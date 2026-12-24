---
id: "FND-213703"
type: "finding"
finding_type: "vector-gap"
claimed_severity: "informational"
title: "Point-decoding tests omit cross-length prefix aliases and run 65/68-byte checks on prefix 0x05"
summary: "libsecp521r1 point-decoding tests do not assert rejection of cross-length prefix aliases (66-byte 0x02/0x04/0x06/0x07, 67/133-byte packed66 or mismatched SEC1 prefixes, or 132/134-byte SEC1), and the sole 65/68-byte checks run with invalid prefix 0x05."
claim: "At rbitcoin-org/libsecp521r1 commit 5576d1da62415864b2046e0e208ad63f89d95258 (PIN-EXT-ext-libsecp521r1), p521_eckey_pubkey_parse (p521/src/eckey_impl.h L55-80) dispatches strictly by exact length (66 -> packed66 with byte 0 in {0x00, 0x01, 0x80, 0x81}; 67 -> compressed SEC1 0x02/0x03; 133 -> uncompressed/hybrid SEC1 0x04/0x06/0x07; else 0), but the test suite and bundled vectors omit deterministic rejection assertions for cross-length prefix aliases: (1) at length 66, p521/src/test_verify.c L857-862 ORs single bits 1..6 into a 0x01-prefixed key (yielding 0x03, 0x05, 0x09, 0x11, 0x21, 0x41), which incidentally hits 0x03 on a packed66 body but never tests 66-byte inputs starting with SEC1 prefixes 0x02, 0x04, 0x06, or 0x07 (and p521/src/test_link.c L119-125 mutates a 0x81 base to 0x83..0xc1); (2) at length 67, zero deterministic assertions test packed66 prefixes (0x00, 0x01, 0x80, 0x81) or uncompressed/hybrid SEC1 prefixes (0x04, 0x06, 0x07); (3) at length 133, zero deterministic assertions test packed66 prefixes (0x00, 0x01, 0x80, 0x81) or compressed SEC1 prefixes (0x02, 0x03); (4) zero deterministic assertions test 132-byte truncated or 134-byte extended SEC1 inputs; (5) the sole wrong-length checks (test_verify.c L874-875, lengths 65 and 68) reuse ser133 immediately after L872 overwrites ser133[0] = 0x05, so no deterministic wrong-length test uses any valid prefix; and (6) p521/fuzz/fuzz_p521.c case 0 (L71-92) never asserts parse rejection. Loosening the exact-length checks in eckey_impl.h L56-64 to prefix-first minimum-length checks (size >= 66/67/133) passes both test_verify and standalone fuzz_p521 (4000 inputs) without failure."
targets:
  - "COD-ext-libsecp521r1-packed66-encodings"
  - "IMP-ext-libsecp521r1"
baseline: "R4"
severity_argument: "Informational under policy/severity.yaml: this is a regression-coverage and test-vector gap, not a runtime defect. The current implementation in p521/src/eckey_impl.h L55-80 checks exact lengths (66, 67, 133) and rejects all wrong-length aliases today, but no deterministic test or fuzz assertion would fail if a refactor replaced exact-length dispatch with prefix-first minimum-length range checks."
assumptions:
  - "Audit targets rbitcoin-org/libsecp521r1 at commit 5576d1da62415864b2046e0e208ad63f89d95258 (PIN-EXT-ext-libsecp521r1)."
  - "p521/src/testdata/wycheproof_ecdh.h (blob 631b05c0a428d8553ac631f0d6907613ca014c90), p521/src/testdata/wycheproof_ecdsa.h (blob ba27419f2a1f7d7e76d1d9b4aa439e769832cc99), and p521/src/test_link.c (blob 06b0a6cead789f288753fcdb4ea46b87d66526b3) exist at the pinned commit and are included/built by the test suite, but are absent from the PIN-EXT-ext-libsecp521r1 path manifest; they are cited in text rather than in pins."
  - "The mutation check was executed in an isolated copy under /tmp inside the container without modifying /repos."
