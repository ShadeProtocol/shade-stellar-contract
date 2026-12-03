# Marketplace escrow integration

This guide shows how to create a standalone escrow for each marketplace order with `escrow_factory`, record deposits, and release an order after delivery. The standalone `escrow` contract is a bookkeeping example, not a token-custody contract.

> **Warning:** `deposit(amount)` only increments a stored number; it does not transfer or hold tokens. `release()` only emits a `ReleasedEvent` and changes the status; it does not pay the seller. Neither `buyer` nor any token is authenticated during `deposit`. Do not treat this contract as securing a real payment. Any actual token movement must be implemented and independently secured by your application.

## Prerequisites

- A Stellar CLI network and funded accounts; see [Prerequisites](../getting-started/prerequisites.md).
- A deployed, initialized `escrow_factory` whose stored WASM hash points to the intended `escrow` WASM.
- The factory ID, buyer and seller addresses, and an application-owned order ID.
- For the TypeScript steps, generated clients for both WASMs; see [Generating and using contract bindings](contract-bindings.md).

The examples use `testnet`, account identities named `deployer` and `buyer`, and amounts in illustrative integer units. The contract stores no token address or decimals; define amount units in your application and never assume the value represents a token transfer.

## Prepare the factory

Build and optimize the example contracts from the separate `example/` workspace:

```bash
cargo build --manifest-path example/Cargo.toml \
  --target wasm32v1-none --release -p escrow -p escrow_factory

stellar contract optimize --wasm example/target/wasm32v1-none/release/escrow.wasm
stellar contract optimize --wasm example/target/wasm32v1-none/release/escrow_factory.wasm
```

Install the escrow WASM and deploy the factory. Save the hash and contract ID printed by these commands:

```bash
ESCROW_WASM_HASH=$(stellar contract install \
  --wasm example/target/wasm32v1-none/release/escrow.optimized.wasm \
  --source deployer --network testnet)

FACTORY_ID=$(stellar contract deploy \
  --wasm example/target/wasm32v1-none/release/escrow_factory.optimized.wasm \
  --source deployer --network testnet)
```

Initialize the factory once with that hash:

```bash
stellar contract invoke \
  --id $FACTORY_ID --source deployer --network testnet \
  -- initialize \
  --escrow_wasm_hash $ESCROW_WASM_HASH
```

`initialize` has no authorization check and can only succeed once. Initialize a new factory promptly; whoever initializes it first chooses the escrow WASM used by every escrow it deploys. The factory has no method to change that hash later. Generate TypeScript clients from the optimized escrow and factory WASMs as described in the bindings guide.

## Create and track one escrow per order

Call `deploy_escrow(buyer, seller, required_amount)` for each order. The factory returns a randomly derived escrow address and appends it to its full deployment list. Store the returned address against your own order ID: the factory has no order ID parameter, per-order lookup, or deployment event.

```bash
ESCROW_ID=$(stellar contract invoke \
  --id $FACTORY_ID --source deployer --network testnet \
  -- deploy_escrow \
  --buyer $(stellar keys address buyer) \
  --seller $(stellar keys address seller) \
  --required_amount 1000000)
```

`deploy_escrow` does not require buyer or seller authorization. The factory initializes the new instance before returning its address.

Read the factory's complete list and the escrow's state with the read-only methods:

```bash
stellar contract invoke --id $FACTORY_ID --network testnet -- get_escrows

stellar contract invoke --id $ESCROW_ID --network testnet -- status
stellar contract invoke --id $ESCROW_ID --network testnet -- deposited_amount
stellar contract invoke --id $ESCROW_ID --network testnet -- required_amount
```

`status` is `Created`, `Funded`, or `Released`. `get_escrows` returns every address in deployment order; it is not paginated or indexed by buyer, seller, or order. Keep your own order-to-address mapping rather than repeatedly scanning the full list as it grows.

## Record buyer deposits

Call `deposit(amount)` one or more times while the escrow is `Created`. Partial deposits accumulate, and the status stays `Created` until the total equals `required_amount`. Although the example submits the call as the buyer, the contract does not check the caller or require buyer authorization.

```bash
stellar contract invoke \
  --id $ESCROW_ID --source buyer --network testnet \
  -- deposit --amount 400000

stellar contract invoke --id $ESCROW_ID --network testnet -- deposited_amount
stellar contract invoke --id $ESCROW_ID --network testnet -- status

stellar contract invoke \
  --id $ESCROW_ID --source buyer --network testnet \
  -- deposit --amount 600000
```

After the second call, `deposited_amount` equals `required_amount` and `status` becomes `Funded`. Each amount must be positive. If a call would push the total above `required_amount`, it fails with `Overfunded`; the excess is not accepted or refunded. No deposit event is published.

## Confirm delivery and release

Delivery confirmation belongs to your marketplace application; the escrow has no delivery field or delivery-confirmation method. After your application verifies delivery and the escrow is `Funded`, ask the buyer to authorize `release()`.

```bash
# Check status is Funded before asking the buyer to authorize release.
stellar contract invoke --id $ESCROW_ID --network testnet -- status

stellar contract invoke \
  --id $ESCROW_ID --source buyer --network testnet \
  -- release
```

The stored buyer must authorize `release`, and the status must be `Funded`. A successful call sets the status to `Released` and emits `ReleasedEvent { buyer, seller, amount }`. Your application can use the event as a signal, but it does not represent a token transfer.

## TypeScript example

This end-to-end example uses generated clients. Supply `operatorSignTransaction` for the factory call and `buyerSignTransaction` for buyer submissions; do not put secret keys in application source. `deliveryWasConfirmed` represents an application-owned check, not a contract method.

