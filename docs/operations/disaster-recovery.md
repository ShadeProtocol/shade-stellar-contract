# Disaster Recovery and Business Continuity Plan

This plan covers recovery when a capability needed to operate Shade is lost or unavailable: privileged keys, RPC access, indexer data, keeper infrastructure, or archived contract state. It complements the [Admin Operations and Incident Response Runbook](admin-runbook.md), which covers active incidents, pausing, and investigation, and the [Contract Upgrade Runbook](upgrade-runbook.md), which covers code upgrades.

The plan assumes that Stellar's ledger remains authoritative. Application databases, RPC providers, keeper hosts, logs, and local archives are replaceable views or operational dependencies; they must never be treated as the source of truth for balances, invoices, payments, events, or contract configuration.

## Recovery objectives and operating rules

The objectives below are targets for a prepared team, not guarantees supplied by this repository. Record the actual outage start, detection time, containment time, restoration time, and data-loss window for every exercise or incident.

| Capability | Target RTO | Target RPO | Primary recovery source |
|---|---:|---:|---|
| Admin control or signer replacement | 4 hours | 0 committed ledgers | A second approved signer or pre-approved admin-transfer procedure |
| Platform account key | 4 hours | 0 committed ledgers | New controlled account plus on-chain `set_platform_account` |
| RPC access | 1 hour | 0 ledgers | Independent provider or self-hosted endpoint |
| Indexer database | 24 hours | 0 on-chain events | Rebuild from Stellar ledger/event history |
| Billing keeper | 4 hours to resume; 24 hours to reconcile | 0 committed state; missed work retained | Replacement keeper and contract state |
| Archived contract state | 24 hours to inspect; no guaranteed restoration | 0 committed ledgers | Ledger, archived WASM, deployment records, and event history |

RPO is zero for committed on-chain state. A transaction that was never committed must be retried only after checking its status and current contract state; never assume that a client timeout means the transaction failed.

For every recovery:

1. Declare an incident owner and a communications owner.
2. Freeze unrelated deployments and privileged changes.
3. Preserve evidence: transaction hashes, ledger numbers, provider responses, logs, key-custody audit records, and the last known-good deployment artifact.
4. Use two-person review for key changes, contract upgrades, fee changes, platform-account changes, and any recovery that can move funds.
5. Verify on-chain state with an independent RPC or explorer before declaring recovery complete.

## Scenario 1: Admin key loss or compromise

### Impact

The admin controls pause/unpause, upgrades, token and oracle configuration, fees, roles, merchant controls, platform-account configuration, and admin transfer. A lost key can permanently lock these operations. A compromised key can change configuration or upgrade the contract and may put future payments at risk.

### Detection

- The signer cannot authenticate or the key-custody system reports loss.
- An unexpected `ContractUpgradedEvent`, `FeeSetEvent`, `RoleGrantedEvent`, `AdminTransferProposedEvent`, or other privileged transaction appears.
- `get_admin`, role state, fees, accepted tokens, oracle configuration, or platform account differs from the approved change log.

### Recovery steps

1. Treat compromise as active: pause the contract using the trusted admin path if the key is still available, and stop keeper, deployment, and admin automation.
2. Query `get_admin`, pending admin state, recent privileged events, and the current contract version from an independent RPC. Record the ledger and transaction hashes.
3. If the current admin key is controlled, rotate it using the two-step `propose_admin_transfer` / `accept_admin_transfer` procedure in the Admin Runbook. The proposed admin must sign the acceptance itself.
4. If a transfer was already proposed and the pending address is controlled, have that address accept it; do not create a second proposal unless reviewed.
5. If the key is lost and no controlled pending transfer exists, there is no on-chain recovery path in the current contract. Deploy a reviewed successor, initialize it with a new admin, migrate only what the protocol explicitly supports, and communicate the new contract ID. Do not claim the old deployment was rolled back.
6. For compromise, revoke unnecessary Manager roles, correct fees/oracles/platform account, inspect upgrade events, and use the Upgrade Runbook before unpausing or moving traffic.
7. Rotate all off-chain credentials that could have been stored with or accessed by the compromised operator, then verify with a second operator.

### Objective and limits

Target: regain controlled admin access within 4 hours when a second signer or pending transfer exists. A lost sole admin key without a pending transfer is unrecoverable for that deployment; only prevention, rapid migration to a successor deployment, and customer communication remain available.