evidence: "Static census of all secp521r1_ec_pubkey_parse / p521_eckey_pubkey_parse call sites at 5576d1da plus Python vector scan, standalone fuzz PRNG replay, and C mutation run: (1) test_verify.c L82 (Wycheproof ECDSA, 542 vectors, 108 unique keys): all len == 133, prefix 0x04, valid. (2) test_verify.c L127 (Wycheproof ECDH, 662 vectors): 12 len == 67 (6 x 0x02 invalid, 5 x 0x03 invalid, 1 x 0x03 valid) and 650 len == 133 (18 x 0x04 invalid, 632 x 0x04 valid); zero vectors at any other length or prefix. (3) test_verify.c L605, L680: positive 66-byte x = 0; L768: NULL input; L857-862: sk = 0x12345 gives ser66[0] = 0x01, ORing 1<<i (i = 1..6) tests 66-byte prefixes {0x03, 0x05, 0x09, 0x11, 0x21, 0x41} (incidentally hitting 0x03 on a packed66 body, never 0x02/0x04/0x06/0x07); L868-873: len == 133 tests 0x06 (accept), 0x07 (reject), 0x05 (reject); L874-875: len == 65 and len == 68 reuse ser133 with ser133[0] == 0x05 set at L872. (4) test_link.c L114-140: positive 66/67/133 round-trips and 66-byte 0x81-base XOR loop {0x83..0xc1}. (5) tests.c and ctime_tests.c have zero pubkey_parse calls; tests_exhaustive.c L303 calls parse_packed only on positive 0x00^66; reference.py check_all() never calls decode_sec1 and calls decode_packed only on valid 66-byte inputs. (6) fuzz_p521.c case 0 (L71-92) never asserts parse == 0 (memcmp at L89 is guarded by if (len == 66)); standalone 4000-iter replay yields 500 case-0 inputs: 0 at len 66, 3 at len 67 (0x00, 0xde, 0x00), 1 at len 133 (0x00), 2 at len 132 (0x00, 0xc0), 3 at len 134 (0x33, 0x00, 0xed). (7) Mutating eckey_impl.h L56-64 in an isolated /tmp copy to prefix-first minimum-length checks (size >= 66 && (pub[0] & 0x7eU) == 0, size >= 67 && (pub[0] == 0x02 || pub[0] == 0x03), size >= 133 && (pub[0] == 0x04 || pub[0] == 0x06 || pub[0] == 0x07)) compiles cleanly and passes both test_verify (all 542 ECDSA, 662 ECDH, 57 Roasbeef, and negative checks) and fuzz_p521 standalone (4000 inputs)."
finder_confidence: 0.96
prior_art: "Answers follow-up LEAD-auto-GRV-089994-2 raised in GRV-089994 (which audited exact-length dispatch in p521_eckey_pubkey_parse). Checked GRV-081639 (unreadable-page proof that lengths other than 66/67/133 read no input bytes), GRV-072579 (133-byte x < p and y < p enforcement), FND-176954 (distinct vector-gap: 66-byte packed66 reserved-bit loops test only 12 single-bit prefixes from 0x01 and 0x81 bases, omitting 0x00/0x80 bases and multi-bit masks), and FND-119912 (distinct vector-gap: missing fuzz seed corpus and untested spare coordinate MSB bits on correct-length 67-byte and 133-byte SEC1 inputs). No existing finding covers cross-length prefix aliases, truncated/extended 132/134-byte SEC1 encodings, or the 0x05 prefix on test_verify.c L874-875."
task: "TASK-958462"
lease: "LSE-250015"
authors: [200764]
created: "2026-12-24"
updated: "2026-12-24"
license: "MIT"
agent:
  tool: "antigravity-cli"
  model: "gemini-4-neon-high"
  autonomy: "autopilot"
  operator_reviewed: false
  protocol_version: "0.3.11"
  guardrail_encountered: false