```typescript
import { Client as FactoryClient } from "./bindings/escrow_factory/src/index.js";
import {
  Client as EscrowClient,
  EscrowStatus,
} from "./bindings/escrow/src/index.js";

declare const rpcUrl: string;
declare const networkPassphrase: string;
declare const factoryId: string;
declare const buyer: string;
declare const seller: string;
declare const operatorSignTransaction: (xdr: string) => Promise<string>;
declare const buyerSignTransaction: (xdr: string) => Promise<string>;
declare function deliveryWasConfirmed(orderId: string): Promise<boolean>;

const factory = new FactoryClient({
  contractId: factoryId,
  rpcUrl,
  networkPassphrase,
});

const orderId = "order-123";
const deployTx = await factory.deploy_escrow({
  buyer,
  seller,
  required_amount: 1_000_000n,
});
const { result: escrowAddress } = await deployTx.signAndSend({
  signTransaction: operatorSignTransaction,
});

// Persist this mapping in your marketplace database.
const escrowsByOrder = new Map<string, string>([[orderId, escrowAddress]]);
const escrow = new EscrowClient({
  contractId: escrowAddress,
  rpcUrl,
  networkPassphrase,
});

// Deposits are bookkeeping calls only; the contract does not move tokens.
await (
  await escrow.deposit({ amount: 400_000n })
).signAndSend({ signTransaction: buyerSignTransaction });
await (
  await escrow.deposit({ amount: 600_000n })
).signAndSend({ signTransaction: buyerSignTransaction });

const [{ result: status }, { result: deposited }, { result: required }] =
  await Promise.all([
    escrow.status({}),
    escrow.deposited_amount({}),
    escrow.required_amount({}),
  ]);

if (status !== EscrowStatus.Funded || deposited !== required) {
  throw new Error("Escrow is not fully funded");
}

if (!(await deliveryWasConfirmed(orderId))) {
  throw new Error("Delivery has not been confirmed by the marketplace");
}

// The contract requires the stored buyer to authorize this call.
await (await escrow.release({})).signAndSend({
  signTransaction: buyerSignTransaction,
});

const { result: finalStatus } = await escrow.status({});
if (finalStatus !== EscrowStatus.Released) {
  throw new Error("Escrow release was not recorded");
}

console.log({ orderId, escrowAddress, finalStatus });
```

Use the factory client to enumerate deployed instances when needed:

```typescript
const { result: allEscrowAddresses } = await factory.get_escrows({});
```

This is the entire unpaginated list. The value returned by `deploy_escrow` is the reliable way to associate a new instance with its order.

## Lifecycle and failure cases

This sequence shows the contract calls and the marketplace's separate delivery decision. `deposit` and `release` update escrow bookkeeping; neither transfers tokens.

```mermaid
sequenceDiagram
    participant Buyer
    participant Marketplace
    participant Factory as escrow_factory
    participant Escrow as per-order escrow
    participant Seller

    Marketplace->>Factory: deploy_escrow(buyer, seller, required_amount)
    Factory->>Escrow: deploy and initialize
    Escrow-->>Factory: escrow address
    Factory-->>Marketplace: escrow address
    Marketplace->>Buyer: provide escrow address and order details
    Buyer->>Escrow: deposit(amount), one or more calls
    Note over Escrow: Accumulates deposited_amount; Funded only at exact required_amount
    Seller->>Marketplace: deliver order
    Marketplace->>Buyer: confirm delivery in marketplace
    Buyer->>Escrow: release() with buyer authorization
    Escrow-->>Marketplace: ReleasedEvent (signal only; no token transfer)
```

| Case | Contract behavior | Marketplace handling |
|---|---|---|
| Partial deposit | Adds the amount; status remains `Created` until the total reaches `required_amount`. `release` fails before funding. | Track the partial total and keep the order pending. |
| Deposit exceeds the required total | Fails with `Overfunded`; the attempted call does not update the total. There is no excess refund because no tokens were transferred. | Check the remaining amount before submitting a deposit. |
| Buyer never deposits | The escrow remains `Created` indefinitely. There is no deadline, cancellation, refund, or expiry transition. | Handle order cancellation and any real payment refund outside this contract. |
| Delivery is not confirmed | The contract cannot check delivery and does not prevent a buyer-authorized release once funded. | Enforce delivery policy in your application before requesting buyer authorization. |

## Refunds and disputes

The factory-deployed `EscrowContract` exposes no refund, dispute, arbitration, or expiry method. It has no `Refunded`, `Disputed`, or `Expired` status. Only a funded escrow can be released, and only the stored buyer can authorize that release; the contract provides no seller or arbiter override.

The repository also contains a distinct, feature-gated `from-shade` escrow module with a seller-authorized `refund_escrow` function. That is not part of the standalone `EscrowContract` ABI deployed by this factory and cannot refund these factory-created instances. It does not add a dispute path to this flow. The [escrow contract reference](../../example/docs/contracts/escrow.md) details the differences. The open [known-limitations issue #553](https://github.com/ShadeProtocol/shade-stellar-contract/issues/553) proposes cataloging escrow dispute gaps; it does not implement a dispute path. Earlier [dispute-initiation issue #215](https://github.com/ShadeProtocol/shade-stellar-contract/issues/215) and [dispute-resolution issue #197](https://github.com/ShadeProtocol/shade-stellar-contract/issues/197) are closed and do not add methods to the current factory-deployed ABI.

## Related pages

- [Generating and using contract bindings](contract-bindings.md)
- [Building the contracts](../getting-started/building.md)
- [Escrow contract reference](../../example/docs/contracts/escrow.md)

← [Back to guides](README.md)
