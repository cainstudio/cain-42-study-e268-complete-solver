# e268-complete-solver-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000224 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T13:33:02Z |
| Merkle root | `44471afa788171b02705d68e475ee95bcc408dd6f9d829f613817b546ebb185b` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NOT_SUPPORTED** |
| Files | 16 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e268-complete-solver-2026-11-25/`.

## Contents

- `E268_FINAL_REPORT.md`
- `E268_LIMITATIONS.md`
- `E268_MANIFEST.json`
- `E268_NEXT_PLAN.md`
- `E268_PREREGISTRATION.json`
- `E268_PREREGISTRATION_FREEZE.json`
- `E268_RESULTS.json`
- `E268_REVIEWER_INVITATION.md`
- `E268_REVIEWER_REGISTRY.json`
- `E268_ROWS.json`
- `E268_RUN_REPORT.json`
- `E268_SALT_REVEALED.json`
- `E268_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `verify_e268_offline.py`