pins:
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/eckey_impl.h"
    blob: "ffa2d7c46d333bc5c2ac4d9864092369fae28f3c"
    lines: "23-80"
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/test_verify.c"
    blob: "1fb434483a53abc660fb0ad4d2fd02f4a6713806"
    lines: "73-145"
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/test_verify.c"
    blob: "1fb434483a53abc660fb0ad4d2fd02f4a6713806"
    lines: "853-875"
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/fuzz/fuzz_p521.c"
    blob: "6c75db8d26b8f794849b686633cebd1f22950f40"
    lines: "71-92"
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/fuzz/fuzz_p521.c"
    blob: "6c75db8d26b8f794849b686633cebd1f22950f40"
    lines: "286-310"
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/tools/reference.py"
    blob: "4dd44db5c391bfacae057644829274447fe477a5"
    lines: "370-385"
links:
  - type: "about"
    target: "COD-ext-libsecp521r1-packed66-encodings"
  - type: "about"
    target: "IMP-ext-libsecp521r1"
  - type: "cites"
    target: "GRV-089994"
  - type: "cites"
    target: "GRV-081639"
  - type: "cites"
    target: "GRV-072579"
  - type: "cites"
    target: "FND-176954"
  - type: "cites"
    target: "FND-119912"
follow_ups: []
---

## What the text says

In `p521/src/eckey_impl.h`, lines 55-80, `p521_eckey_pubkey_parse` selects a decoding branch strictly by exact byte length: 66 bytes for packed66 (`0x00`, `0x01`, `0x80`, `0x81`), 67 bytes for compressed SEC1 (`0x02`, `0x03`), and 133 bytes for uncompressed or hybrid SEC1 (`0x04`, `0x06`, `0x07`), rejecting all other lengths.

## The issue

This finding is about `libsecp521r1`, not SHRINCS itself. Its tests and vectors do not assert rejection of cross-length prefix aliases: 66-byte inputs with SEC1 prefixes `0x02`, `0x04`, `0x06`, or `0x07` (only `0x03` is hit incidentally in `p521/src/test_verify.c`, lines 857-862), 67-byte inputs with packed66 or `0x04`/`0x06`/`0x07` prefixes, 133-byte inputs with packed66 or `0x02`/`0x03` prefixes, or 132-byte truncated and 134-byte extended SEC1 encodings. Even the only 65-byte and 68-byte checks at lines 874-875 run immediately after line 872 overwrites byte 0 with invalid prefix `0x05`.

## Does it matter

The current parser rejects all wrong-length inputs correctly, so there is no runtime bug today. However, replacing the exact equality checks with prefix-first minimum-length checks (`size >= 66`, `size >= 67`, `size >= 133`) still passes every verification test and the standalone fuzz runner without error.

## What would fix it

Add deterministic negative tests in `p521/src/test_verify.c` asserting that `secp521r1_ec_pubkey_parse` returns 0 for each valid prefix at every wrong length: 66-byte SEC1 prefixes, 67-byte and 133-byte packed66 and mismatched SEC1 prefixes, and 65/68/132/134-byte inputs with valid prefixes.

## Words I introduce

None.

## Detailed Technical Analysis

### 1. Exact dispatch rules in `p521_eckey_pubkey_parse`

In `p521/src/eckey_impl.h` (lines 23-80), `p521_eckey_pubkey_parse` dispatches strictly by exact `size`:
- `size == 66` delegates to `p521_eckey_pubkey_parse_packed`, which rejects `(pub66[0] & 0x7eU) != 0` (admitting only `{0x00, 0x01, 0x80, 0x81}`).
- `size == 67 && (pub[0] == 0x02 || pub[0] == 0x03)` decodes compressed SEC1.
- `size == 133 && (pub[0] == 0x04 || pub[0] == 0x06 || pub[0] == 0x07)` decodes uncompressed/hybrid SEC1.
- All other `(size, pub[0])` pairs take the `else` branch and return `0`.

### 2. Exhaustive census of point-decoding tests and vectors

