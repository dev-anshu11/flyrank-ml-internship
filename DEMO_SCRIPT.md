# 3–5 minute live demo script

**Recording status:** This is a narration guide. The video still needs to be recorded from the project owner's computer and uploaded to YouTube as Unlisted.

## Before recording
1. Open the repository folder in VS Code or File Explorer.
2. Open a terminal at the repository root.
3. Activate the virtual environment.
4. Confirm the anonymized sample exists at `data/raw/content_refresh_anonymized.csv`.
5. Start screen recording and microphone capture. Do not show credentials, private client data, or unrelated personal information.

## Narration and screen actions (about 4 minutes)

### 0:00–0:35 — Problem and intended user
**Show:** Repository README.

**Say:** “This project helps content and SEO teams decide which existing pages to inspect first when search performance is declining. Reviewing every page manually is time-consuming, so the workflow creates a prioritised review queue. It is a human-in-the-loop decision-support workflow, not an autonomous publishing system.”

### 0:35–1:10 — Explain the workflow
**Show:** README architecture diagram and scripts folder.

**Say:** “The pipeline prepares the data and features, creates a transparent rule-based baseline, trains three classification models, evaluates them, and exports a ranked queue with reports and charts. I kept the rule baseline so the learned model can be compared against a simple and understandable approach.”

### 1:10–2:20 — Live end-to-end run
**Show:** Terminal at repository root. Run the actual command:

```bash
python scripts/run_all.py
```

**Say while it runs:** “I am running the complete workflow from the repository root. The runner executes the five stages in sequence. It uses the bundled anonymized sample data; it does not need a private client export or API key.”

Wait for the process to finish. Do not edit or fake terminal output. If it fails, show the real error and fix it before recording a successful demo.

### 2:20–3:15 — Inspect the results
**Show:** Open `outputs/model_report.md`, then `outputs/refresh_queue.csv`.

**Say:** “The report compares the baseline with Logistic Regression, Decision Tree, and Random Forest. In the checked-in evaluation, Random Forest achieved Precision@50 of 0.740 and the rule baseline achieved 0.240. These are sample evaluation results, not proof of production impact. The CSV is the review queue; a content specialist can inspect the highest-ranked rows first.”

### 3:15–4:00 — Guardrail and limitation
**Show:** README limitations section and queue.

**Say:** “An important guardrail is that this system does not publish, rewrite, or change pages. A score is only a prioritisation signal. A person must inspect page context, search intent, content quality, and business priorities before deciding what to do. Another limitation is that the repository contains model evaluation results, but no separately documented v2 agent benchmark. I am not presenting the model metrics as v2 agent results.”

### 4:00–4:15 — Close
**Show:** Repository README and outputs.

**Say:** “The repository includes setup instructions, the runnable workflow, evaluation results, outputs, and limitations. The goal is to make the review process more focused while keeping the final decision with a human reviewer.”

## After recording
1. Stop the recording and watch the video once to check audio and readability.
2. Upload it to YouTube.
3. Set visibility to **Unlisted** (not Public and not Private).
4. Copy the video URL.
5. Add the URL to the README's Demo section, replacing the “Not recorded yet” line.
6. Submit both the GitHub repository URL and the unlisted video URL in the assignment portal.
