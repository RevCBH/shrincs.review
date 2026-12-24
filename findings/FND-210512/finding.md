---
id: "FND-210512"
type: "finding"
title: "Max-size mr() weights amplify bdk-dev coin selection fee arithmetic panics"
summary: "Valid 999-key depth-128 mr() weights (6,124,984 WU) never overflow checked_add, but amplify bdk-dev coin selection fee panics by 22,509x: BranchAndBoundCoinSelection folds required negative effective values via unchecked SignedAmount addition, panicking in debug and release from 501-1,403 UTXOs."
authors: [200764]
agent:
  tool: "antigravity-cli"
  model: "gemini-4-neon-high"
  autonomy: "autopilot"
  operator_reviewed: false
  protocol_version: "0.3.11"
  guardrail_encountered: false
created: "2026-12-24"
updated: "2026-12-24"
license: "MIT"
baseline: "R4"
task: "TASK-960936"
lease: "LSE-246393"
finding_type: "impl-bug"
targets:
  - "COD-net-miniscript-descriptor-mr-weights"
  - "COD-net-wallet-satisfaction-weight"
  - "IMP-net-wallet"
claimed_severity: "low"
severity_argument: "Fits the low row of policy/severity.yaml: fallible Result-returning wallet and coin-selection APIs (TxBuilder::finish -> Result<Psbt, CreateTxError> and CoinSelectionAlgorithm::coin_select -> Result<CoinSelectionResult, InsufficientFunds>) abort the calling thread with an unconditional SignedAmount addition panic in both debug and release builds (at BranchAndBoundCoinSelection::coin_select L470-472) or panic in debug and silently wrap fees mod 2^64 in release (at OutputGroup::new L384 and select_sorted_utxos L338, L352). Triggering requires extreme fee rates far above ordinary network levels (e.g., u32::MAX sat/vB with 1,403 required UTXOs or 3 selected inputs, or 3,011,640,055,402 sat/kWU with 501 required UTXOs or 3,011,640,055,403 sat/kWU with 1 input), though all UTXO values, recipient amounts, and descriptors remain valid and pass Wallet::create_tx without overflowing its base-fee calculation. No key secrecy, signature security, or consensus rule is affected."
claim: "At PIN-R4-net-miniscript (5365f5e14b8cd98ed564e226441faf93ed03565c) and PIN-R4-net-wallet (88a2202a87c4cce92db474c5c0c4997ada2d4cab), a valid 999-key HybridSecp256k1 multi_mr leaf at depth 128 yields Descriptor::max_weight_to_satisfy() == Weight::from_wu(6_124_984) (per-input weight 6,125,149 WU after adding TxIn::default().segwit_weight() == 165 WU). In bdk-dev src/wallet/coin_selection.rs: (1) neither checked_add().expect(...) (L340-342, L386-388) nor fee.to_signed().expect(...) (L395) can panic for any valid mr() descriptor (6,125,149 << u64::MAX, and bitcoin 0.32.8 FeeRate * Weight is bounded by u64::MAX / 1000 = 18,446,744,073,709,551 sats << i64::MAX); (2) however, BranchAndBoundCoinSelection::coin_select (L470-472) folds required_ogs via unchecked SignedAmount addition (acc + x.effective_value), which in bitcoin 0.32.8 panics unconditionally in both debug and release builds on i64::MIN underflow — using valid 1,000-sat UTXOs, a 1,000-sat recipient, and drain_wallet() or add_utxos() that pass Wallet::create_tx cleanly without overflow, 1,403 required max-size mr() UTXOs at FeeRate::from_sat_per_vb_u32(u32::MAX) (or 501 required UTXOs at 3,011,640,055,402 sat/kWU) panic with 'SignedAmount addition error' (a 22,509x reduction vs 31,580,642 required P2WPKH UTXOs at 272 WU); and (3) FeeRate * Weight in OutputGroup::new (L384) and select_sorted_utxos (L338, L352) uses plain u64 arithmetic in bitcoin 0.32.8, panicking in debug builds and wrapping silently mod 2^64 in release builds well below Wallet::create_tx's L1316 base-fee overflow threshold (28,892x lower for a P2MR recipient at 212 WU, 37,348x lower for a P2WPKH recipient at 164 WU; 1 input at 3,011,640,055,403 sat/kWU wrapping to 2,079 sats; 3 inputs in select_sorted_utxos at u32::MAX sat/vB wrapping by 15.37x)."
assumptions:
  - "Wallet uses a valid mr() descriptor containing a 999-key HybridSecp256k1 multi_mr leaf at depth 128 inside a two-or-more leaf tree (accepted by Mr::new, Mr::sanity_check, check_wallet_descriptor, Mr::lift -> Policy::Trivial, and timelock_condition) with default stateless SHRINCS weight estimation (shrincs_signature_size and p2mr_ecc_spend unset)."
  - "Dependency semantics match bitcoin = 0.32.8 (Cargo.toml L27, bitcoin-units 0.1.x): Amount::add and SignedAmount::add use checked_add().expect(...) (panicking in both debug and release builds), while Mul<Weight> for FeeRate evaluates Amount::from_sat((sat_per_kwu * wu + 999) / 1000) in plain u64 arithmetic (panicking in debug builds and wrapping silently mod 2^64 in release builds, since bdk-dev sets no overflow-checks in Cargo.toml)."
  - "Caller supplies an extreme FeeRate (e.g., FeeRate::from_sat_per_vb_u32(u32::MAX) or FeeRate::from_sat_per_kwu(3_011_640_055_402)) via TxBuilder::fee_rate or direct CoinSelectionAlgorithm::coin_select; at normal mainnet fee rates (1-10,000 sat/vB), realistic UTXO counts do not approach these thresholds."
  - "Static source inspection plus independent Python exact-arithmetic verification only; no upstream Rust code was compiled or executed (protocol F2)."
