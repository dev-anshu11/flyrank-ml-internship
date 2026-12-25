# Capstone Research Report — Refresh / Content Opportunity Scoring

- **Research question:** Can safe content and search-performance signals help identify pages for a human-led content-refresh review?
- **Lane:** Lane 2 — Refresh / Content Opportunity Scoring
- **Repository:** https://github.com/dev-anshu11/flyrank-ml-internship
- **Paper:** https://dev-anshu11.github.io/flyrank-ml-internship/

## Abstract

Content teams need a repeatable way to decide which pages deserve editorial review when their page inventory is larger than their review capacity. This study uses the anonymized FlyRank ML Internship content-refresh starter dataset, containing 30,000 page-level records across 32 pseudonymized clients, and compares a transparent traffic-based queue with three machine-learning rankings. The declining label is based on a greater-than-20% decrease in impressions between the previous and latest 30-day windows, and models are evaluated with five-fold client-grouped predictions to reduce client overlap between training and evaluation. The Week-4 rule has an AUC of 0.45 and a 46% decline share in its top 50, while the small Gradient Boosting model reaches a grouped AUC of 0.589 and a 52% decline share in its top 50; uncertainty intervals overlap and the evidence is modest. The resulting output is a ranked, reason-coded human-review playbook, not an automated publishing decision or a claim that refreshing content causes traffic recovery.

## 1. Problem framing

The decision is: **which existing pages should a content team inspect first when editorial review time is limited?** The unit of analysis is one anonymized page record. The workflow creates an eligibility-based queue and ranks candidate pages for a human reviewer. A reviewer checks page context, search intent, accuracy, and the observed traffic trend before deciding whether to protect, improve, monitor, or otherwise investigate a page.

A false positive can waste editorial time; an incorrect edit to a high-traffic page can also put valuable traffic at risk. The workflow therefore supports triage only. It does not publish, rewrite, delete, merge, or redirect pages automatically.

## 2. Data and public-safety rules

The analysis uses the anonymized content_refresh_anonymized.csv starter release supplied for the FlyRank ML Internship. It contains 30,000 rows, 44 original columns, and 32 pseudonymized clients, with one row per content page. The analysis uses this page-level CSV rather than querying warehouse tables directly.

The available comparison windows are the previous 30 days and the latest 30 days, alongside 90-day aggregate fields and static or snapshot-level page attributes. The export has no calendar date column, so it is treated as a single snapshot rather than a longitudinal time series.

The public analysis does not expose client names, domains, page URLs, titles, private queries, credentials, raw exports, or row-level page records. Pseudonymous IDs are used only for grouping and validation, never as model features.

## 3. Methodology

### Target

A page is labelled declining when trend_direction == "down", corresponding to a drop of more than 20% in impressions from the previous 30-day window to the latest 30-day window. The label and any fields derived from the later outcome window are used for evaluation only, never as model inputs.

### Eligibility and transparent baseline

The Week-4 review queue includes pages with at least 91 days since last update and at least 100 impressions in the previous 30-day window. Eligible pages are ordered by previous-period impressions:

**score = impressions_prev_30d × 1(days_since_last_update ≥ 91) × 1(impressions_prev_30d ≥ 100)**

This rule prioritises traffic at stake. It is intentionally simple and interpretable.

### Model features

The modelling workflow uses 11 inputs: previous-30-day impressions, clicks and sessions; days since last update; content age; search volume; competition; cost per click; word count; content type; and main intent.

The analysis excludes trend_direction, trend_pct, later-window metrics such as *_last_30d, 90-day aggregate fields that overlap the label period, and fields such as CTR, average position, and derived tiers where the measurement window is not safely established. Pseudonymous IDs are grouping keys only.

### Models and validation

The model comparison includes Logistic Regression, Random Forest, and a small Gradient Boosting model. Predictions are generated out-of-fold using five folds grouped by client. A client appears in only one test fold, preventing the model from seeing that client's pages during training for its test predictions. This is more cautious than a random page split, where the same client can appear in both training and test data.

A true future-time validation split is not possible because this release is a single snapshot with two comparison windows and no independent later holdout period. The Week-4 rule was designed and assessed on the same dataset, and the best model was selected using the same out-of-fold results reported here; both facts limit how strongly the comparison can be interpreted.

## 4. Results

The dataset contains 16,262 declining pages (54.21%) and 13,738 non-declining pages (45.79%). The eligibility rule produces 7,025 pages across 21 pseudonymized clients. The declining share within this eligible queue is 62.9%, which is the appropriate reference rate for top-of-queue comparisons.

