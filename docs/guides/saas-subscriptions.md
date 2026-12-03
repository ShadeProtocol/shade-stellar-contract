# SaaS subscriptions integration guide

This guide wires the standalone `subscription` Soroban contract into a SaaS product: configure an accepted token and billing plan, enroll a customer, authorize recurring charges, provision access from on-chain state, and handle plan changes and cancellations.

> **Important:** This is the standalone `subscription` contract in `example/subscription/`, not the separate subscription feature built into the Shade hub. They have different interfaces and capabilities. See [Choosing a subscription model](../../example/docs/concepts/choosing-a-subscription-model.md) before selecting which one to integrate.

## Prerequisites

- Deploy and initialize the standalone subscription contract. Keep its contract ID, RPC URL, and matching network passphrase in your environment configuration.
- Have the plan merchant and contract admin addresses available. The merchant manages its plans; the admin controls the contract's accepted-token list.
- Confirm the token contract is deployed on the same network and decide its decimals. Plan amounts are integers in token base units.
- Generate TypeScript bindings for the deployed contract as described in [Generating and using contract bindings](contract-bindings.md). The examples below use the generated `Client`; replace the IDs, addresses, signer callbacks, and business-specific persistence functions with your own.

```typescript
import {
  ChargeOutcome,
  Client,
  SubscriptionStatus,
} from "./bindings/subscription/src/index.js";

const client = new Client({
  contractId: process.env.SUBSCRIPTION_CONTRACT_ID!,
  rpcUrl: process.env.RPC_URL!,
  networkPassphrase: process.env.NETWORK_PASSPHRASE!,
});
```

Provide a `signTransaction` callback from the relevant wallet for every write. Do not put secret keys in frontend or backend source code; use a wallet integration or a secret manager. Generated write calls are simulated first and then submitted with `.signAndSend({ signTransaction })`.

## 1. Configure accepted tokens and create a plan

The admin must add a token to the standalone subscription contract before a merchant can create a plan using it. This token list belongs to that contract instance; configuring a token on the Shade hub does not add it here.

```typescript
const acceptedTokenTx = await client.add_accepted_token({
  token: tokenAddress,
});
await acceptedTokenTx.signAndSend({ signTransaction: adminSigner });
```

The merchant creates a plan with a positive amount and non-zero interval. `interval` and `trial_period` are seconds; `amount` is base units. `creator` is optional: if set, charges are paid to that address instead of the merchant.

```typescript
const planTx = await client.create_plan({
  merchant: merchantAddress,
  description: "Pro monthly",
  token: tokenAddress,
  amount: 9_900_000n, // example: 0.99 tokens when the token has 7 decimals
  interval: 30n * 24n * 60n * 60n,
  creator: undefined,
  trial_period: 0n,
});
const { result: planId } = await planTx.signAndSend({
  signTransaction: merchantSigner,
});
```

New plans have a `grace_period` of zero. Set a grace period before enrolling customers if the product should allow time to recover a failed allowance. With zero grace, a due charge that finds insufficient allowance immediately terminates the subscription.

```typescript
const graceTx = await client.set_plan_grace_period({
  merchant: merchantAddress,
  plan_id: planId,
  grace_period: 7n * 24n * 60n * 60n, // seven days
});
await graceTx.signAndSend({ signTransaction: merchantSigner });
```

The grace period is shared by every subscription on the plan. It is read live, so changing it also changes the deadline for subscriptions already in `PastDue`.

## 2. Enroll a customer and authorize billing

Signup is a two-call customer journey. `subscribe` creates an `Active` record and returns its `sub_id`, but it does not charge the customer or grant an allowance. Then `authorize_billing` asks the customer's wallet to approve the contract as a spender for a chosen number of cycles.

```typescript
const subscribeTx = await client.subscribe({
  customer: customerAddress,
  plan_id: planId,
});
const { result: subId } = await subscribeTx.signAndSend({
  signTransaction: customerSigner,
});

const authorizeTx = await client.authorize_billing({
  customer: customerAddress,
  sub_id: subId,
  cycles: 12, // u32: authorize the current plan amount for 12 charges
});
await authorizeTx.signAndSend({ signTransaction: customerSigner });

const { result: allowance } = await client.get_billing_allowance({
  customer: customerAddress,
  sub_id: subId,
});
await saveSubscriptionForCustomer(customerAddress, subId);
```

Persist the returned `subId` during signup: the contract emits no event when a subscription is created. Verify the allowance before showing signup as complete. Authorization is an ordinary token allowance, not a guarantee that the customer still has enough token balance when a charge is attempted.