### Preventive controls

- Use a hardware-backed, reviewed multisignature or contract-controlled admin where supported by the deployment design; do not leave a production deployment dependent on one untested key.
- Keep two independently controlled recovery signers and test `require_auth` on testnet.
- Store no private keys in the repository, CI logs, shell history, or deployment artifacts.
- Require two-person approval and transaction simulation for upgrades, fees, roles, or account changes.
- Maintain an approved admin-transfer transaction template and an offline record of the intended successor address.

## Scenario 2: Platform account key loss

### Impact

The platform account receives platform fees. Losing its key prevents withdrawal or other account operations for that account, but does not by itself invalidate invoice settlement. A compromised key can expose accumulated platform funds.

### Detection

- The platform account cannot sign a read-only balance check or withdrawal.
- The account's balance or outgoing transactions differ from the treasury record.
- `get_platform_account` does not match the approved account record.

### Recovery steps

1. Pause fee-sensitive operational changes and determine whether the key is lost or compromised. Do not rotate the account merely because a withdrawal failed until the failure is diagnosed.
2. Query `get_platform_account`, token balances, and recent outgoing transactions from an independent RPC. Preserve the last known ledger.
3. If the account is compromised and its key still works, move funds only under the incident approval process, then rotate credentials and set a new controlled platform account.
4. Generate and independently verify a new platform account. The admin must call `set_platform_account` and read back `get_platform_account` from two RPC sources.
5. Confirm a small test payment routes only the new platform fee to the new account. Reconcile balances before resuming normal operations.
6. If the old account contains funds and its key is irrecoverably lost, those funds cannot be recovered by Shade; coordinate a transparent customer/treasury response rather than representing the change as a rollback.

### Objective and limits

Target: configure a new platform account within 4 hours when the Shade admin remains available. Funds already held by an account whose key is permanently lost are unrecoverable at the protocol layer.

### Preventive controls

- Use a separate treasury account with threshold or multisignature custody.
- Keep the account address, supported assets, and expected balance in an independently backed-up treasury record.
- Exercise platform-account rotation on testnet and keep a small, disposable smoke-test procedure.
- Monitor `PlatformAccountSetEvent`, fee-routing events, and unexpected outgoing transfers.

## Scenario 3: RPC provider outage

### Impact

Applications, keepers, deployments, and indexers may be unable to submit or observe transactions. The outage does not change committed Stellar state, but retries can duplicate work if transaction status is not checked first.

### Detection

- Health checks fail, latency exceeds the service objective, or responses disagree across providers.
- Submission timeouts occur without a known transaction hash or without a final status.
- Ledger sequence or event streams stop advancing while an independent explorer continues to advance.

### Recovery steps

1. Confirm the incident with a second independent endpoint and classify it as provider-specific or network-wide.
2. Stop blind retries. For every timed-out submission, look up the transaction hash and inspect the relevant contract state before resubmitting.
3. Switch read traffic and transaction submission to the approved secondary provider. Verify network passphrase, chain, protocol version, and latest ledger before signing.
4. Re-run health checks, a harmless read, and a small test transaction on the replacement endpoint. Compare the result with an independent source.
5. Replay any missed indexer range from the last finalized ledger and reconcile keeper actions against on-chain events.
6. Keep the primary provider disabled until it passes the same checks for a sustained observation period; then restore it through a reviewed configuration change.

### Objective and limits

Target: fail over within 1 hour with no on-chain data loss. If all providers and independent network views are unavailable, do not sign transactions; wait for authoritative ledger visibility rather than creating uncertain duplicate submissions.

### Preventive controls

- Maintain at least two providers with independent credentials and routing.
- Pin and verify the network passphrase and expected chain on startup.
- Alert on stale ledgers, error rates, latency, and disagreement between providers.
- Make transaction submission idempotent at the workflow layer by recording hashes and checking status before retrying.

## Scenario 4: Indexer database loss

### Impact

Dashboards, search, webhook delivery, analytics, and reconciliation may be unavailable or incomplete. On-chain balances and contract state remain authoritative. An indexer that resumes from the wrong ledger can create duplicate or missing records.

### Detection