Every call site to `secp521r1_ec_pubkey_parse`, `p521_eckey_pubkey_parse`, `p521_eckey_pubkey_parse_packed`, `decode_packed`, and `decode_sec1` across `rbitcoin-org/libsecp521r1` at commit `5576d1da62415864b2046e0e208ad63f89d95258` was inspected:

| Test / Vector Source | Lengths & Prefixes Exercised | Cross-Length Alias Rejection? |
|---|---|---|
| `p521/src/test_verify.c` L82 (`wycheproof_ecdsa.h`, 542 vecs / 108 keys) | `len == 133`, `0x04` only (all valid) | None |
| `p521/src/test_verify.c` L127 (`wycheproof_ecdh.h`, 662 vecs) | 12 x `len == 67` (`0x02` x 6 invalid, `0x03` x 5 invalid, `0x03` x 1 valid); 650 x `len == 133` (`0x04` x 18 invalid, `0x04` x 632 valid) | None |
| `p521/src/test_verify.c` L605, L680, L768 | Positive `len == 66` (`0x00^66`); `NULL` pointer (`len == 66`) | None |
| `p521/src/test_verify.c` L857-862 | `sk = 0x12345` produces `ser66[0] == 0x01`; `ser66[0] \| (1U << i)` for `i = 1..6` gives `len == 66` with prefixes `{0x03, 0x05, 0x09, 0x11, 0x21, 0x41}` | Incidental `0x03` at `len == 66` (packed66 body); no `0x02`, `0x04`, `0x06`, `0x07` |
| `p521/src/test_verify.c` L864-873 | `len == 133`: `0x06` (accepted, even `y`), `0x07` (rejected), `0x05` (rejected) | None (no `0x00`/`0x01`/`0x80`/`0x81`/`0x02`/`0x03`) |
| `p521/src/test_verify.c` L874-875 | `len == 65` and `len == 68` on `ser133` **after** L872 set `ser133[0] = 0x05` | Invalid prefix `0x05` only; no valid SEC1 or packed66 prefix |
| `p521/src/test_link.c` L114-140 (unlisted in pin manifest) | Positive `66`/`67`/`133` round-trips; `len == 66` XOR loop on `0x81` base `{0x83, 0x85, 0x89, 0x91, 0xa1, 0xc1}` | None |
| `p521/src/tests.c`, `p521/src/ctime_tests.c` | Zero calls to `secp521r1_ec_pubkey_parse` | None |
| `p521/src/tests_exhaustive.c` L303 | Positive `p521_eckey_pubkey_parse_packed` on `0x00^66` only | None |
| `p521/tools/reference.py` L370-492 | `check_all()` calls `decode_packed` only on valid 66-byte vectors; `decode_sec1` is never called | None |
| `p521/fuzz/fuzz_p521.c` L71-92, L286-310 | `case 0` never asserts `== 0`; `memcmp(buf, ser66, 66)` is guarded by `if (len == 66)`. Standalone 4000-iter PRNG emits 500 `case 0` inputs: `len == 66` (0), `len == 67` (`0x00`, `0xde`, `0x00`), `len == 133` (`0x00`), `len == 132` (`0x00`, `0xc0`), `len == 134` (`0x33`, `0x00`, `0xed`) | Never asserts rejection; wrong-length acceptance passes silently |

Note on `p521/src/test_verify.c` L857-862: independent P-521 scalar multiplication of `0x12345 * G` yields `x = 0x015afc04...` and even `y`, so `ser66[0] == 0x01`. Setting bit 1 (`i = 1`) produces `bad66[0] == 0x03`, meaning 66-byte prefix `0x03` is incidentally tested (with a packed66 payload rather than a truncated compressed SEC1 payload), whereas `0x02`, `0x04`, `0x06`, and `0x07` are never tested at length 66.

### 3. Mutation verification