`authorize_billing` sets the allowance to `plan.amount × cycles`; calling it again replaces the remaining allowance rather than adding to it. Its expiration is approximately one day per authorized cycle, independent of the plan interval. Choose the cycle count with the expiration and billing interval in mind, and prompt the customer to re-authorize before it expires. See [Subscription billing authorization and allowances](../../example/docs/concepts/subscription-billing-authorization.md) for the calculation and token behavior.

Before the wallet prompt, show the customer the token, plan price and interval, the number of cycles being authorized, and the allowance amount. Explain that this is a token-spender approval for recurring charges. A first charge is due at `created_at + trial_period`; with `trial_period: 0`, the keeper may charge as soon as it processes the subscription. Set a trial period or delay access according to your product's signup and payment policy. The contract does not define whether an `Active` customer should receive paid access before the first successful charge.

## 3. Run recurring charges

The contract does not schedule or execute its own billing. An off-chain keeper selects subscriptions to process and calls `process_billing_cycle`; this batch entry point returns one `ChargeOutcome` per ID in the same order. It is permissionless, but the submitting account pays transaction fees.

```typescript
const subIds = await dueOrPastDueSubscriptions(); // bigint[] from your own store
const batchTx = await client.process_billing_cycle({ sub_ids: subIds });
const { result: outcomes } = await batchTx.signAndSend({
  signTransaction: keeperSigner,
});

for (let i = 0; i < subIds.length; i++) {
  await handleChargeOutcome(subIds[i], outcomes[i]);
}
```

Use the [Billing Keeper Operator Guide](../../example/docs/operations/billing-keeper.md) for due-time calculation, discovery, retry behavior, batch sizing, and monitoring. Prefer the forgiving batch entry point over strict `charge`: ordinary insufficient allowance and not-due cases become outcomes rather than aborting the batch. Token transfer failures, such as a customer balance that cannot cover a charge, can still fail the transaction.

## 4. Map state and outcomes to product access

Use both the keeper's `ChargeOutcome` and the subscription's current `SubscriptionStatus`. Outcomes describe a particular charge attempt; status is the durable state to reconcile against. The product decides its entitlement policy, but a common mapping is:

| Contract state or outcome | Suggested SaaS action |
|---|---|
| `Active` | Grant or retain access according to the product's paid-through/trial policy. `Active` alone does not prove a charge has succeeded or that an allowance exists. |
| `Charged` | Record the successful renewal and extend the customer's paid-through period. |
| `EnteredGrace` / `PastDue` | Keep access during the configured grace window if that matches your terms; notify the customer to restore allowance. While `PastDue`, they must use the token's standard `approve` call directly; `authorize_billing` only accepts `Active` subscriptions. |
| `Recovered` | Record the successful retry, clear dunning, and restore normal access. |
| `Terminated` | Revoke access. This state is terminal; the customer must subscribe again to create a new subscription. |
| `Cancelled` | Stop future billing. Apply your communicated cancellation policy to any already-paid time; a plain cancellation does not refund the unused cycle. |
| `NotDueYet` | No billing or access change. |
| `Skipped` | Re-read the subscription and stop scheduling it; it was already cancelled or terminated. |

There is an important recovery limitation: `authorize_billing` rejects a `PastDue` subscription. Before the grace deadline, the customer must directly call the billing token's SEP-41 `approve` entry point, naming the subscription contract as spender and granting enough allowance for a charge. Then the keeper must retry with `process_charge` or `process_billing_cycle`; a successful retry returns `Recovered` and restores `Active`. Once active again, the customer can use `authorize_billing` to replenish future cycles.

For example, with a generated client for the billing token contract:

```typescript
const approveTx = await tokenClient.approve({
  from: customerAddress,
  spender: subscriptionContractId,
  amount: planAmount, // i128 base units; enough for the retry charge
  expiration_ledger: expirationLedger, // a future ledger sequence
});
await approveTx.signAndSend({ signTransaction: customerSigner });
```

```typescript
async function handleChargeOutcome(subId: bigint, outcome: ChargeOutcome) {
  switch (outcome) {
    case ChargeOutcome.Charged:
      await recordRenewal(subId);
      break;
    case ChargeOutcome.Recovered:
      await clearDunning(subId);
      await recordRenewal(subId);
      break;
    case ChargeOutcome.EnteredGrace:
      await notifyPaymentActionRequired(subId);
      break;
    case ChargeOutcome.Terminated:
    case ChargeOutcome.Skipped:
      break;
    case ChargeOutcome.NotDueYet:
      return;
  }

  const { result: subscription } = await client.get_subscription({
    sub_id: subId,
  });
  switch (subscription.status) {
    case SubscriptionStatus.Active:
      await reconcileActiveEntitlement(subId, subscription);
      break;
    case SubscriptionStatus.PastDue:
      await applyGraceEntitlement(subId, subscription);
      break;
    case SubscriptionStatus.Cancelled:
    case SubscriptionStatus.Terminated:
      await revokeAccessAccordingToTerms(subId, subscription.status);
      break;
  }
}
```