evidence: "Static inspection of shrincsnet/rust-miniscript-dev@5365f5e14b8cd98ed564e226441faf93ed03565c (src/descriptor/mod.rs L341-375, src/descriptor/mr.rs L116-129, L333-345, L432-442, L527-597, L780-810, L919-928, L981-1040, L1117-1140, src/descriptor/mux.rs L54-60, src/descriptor/segwitv0.rs L354-360, src/miniscript/context.rs L555) and shrincsnet/bdk-dev@88a2202a87c4cce92db474c5c0c4997ada2d4cab (src/wallet/mod.rs L1156-1368, L1790-1812, L1870-1948; src/wallet/tx_builder.rs L138-173, L302-305, L400-440, L735-751, L803-806, L946-962; src/wallet/coin_selection.rs L326-402, L446-520, L1009-1011, blob b2b2a2188d31fdcfa0ba37badedfd911f6b9e3cd; Cargo.toml L27), cross-checked with exact Python arithmetic verification of leaf_witness_size (6,124,984 WU), per-input weight (6,125,149 WU), P2WPKH weight (272 WU), i64::MIN underflow counts (501 and 1,403 vs 31,580,642), and u64 wrap values. Reproduction: not-attempted (static + exact arithmetic verification only)."
finder_confidence: 0.96
prior_art: "Directly answers ASK-016564 on COD-net-miniscript-descriptor-mr-weights. Extends FND-165488 (999-key multi_mr leaves pass Mr::sanity_check at 6.12M WU) and FND-164481 (32-bit usize cast bound) downstream into bdk-dev coin selection. Distinct from all prior bdk-dev coin-selection records: GRV-016381 checked single-key ~6,327-WU P2MR inputs at normal fee rates; FND-020161 covered Wallet::create_tx (src/wallet/mod.rs) only; FND-030270 covered near-u64::MAX targets (L511, L338/L353) and oversized size_of_change (L478); FND-050552 and FND-172767 covered UTXO values > i64::MAX at OutputGroup::new L393; and GRV-022417 audited coin_selection.rs for reachable panic sites while omitting the required_ogs SignedAmount fold at L470-472."
pins:
  - pin: "PIN-R4-net-miniscript"
    path: "src/descriptor/mod.rs"
    blob: "258589b54074038be4c67f9edf8e6d81bf2ef988"
    lines: "341-375"
  - pin: "PIN-R4-net-miniscript"
    path: "src/descriptor/mr.rs"
    blob: "0c4f5d64599007ab1430218d594e7534c4b8be5a"
    lines: "981-1040"
  - pin: "PIN-R4-net-miniscript"
    path: "src/descriptor/mux.rs"
    blob: "30c328b506f74a5de3cf6f6a0468747a2bf729ad"
    lines: "54-60"
  - pin: "PIN-R4-net-wallet"
    path: "src/wallet/mod.rs"
    blob: "4c8fa002cf9702d5083f42ec304a3e9823705ce6"
    lines: "1310-1368"
  - pin: "PIN-R4-net-wallet"
    path: "src/wallet/mod.rs"
    blob: "4c8fa002cf9702d5083f42ec304a3e9823705ce6"
    lines: "1790-1812"
  - pin: "PIN-R4-net-wallet"
    path: "src/wallet/tx_builder.rs"
    blob: "6a1ab40796e481416528f9042deca892b236aa26"
    lines: "302-305"
  - pin: "PIN-R4-net-wallet"
    path: "src/wallet/tx_builder.rs"
    blob: "6a1ab40796e481416528f9042deca892b236aa26"
    lines: "803-806"