| Ranking | ROC AUC | Declined in top 50 | Impressions lost in top 50 |
|---|---:|---:|---:|
| Random eligible page (expected) | 0.500 | 62.9% | 34,929 |
| Week-4 traffic rule | 0.450 | 46.0% | 820,422 |
| Logistic Regression by decline probability | 0.493 | 86.0% | 69,345 |
| Random Forest by decline probability | 0.575 | 46.0% | 4,710 |
| Gradient Boosting by decline probability | 0.589 | 52.0% | -1,498 |
| Gradient Boosting × previous impressions | 0.589 | 52.0% | 930,062 |

The rule is useful for ordering pages by traffic at stake, but it performs worse than chance on decline odds (AUC 0.45). Gradient Boosting provides a modest grouped AUC of 0.589 and beats the rule's AUC in four of five folds. At the top 50, the model's 52% decline share is only modestly above the rule's 46%; the 95% intervals overlap. Ranking by predicted decline probability alone does not retain much traffic stake. Multiplying the model score by previous impressions retains more stake, but does not establish reliable predictive lift.

The Week-6 audit showed why split design matters: a random page split produced AUC around 0.70, while client-grouped validation produced AUC around 0.589. The same audit found that including later-window or label-derived fields artificially inflated results, so those fields remain excluded.

## 5. Limitations and honest framing

- **Single snapshot:** there is no independent future period for a true time-based holdout.
- **Client concentration:** four clients account for about 94% of the eligible queue, so the results are heavily influenced by a small number of clients.
- **Weak freshness variation:** about 98% of stale eligible pages have an update age near 104 days, limiting the usefulness of update age as a ranking signal.
- **Selection and optimism:** the rule was designed and graded on the same data, and the best model was selected using the same out-of-fold predictions used for its reported score.
- **No causal evidence:** the observed label is not an outcome of a controlled content refresh. The analysis does not show that editing a page will recover traffic.
- **No human adjudication:** the ranked output has not been validated by editors against full page context.

Results should be described as observed, measured, directional, and decision-support evidence. They do not prove how Google's algorithm works and do not guarantee performance on new clients or future periods.

## 6. Ranked recommendations and action playbook

The action playbook groups all 30,000 pages into four archetypes. The counts below describe the full dataset; A1 and A2 together form the 7,025-page eligible review queue.

| Operational priority | Archetype | Pages | Recommended action |
|---:|---|---:|---|
| 1 | A1 — stale, high traffic | 1,757 | Review first; check intent, accuracy, rankings, and traffic changes. Require a second reviewer before major edits. |
| 2 | A2 — stale, mid traffic | 5,268 | Review in batches after A1; confirm that a refresh is still relevant to the page's purpose. |
| 3 | A3 — stale, low traffic | 2,320 | Do not place in the current queue; monitor and revisit periodically because the available traffic signal is limited. |
| 4 | A4 — recently updated | 20,655 | Hold from the stale-page queue and re-check after the 91-day threshold. |

Use the transparent traffic rule as the main operational queue and the model as a second opinion, not as an automatic replacement. Every action requires human review. Do not automate publishing, deleting, merging, or redirecting based on a score alone.

## 7. Reproducibility

The repository contains the weekly notebooks, capstone notebook, data-use rules, scripts, and supporting outputs.

Key notebooks:
- work/notebooks/w01_research_question.ipynb
- work/notebooks/w02_ml_task_framing.ipynb
- work/notebooks/w03_data_contract.ipynb
- work/notebooks/w03_feature_leakage_check.ipynb
- work/notebooks/w04_baseline_score.ipynb
- work/notebooks/w04_signal_audit.ipynb
- work/notebooks/w05_model.ipynb
- work/notebooks/w06_validation_audit.ipynb
- work/notebooks/w07_action_playbook.ipynb
- work/notebooks/capstone.ipynb

The model comparison and grouped validation are documented in W05 and W06. The ranked archetype playbook and its committed metrics are documented in W07 and work/outputs/w07_playbook_metrics.json. Open the notebooks in Google Colab and run the cells in order using the approved anonymized starter dataset. See README.md, DATA_USE.md, and requirements.txt for setup and data-use requirements.

Repository: https://github.com/dev-anshu11/flyrank-ml-internship

## 8. Acknowledgments and data credit

Built on the [FlyRank ML Internship dataset](https://flyrank.ai). The anonymized starter data is used for educational analysis and decision-support research. No client-identifying information is included in this public report.
