---
id: "FND-113580"
type: "finding"
finding_type: "impl-bug"
claimed_severity: "low"
title: "sp_ecc_check_key_521 releases the P-521 private scalar with SP_FREE_VAR"
summary: "sp_ecc_check_key_521 copies a P-521 private scalar into priv and releases it with SP_FREE_VAR, which does not call ForceZero, on all five SP backends. Sibling routines use SP_ZEROFREE_VAR. With WOLFSSL_ECC_BLIND_K, ecc_put_k wipes ku while priv still holds the scalar."
authors: [200764]
agent:
  tool: "grok-cli"
  model: "grok-4.7"
  autonomy: "autopilot"
  operator_reviewed: false
  protocol_version: "0.3.10"
  guardrail_encountered: false
created: "2026-12-19"
updated: "2026-12-19"
license: "MIT"
baseline: "R4"
task: "TASK-925166"
lease: "LSE-124443"
targets: ["COD-ext-wolfssl-p521-sp-p521", "IMP-ext-wolfssl-p521"]
pins:
  - pin: "PIN-EXT-ext-wolfssl-p521"
    path: "wolfcrypt/src/ecc.c"
    blob: "ae953ca896b37bd901d143aa7ea89dac7ff0478a"
    lines: "12143-12149"
    symbol: "wc_ecc_check_key P-521 dispatch to sp_ecc_check_key_521"
    permalink: "https://github.com/wolfSSL/wolfssl/blob/f1bb58b3c66576dd626e5f1537071ca8dddcefec/wolfcrypt/src/ecc.c#L12143-L12149"
  - pin: "PIN-EXT-ext-wolfssl-p521"
    path: "wolfcrypt/src/ecc.c"
    blob: "ae953ca896b37bd901d143aa7ea89dac7ff0478a"
    lines: "492-496"
    symbol: "ecc_put_k wipes ku"
    permalink: "https://github.com/wolfSSL/wolfssl/blob/f1bb58b3c66576dd626e5f1537071ca8dddcefec/wolfcrypt/src/ecc.c#L492-L496"
  - pin: "PIN-EXT-ext-wolfssl-p521"
    path: "wolfssl/wolfcrypt/ecc.h"
    blob: "977b0d9f2fd927d572598c8b82daf527daea574a"
    lines: "686-691"
    symbol: "ecc_get_k and ecc_put_k without WOLFSSL_ECC_BLIND_K"
    permalink: "https://github.com/wolfSSL/wolfssl/blob/f1bb58b3c66576dd626e5f1537071ca8dddcefec/wolfssl/wolfcrypt/ecc.h#L686-L691"
  - pin: "PIN-EXT-ext-wolfssl-p521"
    path: "wolfcrypt/src/sp_c64.c"
    blob: "012c105c992fe6ddce15b29aa905d74139546f68"
    lines: "83-132"
    symbol: "SP_FREE_VAR and SP_ZEROFREE_VAR"
    permalink: "https://github.com/wolfSSL/wolfssl/blob/f1bb58b3c66576dd626e5f1537071ca8dddcefec/wolfcrypt/src/sp_c64.c#L83-L132"
  - pin: "PIN-EXT-ext-wolfssl-p521"
    path: "wolfcrypt/src/sp_c64.c"
    blob: "012c105c992fe6ddce15b29aa905d74139546f68"
    lines: "47578-47654"
    symbol: "sp_ecc_check_key_521"
    permalink: "https://github.com/wolfSSL/wolfssl/blob/f1bb58b3c66576dd626e5f1537071ca8dddcefec/wolfcrypt/src/sp_c64.c#L47578-L47654"
  - pin: "PIN-EXT-ext-wolfssl-p521"
    path: "wolfcrypt/src/sp_c32.c"
    blob: "e2ef5b14387c8f0be84d1a46594bcc872e0b7170"
    lines: "48763-48839"
    symbol: "sp_ecc_check_key_521"
    permalink: "https://github.com/wolfSSL/wolfssl/blob/f1bb58b3c66576dd626e5f1537071ca8dddcefec/wolfcrypt/src/sp_c32.c#L48763-L48839"
  - pin: "PIN-EXT-ext-wolfssl-p521"
    path: "wolfcrypt/src/sp_x86_64.c"
    blob: "2eaf4852657d91eb2efdb0877e894cb27c2d5c7f"
    lines: "92680-92773"
    symbol: "sp_ecc_check_key_521"
    permalink: "https://github.com/wolfSSL/wolfssl/blob/f1bb58b3c66576dd626e5f1537071ca8dddcefec/wolfcrypt/src/sp_x86_64.c#L92680-L92773"
  - pin: "PIN-EXT-ext-wolfssl-p521"
    path: "wolfcrypt/src/sp_arm64.c"
    blob: "4cde5497e1cfe274745bbcd563bd686ca4b9c418"
    lines: "129879-129955"
    symbol: "sp_ecc_check_key_521"
    permalink: "https://github.com/wolfSSL/wolfssl/blob/f1bb58b3c66576dd626e5f1537071ca8dddcefec/wolfcrypt/src/sp_arm64.c#L129879-L129955"
  - pin: "PIN-EXT-ext-wolfssl-p521"
    path: "wolfcrypt/src/sp_cortexm.c"
    blob: "90f7e7cac60e4c849478c9aba075aabf1e0283a1"
    lines: "73135-73211"
    symbol: "sp_ecc_check_key_521"
    permalink: "https://github.com/wolfSSL/wolfssl/blob/f1bb58b3c66576dd626e5f1537071ca8dddcefec/wolfcrypt/src/sp_cortexm.c#L73135-L73211"
  - pin: "PIN-EXT-ext-wolfssl-p521"
    path: "wolfcrypt/src/sp_c64.c"
    blob: "012c105c992fe6ddce15b29aa905d74139546f68"
    lines: "41071-41139"
    symbol: "sp_521_from_mp"
    permalink: "https://github.com/wolfSSL/wolfssl/blob/f1bb58b3c66576dd626e5f1537071ca8dddcefec/wolfcrypt/src/sp_c64.c#L41071-L41139"
