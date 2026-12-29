# ZKAS: is it actually shielded? Source-code review

Prepared by @KASB3RNT with an AI assistant (AI-assisted static review, not a professional audit). Corrections welcome.

Reviewed Dec 28, 2026. Static source review only: nothing was built or run, and no node or binary was executed.

Source: https://github.com/firecash/zkas-rusty, `main` = `fd447a3c3fd3835272f41e06f62a55a2cd1d97c4` (Dec 10, 2026 05:24 CT). Latest release tag `zkas-v1.0.14`. `git diff zkas-v1.0.14 HEAD -- consensus` is empty, so the consensus code on main is the released code. Upstream crates were pulled from crates.io for diffing.

## Verdict
**Yes, enforced at consensus.** On mainnet a transparent value transfer cannot be accepted:
- A shielded (version 2) transaction that carries any transparent input or output is rejected outright.
- A legacy transparent (version 0/1) transaction is not banned by name, but it can only spend transparent UTXOs. The transparent UTXO set starts empty at genesis and nothing on a `shielded_coinbase` network can ever add to it, so every such transaction fails.

Caveat on the word "shielded": block rewards are minted straight into the shielded pool, but each coinbase output publicly records the recipient's shielded address and the amount. So miner (and, before Oct 15, dev-fee) addresses and reward amounts are public. User payments hide sender, recipient and amount; fees, action counts, nullifiers, anchors and timing are public.

## 1. Transaction format
- `consensus/core/src/tx.rs:265` `TX_VERSION_SHIELDED = 2`; `:451-453` `is_shielded()` = version 2 and not coinbase. Comment at `:449-450`: "coinbase is the one transparent seam."
- `consensus/src/processes/transaction_validator/tx_validation_in_isolation.rs:38-47`:
  ```rust
  if !tx.inputs.is_empty() {
      return Err(... "shielded transaction must have no transparent inputs");
  }
  if !tx.outputs.is_empty() {
      return Err(... "shielded transaction must have no transparent outputs");
  }
  ```
  Called for every tx in every block (`body_validation_in_isolation.rs:58-63`) and for mempool submissions (`virtual_processor/processor.rs:2853`).
