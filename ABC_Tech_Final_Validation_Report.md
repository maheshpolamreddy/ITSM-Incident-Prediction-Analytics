# ABC Tech Final Validation Report — PRCL-0012 FINAL

## Execution
Notebook `PRCL_0012_ABC_Tech_ITSM_Final_Submission_FINAL.ipynb` executed with embedded outputs.
Fingerprint sha256=`6185ec13fdb0f6e4873cc94e18b3db854b685cb18cff85990ba8bc6a36b3e692`; n=46606.

## Validation design
- Exclusive chronological train/valid/test (no shared Open_Time across partitions).
- Obj1 expanding-window hyperparameter search on development data; threshold on validation only.
- Obj3/Obj4 expanding-window results after selection are **stability diagnostics**, not nested CV.
- Obj4 applies 30-day **horizon purging** so training label windows end before validation.
- Holdout inspected previously is disclosed; not used for selection.

## Objective results (executed; authoritative)
| Objective | Key metric | Value |
|---|---|---|
| Obj1 | model / thr / test AP / ROC / F2 | xgboost / 0.009316 / 0.026792 / 0.566317 / 0.118679 |
| Obj2 | next-month / 13w sum / calendar-quarter | 7326.333333333333 / 19620.25 / None (UNSUPPORTED) |
| Obj3 | primary / E / full macro-F1 | 0.234026 / 0.230840 / 0.635080 |
| Obj4 | selected / valid AP / test AP | decision_tree / 0.4135363306485144 / 0.24993758795879606 |
| Matrix | agreement | 45226/45226 |

## Quality posture
Substantive checks cover experiment completion, baseline comparison, genuine tuning artefacts, exclusive temporal splits, horizon purge, feature availability, metric consistency, forecast horizon validity, residual separation by spec, reproducibility packaging, and confidentiality scanning.
Technical correctness is distinguished from predictive usefulness.

## Limitations
- Unconfirmed WBS/CI_Subcat timing at open.
- No department labels for routing.
- No confirmed RFC/failure/misconfiguration labels for Obj4.
- 13-week totals are not calendar quarters; annual scenarios are unvalidated.
- Do not invent savings or operational gains beyond the measured metrics.