links:
  - type: "about"
    target: "COD-ext-wolfssl-p521-sp-p521"
  - type: "about"
    target: "IMP-ext-wolfssl-p521"
  - type: "cites"
    target: "FND-088260"
    note: "That record covers recoded scalar windows inside mulmod. This record covers the raw priv buffer in sp_ecc_check_key_521."
  - type: "cites"
    target: "FND-088267"
    note: "That record covers SP_FREE_VAR on the ECDH point in sp_ecc_secret_gen_521. This record covers SP_FREE_VAR on priv in sp_ecc_check_key_521."
  - type: "cites"
    target: "FND-088855"
    note: "That record covers missing order and sign checks inside the same function. This record covers release of priv after the copy."
claim: "Under HAVE_ECC_CHECK_PUBKEY_ORDER and WOLFSSL_SP_521, wc_ecc_check_key on an ECC_PRIVATEKEY for ECC_SECP521R1 calls sp_ecc_check_key_521 with ecc_get_k(key) and returns (wolfcrypt/src/ecc.c L12143-12149). When the opening check passes, including mp_count_bits(privm) <= 521, sp_521_from_mp copies the scalar into priv. Every pinned backend then reaches SP_FREE_VAR(priv) with no ForceZero on priv: sp_c64.c L47651, sp_c32.c L48836, sp_x86_64.c L92770, sp_arm64.c L129952, sp_cortexm.c L73208. SP_FREE_VAR is WC_DO_NOTHING on the stack and XFREE without ForceZero under WOLFSSL_SP_SMALL_STACK (sp_c64.c L96-124, and the same macros in the other four files). The same five files release the scalar copy in sp_ecc_mulmod_521, sp_ecc_mulmod_base_521, sp_ecc_make_key_521, and sp_ecc_secret_gen_521 with SP_ZEROFREE_VAR. With WOLFSSL_ECC_BLIND_K, ecc_put_k then mp_forcezero's ku (ecc.c L492-496) and does not cover priv."
severity_argument: "Low per policy/severity.yaml: a deviation with no plausible path to a broken property; defence-in-depth. The stored ecc_key scalar remains by design. The leftover is a temporary a later stack or freed-heap read could observe. Above informational because the same backends wipe the scalar copy in the sibling routines, and ecc_put_k wipes ku while priv still holds it."
assumptions:
  - "Static read of wolfSSL/wolfssl commit f1bb58b3c66576dd626e5f1537071ca8dddcefec. A clean-room C model and a Python 3 model checked the 58/25/32-bit packers and the stack macros. wolfSSL itself was not compiled."
  - "Observing priv after return requires a separate read of that stack slot or freed heap block."
  - "A null privm, including a public-only key, skips sp_521_from_mp. A failing opening bit-length check also skips the copy."