Do not build access control solely from events. `SubRenewed` marks successful charges and recoveries, and `SubExpired` is emitted for both cancellation and termination, but entering `PastDue` emits no event. Subscription creation and plan updates also emit no event. Persist IDs from signup, record keeper outcomes, and poll `get_subscription`/`get_plan` to reconcile. See [Subscription grace periods and past-due handling](../../example/docs/concepts/subscription-grace-periods.md) for the full state machine.

## 5. Change plan pricing or interval

Plan changes affect all subscriptions attached to that plan. The new amount is used at the next charge; changing the interval changes the due-time calculation from the existing `last_charged` timestamp. Neither method updates a customer's existing token allowance or emits a plan-change event.

```typescript
const priceTx = await client.update_plan_amount({
  merchant: merchantAddress,
  plan_id: planId,
  new_amount: 12_900_000n,
});
await priceTx.signAndSend({ signTransaction: merchantSigner });

const intervalTx = await client.update_plan_interval({
  merchant: merchantAddress,
  plan_id: planId,
  new_interval: 30n * 24n * 60n * 60n,
});
await intervalTx.signAndSend({ signTransaction: merchantSigner });
```

Communicate price and cadence changes before applying them. After a price increase, an existing allowance may cover fewer cycles; inspect `get_billing_allowance` and prompt customers to authorize their full desired remaining coverage at the new price. Re-authorization replaces the allowance. A price decrease can leave more allowance than expected. Interval changes can move the next charge earlier or later for every existing subscriber; they do not prorate the current cycle. There is no dedicated plan-update event, so track the merchant's successful update transaction and reconcile `get_plan`.

## 6. Cancel a subscription

### Stop future billing without a refund

The customer or plan merchant may call `cancel_subscription`. Customer-initiated cancellation also zeros the customer's token allowance in the same call. Merchant-initiated cancellation changes the subscription status but cannot revoke the customer's allowance; the customer may call `revoke_billing_authorization` separately.

```typescript
const cancelTx = await client.cancel_subscription({
  caller: customerAddress,
  sub_id: subId,
});
await cancelTx.signAndSend({ signTransaction: customerSigner });
```

Tell the customer that renewal has stopped and explain the effective access end date under your terms. The contract does not issue a refund or decide whether access continues through already-paid time. Read the resulting status and apply your stored paid-through policy.

### Cancel and refund unused time

Use `quote_prorated_refund` to show an estimate, then call `cancel_with_prorated_refund` only when your terms promise a refund and the refund source agrees. The formula prorates the current plan amount by the unused seconds in the current interval, rounded down to token base units. The source is `plan.creator` when configured, otherwise the merchant. It needs sufficient token balance and a pre-approved allowance to the subscription contract. The caller and counterparty must both authorize the refund transaction.

```typescript
const { result: estimate } = await client.quote_prorated_refund({
  sub_id: subId,
});
showRefundEstimate(formatTokenAmount(estimate, tokenDecimals));

// Submit only after the required customer and refund-source authorizations
// have both been collected by your wallet/transaction flow.
const refundTx = await client.cancel_with_prorated_refund({
  caller: customerAddress,
  sub_id: subId,
});
await submitWithCustomerAndRefundSourceAuthorization(refundTx);
```

The quote is time-sensitive: the amount is recomputed at execution and may be lower than the displayed estimate. No refund is available if the subscription was never charged or the billing interval has elapsed; the call then fails with `NothingToRefund`. This path sets status to `Cancelled` but does **not** revoke the customer's remaining billing allowance; the customer should call `revoke_billing_authorization` if they also want to remove it. See [Subscription prorated cancellation refunds](../../example/docs/concepts/subscription-prorated-refunds.md) for the formula, two-party authorization requirements, and failure cases.

Before requesting both authorizations, explain that the quoted refund is only an estimate and depends on the plan's current amount and the execution time. After confirmation, tell the customer the final refunded amount, that renewal is cancelled, and the access end date under your terms.

Regardless of cancellation path, `SubExpired` is not enough to distinguish cancellation from grace-period termination. Read `get_subscription(sub_id).status` before updating customer access or support records.

## Related pages

- [Billing Keeper Operator Guide](../../example/docs/operations/billing-keeper.md)
- [Subscription contract reference](../../example/docs/contracts/subscription.md)
- [Subscription billing authorization and allowances](../../example/docs/concepts/subscription-billing-authorization.md)
- [Subscription grace periods and past-due handling](../../example/docs/concepts/subscription-grace-periods.md)
- [Subscription prorated cancellation refunds](../../example/docs/concepts/subscription-prorated-refunds.md)
- [Generating and using contract bindings](contract-bindings.md)
