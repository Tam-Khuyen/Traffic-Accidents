# LLM Usage Log

## 2026-11-06 - Codex

- **Request:** Review and complete `01_collection_exploration.ipynb` against the final-project requirements, including data provenance and licensing, numerical and categorical exploration, missing/placeholder analysis, relationships, visualizations, preprocessing checks, and a complete review draft of the exploration summary.
- **How the response was used:** Codex added executable exploration cells, labelled plots, reproducibility assertions, a cautious source-and-license statement, and an explicitly marked LLM-assisted review draft. The team member must rerun the notebook, verify every output and source claim, revise the interpretation to reflect their own understanding, and be able to explain every line before submission.
- **Student changes/review:** To be completed by the student after reviewing the executed notebook.

## 2026-11-20 - Codex

- **Request:** Finish notebook 01 after the review and verify that it runs from a fresh repository copy.
- **Assistance used:** Codex implemented raw-data extraction and the validated CSV export, added checks for how placeholders vary by injury status and how lighting varies by time period, clarified dataset provenance and licensing, and drafted the updated exploratory findings and explanatory Markdown.
- **Student review:** Pending. The findings and code above include AI contributions.

## 2026-11-20 - Codex (Q1 and Q2)

- **Request:** Complete the Q1 and Q2 analysis of the shared Chicago crash snapshot.
- **Assistance used:** Codex extended the analysis notebook, checked the DST rule against NIST, implemented the added comparisons and robustness checks, verified the executed results, and drafted the interpretation for review.
- **Student review:** Pending. The Q1 and Q2 analysis and interpretation include AI contributions.

## 2026-11-20 - Codex (Q3-Q6)

- **Request:** Prepare the Q3-Q6 notebook drafts from the team's question assignments and verify them against the processed crash snapshot.
- **Assistance used:** Codex obtained the NOAA station subset, wrote and executed the Q3-Q6 analysis code, generated plots, and drafted results and limitations. The Q4 draft used time-only inputs and a chronological holdout.
- **Student review:** Pending. This draft records AI contributions and does not claim that the question owners authored or reviewed them.

## 2026-11-20 - Codex (README and presentation)

- **Request:** Complete the project README and prepare the fifteen-minute presentation PDF.
- **Assistance used:** Codex documented the notebook workflow, checked public references, and summarized the saved Q1-Q6 results in the README and slide deck. The slide charts use values from notebook outputs.
- **Student review:** Pending. Presenters should check the figures and explain their own analysis in their own words.

## 2026-12-03 - Codex (Q1-Q2 simplification)

- **Request:** Review and shorten `02_analysis_q1_q2.ipynb` for easier individual Q&A while retaining the project requirements.
- **Assistance used:** Codex condensed repeated Markdown and tables, retained two plots per question, Wilson confidence intervals, the Q1 alternative-start-date check, and the Q2 calendar join, difference interval and alternative-hours check. Removed the Q1 YoY/monthly injury plots, pairwise z-tests/Holm, raw-duplicate and separate-COVID-year checks, and the Q2 Wilcoxon/z-tests. The original notebook was backed up outside the repository before editing.
- **Student review:** Pending. The owner should review the shorter code and interpretation and explain the retained calculations and assumptions in their own words.

## 2026-12-06 - Codex (replace Q2)

- **Request:** Replace the autumn clock-change Q2 with a shorter weekday/weekend injury-share comparison, including within-time-band comparisons and confidence intervals.
- **Assistance used:** Codex replaced Q2, retained the Q1 analysis sources, documented the existing derived variables, added two labelled plots and Newcombe intervals for overall and within-band differences, executed the notebook, and drafted the new results and limitations. Updated the README question and findings; the slide deck and earlier study PDFs still describe the previous Q2. The pre-change notebook was backed up outside the repository.
- **Student review:** Pending. The owner should verify the outputs and be able to explain the denominators, time-band comparisons, confidence intervals and limitations in their own words.

## 2026-12-06 - Codex (Q1-Q2 slide update)

- **Request:** Update only the Q1-Q2 content in the existing English `slides.pdf`, preserving the other members' sections.
- **Assistance used:** Verified the Q1 slide against the notebook; replaced the old Q2 DST slide with weekday/weekend injury shares and within-hour differences. Updated only the related summary sentence and removed the obsolete NIST source. The original deck was backed up outside the repository.
- **Student review:** Pending. Hưng should review the Q2 comparisons, denominators and confidence intervals before presenting.