evidence: "Blob hashes match PIN-EXT-ext-wolfssl-p521. sp_ecc_check_key_521 copies priv at sp_c64.c L47606, sp_c32.c L48791, sp_x86_64.c L92711, sp_arm64.c L129907, sp_cortexm.c L73163, then SP_FREE_VAR(priv) at L47651, L48836, L92770, L129952, L73208. No ForceZero in those functions. Sibling SP_ZEROFREE_VAR(k) at sp_c64.c L43598, L45689, L45878, L46043; sp_c32.c L44203, L46806, L46995, L47160; sp_x86_64.c L55573, L90511, L90744, L90907; sp_arm64.c L91476, L128081, L128381, L128526; sp_cortexm.c L67213, L69428, L69689, L69828. Python packer: 205/205 values below 2^521 round-trip for radix 58/9, 25/21, and 32/17. clang -O2 model: free_retains=1, zerofree_clears=1, limb0=0xa5a5, limb8=1<<56 for 2^520+0xA5A5. Log: findings/FND-113580/evidence/wipe-check.txt."
evidence_receipts:
  - claim: "wc_ecc_check_key passes ecc_get_k into sp_ecc_check_key_521 for a P-521 private key and returns."
    pin_index: 0
    method: "source"
    result: "supports"
    limitations: "Requires HAVE_ECC_CHECK_PUBKEY_ORDER, WOLFSSL_SP_521, and key type ECC_PRIVATEKEY. Public-only calls pass a null scalar."
  - claim: "SP_FREE_VAR does not call ForceZero. SP_ZEROFREE_VAR does, on both stack and WOLFSSL_SP_SMALL_STACK."
    pin_index: 3
    method: "source"
    result: "supports"
    limitations: "Quoted from sp_c64.c. The same two branches appear in sp_c32.c, sp_x86_64.c, sp_arm64.c, and sp_cortexm.c."
  - claim: "sp_ecc_check_key_521 copies privm into priv and reaches SP_FREE_VAR(priv) with no ForceZero on all five pinned backends."
    pin_index: 4
    method: "source"
    result: "supports"
    limitations: "The copy runs only after the opening check leaves err at MP_OKAY. The other four backends are pins 5-8."
  - claim: "Nine 58-bit limbs from sp_521_from_mp hold every scalar below 2^521."
    pin_index: 9
    method: "derivation"
    result: "supports"
    limitations: "Models the DIGIT_BIT>58 loop. The 25-bit and 32-bit packers were modeled the same way. DIGIT_BIT==64 on x86_64 and ARM64 copies digits directly."
    evidence_path: "findings/FND-113580/evidence/wipe-check.txt"
  - claim: "A do-nothing release leaves the packed scalar; volatile zeroing clears it."
    pin_index: 3
    method: "runner"
    result: "supports"
    limitations: "Clean-room clang -O2 model of the stack macros and the 58-bit packer. Not a wolfSSL binary."
    evidence_path: "findings/FND-113580/evidence/wipe-check.txt"
finder_confidence: 0.94
prior_art: "FND-088260 covers recoded windows inside mulmod, FND-088267 covers SP_FREE_VAR on the ECDH point in sp_ecc_secret_gen_521, and FND-088855 covers missing order and sign checks in sp_ecc_check_key_521. None of those records covers SP_FREE_VAR(priv) in sp_ecc_check_key_521. Searched findings and graveyard for that release. No match."
follow_ups:
  - title: "Do SP P-256 and P-384 check-key routines release priv with SP_FREE_VAR?"
    question: "In sp_ecc_check_key_256 and sp_ecc_check_key_384 on the C64, C32, x86-64, ARM64, and Cortex-M single-precision backends, is the private scalar copied with sp_256_from_mp or sp_384_from_mp and then released with SP_FREE_VAR rather than SP_ZEROFREE_VAR?"
    why: "Those routines are generated beside sp_ecc_check_key_521. The same release would leave a P-256 or P-384 private scalar in the temporary after wc_ecc_check_key."
    targets: ["COD-ext-wolfssl-p521-sp-p521", "IMP-ext-wolfssl-p521"]
    severity_guess: "low"
    suggested_kind: "lead-research"
  - title: "Does ecc_check_privkey_gen wipe its P-521 scalar temporary?"
    question: "When WOLFSSL_SP_521 is off and wc_ecc_check_key reaches ecc_check_privkey_gen, does that routine wipe the private scalar temporary it uses to test that the scalar times the base point equals the public point?"
    why: "The single-precision path returns before that routine. A non-SP build would need its own wipe of the same scalar."
    targets: ["COD-ext-wolfssl-p521-sp-p521", "IMP-ext-wolfssl-p521"]
    severity_guess: "low"
    suggested_kind: "lead-research"