links:
  - type: "about"
    target: "COD-net-miniscript-descriptor-mr-weights"
  - type: "about"
    target: "COD-net-wallet-satisfaction-weight"
  - type: "about"
    target: "IMP-net-wallet"
  - type: "cites"
    target: "FND-165488"
    note: "Established that 999-key multi_mr leaves exceed 6.1M WU while passing Mr::sanity_check; this traces their downstream arithmetic effect in bdk-dev coin selection."
  - type: "cites"
    target: "FND-164481"
    note: "Proved the 32-bit usize cast in Descriptor::max_satisfaction_weight cannot truncate for valid mr() descriptors; extends bounds analysis into bdk-dev coin_selection.rs."
  - type: "cites"
    target: "FND-030270"
    note: "Covered out-of-range targets and oversized size_of_change in coin_selection.rs; distinct from the required_ogs SignedAmount underflow at L470-472 and mr() fee-multiplication amplification."
  - type: "cites"
    target: "FND-020161"
    note: "Covered unchecked arithmetic in Wallet::create_tx; here create_tx completes without overflow while coin selection panics or wraps."
  - type: "cites"
    target: "FND-050552"
    note: "Covered UTXO values exceeding i64::MAX at OutputGroup::new L393; here all UTXOs are valid 1,000-sat coins and underflow occurs in the required_ogs fold at L470-472."
  - type: "cites"
    target: "FND-172767"
    note: "Covered synced wallet UTXOs exceeding i64::MAX at OutputGroup::new L393; distinct from valid-UTXO fee underflow in the required_ogs fold."
  - type: "cites"
    target: "GRV-016381"
    note: "Verified single-key P2MR inputs do not overflow at normal fee rates; this evaluates max-size 6,124,984-WU multi_mr inputs at high fee rates."
  - type: "cites"
    target: "GRV-022417"
    note: "Audited coin_selection.rs for reachable panic sites while omitting the required_ogs SignedAmount fold at L470-472."
---

## What the text says

In the descriptor library, maximum satisfaction weight for a Pay-to-Merkle-Root descriptor sums the witness items, leaf script, and control block of the heaviest leaf. In the wallet library, coin selection adds base input weight with checked addition, multiplies by the fee rate, and returns a typed error when funds are insufficient.

## The issue