- Database corruption, unavailable storage, failed migrations, or an unexplained gap in indexed ledgers/events.
- The indexer's cursor is behind the network beyond the agreed lag, or independent event counts disagree.
- Reconciliation against contract reads or ledger events fails.

### Recovery steps

1. Stop consumers that would act on incomplete data, especially payout, refund, or keeper automation driven by the indexer.
2. Preserve the database volume, schema version, last committed cursor, and logs. Do not overwrite the only copy while investigating.
3. Provision a clean database from the approved schema and restore the latest backup if it passes integrity checks. Record the backup timestamp and ledger cursor.
4. Choose a replay start ledger at or before the last known-good cursor, with a safety overlap. Re-read contract events and relevant transaction results from the ledger; make writes idempotent by event/transaction identity.
5. Rebuild derived tables, balances, search indexes, analytics, and webhook delivery status. Reconcile invoice, payment, fee, refund, and merchant totals against direct contract queries and an independent event sample.
6. Quarantine duplicate or ambiguous deliveries and replay webhooks only after consumers confirm their idempotency behavior.
7. Publish the recovered cursor and reconciliation result. Resume consumers in dependency order, starting with read-only views and then operational automation.

### Objective and limits

Target: restore a usable index within 24 hours. The rebuild must cover the full retained ledger range required by the product; if the chosen provider cannot serve the required historical range, use an archival provider or a previously exported event archive. A missing, permanently unavailable ledger range cannot be reconstructed from the database alone.

### Preventive controls

- Take encrypted, tested database backups and record their ledger cursor.
- Store immutable event exports and deployment metadata outside the indexer host.
- Keep a checkpoint containing network, contract IDs, schema version, and last finalized ledger.
- Use unique keys for transaction/event identity and make consumers idempotent.
- Run periodic restore drills and compare rebuilt totals with direct on-chain reads.

## Scenario 5: Billing keeper outage and missed cycles

### Impact

Scheduled billing, subscription renewals, or other keeper-triggered calls may be delayed. The contract's committed state is preserved, but customers may see late service, missed webhook notifications, or a backlog of eligible cycles. A keeper must not invent a payment or silently skip a cycle.

### Detection

- Keeper heartbeat or schedule lag exceeds one cycle.
- Expected contract events are absent after a due interval.
- The keeper host, signing key, queue, or RPC dependency is unhealthy.

### Recovery steps

1. Disable the failed worker and preserve its queue, last processed item, transaction hashes, and logs. Prevent two workers from claiming the same cycle unless the claim mechanism is explicitly idempotent.
2. Check contract state and ledger events for each due cycle. Classify each item as committed, pending/unknown, eligible but unprocessed, expired, or invalid.
3. Restore a replacement keeper from the last reviewed release, with a fresh health check and least-privilege signer. Verify network and contract IDs before enabling it.
4. Replay only eligible missed cycles in chronological order, respecting contract time windows, authorization, balances, and any retry/backoff rules. Check transaction status before retrying an unknown submission.
5. Reconcile every replayed cycle to its on-chain event and resulting state. Mark expired or permanently failed cycles for the documented customer-support path; do not force them through with an administrative shortcut.
6. Drain the backlog at a rate that does not overload the RPC or create duplicate customer notifications. Resume the normal schedule only after the backlog and reconciliation report are approved.

### Objective and limits

Target: restore a signing keeper within 4 hours and reconcile all missed cycles within 24 hours. Cycles whose contract-defined window has expired, or whose required funds/authorization are unavailable, may not be recoverable by the keeper; handle them according to the billing and customer policy.

### Preventive controls

- Run redundant workers with a single-leader or durable-claim mechanism.
- Separate keeper signing credentials from the admin and platform-account keys.
- Maintain a durable queue, heartbeat, last-processed cursor, and replay-safe idempotency key.
- Alert before a cycle becomes unrecoverable, not only after a worker crashes.
- Exercise failover and backlog replay on testnet with duplicate-submission tests.

## Scenario 6: Archived contract instance or critical entries

### Impact

An old contract instance, WASM artifact, local state archive, or critical storage entry may be unavailable to an operator. Stellar contract state is on-chain; deleting a local archive does not delete the chain. Conversely, a missing on-chain entry or an irreversible bad write cannot be restored by copying a local file.

### Detection