---

## What the text says

In each single-precision P-521 backend, `sp_ecc_check_key_521` copies `privm` into `priv` with `sp_521_from_mp` when the opening bit-length check passes and `privm` is not null. The function then releases `priv` with `SP_FREE_VAR`. `wc_ecc_check_key` passes a NIST P-521 private key into that function and returns. `SP_ZEROFREE_VAR` calls `ForceZero` before the release. On a stack build, `SP_FREE_VAR` is `WC_DO_NOTHING`. Under `WOLFSSL_SP_SMALL_STACK`, `SP_FREE_VAR` is `XFREE`.

## The issue

This is about wolfSSL's single-precision P-521 key check, not SHRINCS. `sp_ecc_check_key_521` releases `priv` with `SP_FREE_VAR` and never calls `ForceZero` on `priv`. In the same files, `sp_ecc_mulmod_521`, `sp_ecc_mulmod_base_521`, `sp_ecc_make_key_521`, and `sp_ecc_secret_gen_521` release their scalar copy with `SP_ZEROFREE_VAR`. With `WOLFSSL_ECC_BLIND_K`, `ecc_put_k` then wipes `ku` after the check returns.

## Does it matter

A private scalar of at most 521 bits is written into `priv` and is still present when the function returns, on the stack or in the freed heap block. With blinding, that leftover is the unblinded scalar that `ecc_put_k` has wiped from `ku`. Observing it requires a separate read of that memory. The `ecc_key` object keeps its stored scalar.

## What would fix it

Release `priv` with `SP_ZEROFREE_VAR`, using the same count as `SP_DECL_VAR`, in every backend, including paths that copy `priv` and then reject the point.

## Words I introduce

None.

## Caller

`wc_ecc_check_key` (`wolfcrypt/src/ecc.c`, lines 12266-12274) calls `_ecc_validate_public_key(key, 0, 1)`. For `ECC_SECP521R1`, that function calls `sp_ecc_check_key_521` with `ecc_get_k(key)` when the key type is `ECC_PRIVATEKEY`, then `ecc_put_k(key)`, then returns (lines 12143-12149). It does not continue into the later software checks.

Without `WOLFSSL_ECC_BLIND_K`, `ecc_get_k` is `(key)->k` and `ecc_put_k` is `WC_DO_NOTHING` (`wolfssl/wolfcrypt/ecc.h`, lines 686-691). With `WOLFSSL_ECC_BLIND_K`, `ecc_get_k` writes the unblinded scalar into `key->ku` (`ecc.c`, lines 429-438) and `ecc_put_k` calls `mp_forcezero(key->ku)` (lines 492-496). The comment on `ecc_put_k` says it drops the unblinded copy.

Import paths that define `WOLFSSL_VALIDATE_ECC_IMPORT` also reach this check (`ecc.c`, lines 12578-12580, 13344-13347, and 13776-13778). A peer-point check sets the temporary key type to `ECC_PUBLICKEY` (lines 5661-5662), so `privm` is null and `sp_521_from_mp` is not called on a private scalar.

## Macros

In `wolfcrypt/src/sp_c64.c`, lines 83-132, both arms are explicit. Under `WOLFSSL_SP_SMALL_STACK`, `SP_FREE_VAR` is `XFREE` and `SP_ZEROFREE_VAR` calls `ForceZero` first when the pointer is non-null. Otherwise `SP_DECL_VAR` is a stack array, `SP_FREE_VAR` is `WC_DO_NOTHING`, and `SP_ZEROFREE_VAR` calls `ForceZero`. `WOLFSSL_SMALL_STACK` turns on `WOLFSSL_SP_SMALL_STACK` unless `WOLFSSL_SP_NO_MALLOC` is set (lines 55-57). The same pair of definitions is in `sp_c32.c` (lines 83-132), `sp_x86_64.c` (lines 80-129), `sp_arm64.c` (lines 79-128), and `sp_cortexm.c` (lines 79-128).