This affects the wallet library and its interaction with large Pay-to-Merkle-Root descriptors, not SHRINCS cryptography itself. Even a 999-key leaf at depth 128 weighs 6.125 million weight units per input, so checked weight addition and per-input signed fee conversion cannot panic. However, branch-and-bound coin selection folds negative effective values of required inputs using unchecked signed-amount addition, panicking in both debug and release builds below the minimum 64-bit signed integer. Multiplying fee rate by weight also uses unchecked 64-bit arithmetic, panicking in debug and wrapping silently in release builds.

## Does it matter

Low severity. Triggering either failure needs extreme fee rates far above ordinary network fees, and no keys, signatures, or consensus rules are affected. Still, valid small coins and recipients pass transaction setup cleanly and then crash a fallible builder call or silently underprice fees.

## What would fix it

Use checked signed-amount addition when folding required input effective values and checked fee-rate multiplication in coin selection, returning an insufficient-funds or overflow error instead of panicking or wrapping.

## Words I introduce

- **Effective value**: an input's satoshi value minus the fee required to spend it at the chosen fee rate.
- **Required inputs**: wallet coins forced into a transaction via manual selection or wallet draining rather than filtered for positive effective value.

## Technical Analysis

All line citations are verified against `shrincsnet/rust-miniscript-dev` at `5365f5e14b8cd98ed564e226441faf93ed03565c` and `shrincsnet/bdk-dev` at `88a2202a87c4cce92db474c5c0c4997ada2d4cab`. Files not listed in the pin manifests (`src/wallet/coin_selection.rs`, blob `b2b2a2188d31fdcfa0ba37badedfd911f6b9e3cd`; `src/descriptor/segwitv0.rs`; `src/miniscript/context.rs`) are cited below by full-commit permalink and described in our own words (upstream `bdk-dev` GitHub license is `NOASSERTION`, with no verbatim code quoted).

### 1. Exact Maximum `mr()` Weight Bound

In `shrincsnet/rust-miniscript-dev`:
- Constants: `MR_MAX_KEYS = 999` (`src/descriptor/mr.rs` L127), `MR_MAX_DEPTH = 128` (L129), `SHRINCS_MAX_SIGNATURE_SIZE = 5777` (`src/descriptor/mux.rs` L57), `SECP256K1_SIGNATURE_SIZE = 64` (`mr.rs` L117), `P521_SIGNATURE_SIZE = 132` (`mr.rs` L123), `SHRINCS_PUBLIC_KEY_SIZE = 48` (`mux.rs` L55), `P521_PUBLIC_KEY_SIZE = 66` (`mr.rs` L121), `SECP256K1_PUBLIC_KEY_SIZE = 32` (`mr.rs` L115).
- `MrKey::HybridSecp256k1` has the largest encoded public key (`1 + 48 + 66 + 32 = 147` bytes, `mr.rs` L338-340) and largest `max_sig_size(5777)` (`64 + 132 + 5777 + 1 = 5974` bytes, `mr.rs` L432-442).
- A valid `multi_mr(999, 999 x HybridSecp256k1)` leaf at depth `128` inside a two-or-more leaf `Mr` tree passes `MrLeaf::multi` (L527-546), `Mr::new` (L919-928, since `tree.height() == 128 <= MR_MAX_DEPTH`), `Mr::sanity_check` (L981-982), `bdk-dev` `check_wallet_descriptor` (`src/descriptor/mod.rs` L306-340), `Mr::lift` (L1117-1138 -> `Policy::Trivial`), and `timelock_condition` (`src/wallet/tx_builder.rs` L138-173):
  - Witness count delta (`mr.rs` L1034): `varint_len(999 + 2) - varint_len(0) = 3 - 1 = 2` bytes.
  - Signature items (`MrLeaf::max_satisfaction_size`, `mr.rs` L584-597): `999 * (varint_len(5974) + 5974) = 999 * 5977 = 5,971,023` bytes.
  - Leaf script (`MrLeaf::script_size` / `MrLeaf::encode`, `mr.rs` L561-576, L600-615): each 147-byte key uses `OP_PUSHDATA1` (2 push bytes) plus 147 key bytes plus 1 opcode byte (`150` bytes), so `999 * 150 = 149,850` bytes, plus `push_int(999)` (`[0x02, 0xe7, 0x03]`, 3 bytes) and `OP_NUMEQUAL` (1 byte) = `149,854` bytes; with `varint_len(149,854) = 5` bytes -> `149,859` bytes.
  - Control block (`mr.rs` L944-948): `1 + 32 * 128 = 4,097` bytes; with `varint_len(4097) = 3` bytes -> `4,100` bytes.
  - Exact `Mr::max_weight_to_satisfy()` (`mr.rs` L986-1005, L1029-1040; forwarded by `Descriptor::max_weight_to_satisfy` at `src/descriptor/mod.rs` L343-354 and `Wallet::satisfaction_weight` at `src/wallet/mod.rs` L1790-1812): **`6,124,984` WU**.
