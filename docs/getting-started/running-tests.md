# Running the test suite

How the Shade Protocol test suite is organized, how to run all of it or any subset, how the generated `test_snapshots/` directories work, and the conventions to follow when you add a test module.

This page assumes you have a working toolchain — see [Prerequisites and Local Toolchain Setup](prerequisites.md) if `cargo test` does not yet run for you.

## Running tests

Tests compile and run against the **native** build, not WASM. You do not need the `wasm32-unknown-unknown` target to run them.

### Everything

```bash
cargo test --workspace --all-features
```

This is exactly what CI runs ([.github/workflows/ci.yml](../../.github/workflows/ci.yml)). The `example/` workspace is not included. `--all-features` matters: each contract crate enables the SDK's `testutils` feature through its `[dev-dependencies]`, and helpers like `Address::generate` and `env.mock_all_auths()` do not exist without it.

The [`Makefile`](../../Makefile) wraps this as `make test`.

### A single crate

```bash
cargo test -p shade
cargo test -p account
```

`-p <crate-name>` works from anywhere in the workspace and takes the `[package].name` from that crate's `Cargo.toml`. The equivalent long form is:

```bash
cargo test --manifest-path contracts/shade/Cargo.toml
```

### A single module

Everything after the crate selection is a substring filter on the full test path, so a module name selects every test inside it:

```bash
cargo test -p shade tests::test_invoice
cargo test -p shade tests::test_upgrade
```

> **Warning:** The filter is a substring match, not a prefix match. `cargo test -p shade tests::test_invoice` also runs `tests::test_invoice_expiry`, `tests::test_invoice_void`, and every other module whose path contains that string. Add `::` and the test name, or `-- --exact`, when you need precision.

### A single test by name

```bash
cargo test -p shade tests::test_upgrade::test_state_persists_after_upgrade -- --exact
```

`--exact` (passed through to the test harness after `--`) requires the full path to match rather than merely contain the filter.

### A single integration test file

For crates using the `tests/` directory layout, each file is its own binary and `--test` selects it by file stem:

```bash
cargo test -p shade --test <test-file-stem>
```

### Useful flags

| Flag | Effect |
|---|---|
| `-- --nocapture` | Prints `std::println!`/`eprintln!` output from passing tests, including the SDK's snapshot-file notices. |
| `-- --exact` | Treats the filter as a full test path rather than a substring. |
| `-- --ignored` | Runs only tests marked `#[ignore]`. |
| `--no-fail-fast` | Keeps going after a crate fails, so you see every failure in one run. |
| `-- --test-threads=1` | Serializes tests; useful when you are reading interleaved output. |

## Test fixtures

### The account WASM fixture

`shade`'s tests deploy merchant accounts from the committed fixture `contracts/shade/src/tests/fixtures/account.wasm`. That file is built from the `account` contract source by `make fixtures` and is committed to the repository.

If the committed fixture falls behind the `account` source, tests run without `cargo test` may exercise old account code and see different results from CI. CI guards against this by rebuilding the fixture and failing if the build produces a different file.

**Before running the test suite locally, and whenever you change the `account` contract, run:**

```bash
make fixtures
```

Then commit the updated `contracts/shade/src/tests/fixtures/account.wasm` alongside your source changes. CI runs `make fixtures` and fails with a diff if the committed fixture does not match the current `account` source, so a stale fixture will block the pull request.

To check locally without running the whole suite:

```bash
make fixtures
git diff --exit-code contracts/shade/src/tests/fixtures/account.wasm
```

If the diff is empty, the committed fixture is up to date. If not, run `make fixtures` and commit the result.

> **Note:** The fixture build is expected to be byte-for-byte reproducible across CI and local machines. If your local build produces a different file for the same source, check that your Rust toolchain matches the one pinned in the repository before committing.

## Test layout

Tests live inside each crate.

### In-crate unit tests (`src/tests/mod.rs`)

Test modules live inside the crate's own source tree and are compiled as part of the crate under `#[cfg(test)]. They can reach private items, internal components, and storage keys directly.

Both crates use this layout.

It has three levels. The crate root declares the module:

```rust
// contracts/shade/src/lib.rs
#[cfg(test)]
pub mod tests;
```