- A deployment record points to a contract ID that an RPC cannot query.
- A required WASM hash, source commit, event range, or state snapshot is missing.
- A read returns a missing/expired entry, unexpected TTL, or a value inconsistent with the last verified record.

### Recovery steps

1. Verify network, contract ID, ledger, and RPC endpoint. Query an independent provider before treating the instance or entry as lost.
2. Locate the immutable deployment record: source commit/tag, WASM hash, contract ID, initialization transaction, configuration transactions, and last verified ledger.
3. Retrieve the archived WASM/source and reconstruct local tooling from the recorded versions. Never substitute an unverified WASM for an incident response.
4. For indexer or local archive loss, rebuild observations from ledger history and events as in Scenario 4.
5. For an expired or missing recoverable entry, determine whether the contract exposes a safe, authorized reinitialization or migration operation. Use the Upgrade Runbook and testnet rehearsal before any write.
6. If the contract has no recovery/migration operation, deploy a reviewed successor only if the business continuity decision approves it. Publish an explicit mapping from the old contract ID to the successor and reconcile supported balances and obligations; do not fabricate state that cannot be proven from the ledger.
7. Verify all successor configuration, roles, accepted tokens, fees, oracles, and platform account independently before redirecting clients.

### Objective and limits

Target: restore historical inspection within 24 hours if ledger/RPC history and artifacts are available. There is no guaranteed RTO for restoring an arbitrary on-chain storage entry. Soroban has no general undeploy or rollback operation; committed state, paid invoices, transfers, and irreversible writes cannot be erased or restored by this plan.

### Preventive controls

- Keep immutable release artifacts, optimized WASM hashes, contract IDs, initialization/configuration transactions, and toolchain versions.
- Export critical event history and periodic state readbacks to separate storage.
- Monitor TTLs and rehearse any contract-specific extend/restore operation before it is needed.
- Keep source, artifacts, backups, and access credentials in separate failure domains.
- Document which values are derivable from events and which require direct contract reads.

## Scenarios that are not recoverable

The following are explicit limits, not reasons to improvise:

- A sole admin key permanently lost with no pending controlled admin transfer.
- Funds held by a platform or merchant account whose only signing key is permanently lost.
- A committed on-chain transaction, payment, transfer, or configuration write that must be undone; there is no chain rollback or undeploy procedure.
- Contract state that was never emitted, exported, or recoverable from the ledger, when the contract provides no authorized migration or repair method.
- Billing cycles whose contract-defined validity window has expired or whose required authorization/funds cannot be recreated.
- Historical ledger data outside every available RPC/archive retention window.

For each case, the business decision is to contain impact, preserve evidence, communicate the limitation, and use a reviewed successor/migration or customer remediation process where appropriate. Never represent a new deployment or a compensating payment as restoration of the original state.

## Testing and maintenance schedule

| Frequency | Exercise | Evidence to retain |
|---|---|---|
| Every release | Verify deployment artifact, WASM hash, contract ID, admin, platform account, and configuration record | Signed release checklist and read-back results |
| Monthly | Restore an indexer backup and replay a bounded ledger range; compare event identities and financial totals | Restore duration, cursor, reconciliation report, discrepancies |
| Quarterly | RPC failover and billing-keeper failover; replay a deliberately delayed cycle without duplicates | Provider health results, transaction hashes, backlog reconciliation |
| Semi-annually | Test admin-transfer and platform-account rotation on testnet with two operators; exercise lost-key decision path | Approval record, testnet transactions, recovery timing, gaps |
| Annually and after major contract changes | Full continuity exercise covering a simulated provider outage, indexer rebuild, keeper backlog, and archived-artifact recovery | End-to-end timeline, RTO/RPO results, action items and owners |

After every exercise or real incident, update this plan, the Admin Runbook, custody records, monitoring thresholds, and contact/escalation details. A control is not considered operational until the exercise produces evidence that another operator can follow without relying on the original author's local machine.

## Recovery record

Use this minimum record for each incident or drill:

```text
Incident/drill ID:
Start and detection time (UTC):
Scenario:
Incident owner / communications owner:
Network and contract IDs:
Last known-good ledger and state readback:
Affected capability and customer impact:
Containment transaction(s):
Recovery transaction(s):
Independent verification source:
Actual RTO / estimated RPO:
Unrecovered items and customer communication:
Approvers:
Follow-up actions, owners, and due dates:
```