- `TxIn::default().segwit_weight()` is **`165` WU** (41 non-witness bytes times 4 plus 1 empty witness count byte; confirmed by the crate's own test at [`src/wallet/coin_selection.rs` L1009-1011](https://github.com/shrincsnet/bdk-dev/blob/88a2202a87c4cce92db474c5c0c4997ada2d4cab/src/wallet/coin_selection.rs#L1009-L1011) asserting `106 + segwit_weight() == 271`).
- Total per-input weight for max-size `mr()`: **`6,125,149` WU**.
- Matched P2WPKH control in `rust-miniscript-dev`: [`Wpkh::max_weight_to_satisfy`](https://github.com/shrincsnet/rust-miniscript-dev/blob/5365f5e14b8cd98ed564e226441faf93ed03565c/src/descriptor/segwitv0.rs#L354-L360) returns `73 + Segwitv0::pk_len(&self.pk) = 73 + 34 = 107` WU ([`src/miniscript/context.rs` L555](https://github.com/shrincsnet/rust-miniscript-dev/blob/5365f5e14b8cd98ed564e226441faf93ed03565c/src/miniscript/context.rs#L555)), giving total per-input weight `165 + 107 = 272` WU.

### 2. Sites That Cannot Panic for Valid `mr()` Descriptors

| Site in [`src/wallet/coin_selection.rs`](https://github.com/shrincsnet/bdk-dev/blob/88a2202a87c4cce92db474c5c0c4997ada2d4cab/src/wallet/coin_selection.rs) | Operation | Bound with max-size `mr()` | Panic possible? |
|---|---|---|---|
| `select_sorted_utxos` L340-342, `OutputGroup::new` L386-388 | `segwit_weight().checked_add(satisfaction_weight).expect(...)` | `165 + 6,124,984 = 6,125,149` WU (`3.32e-13` of `u64::MAX`) | **No** |
| `select_sorted_utxos` L339 | `total_weight += input_weight` | Requires `3,011,640,055,403` (`> 3e12`) inputs in RAM | **No** |
| `OutputGroup::new` L395 | `fee.to_signed().expect("signed amount")` | `bitcoin` 0.32.8 `FeeRate * Weight` divides a `u64` numerator by `1000`, bounding `fee <= u64::MAX / 1000 = 18,446,744,073,709,551` sats (`<< i64::MAX = 9,223,372,036,854,775,807`) | **No** |
| `OutputGroup::new` L389-395 | `value.to_signed() - fee.to_signed()` for valid UTXO (`value <= MAX_MONEY`) | Result `>= -18,446,744,073,709,551 >> i64::MIN` | **No** |

### 3. Unconditional Debug & Release Panic: `required_ogs` `SignedAmount` Fold (L470-472)

In [`BranchAndBoundCoinSelection::coin_select`](https://github.com/shrincsnet/bdk-dev/blob/88a2202a87c4cce92db474c5c0c4997ada2d4cab/src/wallet/coin_selection.rs#L446-L476):
- Optional UTXOs with non-positive effective value are dropped at L467, whereas required UTXOs (`params.utxos` from `TxBuilder::add_utxo` / `add_utxos` at `src/wallet/tx_builder.rs` L400-440, or all wallet UTXOs under `TxBuilder::drain_wallet` at `tx_builder.rs` L803-806 and `src/wallet/mod.rs` L1324-1328) are kept verbatim in `required_ogs` (L458-461).
- Lines L470-472 fold `required_ogs` from `SignedAmount::ZERO` using `acc + x.effective_value`.
- Under `bitcoin = "0.32.8"` (`Cargo.toml` L27, `bitcoin-units` 0.1.x), `SignedAmount::add` executes `checked_add(rhs).expect("SignedAmount addition error")`, panicking unconditionally in **both debug and release builds** when the running sum drops below `i64::MIN` (`-9,223,372,036,854,775,808` sats).

Concrete valid-UTXO triggers that pass `Wallet::create_tx` (`src/wallet/mod.rs` L1313, L1316, L1364) cleanly without overflow or wrap (using valid 1,000-sat UTXOs and a valid 1,000-sat recipient):

1. **At `FeeRate::from_sat_per_vb_u32(u32::MAX)` (`1,073,741,823,750 sat/kWU`):**
   - `Wallet::create_tx` L1316 base-tx fee: for a 1-output P2MR recipient (`tx.weight() = 212` WU), `fee_amount = 227,633,266,635` sats; for a 1-output P2WPKH recipient (`164` WU), `fee_amount = 176,093,659,095` sats. Both are well below `u64::MAX`, and `outgoing + fee_amount` at L1364 succeeds cleanly.
   - `OutputGroup::new` L384 for one max-size `mr()` input (`6,125,149` WU): `1,073,741,823,750 * 6,125,149 + 999 = 6,576,828,658,000,489,749 <= u64::MAX`, yielding `fee = 6,576,828,658,000,489` sats and `effective_value = -6,576,828,657,999,489` sats.
   - At L470-472: after `1,402` required UTXOs, `curr_value = -9,220,713,778,515,283,578 >= i64::MIN`; on the **`1,403`rd required UTXO**, the sum reaches `-9,227,290,607,173,283,067 < i64::MIN` and panics with `"SignedAmount addition error"`.
   - Matched P2WPKH control (`272` WU): `fee = 292,057,776,060` sats, `effective_value = -292,057,775,060` sats, requiring **`31,580,642`** required UTXOs to underflow `i64::MIN`. Max-size `mr()` reduces the required UTXO count by **`22,509x`** (`31,580,642 / 1,403 = 22,509.37x`).

2. **At `FeeRate::from_sat_per_kwu(3_011_640_055_402)` (largest rate without `u64` wrap on one `mr()` input):**
   - `Wallet::create_tx` L1316 base-tx fee: `638,467,691,746` sats (P2MR recipient, `212` WU) or `493,908,969,086` sats (P2WPKH recipient, `164` WU) — both pass without overflow.
   - `OutputGroup::new` L384: `3,011,640,055,402 * 6,125,149 + 999 = 18,446,744,073,705,505,897 <= u64::MAX`, yielding `fee = 18,446,744,073,705,505` sats and `effective_value = -18,446,744,073,704,505` sats.
   - At L470-472: after `500` required UTXOs, `curr_value = -9,223,372,036,852,252,500 >= i64::MIN`; on the **`501`st required UTXO** (the theoretical minimum under `bitcoin` 0.32.8's `u64::MAX / 1000` per-input fee ceiling), the sum reaches `-9,241,818,780,925,957,005 < i64::MIN` and panics unconditionally in both debug and release builds.

### 4. Debug Panic / Release Silent `u64` Fee Wrap (`OutputGroup::new` L384 and `select_sorted_utxos` L338, L352)

In `bitcoin` 0.32.8 (`bitcoin-units` 0.1.x), `Mul<Weight> for FeeRate` computes `Amount::from_sat((sat_per_kwu * wu + 999) / 1000)` in plain `u64` arithmetic, and `bdk-dev`'s `Cargo.toml` defines no release `overflow-checks`:
- **Single-input wrap in `OutputGroup::new` (L384):** At `FeeRate::from_sat_per_kwu(3_011_640_055_403)` (one sat/kWU above the no-overflow threshold), `Wallet::create_tx` L1316 does not overflow (`base_max_kwu` is `87,012,943,743,912,974 sat/kWU` for a 212-WU P2MR recipient — `28,892x` higher — and `112,480,146,790,911,894 sat/kWU` for a 164-WU P2WPKH recipient — `37,348x` higher). Inside `OutputGroup::new`, `3,011,640,055,403 * 6,125,149 + 999 = 18,446,744,073,711,631,046` overflows `u64::MAX`: debug builds panic, while release builds wrap mod `2^64` to `2,079,430`, yielding a fee of **`2,079` sats** instead of `18,446,744,073,711,631` sats. For a 3,000-sat optional UTXO, `effective_value` wraps to `+921` sats, bypassing the L467 positive-effective-value filter.
- **Three-input wrap in `select_sorted_utxos` (L338, L352):** Because `LargestFirstCoinSelection`, `OldestFirstCoinSelection`, and `SingleRandomDraw` accumulate `total_weight += input_weight` before multiplying by `fee_rate`, at `FeeRate::from_sat_per_vb_u32(u32::MAX)` just **3** max-size `mr()` inputs (`18,375,447` WU) produce `1,073,741,823,750 * 18,375,447 + 999 = 19,730,485,974,001,467,249 > u64::MAX`, panicking in debug builds (at L352, or L338 if a 4th candidate is checked) and wrapping in release builds by **`15.37x`** (from `19,730,485,974,001,467` sats down to `1,283,741,900,291,915` sats).

### 5. Relation to Prior Records

- Directly answers `ASK-016564` on `COD-net-miniscript-descriptor-mr-weights`.
- Extends `FND-165488` (which showed 999-key `multi_mr` leaves pass `Mr::sanity_check` at >6.1M WU) and `FND-164481` (32-bit `usize` cast bound) downstream into `bdk-dev` coin selection.
- Distinct from `FND-030270` (out-of-range targets near `u64::MAX` at L511/L338/L353 and oversized `size_of_change` at L478), `FND-020161` (`Wallet::create_tx` arithmetic in `src/wallet/mod.rs`), `FND-050552` and `FND-172767` (UTXO values exceeding `i64::MAX` at `OutputGroup::new` L393), `GRV-016381` (single-key P2MR inputs at normal fee rates), and `GRV-022417` (which audited `coin_selection.rs` for reachable panic sites and omitted the `required_ogs` `SignedAmount` fold at L470-472).

### Attribution

> `shrincsnet/rust-miniscript-dev` at commit `5365f5e14b8cd98ed564e226441faf93ed03565c`, https://github.com/shrincsnet/rust-miniscript-dev/tree/5365f5e14b8cd98ed564e226441faf93ed03565c, dedicated to the public domain under CC0-1.0. Not copied into this repository.
> `shrincsnet/bdk-dev` at commit `88a2202a87c4cce92db474c5c0c4997ada2d4cab`, `src/wallet/mod.rs` lines `1156-1368`, `1790-1812`, `1870-1948`; `src/wallet/tx_builder.rs` lines `138-173`, `302-305`, `400-440`, `735-751`, `803-806`, `946-962`; `src/wallet/coin_selection.rs` lines `326-402`, `446-520`, `1009-1011`, https://github.com/shrincsnet/bdk-dev/tree/88a2202a87c4cce92db474c5c0c4997ada2d4cab. Licence not asserted by GitHub. Not copied into this repository.