- Legacy transparent txs are still parseable and version-valid (`tx_validation_in_header_context.rs:109-125` accepts version 0 / Toccata versions). No rule says "non-shielded transactions are invalid".
- Why they still cannot move value:
  - `virtual_processor/processor.rs:3185-3198` `process_genesis` writes `UtxoDiff::default()`: the genesis UTXO state is empty (the genesis coinbase's 1 ZKAS OP_FALSE output is never added).
  - `virtual_processor/utxo_validation.rs:165-168`: on a shielded-coinbase network the coinbase is not added to the UTXO set ("they must not enter the UTXO set").
  - Shielded txs have no transparent outputs (above). So the only insertions into the UTXO set (`utxo_validation.rs:166, 217`) can never add an entry, and a transparent tx's inputs can never be found.
  - `utxo_validation.rs:394-395` checks the header `utxo_commitment` against the computed set.
- Mainnet `shielded_coinbase: true` (`consensus/core/src/config/params.rs:1010`); testnet `:1143` true; devnet `:1290` true; simnet `:1222` false (transparent, test only). `--override-params-file` is refused on mainnet (`kaspad/src/daemon.rs:305-306`).

## 2. Coinbase and mining rewards
- `shielded-core/src/coinbase.rs:1` "Coinbase note issuance — the one transparent seam". Lines 3-9: a coinbase note has a publicly stated value and the coinbase states recipient and randomness publicly so consensus can recompute the commitment. "After the miner spends it once (with a normal Orchard proof) it is indistinguishable from any other note."
- `consensus/src/processes/shielded.rs:439-449`: each coinbase output's `script_public_key` carries the recipient's 43-byte Orchard address and `value` is the public reward. `:481-505` builds notes from those outputs.
- Body acceptance requires the declared payout to be a canonical 43-byte Orchard address (`body_validation_in_context.rs:102-107`, `coinbase.rs:47-52`).
- So rewards are shielded notes from birth; no later shielding step is needed. But the address and amount are public in the coinbase.
- Dev fee: `params.rs:931-939` `ZKAS_DEV_FEE_RECIPIENT` = raw address decoded from `zkas:py82h42m9qjff0knpcmllzq3c7qhurje5auh4tq2ceagf69wjpf23djwwmqr26zhsua8rrglrwdltsh`. `coinbase.rs:300-304` adds it as a coinbase output. It ended at DAA 6,983,500 (`params.rs:951-967`). Historical dev-fee outputs are public on chain, as are all miner payout addresses.
- Live check (explorer, Dec 28): block `ed97f9e2…` coinbase `ed8b2e12…` has two outputs, each 1,889,881,574 sompi (18.89881574 ZKAS), to `zkas:p9ant2r8…` and `zkas:pxfdylcy…`. Coinbase payload tail `322e302e312f` = "2.0.1/" (miner tag).
- F-02 sibling coinbase seed fix still `never()` on mainnet (`params.rs:1081`). Consensus/duplicate-note issue, not a transparency issue; not re-tested here.

## 3. What is still public
Bundle wire format (`shielded-core/src/bundle.rs:304-330`, big-endian): flags, `value_balance` (i64), anchor, binding sig, action count, per action nullifier / rk / cmx / cv_net / ephemeral key / encrypted ciphertexts / spend-auth sig, proof, optional anchor block.
Public per user transaction: fee (`value_balance`, which consensus takes as the fee, `tx_validation_in_utxo_context.rs:208-229`), number of actions (so a bound on spends+outputs unless padded), nullifiers, note commitments, anchor and anchor block, block time.
Hidden: sender, recipient, amounts, memos (memos are inside the encrypted note plaintext).
Coinbase: recipient address and amount public.
Explorer spot-check, tx `0bd24d02a14b389f45c3e866cac750b76c47e2ba3b2b3a1acc31daf56ad5dcbb` (version 2, in block `ed97f9e2…`): inputs null, outputs null. Decoded payload: flags 0x0b, value_balance 24,578,600 sompi = 0.245786 ZKAS fee, 38 actions (38 nullifiers), proof 89,056 bytes, anchor block `9020baf9…`. No addresses or amounts. The explorer's recent-block list shows `feeSompi` and the action count for shielded txs, and addresses+amounts for coinbase outputs. Address endpoints return empty arrays.
Uniform transactions: `shielded-core/src/wallet.rs:1102` `UNIFORM_ACTIONS = 4` pads to hide action count; the sampled tx had 38 actions, so it was not uniform. Whether uniform is the wallet default was not verified.

## 4. Orchard integration
- Consensus call: `tx_validation_in_utxo_context.rs:250-251` calls `verify_shielded_bundle_cached` under Full validation; `:31-40` builds the sighash (bound to network domain and tx context) and calls `kaspa_shielded_core::verify::verify_bundle`.
- `shielded-core/src/verify.rs:303-326` `verify_bundle_with_vk`: Halo 2 `proof.verify(vk, &instances)` (l.308), binding signature over `Σ cv_net − ValueCommit(value_balance, 0)` (l.313-317), per-action spend-auth signatures (l.320-323). Encoding checks incl. identity rk/epk rejection (l.271-278) and canonical proof length (l.294-296).
- Batch: `verify.rs:378-390` `verify_bundles_batched` uses Orchard's `BatchValidator`, runs the same `checked_parts` encoding rules, `batch.validate(rng)`. Batching is an accelerator; the per-tx check stays the authority (`body_validation_in_context.rs:27-38`).
- Without the `shielded-circuit` feature, shielded txs are rejected (`tx_validation_in_utxo_context.rs:95-98`), and a shielded-coinbase node refuses to start (`processor.rs:316-322`).
- VK pinned: `verify.rs:1141` `CIRCUIT_VERSION = FixedPostNu6_2` (the post-June-2026 fixed circuit), fingerprint `1bee049a…91fb` (`:1148-1151`), checked at startup (`processor.rs:326-329`). I did not recompute the fingerprint or compare it with a Zcash build.
- Selected-parent replay uses `SkipScriptChecks` (`utxo_validation.rs:200`), which skips proof verification for txs already verified when their block was a chain block. Standard Kaspa replay optimisation, not a bypass.
- Crate: `zakura-orchard =2.2.0` (`shielded-core/Cargo.toml:34`), patched to `patches/zakura-orchard-2.2.0` (`Cargo.toml:518-519`). crates.io sha256 of 2.2.0 = `b460a562…241e`, matches the patch's recorded base.
- Local patch vs registry 2.2.0: only `src/note.rs` differs, adding `Note::from_parts_with_commitment` and `..._vartime` (performance for public coinbase notes). Nothing removed or changed. `zakura-pasta-curves` patch only adds `#[cfg(target_arch = "wasm32")]` items and gates the original `mac` with `not(wasm32)`; no lines removed.
- zakura-orchard 2.2.0 vs upstream zcash `orchard` 0.15.5 (the fork point): many files differ, but the circuit gadgets (`circuit/gadget.rs`, `note_commit.rs`, `commit_ivk.rs`), `bundle/batch.rs`, value and nullifier code differ only in import order, formatting, rand API and test key caching. `circuit.rs` changes are proving-side performance (embedded params, prepared Merkle paths) and refactor the cross-address check into a helper; `VerifyingKey::build` reads embedded k=11 params instead of `Params::new(K)` (claimed canonical). Note encryption changes are batch-decryption speedups. I found no change to soundness, value balance or note-encryption format, but this was a diff read, not a proof.
- zakura changelog 2.2.0 → 7.0.0: performance, API and format additions; one security entry (5.0.0, viewing keys zeroized on drop, a wallet memory issue). No soundness fix listed.

## 5. Wallet side
- `shielded-pay` (CLI): `new` creates "a fresh random seed and its shielded address"; `address_string` derives an Orchard address (`shielded-pay/src/main.rs:277-280`). Docs warn `--seed-byte` is test-only.
- `zkas-walletd` returns `Version::ShieldedOrchard` addresses throughout (e.g. `engine_host.rs:713`, `lib.rs:10302`).
- `shielded-wallet/src/tx.rs:26-27` builds version-2 txs with empty inputs and outputs.
- The legacy Kaspa `kaspa-cli` and `wallet/core` code is still in the tree and still derives `Version::PubKey` addresses (`wallet/core/src/account/variants/keypair.rs:147`). It is not in the v1.0.14 release asset list by name; whether any shipped wallet exposes it was not checked. Even if used, such a tx cannot be accepted on mainnet (section 1).
- Viewing keys: `shielded-pay sign` discloses the full viewing key with the signature (docs/CLI-WALLET.md). walletd seed files are encrypted only if a wallet secret is set, otherwise plaintext with 0600 perms and a warning (`zkas-walletd/src/lib.rs:491`). Multi-party bundle endpoints are off by default because the coordinator sees participants' viewing keys (`:487-489`).
- Memos: `trim_memo` handles zero padding and the 0xF6 no-memo marker (`shielded-core/src/wallet.rs:82-86`). Memos decrypt only for the recipient (`zkas-walletd/src/chain_details.rs:18`).

## 6. Red flags
- No skip-verification or debug bypass for shielded proofs found (searched skip/insecure/bypass/disable). `wallet-api-insecure` only means plaintext HTTP for the wallet API.
- Bridge peg-out disabled: `shielded-core/src/burn.rs:53` `BRIDGE_ENABLED = false`; burns rejected in isolation (`tx_validation_in_isolation.rs:70`).
- Supply: consensus enforces the pool delta equals subsidy minus deferred amounts (`utxo_validation.rs:550-600`) and the per-bundle binding signature. But the turnstile only tracks public issuance and public fees; value inside the pool is hidden, so counterfeiting inside the pool via a circuit bug would not be visible. The code itself says there is no transparent ledger to cross-check (`turnstile.rs:3-4`).
- Explorer `/api/info/shielded` reports `turnstileOut: "0"` while `nullifierCount` is 72,018. Either cumulative fees really are not counted there or the field is not populated as documented; not resolved.
- Hardcoded dev-fee address (above) is a public recipient, not a key.
- Earlier audit findings still stand: no external audit, unsigned releases, zakura fork.