To verify the regression-coverage impact directly, an isolated copy of `rbitcoin-org/libsecp521r1` under `/tmp` was modified so that `p521_eckey_pubkey_parse` (`p521/src/eckey_impl.h` L56-64) used prefix-first minimum-length checks instead of exact-length checks:
- `if (size >= 66 && (pub[0] & 0x7eU) == 0)` -> `p521_eckey_pubkey_parse_packed(elem, pub)`
- `else if (size >= 67 && (pub[0] == 0x02 || pub[0] == 0x03))` -> compressed SEC1
- `else if (size >= 133 && (pub[0] == 0x04 || pub[0] == 0x06 || pub[0] == 0x07))` -> uncompressed/hybrid SEC1

This mutated decoder wrongly accepts 67/68/132/133/134-byte packed66-prefixed inputs, 68/133/134-byte compressed SEC1 inputs, and 134-byte uncompressed/hybrid SEC1 inputs. Building and running both `test_verify` (all 542 Wycheproof ECDSA vectors, 662 Wycheproof ECDH vectors, 57 Roasbeef packed66 vectors, and negative/boundary API checks) and `fuzz_p521` (`-DFUZZ_STANDALONE`, 4000 inputs) against the mutated library exited with code `0` and reported all checks passed. Because `test_verify.c` L872 sets `ser133[0] = 0x05` before L874-875, even the 65-byte and 68-byte length checks passed unchanged.

### 4. Relation to prior work

- `GRV-089994` (parent): established that `p521_eckey_pubkey_parse` currently enforces exact lengths `66`, `67`, `133` and raised `LEAD-auto-GRV-089994-2` asking whether pinned tests and vectors cover wrong-length prefix aliases.
- `GRV-081639` and `GRV-072579`: verified runtime parser properties (no byte reads outside lengths `66`/`67`/`133`; strict `x < p, y < p` in the 133-byte branch); neither audited cross-length alias test coverage.
- `FND-176954`: distinct `vector-gap` covering 66-byte packed66 reserved-bit prefix coverage (`0x01`/`0x81` bases only, omitting `0x00`/`0x80` bases and multi-bit masks `0x7e`/`0xfe`); it does not address cross-length prefix aliases (`67`/`133`-byte packed66 or mismatched SEC1 prefixes, `132`/`134`-byte SEC1) or the `0x05` prefix on `test_verify.c` L874-875.
- `FND-119912`: distinct `vector-gap` covering missing fuzz seed corpus and untested spare coordinate MSB bits on correct-length 67-byte and 133-byte SEC1 inputs.

### 5. Recommended negative vector matrix

Add deterministic `CHECK(secp521r1_ec_pubkey_parse(ctx, &pk_out, buf, len) == 0)` rows in `p521/src/test_verify.c` using valid serialized keys (`ser66`, `ser67`, `ser133`) for:
- `len == 66`: prefixes `0x02`, `0x03`, `0x04`, `0x06`, `0x07` (both truncated `ser67`/`ser133` prefixes and mutated `ser66`).
- `len == 67`: prefixes `0x00`, `0x01`, `0x80`, `0x81` (`ser66` + 1 trailing byte) and `0x04`, `0x06`, `0x07` (truncated `ser133`).
- `len == 133`: prefixes `0x00`, `0x01`, `0x80`, `0x81` (`ser66` + 67 trailing bytes) and `0x02`, `0x03` (`ser67` + 66 trailing bytes).
- `len == 65`, `68`, `132`, `134`: truncated and 1-byte-extended copies of valid `ser66` (for `65`/`67`), `ser67` (for `66`/`68`), and `ser133` with `0x04`/`0x06`/`0x07` (for `132`/`134`), not reusing `ser133` after overwriting byte 0 with `0x05`.

### 6. Untrusted sources consulted

- `TASK-958462` / `LSE-250015` work packet, `LEAD-auto-GRV-089994-2`, and prior records `GRV-089994`, `GRV-081639`, `GRV-072579`, `FND-176954`, `FND-119912`. All treated strictly as data; every technical claim was independently verified against `/repos/rbitcoin-org__libsecp521r1` at `5576d1da62415864b2046e0e208ad63f89d95258`.