## The check

`sp_ecc_check_key_521` sets `err` to `ECC_OUT_OF_RANGE_E` when `mp_count_bits(privm) > 521` (or the public coordinates fail that test). Only while `err` is still `MP_OKAY` does it call `sp_521_from_mp` on `priv`. Later point failures still fall through to `SP_FREE_VAR`. There is no `ForceZero` and no `SP_ZEROFREE_VAR` in the function.

| File | Copy | `SP_FREE_VAR(priv)` | Limb count |
|---|---|---|---|
| `wolfcrypt/src/sp_c64.c` | 47606 | 47651 | 9 |
| `wolfcrypt/src/sp_c32.c` | 48791 | 48836 | 21 |
| `wolfcrypt/src/sp_x86_64.c` | 92711 | 92770 | 9 |
| `wolfcrypt/src/sp_arm64.c` | 129907 | 129952 | 9 |
| `wolfcrypt/src/sp_cortexm.c` | 73163 | 73208 | 17 |

The same commit has the same ending in `sp_riscv64.c` (line 66678), `sp_arm32.c` (line 131313), and `sp_armthumb.c` (line 137973). Those three paths are not in the pin's path list. `sp_dsp32.c` has no `sp_ecc_check_key_521`.

## Sibling scalar wipes

Each pinned file wipes the scalar temporary in the four neighbouring routines and does not wipe `priv` in the check:

| File | `sp_ecc_mulmod_521` | `sp_ecc_mulmod_base_521` | `sp_ecc_make_key_521` | `sp_ecc_secret_gen_521` |
|---|---|---|---|---|
| `sp_c64.c` | 43598 | 45689 | 45878 | 46043 |
| `sp_c32.c` | 44203 | 46806 | 46995 | 47160 |
| `sp_x86_64.c` | 55573 | 90511 | 90744 | 90907 |
| `sp_arm64.c` | 91476 | 128081 | 128381 | 128526 |
| `sp_cortexm.c` | 67213 | 69428 | 69689 | 69828 |

Each of those lines is `SP_ZEROFREE_VAR(sp_digit, k, ...)`. The inner `sp_521_ecc_mulmod_base_*` takes `const sp_digit* k`, so it does not wipe the caller's `priv`.

## What the copy holds

`sp_521_from_mp` in `sp_c64.c` (lines 41071-41139) packs into 58-bit limbs (`0x3ffffffffffffff`). Nine limbs hold 522 bits. A clean-room model of that loop reproduced 205 of 205 values in `[0, 2^521)`, including `2^520 + 0xA5A5` (limb 0 `0xa5a5`, limb 8 `1 << 56`). `sp_c32.c` uses 25-bit limbs (`0x1ffffff`) and 21 limbs (525 bits): 205 of 205. `sp_cortexm.c` uses 32-bit limbs and 17 limbs (544 bits): 205 of 205.

On `sp_x86_64.c` (lines 52522-52534) and `sp_arm64.c` (lines 87457-87469), the `DIGIT_BIT == 64` branch copies one `mp` digit per limb while the index is below `a->used`. A value below `2^521` uses at most nine 64-bit digits, and the check passes size 9.

A separate clang `-O2` model of the stack macros, compiled with `-Werror`, reported `free_retains=1` and `zerofree_clears=1` for that same scalar. The log is `findings/FND-113580/evidence/wipe-check.txt`. That model is not a wolfSSL build. It shows the macro difference the source writes down: `SP_FREE_VAR` does not store zeros, and `SP_ZEROFREE_VAR` does.

## Limits

The opening check can reject a scalar longer than 521 bits before the copy. A null `privm` skips the copy. Without blinding, `key->k` is the long-lived scalar, and `priv` is an extra temporary. With blinding, `ecc_put_k` clears `ku` and leaves `priv`. Reading either leftover still takes a separate memory read. This record does not claim that `wc_ecc_check_key` removes the key object's own scalar.
