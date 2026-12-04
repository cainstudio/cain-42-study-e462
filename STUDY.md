# e462-alpha-ledger-2026-11-28

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** A colony may test many ideas; only a calibrated ledger may promote one.

| | |
|---|---|
| OMEGA seal | OMEGA-000000781 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-28T14:55:23Z |
| Merkle root | `a84582dc110b641fa1e845ad048f2cd5b5f7416fae5b2c93404b805ac9d19908` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **GOVERNED_ALPHA_LEDGER_SUPPORTED** |
| Files | 19 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e462-alpha-ledger-2026-11-28/`.

## Contents

- `ABP_ACCEPTANCE_REGISTRY.json`
- `ABP_DEVIATIONS.json`
- `ABP_EXTERNAL_REVIEW_STATUS.json`
- `ABP_FINAL_REPORT.md`
- `ABP_LIMITATIONS.md`
- `ABP_MANIFEST.json`
- `ABP_NEXT_PLAN.md`
- `ABP_OMEGA_SEAL.json`
- `ABP_PREREGISTRATION.json`
- `ABP_PREREGISTRATION_FREEZE.json`
- `ABP_PUBKEY.pem`
- `ABP_PUBLIC_SUMMARY.md`
- `ABP_RUN_REPORT.json`
- `ABP_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_abp_offline.py`