[`contracts/shade/src/tests/mod.rs]([../../contracts/shade/src/tests/mod.rs) then declares every test file:

```rust
pub mod test;
pub mod test_accepted_tokens;
pub mod test_access_control;
// … one line per file in contracts/shade/src/tests/
```

And each file opens with an inner `#![cfg(test)]` attribute, then imports through `crate::`:

```rust
// contracts/shade/src/tests/test_upgrade.rs
#![cfg(test)]
use crate::shade::{Shade, ShadeClient};
use crate::types::DataKey;
use soroban_sdk::testutils::{Address as _, Events as _};
use soroban_sdk::{Address, BytesN, Env, Map, Symbol, TryIntoVal, Val, Vec};
```

Because the module is inside the crate, this test can read raw storage through `crate::types::DataKey` — something an integration test cannot do:

```rust
let stored_admin: Address = env.as_contract(&contract_id, || {
    env.storage().persistent().get(&DataKey::Admin).unwrap()
});
```

## Test snapshots

### What generates them

Nothing in this repository writes snapshots explicitly — the SDK does it. Every `Env` created with `testutils` enabled writes a JSON snapshot when it is dropped at the end of a test, as long as that `Env` captured something meaningful. `Env::default()` sets `capture_snapshot_at_drop: true`.

Files land under a `test_snapshots/` directory at the crate root, with the test's module path expanded into directories:

```text
contracts/shade/test_snapshots/tests/test_upgrade/test_state_persists_after_upgrade.1.json
```

The trailing number distinguishes multiple `Env` instances created within one test. Running with `-- --nocapture prints a `Writing test snapshot file for test …` line per file written.

### What they capture

A snapshot is the observable state of the test's Soroban host at the moment the `Env` was dropped:

- **`ledger.entries`** — every ledger entry the test created or touched: contract instances, uploaded WASM, contract data, and their TTLs.
- **`events`** — the contract and system events emitted during the test.
- **`auth`** — the authorization tree that was required and satisfied.

A snapshot with none of those three is skipped, so a test that only reads a getter produces no file.

### Whether to commit them

**Not in this repository.** [.gitignore](../../.gitignore) ignores them workspace-wide:

```text
# Test snapshots
test_snapshots/
```

The SDK's own guidance is to commit snapshots so that behavior changes show up as diffs across contract edits, SDK upgrades, and protocol upgrades. Shade has deliberately not adopted that: the suite spans hundreds of tests across nine crates, and the snapshots would dominate every diff. Behavior is asserted explicitly in test bodies instead — see [Asserting on events](#asserting-on-events) below.

The practical consequences:

- A `test_snapshots/` directory appearing in your working tree after `cargo test` is expected. Leave it alone; git already ignores it.
- Never `git add -f` a snapshot file.
- If you want a durable snapshot for one specific investigation, write it somewhere explicit with `env.to_snapshot_file("path.json")` rather than relying on the drop behavior.

### Regenerating and reading them

There is no separate regeneration command and no "accept new snapshot" step — the files are rewritten from scratch on every run:

```bash
# Refresh everything
cargo test --workspace --all-features

# Refresh just one crate's snapshots
rm -rf contracts/shade/test_snapshots
cargo test -p shade
```

To compare behavior before and after a change, copy the directory aside, make the change, re-run, and diff:

```bash
cargo test -p shade
cp -r contracts/shade/test_snapshots /tmp/snapshots-before
# … make your change …
cargo test -p shade
diff -r /tmp/snapshots-before contracts/shade/test_snapshots
```

To suppress snapshot writing entirely in a test — worth doing for a test that creates many `Env`s in a loop — build the `Env` with an explicit config:

```rust
use soroban_sdk::testutils::EnvTestConfig;
use soroban_sdk::Env;

let env = Env::new_with_config(EnvTestConfig {
    capture_snapshot_at_drop: false,
});
```

`env.set_config(…)` changes the setting on an `Env` you already hold.

## Writing a new test module

### Naming and registration

1. Name the file `test_<subject>.rs` — `test_invoice_expiry.rs`, `test_platform_fee.rs`. Feature-numbered names (`test_feature_211.rs`) exist for work tracked to a specific issue; prefer a descriptive name for anything else.
2. Put it in `src/tests/`.
3. Start an in-crate file with `#![cfg(test)]` as its first line.
4. **Register it.** In `src/tests/`, add a `pub mod test_<subject>;` line to that crate's `mod.rs`. An unregistered file compiles as nothing and silently runs zero tests. Files under `tests/` need no registration.
5. Name each test function `test_<behavior>` and make the name describe the assertion, not the call: `test_state_persists_after_upgrade`, not `test_upgrade_2`.

> **Warning:** Declaring the same module twice in a `mod.rs` is a compile error, and so is declaring a module whose file you later delete. If a crate stops compiling right after you touch a test, check `mod.rs` first.

### Setting up the environment

Almost every test starts the same way — construct the `Env`, register the contract, wrap it in the generated client:

```rust
let env = Env::default();
let contract_id = env.register(Shade, ());
let client = ShadeClient::new(&env, &contract_id);
```

Crates with a lot of shared setup factor it into a private helper, which is the pattern to follow:

```rust
// contracts/shade/src/tests/test_access_control.rs
fn setup_test(env: &Env) -> (ShadeClient<'_>, Address) {
    let contract_id = env.register(Shade, ());
    let client = ShadeClient::new(env, &contract_id);
    let admin = Address::generate(env);
    client.initialize(&admin);
    (client, admin)
}
```

### `mock_all_auths` versus explicit auth

Every state-changing entry point in Shade calls `require_auth()` on the acting address, so a test must either satisfy or deliberately withhold that authorization.

**Use `env.mock_all_auths()` when authorization is not what you are testing.** It approves every `require_auth` in the test, letting you focus on the behavior under test:

```rust
let env = Env::default();
env.mock_all_auths();
let (client, admin) = setup_test(&env);

client.grant_role(&admin, &user, &Role::Manager);
assert!(client.has_role(&user, &Role::Manager));
```

**Omit it, or use `mock_auths` with an explicit list, when authorization *is* what you are testing.** `mock_auths` grants exactly the authorizations you name and nothing else, so an unauthorized caller genuinely fails:

```rust
// contracts/shade/src/tests/test_admin_transfer.rs
use soroban_sdk::testutils::{MockAuth, MockAuthInvoke};

let env = Env::default();                       // note: no mock_all_auths
let (client, _admin) = setup_test(&env);

env.mock_auths(&[MockAuth {
    address: &malicious,
    invoke: &MockAuthInvoke {
        contract: &client.address,
        fn_name: "propose_admin_transfer",
        args: (&malicious, &new_admin).into_val(&env),
        sub_invokes: &[],
    },
}]);

let result = client.try_propose_admin_transfer(&malicious, &new_admin);
assert!(result.is_err());
```

Here `malicious` really does sign the call, so the test proves the contract's own `assert_admin` check rejects it — not merely that a signature was missing. That distinction is the reason to reach for `mock_auths`.

> **Security:** A negative authorization test written under `mock_all_auths()` proves nothing about access control if the contract never called `require_auth` at all. When the assertion is "this caller must be rejected," write it with `mock_auths` or with no mocking.

### Asserting on expected panics and errors

I Two forms, and they are not interchangeable.

**`#[should_panic]`** asserts the whole call traps, matching on the rendered host error. The number is the discriminant from that crate's error enum ([`contracts/shade/src/errors.rs`](../../contracts/shade/src/errors.rs)):

```rust
#[should_panic(expected = "HostError: Error(Contract, #2)")]
#[test]
fn test_initialize_twice() {
    let env = Env::default();
    let contract_id = env.register(Shade, ());
    let client = ShadeClient::new(&env, &contract_id);

    let admin = Address::generate(&env);
    client.initialize(&admin);
    client.initialize(&admin);
}
```

**`try_*` plus a typed comparison** is the stronger form: every generated client method has a `try_` twin that returns a `Result` instead of trapping, so the test can name the error by its variant rather than by a magic number, and can keep asserting afterwards:

```rust
// contracts/shade/src/tests/test_accepted_tokens.rs
use crate::errors::ContractError;

let expected_error =
    soroban_sdk:Error::from_contract_error(ContractError::NotAuthorized as u32);
```
