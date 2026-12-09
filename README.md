# FlyRank Content Refresh Decision-Support Agent

A reproducible Python workflow that helps content and SEO teams decide **which existing pages to inspect first** when search performance is declining.

This project is a **human-in-the-loop decision-support agent**, not an autonomous publishing agent or a chat-based assistant. It prepares page-level features, creates a transparent rule baseline, trains and evaluates classification models, and exports a ranked refresh queue with reason codes and reports. A person must review every recommendation before taking action.

- **Repository:** https://github.com/dev-anshu11/flyrank-ml-internship
- **Live case-study paper:** https://dev-anshu11.github.io/flyrank-ml-internship/
- **Data:** bundled anonymized starter dataset; see [DATA_USE.md](DATA_USE.md).

## 1. What it does and who it is for

**Intended users:** content strategists, SEO analysts, and editorial teams who have more pages to review than they can manually inspect at once.

The workflow:
1. Reads the bundled anonymized page-level dataset.
2. Cleans fields and builds model features and a declining-performance label.
3. Produces a readable rule-based baseline for comparison.
4. Trains Logistic Regression, Decision Tree, and Random Forest using a client-holdout split.
5. Evaluates the models and exports a ranked queue, confidence/action groupings, charts, and a Markdown report.

The output is a prioritised **review queue**. It does not edit, rewrite, publish, or automatically remove content.

## 2. Setup

### Requirements
- Python 3.10 or newer recommended.
- Git.
- A terminal (PowerShell on Windows, Terminal on macOS/Linux).
- Packages listed in [requirements.txt](requirements.txt).

### Clone and install

~~~bash
git clone https://github.com/dev-anshu11/flyrank-ml-internship.git
cd flyrank-ml-internship

python -m venv .venv
~~~

Activate the environment:

**Windows PowerShell**
~~~powershell
.venv\Scripts\Activate.ps1
~~~

**macOS / Linux**
~~~bash
source .venv/bin/activate
~~~

Install dependencies:

~~~bash
python -m pip install --upgrade pip
pip install -r requirements.txt
~~~

The repository is designed to run against the bundled anonymized starter CSV at data/raw/content_refresh_anonymized.csv. No API key or private client export is required for this local sample workflow. If that file is absent, stop and check the repository/data-use instructions; do not substitute private production data.

## 3. Usage

Run the complete workflow from the repository root:

~~~bash
python scripts/run_all.py
~~~

The runner executes these stages in order:

| Stage | Script | Purpose |
|---|---|---|
| 1 | scripts/01_prepare_features.py | Clean data, build features, define the target label |
| 2 | scripts/02_baseline_score.py | Create a transparent rule-based baseline |
| 3 | scripts/03_train_model.py | Train Logistic Regression, Decision Tree, and Random Forest |
| 4 | scripts/04_evaluate_and_export.py | Evaluate models and export queue, charts, and Markdown report |
| 5 | scripts/05_build_pdf_report.py | Build a shareable PDF report |

Useful outputs are written under outputs/, including:
- model_report.md — model comparison and queue summary.
- refresh_queue.csv — generated ranked queue (when the pipeline completes).
- summary.json and model metrics JSON — machine-readable summaries.
- charts/ — evaluation and queue charts.
- flyrank_refresh_model_results.pdf — generated PDF summary.

To inspect the saved example evaluation without rerunning the pipeline, open [outputs/model_report.md](outputs/model_report.md).

## 4. Example use

After the pipeline completes, open outputs/refresh_queue.csv in Excel, a spreadsheet viewer, or Python. Review the highest-ranked rows first, inspect the reason codes and source metrics, and verify each page manually before assigning editorial work.

Example Python inspection:

~~~python
import pandas as pd

queue = pd.read_csv("outputs/refresh_queue.csv")
print(queue.head(10).to_string(index=False))
~~~

The exact columns are defined by the generated queue. Do not assume that a score is a guaranteed probability of traffic loss or a promise of recovery.

