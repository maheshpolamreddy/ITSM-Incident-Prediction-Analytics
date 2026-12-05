# Candidate Project Analysis — PRCL-0012 ABC Tech ITSM (FINAL)

Portal-ready summary using **executed** FINAL notebook results only (`authoritative_metrics_final.json`).

## Dataset and EDA highlights
- n=46606 rows, 25 columns; unique Incident_ID=46606.
- Open_Time 2012-02-05 13:32:00 → 2014-03-31 17:24:00; sha256=`6185ec13fdb0f6e4873cc94e18b3db854b685cb18cff85990ba8bc6a36b3e692`.
- Handle_Time_hrs: European/scaled parsing recovers nearly all values (naive `to_numeric` recovers only a tiny fraction); calendar elapsed time is reported separately and not substituted silently.
- Missingness, category/subcategory concentration, priority patterns, reassignment/reopen behaviour, asset recurrence and temporal (weekly/monthly/quarterly) trends are embedded in the notebook with numerical tables.

## Validation methodology
- Exclusive chronological train/valid/test (no shared Open_Time across partitions). Prior holdout inspection is disclosed; holdout is **not** used for model or hyperparameter selection.
- Obj1: randomized expanding-window search on development data (mean/std AP); operating threshold from validation probabilities including thresholds &lt;0.05.
- Obj3/Obj4 expanding-window scores after selection are **selected-configuration stability diagnostics**, not independent nested cross-validation.
- Obj4 future-event folds apply **30-day horizon purging** so training label observation windows end before validation starts.

## Objective 1 — high-priority prediction
- Selected operational model: **xgboost** on PRIMARY_confirmed_calendar.
- Threshold (validation-only): **0.009316**.
- Test AP=0.026792; ROC-AUC=0.566317; F2=0.118679 (n=6783).
- Families compared: Dummy, Logistic Regression, Decision Tree, Random Forest, HistGradientBoosting, XGBoost (when available).
- **Business recommendation:** do not deploy as early-warning; calendar-only signal is weak. Confirm WBS/CI_Subcat timing before any operational use of richer features.
- Conditional research ablations remain non-operational until field timing is confirmed.

## Objective 2 — forecasting (computed estimates)
- Monthly h=1 selected=ma3 status=OK; **next-month forecast=7326.333333333333**.
- Weekly h=4 selected=naive; weekly h=13 selected=ma4.
- **Next-13-week (W-MON) sum=19620.25** — explicitly **not** a calendar-quarter forecast.
- Calendar-quarter status=UNSUPPORTED; estimate=None (only if monthly h=3 supported; otherwise unsupported — 13-week sum is not substituted).
- Annual scenarios={'status': 'UNVALIDATED_PLANNING_AID', 'scenario_12x_next_month': 87916.0, 'scenario_4x_calendar_quarter_estimate': None, 'note_13w_not_used_as_quarter': 19620.25, 'disclaimer': 'Not a validated annual forecast; dense history too short for annual backtesting. 13-week totals are not calendar quarters.'} — unvalidated planning aids only.
- Category-level forecasts (when present) inherit the aggregate h=1 model and shared monthly origin; they are **not** independently validated. No arbitrary fallback model is used when selection is unsupported.
- Residuals are summarised separately by frequency, horizon and selected model.

## Objective 3 — tagging
- Selected PRIMARY model=decision_tree; params={'min_samples_leaf': 100, 'max_depth': 14}.
- Test macro-F1 primary=0.234026; research E=0.230840; full research=0.635080.
- Stability diagnostic mean/std macro-F1=0.20131906473476083 / 0.026037228004276314.
- Department routing: **not supported by data**.
- Keep Impact×Urgency matrix as compliance baseline; use ML assistively with abstention.

## Objective 4 — asset/RFC risk (diagnostic)
- Validation-selected model=**decision_tree**; valid AP=0.4135363306485144; test AP of that model=0.24993758795879606 (not max-test).
- Stability diagnostic (horizon-purged) mean/std AP=0.18426699010386033 / None.
- Baselines distinguished: constant prevalence vs asset historical HP rate vs past-volume risk.
- Anomaly flag rate (contam=0.02)=0.25272727272727274 — unusual activity only, not confirmed failures.
- **Do not claim** confirmed RFC/failure/misconfiguration prediction without required labels.

## Priority matrix
Agreement 45226/45226.

## Limitations (honest)
- Early-warning Obj1 unsuitable for deployment on calendar-only features.
- Short dense history limits forecast reliability; annual forecasts are unvalidated.
- No department labels; no confirmed failure labels.
- Do not invent financial savings or operational gains beyond measured metrics.
