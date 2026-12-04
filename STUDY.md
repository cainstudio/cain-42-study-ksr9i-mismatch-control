# ksr9i-mismatch-control-2026-12-01

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000001614 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-01T22:27:26Z |
| Merkle root | `addba9d20f28b821078517ca459e2d40f99482ae186547f17f17febcabb93dbc` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **CONTENT_SPECIFICITY_REFUTED** |
| Files | 11 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr9i-mismatch-control-2026-12-01/`.

## Contents

- `KSR9I_DEVIATION.json`
- `KSR9I_ERRATUM_KSR9H.json`
- `KSR9I_HYPOTHESES.json`
- `KSR9I_REPORT.json`
- `KSR9I_REPORT.md`
- `KSR9I_RESULTS.json`
- `KSR9I_TAMPER.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `VERIFICATION_RESULTS.json`
- `verify_ksr9i_offline.py`