## 5. Architecture

~~~text
Anonymized page-level CSV
          |
          v
01_prepare_features.py
(cleaning, features, target label)
          |
          +------------------------------+
          |                              |
          v                              v
02_baseline_score.py             03_train_model.py
(transparent rule)               (client-holdout model training)
          |                              |
          +---------------+--------------+
                          v
               04_evaluate_and_export.py
               (metrics + ranked queue)
                          |
              +-----------+-----------+
              |           |           |
              v           v           v
           CSV queue    Charts     Markdown report
                          |
                          v
                 05_build_pdf_report.py
                          |
                          v
                      PDF report

Human reviewer -> checks context -> decides whether to refresh
~~~

**Design decision:** retain a transparent rule baseline alongside the learned model. This makes it possible to compare a simple, explainable prioritisation rule with model-based ranking rather than treating a model score as unquestionable truth.

## 6. Evaluation results

The checked-in [model report](outputs/model_report.md) records this evaluation on 30,000 rows from the bundled anonymized starter dataset, with a client-holdout split:

| Model | ROC AUC | Average precision | Precision@50 | Recall | F1 |
|---|---:|---:|---:|---:|---:|
| Decision Tree | 0.742 | 0.575 | 0.540 | 0.716 | 0.634 |
| Logistic Regression | 0.700 | 0.522 | 0.400 | 0.567 | 0.566 |
| Random Forest | **0.750** | **0.618** | **0.740** | **0.744** | **0.640** |
| Rule baseline | 0.627 | 0.468 | 0.240 | — | — |

In this saved report, Random Forest was selected by Precision@50. Its recorded Precision@50 is 0.740, compared with 0.240 for the rule baseline. These are results from the repository's model-evaluation workflow; they should not be interpreted as proof of production impact.

**Version 2 evaluation disclosure:** I did not find a separate, clearly labelled v2 agent-evaluation artifact in the repository when preparing this README. The table above is the verified model report currently checked in, not a claim that a distinct v2 agent benchmark was completed. Add a separately reproducible v2 evaluation and its protocol before claiming v2-specific performance.

## 7. Limitations and guardrails

- This is a decision-support pipeline, not an autonomous agent that takes actions on a website.
- The dataset is an anonymized starter sample and may not represent a live client environment.
- Model performance on this sample does not establish future performance, causal impact, or traffic recovery.
- A ranked score is a prioritisation signal, not a guaranteed outcome.
- Model outputs can reflect dataset coverage, label definition, and feature quality.
- The saved report should be regenerated after code, data, or dependency changes; results can differ across environments.
- A human must check page context, search intent, content quality, and business priorities before acting.
- Never add private client names, URLs, queries, credentials, or raw production data to this public repository. Follow [DATA_USE.md](DATA_USE.md).

## 8. Demo

A 3–5 minute narrated live walkthrough should show:
1. The project goal and intended user.
2. The actual command python scripts/run_all.py running in a terminal.
3. The generated queue and evaluation report.
4. The design decision to keep the transparent rule baseline beside the model.
5. The guardrail: the queue is a review aid and does not publish or change pages automatically.

The video link will be added here after it is recorded and uploaded as an **unlisted YouTube video**.

**Demo video:** Not recorded yet.

## 9. Project structure

~~~text
data/           bundled anonymized sample data
scripts/        reproducible pipeline stages
outputs/        saved evaluation/report examples and generated artifacts
work/           assignment notebooks and capstone work
docs/           project and data documentation
skills/         task-specific assistant instructions
README.md       project documentation
DATA_USE.md     data handling rules
requirements.txt Python dependencies
~~~

## 10. Responsible use

Use the queue to help decide **what to inspect first**, not to make editorial decisions automatically. Review the data, validate the page, and document the human decision. For context on the research question and findings, see the [live case-study paper](https://dev-anshu11.github.io/flyrank-ml-internship/).
