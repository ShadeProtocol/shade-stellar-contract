# Network environments and deployed addresses

This page is the canonical reference for Stellar network connection settings, Shade deployment records, and the token addresses configured for those deployments. Network endpoints and public test assets can change; verify them before each deployment.

## Network connection settings

| Network | Soroban RPC endpoint | Network passphrase | Friendbot | Reset cadence | Recommended use |
|---|---|---|---|---|---|
| Local (`local`) | `http://localhost:8000/rpc` | `Standalone Network ; February 2017` | Yes, when the local container provides it: `http://localhost:8000/friendbot?addr=<G...>` | Controlled by the local operator; recreating the container or its data can reset the ledger. | Unit and integration development with disposable state. |
| Testnet (`testnet`) | `https://soroban-testnet.stellar.org` | `Test SDF Network ; September 2015` | Yes: `https://friendbot.stellar.org` (test XLM) | Regular resets, typically 2–4 times a year. Reset dates are announced on the [Stellar Dashboard](https://dashboard.stellar.org); do not rely on an exact date. | Stable development and integration testing against public infrastructure. |
| Futurenet (`futurenet`) | `https://rpc-futurenet.stellar.org` | `Test SDF Future Network ; October 2022` | Yes: `https://friendbot-futurenet.stellar.org` (test XLM) | As needed; there is no fixed schedule. | Testing protocol features before they reach Testnet. Expect disruption and resets. |
| Mainnet (`mainnet`) | Provider-specific; choose an endpoint from the [Stellar RPC provider list](https://developers.stellar.org/docs/data/apis/rpc/providers). | `Public Global Stellar Network ; September 2015` | No. Use a funded account and real XLM. | Never. | Production only; transactions and contract state are permanent. |

These are the current Stellar CLI network defaults. A custom local network can use a different RPC URL and passphrase; check the configured pair with `stellar network ls` and do not mix a passphrase from one network with another network's RPC.

The public Testnet resets periodically and clears accounts, token contracts, Shade contracts, and all ledger state. After a reset, old contract IDs no longer refer to the prior deployment. Redeploy from the intended source revision, reapply configuration, verify the new IDs and hashes, and update this registry and application configuration. The [deployment runbook](../operations/deployment.md) describes the deployment and verification steps.

The repository's automated deployment runner supports only Testnet and Mainnet. Futurenet and local deployments are manual or disposable environments, not managed release deployments.

## Current deployment registry

The registry below reflects the project records checked into this repository as of **2026-12-03**. An entry of “No canonical record” means that no verified contract ID, WASM SHA-256, UTC deployment date, or release tag is available to publish. It does not claim that no one has ever deployed a personal or temporary instance.

The core deployment runner operates on `shade` and the `account` WASM template. The seven standalone examples are `crowdfund`, `crowdfund_factory`, `escrow`, `escrow_factory`, `subscription`, `ticketing`, and `ticketing_factory`; they live outside the root workspace and have no canonical network deployment records here.

| Contract artifact | Local | Testnet | Futurenet | Mainnet |
|---|---|---|---|---|
| `shade` | Ephemeral per-run ID; record locally if needed. | No canonical record. | No canonical record. | Not deployed in the project registry. |
| `account` template WASM | Uploaded per local deployment; merchant instance IDs are per deployment. | No canonical record. | No canonical record. | Not deployed in the project registry. |
| `crowdfund` | No canonical record. | No canonical record. | No canonical record. | No canonical record. |
| `crowdfund_factory` | No canonical record. | No canonical record. | No canonical record. | No canonical record. |
| `escrow` | No canonical record. | No canonical record. | No canonical record. | No canonical record. |
| `escrow_factory` | No canonical record. | No canonical record. | No canonical record. | No canonical record. |
| `subscription` | No canonical record. | No canonical record. | No canonical record. | No canonical record. |
| `ticketing` | No canonical record. | No canonical record. | No canonical record. | No canonical record. |
| `ticketing_factory` | No canonical record. | No canonical record. | No canonical record. | No canonical record. |

There are no release tags in the repository yet. The checked-in [`deploy/testnet.toml`](../../deploy/testnet.toml) and [`deploy/mainnet.toml`](../../deploy/mainnet.toml) have blank token addresses. The IDs and hashes shown as examples in the [Stellar CLI cookbook](cli-cookbook.md) are not deployment records: they do not have a verified network, deployment date, or release tag associated with them.

For each shared deployment, record all of the following together. For `account`, record the uploaded WASM hash rather than treating the reusable template WASM as one deployed account contract.

| Field | What to record |
|---|---|
| Network | `local`, `testnet`, `futurenet`, or `mainnet`, and the matching passphrase. |
| Contract | Contract name and whether the entry is a deployed instance or an uploaded WASM template. |
| Contract ID | The exact ID returned by deployment; use `N/A` for a WASM upload with no instance. |
| WASM SHA-256 | Hash of the exact optimized WASM deployed or uploaded; verify it against the release's `SHA256SUMS` where applicable. |
| Deployment date | UTC timestamp, and ledger or transaction hash when available. |
| Source version | Git tag and commit SHA. If the deployment is not from a tagged release, record the commit SHA and mark the tag `none`. |

## Accepted tokens

Accepted tokens are configured on each Shade instance; there is no network-wide Shade whitelist. The repository's Testnet and Mainnet deployment templates are currently blank, so this project does not publish a configured accepted-token list for either shared network.

| Network | Token address and status |
|---|---|
| Local | Derive the native XLM Stellar Asset Contract (SAC) address for the local network with `stellar contract asset id --asset native --network local`. It is not automatically accepted by a Shade instance. |
| Testnet | The native XLM SAC is `CDLZFC3SYJYDZT7K67VZ75HPJVIEUVNIXF47ZG2FB2RMQQVU2HHGCYSC`. The testnet smoke script derives this address and accepts it only on the fresh, temporary Shade instance created by that run. No persistent Shade deployment or USDC address is registered here. |
| Futurenet | Derive the native XLM SAC address with `stellar contract asset id --asset native --network futurenet`. No accepted-token configuration is registered here. |
| Mainnet | Derive the native XLM SAC address with `stellar contract asset id --asset native --network mainnet`. No accepted-token configuration is registered here; verify every production token and issuer independently before configuring a deployment. |

The SAC address is network-dependent. For example, do not copy the Testnet XLM SAC address to another network. Testnet USDC and other test assets can be reissued or change across resets; this repository does not pin a verified Testnet USDC contract address. Confirm the current issuer and contract ID from the asset issuer or a trusted network source before adding it to `deploy/testnet.toml`.

## Updating this registry

Update this page as part of every shared-network deployment or redeployment:

1. Follow the [deployment runbook](../operations/deployment.md), and save the generated `.stellar/deployments/<network>.json` record with the team's operational records. That local file is ignored by Git and is not a substitute for this published registry.
2. Verify the deployed contract ID, the optimized WASM hash, the network, and the initialized configuration against the target RPC. Record the deployment date, source commit, release tag (or `none`), and accepted token contract addresses.
3. Update the matching rows in this registry in the same change that records the deployment. For a `shade` redeployment on Testnet, mark the prior ID as superseded rather than silently replacing it; retain enough history to identify which tag and hash each ID used.
4. After a Testnet or Futurenet reset, mark pre-reset IDs as expired and record the reset date before publishing replacement IDs. Do not point integrators at IDs from the cleared ledger.
5. Review the registry change independently for Mainnet, then update any deployment scripts or application configuration that consume the addresses.

Do not add per-run local IDs to the shared deployment registry. Keep local IDs with the test run that produced them.

## Related pages

- [Deployment runbook](../operations/deployment.md)
- [Verifying deployed contracts](../security/verifying-deployments.md)
- [Releases runbook](../operations/releases.md)
- [Stellar network documentation](https://developers.stellar.org/docs/networks)

← [Back to reference](README.md)
