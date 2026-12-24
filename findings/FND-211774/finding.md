---
id: "FND-211774"
type: "finding"
finding_type: "discrepancy"
title: "Pkh and Wpkh plan_satisfaction return Witness::Unavailable with has_sig true for a missing ECDSA key"
summary: "When an ECDSA key is missing, public Pkh, Wpkh, and wrapped Sh(Wpkh) plan_satisfaction methods return Witness::Unavailable with has_sig true. This contradicts the Witness enum contract and diverges from Terminal::PkK, Terminal::PkH, and Descriptor::Mr, which return Witness::Impossible."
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
task: "TASK-961260"
lease: "LSE-247842"
targets:
  - "COD-net-miniscript-descriptor-mr-plan"
claimed_severity: "informational"
severity_argument: >-
  Informational under policy/severity.yaml: a concrete public-API contract discrepancy with no
  security or transaction-validity consequence on standard planning flows. Descriptor::plan and
  Descriptor::plan_mall collapse every non-Stack witness into Err(self), and no in-tree caller
  in rust-miniscript-dev or bdk-dev calls Pkh::plan_satisfaction or Wpkh::plan_satisfaction
  directly. However, Pkh, Wpkh, Sh, Satisfaction, Witness, and Witness::Ord are public exports,
  and returning Witness::Unavailable ("Third party can possibly satisfy the fragment but we
  cannot") with has_sig true for a missing ECDSA private key directly contradicts the documented
  Witness enum contract and the Miniscript signature invariant.
claim: >-
  At shrincsnet/rust-miniscript-dev commit 5365f5e14b8cd98ed564e226441faf93ed03565c, when
  AssetProvider::provider_lookup_ecdsa_sig returns false, the public methods
  Pkh::plan_satisfaction and Pkh::plan_satisfaction_mall (src/descriptor/bare.rs L320-349,
  same-commit blob 66be5d6d40364ca4a509ec108fe25691232a556a), Wpkh::plan_satisfaction and
  Wpkh::plan_satisfaction_mall (src/descriptor/segwitv0.rs L438-467, same-commit blob
  b04c1ad3a080d6202745572290c6087dede64bbf), and by delegation Sh::plan_satisfaction and
  Sh::plan_satisfaction_mall on ShInner::Wpkh (src/descriptor/sh.rs L406-435, same-commit blob
  c575c3476519aa7ddd9b16aefbbf468993c7f62e) return Satisfaction { stack: Witness::Unavailable,
  has_sig: true, relative_timelock: None, absolute_timelock: None }. This contradicts the public
  Witness enum contract in src/miniscript/satisfy.rs L771-780 (where Unavailable means a third
  party can possibly satisfy the fragment and Impossible means no third party can produce a
  satisfaction without the private key) and diverges from Witness::signature (L808-831),
  Terminal::PkK and Terminal::PkH (L1319-1336, returning Witness::Impossible with has_sig true),
  the unreachable! invariant in Terminal::Multi and Terminal::MultiA (L1557-1559, L1610-1612),
  and Descriptor::Mr in Descriptor::plan and plan_mall (src/descriptor/mod.rs L559-564, L594-599,
  returning Witness::Impossible with has_sig false). Descriptor::plan and plan_mall mask the
  split by converting every non-Stack witness into Err(self) (L567-576, L602-612).
assumptions:
  - "Verified statically against shrincsnet/rust-miniscript-dev at commit 5365f5e14b8cd98ed564e226441faf93ed03565c with git rev-parse, git hash-object blob checks, cross-repo grep in rust-miniscript-dev and bdk-dev, and an independent Python state-machine model."
  - "No Rust compiler or cargo test suite was run in this container; reachability and return values follow directly from Rust item visibility and the read control flow."
  - "src/descriptor/bare.rs, src/descriptor/segwitv0.rs, and src/descriptor/sh.rs are at the same commit 5365f5e14b8cd98ed564e226441faf93ed03565c outside the PIN-R4-net-miniscript manifest path list; only manifest paths appear in the pins front-matter list."
evidence: >-
  Verified HEAD 5365f5e14b8cd98ed564e226441faf93ed03565c and recomputed git hash-object for all
  cited files. Confirmed public re-exports of Bare, Pkh, Wpkh, Wsh, Sh, and Tr
  (src/descriptor/mod.rs L43-49, src/lib.rs L123), public Satisfaction and Witness types and
  Witness::Ord (src/miniscript/mod.rs L34, src/miniscript/satisfy.rs L771-803, L946-958), and
  public plan_satisfaction / plan_satisfaction_mall inherent methods. In bare.rs L327-338 and
  segwitv0.rs L445-456, missing provider_lookup_ecdsa_sig yields Witness::Unavailable with
  has_sig: true, and sh.rs L415 / L432 delegates ShInner::Wpkh to Wpkh::plan_satisfaction. In
  contrast, satisfy.rs L774-780 documents Unavailable as third-party-satisfiable and Impossible
  as impossible without the private key, Witness::signature L811-818 returns Witness::Impossible
  for missing ECDSA signatures, Terminal::PkK/PkH L1319-1336 return Witness::Impossible with
  has_sig: true, Terminal::Multi/MultiA L1557-1559 and L1610-1612 enforce unreachable! on
  Witness::Unavailable for signatures, and Descriptor::plan/plan_mall L559-564 and L594-599
  construct Witness::Impossible (has_sig: false) for Descriptor::Mr. Cross-repo grep across
  rust-miniscript-dev and bdk-dev confirms no in-tree caller invokes Pkh/Wpkh plan_satisfaction
  outside Descriptor::plan, Descriptor::plan_mall, and Sh::plan_satisfaction. An independent
  Python state model confirmed the missing-key versus present-key matrix and Ord ordering.
evidence_receipts:
  - pin_index: 0
    method: "source"
    claim: "Bare, Pkh, Wpkh, Wsh, Sh, and Tr are publicly re-exported from descriptor module."
    result: "supports"
    limitations: "Static visibility check at pinned commit 5365f5e14b8cd98ed564e226441faf93ed03565c."
  - pin_index: 1
    method: "source"
    claim: "Descriptor::plan and plan_mall delegate to variant plan_satisfaction, construct Witness::Impossible (has_sig false) for Mr, and map every non-Stack witness to Err(self)."
    result: "supports"
    limitations: "Static control-flow check; bare.rs, segwitv0.rs, and sh.rs verified at the same commit outside the manifest."
  - pin_index: 2
    method: "source"
    claim: "Witness::Unavailable is documented as third-party-satisfiable, Witness::Impossible as impossible without private key, Witness::Ord orders Impossible < Unavailable, and Witness::signature returns Impossible."
    result: "supports"
    limitations: "Static source and docstring inspection."
  - pin_index: 3
    method: "source"
    claim: "Satisfaction and all four of its fields (stack, has_sig, absolute_timelock, relative_timelock) are public."
    result: "supports"
    limitations: "Static visibility check at pinned commit."
  - pin_index: 4
    method: "source"
    claim: "Terminal::PkK and Terminal::PkH return Witness::Impossible with has_sig true when ECDSA signature lookup returns false."
    result: "supports"
    limitations: "Static source inspection paired with an independent Python state-machine model."
  - pin_index: 5
    method: "source"
    claim: "Terminal::Multi and Terminal::MultiA mark Witness::Unavailable from signature lookup as unreachable."
    result: "supports"
    limitations: "Static source inspection."
finder_confidence: 0.95
prior_art: >-
  Searched all findings in shrincs.review for Witness::Unavailable, Pkh::plan_satisfaction,
  Wpkh::plan_satisfaction, bare.rs, and segwitv0.rs; no existing finding reports this defect.
  Extends and overturns the null-result conclusion of GRV-135235 (and builds on GRV-133169).
  GRV-133169 mapped which descriptor arms produce Witness::Impossible versus Witness::Unavailable,
  and GRV-135235 verified that public plan_satisfaction methods expose Pkh and Wpkh returning
  Witness::Unavailable with has_sig true, but GRV-135235 concluded that callers see the split
  by design and that no invariant in the source was violated. This finding shows that
  src/miniscript/satisfy.rs explicitly documents Witness::Unavailable as third-party-satisfiable
  versus Witness::Impossible as impossible without the private key (L774-780), comments that
  signatures cannot be forged before returning Witness::Impossible (L816-817), returns
  Witness::Impossible for Terminal::PkH (L1325-1336), and asserts unreachable!("Signature
  satisfaction without witness must be impossible") in Terminal::Multi and Terminal::MultiA
  (L1557-1559, L1610-1612), establishing a clear public-API contract discrepancy on Pkh, Wpkh,
  and Sh(Wpkh).
pins:
  - pin: "PIN-R4-net-miniscript"
    path: "src/descriptor/mod.rs"
    blob: "258589b54074038be4c67f9edf8e6d81bf2ef988"
    lines: "43-49"
  - pin: "PIN-R4-net-miniscript"
    path: "src/descriptor/mod.rs"
    blob: "258589b54074038be4c67f9edf8e6d81bf2ef988"
    lines: "547-613"
  - pin: "PIN-R4-net-miniscript"
    path: "src/miniscript/satisfy.rs"
    blob: "174d997ca366b47d6f5a84566074bb4e42537ba0"
    lines: "771-832"
  - pin: "PIN-R4-net-miniscript"
    path: "src/miniscript/satisfy.rs"
    blob: "174d997ca366b47d6f5a84566074bb4e42537ba0"
    lines: "946-958"
  - pin: "PIN-R4-net-miniscript"
    path: "src/miniscript/satisfy.rs"
    blob: "174d997ca366b47d6f5a84566074bb4e42537ba0"
    lines: "1319-1336"
  - pin: "PIN-R4-net-miniscript"
    path: "src/miniscript/satisfy.rs"
    blob: "174d997ca366b47d6f5a84566074bb4e42537ba0"
    lines: "1546-1616"
  - pin: "PIN-R4-net-miniscript"
    path: "src/plan.rs"
    blob: "ce731cc6722bca63dd177c05cc49c5b3b0b9564f"
    lines: "43-46"
  - pin: "PIN-R4-net-miniscript"
    path: "src/descriptor/tr.rs"
    blob: "d7c9c4556a94a61ffcddbe29c937e94e03e65a89"
    lines: "900-966"
links:
  - type: "about"
    target: "COD-net-miniscript-descriptor-mr-plan"
  - type: "cites"
    target: "GRV-135235"
    note: "GRV-135235 confirmed reachability of Pkh and Wpkh plan_satisfaction returning Witness::Unavailable with has_sig true but concluded no source invariant was violated; this finding identifies the explicit Witness enum contract and signature invariants that Pkh, Wpkh, and Sh(Wpkh) contradict."
  - type: "cites"
    target: "GRV-133169"
    note: "GRV-133169 mapped Impossible versus Unavailable across descriptor arms in plan and plan_mall; this finding documents the concrete public-API contract discrepancy for Pkh, Wpkh, and Sh(Wpkh)."
follow_ups: []
---

## What the text says

In src/miniscript/satisfy.rs, lines 771-780, the public Witness enum defines two failure states: Unavailable means a third party can possibly satisfy the fragment, whereas Impossible means no third party can produce a satisfaction without the private key. Witness::signature (lines 808-831) returns Impossible when an ECDSA or Schnorr signature is missing, and Multi and MultiA (lines 1557-1559 and 1610-1612) treat Unavailable for a signature as unreachable.

## The issue

This finding is about the rust-miniscript-dev descriptor library, not SHRINCS itself. When provider_lookup_ecdsa_sig returns false, the public plan_satisfaction and plan_satisfaction_mall methods on Pkh (src/descriptor/bare.rs, lines 320-349), Wpkh (src/descriptor/segwitv0.rs, lines 438-467), and Sh wrapping Wpkh (src/descriptor/sh.rs, lines 406-435) return Witness::Unavailable with has_sig set to true. By contrast, PkK and PkH miniscript terminals (src/miniscript/satisfy.rs, lines 1319-1336) return Witness::Impossible with has_sig true, and Mr descriptors (src/descriptor/mod.rs, lines 559-564) return Witness::Impossible with has_sig false.

## Does it matter

Descriptor::plan and plan_mall (src/descriptor/mod.rs, lines 547-613) collapse every non-Stack witness into Err(self), so high-level planning and transaction validity are unchanged. Because Pkh, Wpkh, Sh, Satisfaction, and Witness are public exports, downstream callers invoking plan_satisfaction directly receive a misleading third-party-satisfiable status for a missing private key, and Witness::Ord ranks Impossible below Unavailable.

## What would fix it

Return Witness::Impossible instead of Witness::Unavailable in the missing-key branches of Pkh::plan_satisfaction (src/descriptor/bare.rs, line 335) and Wpkh::plan_satisfaction (src/descriptor/segwitv0.rs, line 453) so every ECDSA single-key planner matches the Witness contract and Terminal::PkH.

## Words I introduce

None.

## Detailed technical analysis

### 1. Direct answer to `ASK-016652`

**Yes.** At `shrincsnet/rust-miniscript-dev` commit `5365f5e14b8cd98ed564e226441faf93ed03565c`, when `AssetProvider::provider_lookup_ecdsa_sig` (`src/plan.rs` L43–46, blob `ce731cc6722bca63dd177c05cc49c5b3b0b9564f`) returns `false`:

- `Pkh<DefiniteDescriptorKey>::plan_satisfaction` (`src/descriptor/bare.rs` L320–339, same-commit blob `66be5d6d40364ca4a509ec108fe25691232a556a`, outside the `PIN-R4-net-miniscript` manifest path list) and `Pkh::plan_satisfaction_mall` (L341–349, which delegates to `self.plan_satisfaction(provider)`) return:
  ```rust
  Satisfaction {
      stack: Witness::Unavailable,
      has_sig: true,
      relative_timelock: None,
      absolute_timelock: None,
  }
  ```
- `Wpkh<DefiniteDescriptorKey>::plan_satisfaction` (`src/descriptor/segwitv0.rs` L438–457, same-commit blob `b04c1ad3a080d6202745572290c6087dede64bbf`, outside the manifest path list) and `Wpkh::plan_satisfaction_mall` (L459–467, calling `self.plan_satisfaction(provider)`) return the same `Witness::Unavailable` with `has_sig: true`.
- By delegation, `Sh<DefiniteDescriptorKey>::plan_satisfaction` (`src/descriptor/sh.rs` L406–420, same-commit blob `c575c3476519aa7ddd9b16aefbbf468993c7f62e`, outside the manifest path list) routes `ShInner::Wpkh(ref wpkh)` to `wpkh.plan_satisfaction(provider)` (L415), and `Sh::plan_satisfaction_mall` (L422–434) delegates via `_ => self.plan_satisfaction(provider)` (L432), so `sh(wpkh(K))` also returns `Witness::Unavailable` with `has_sig: true`.

### 2. Contradiction with documented `Witness` semantics and Miniscript signature invariants

`src/miniscript/satisfy.rs` (blob `174d997ca366b47d6f5a84566074bb4e42537ba0`) defines the semantic contract on the public `Witness` enum (L771–780):

```rust
pub enum Witness<T> {
    /// Witness Available and the value of the witness
    Stack(Vec<T>),
    /// Third party can possibly satisfy the fragment but we cannot
    /// Witness Unavailable
    Unavailable,
    /// No third party can produce a satisfaction without private key
    /// Witness Impossible
    Impossible,
}
```

Every signature-requiring Miniscript path enforces this distinction:

1. **`Witness::signature` (`src/miniscript/satisfy.rs` L808–831):** For `SigType::Ecdsa`, when `sat.provider_lookup_ecdsa_sig(pk)` returns `false`, it comments `// Signatures cannot be forged` and returns `Witness::Impossible` (L815–818). The `SigType::Schnorr` branch returns `Witness::Impossible` on `None` with the same comment (L827–828). `Witness::pkh_signature` (L854–877) likewise returns `Witness::Impossible` when a raw-pkh signature is absent.
2. **`Terminal::PkK` and `Terminal::PkH` (`src/miniscript/satisfy.rs` L1319–1336):** Both invoke `Witness::signature`. For `Terminal::PkH`, `Witness::combine(Witness::Impossible, Witness::Stack([Pubkey]))` reduces to `Witness::Impossible` (L934–941), so `Bare`, `Wsh`, and `Sh(Ms)` descriptors wrapping `pk(K)` or `pkh(K)` return `Satisfaction { stack: Witness::Impossible, has_sig: true, relative_timelock: None, absolute_timelock: None }`.
3. **`Terminal::Multi` and `Terminal::MultiA` (`src/miniscript/satisfy.rs` L1546–1616):** Both explicitly assert the invariant on missing signatures (L1557–1559, L1610–1612):
   ```rust
   Witness::Unavailable => unreachable!(
       "Signature satisfaction without witness must be impossible"
   ),
   ```
4. **`Descriptor::Mr` (`src/descriptor/mod.rs` L559–564, L594–599, blob `258589b54074038be4c67f9edf8e6d81bf2ef988`):** Both `Descriptor::plan` and `Descriptor::plan_mall` hard-code `Witness::Impossible` with `has_sig: false` and `None` timelocks.

By contrast, `Pkh::plan_satisfaction` (`bare.rs` L335) and `Wpkh::plan_satisfaction` (`segwitv0.rs` L453) hard-code `Witness::Unavailable` while simultaneously setting `has_sig: true` (L338, L456), claiming both that a signature is present/required and that a third party can possibly satisfy the descriptor without the private key. Note that `Tr::plan_satisfaction` (`src/descriptor/tr.rs` L581–600 -> `best_tap_spend` L900–966, blob `d7c9c4556a94a61ffcddbe29c937e94e03e65a89`) also initializes `min_satisfaction` to `Witness::Unavailable` with `has_sig: false` when `provider_lookup_tap_key_spend_sig` returns `None` and skips non-`Stack` script leaves.

### 3. Public API reachability, `Witness::Ord`, and high-level masking

- **Public reachability:** `src/lib.rs` exports `pub mod descriptor` (L123), `pub mod miniscript` (L127), and `pub mod plan` (L128); `src/miniscript/mod.rs` exports `pub mod satisfy` (L34); `src/descriptor/mod.rs` publicly re-exports `Bare`, `Pkh`, `Wpkh`, `Wsh`, `Sh`, and `Tr` (L43–49). Inherent `pub fn plan_satisfaction` and `pub fn plan_satisfaction_mall` on `Pkh<DefiniteDescriptorKey>`, `Wpkh<DefiniteDescriptorKey>`, and `Sh<DefiniteDescriptorKey>` return `Satisfaction<Placeholder<DefiniteDescriptorKey>>`, whose type and all four fields (`stack`, `has_sig`, `absolute_timelock`, `relative_timelock`) are `pub` (`satisfy.rs` L946–958).
- **`Witness::Ord` ranking:** `impl Ord for Witness<Placeholder<Pk>>` (`satisfy.rs` L786–803) defines `Witness::Stack(_) < Witness::Impossible < Witness::Unavailable` (L796–797). A downstream caller comparing `Satisfaction::stack` across descriptor types with missing ECDSA keys therefore sees `Bare`/`Wsh`/`Sh(Ms)` `pkh(K)` (`Impossible`) ordered strictly below `Pkh`/`Wpkh`/`Sh(Wpkh)` (`Unavailable`).
- **High-level masking and in-tree callers:** `Descriptor::plan` (`mod.rs` L567–576) and `Descriptor::plan_mall` (L602–612) accept only `Witness::Stack(stack)` and map both `Witness::Impossible` and `Witness::Unavailable` to `Err(self)`. Grepping `plan_satisfaction` across both `shrincsnet/rust-miniscript-dev` and `shrincsnet/bdk-dev` confirms no in-tree caller invokes `Pkh::plan_satisfaction` or `Wpkh::plan_satisfaction` directly outside `Descriptor::plan`, `Descriptor::plan_mall`, and `Sh::plan_satisfaction`/`plan_satisfaction_mall`. This bounds the severity to `informational`.

### 4. Independent state-machine verification (with controls)

An independent Python model of the descriptor planning arms and `Descriptor::plan` guard was executed at commit `5365f5e14b8cd98ed564e226441faf93ed03565c`:

| Descriptor | Missing ECDSA key (`plan_satisfaction`) | Control: ECDSA key present (`plan_satisfaction`) | `Descriptor::plan` (missing) |
|---|---|---|---|
| `Pkh(K)` (`bare.rs` L320–349) | `Witness::Unavailable`, `has_sig: true` | `Witness::Stack([EcdsaSigPk, Pubkey])`, `has_sig: true` | `Err(self)` |
| `Wpkh(K)` (`segwitv0.rs` L438–467) | `Witness::Unavailable`, `has_sig: true` | `Witness::Stack([EcdsaSigPk, Pubkey])`, `has_sig: true` | `Err(self)` |
| `Sh(Wpkh(K))` (`sh.rs` L406–435) | `Witness::Unavailable`, `has_sig: true` | `Witness::Stack([EcdsaSigPk, Pubkey])`, `has_sig: true` | `Err(self)` |
| `Bare(pk(K) / pkh(K))` (`satisfy.rs` L1319–1336) | `Witness::Impossible`, `has_sig: true` | `Witness::Stack(...)`, `has_sig: true` | `Err(self)` |
| `Wsh(pkh(K))` / `Sh(Ms(pkh(K)))` | `Witness::Impossible`, `has_sig: true` | `Witness::Stack(...)`, `has_sig: true` | `Err(self)` |
| `Mr(...)` (`mod.rs` L559–564, L594–599) | `Witness::Impossible`, `has_sig: false` | `Witness::Impossible`, `has_sig: false` | `Err(self)` |

### 5. Relation to prior records

`GRV-133169` mapped which descriptor arms produce `Witness::Impossible` versus `Witness::Unavailable` inside `Descriptor::plan` and `plan_mall`. `GRV-135235` subsequently verified that the per-descriptor `plan_satisfaction` methods are publicly reachable and expose `Pkh`/`Wpkh` returning `Witness::Unavailable` with `has_sig: true`, but concluded as a null result that callers observe the distinction "by design" and that no source invariant was violated. That conclusion overlooked the explicit `Witness` enum docstrings (`satisfy.rs` L774–780), `Witness::signature` (`// Signatures cannot be forged`, L816–817), `Terminal::PkH` (L1325–1336), and the `unreachable!("Signature satisfaction without witness must be impossible")` assertions in `Terminal::Multi` / `MultiA` (L1557–1559, L1610–1612). No prior `FND-*` record reports this discrepancy.

### 6. Attribution and limitations

> `shrincsnet/rust-miniscript-dev` at commit `5365f5e14b8cd98ed564e226441faf93ed03565c`, https://github.com/shrincsnet/rust-miniscript-dev/tree/5365f5e14b8cd98ed564e226441faf93ed03565c, dedicated to the public domain under CC0-1.0. Not copied into this repository.

No Rust toolchain was present in the isolated container, so verification is based on direct inspection of the pinned source tree, `git rev-parse` / `git hash-object` blob verification, cross-repository grep, and an independent Python state-machine check.
