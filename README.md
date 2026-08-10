# Vahan — Lead-Source Cohort Performance

Product Analytics Internship case study: which lead-source cohorts convert best to First Trip (FT), an aggregation query over the raw lead data, and a logistic regression model of what drives conversion.

**Submitted by:** Erajamurugan

## Contents

| File | What it is |
|---|---|
| `Vahan_Case_Study_Erajamurugan.pdf` | Full write-up — methodology, findings, and recommendations for all three questions |
| `Vahan_Case_Study_Erajamurugan.ipynb` | Analysis notebook, already executed — tables, confusion matrix, and charts render inline |
| `vahan_analysis.py` | Same analysis as a plain script |
| `Vahan_Case_Study_Supporting_Data.xlsx` | Aggregated Q2 output table |

## Summary

- **Top cohorts:** Single Referral > 7 days (0.93% lead→FT), Khanna – 2W 26th Jul (0.91%), PreOb-Ob Fees Paid Set 1 (0.47%) — with a caveat that the top two are different in kind (re-engagement vs. fresh acquisition), and sample sizes are thin enough to treat this as directional.
- **Aggregation:** grouped at `lead_source × upload_date`, the grain a daily ops view would actually need.
- **Model:** logistic regression on attempted leads only (FT never happens without an attempt), class-balanced for the ~0.45% positive rate. Confusion matrix, AUC (0.66), and odds ratios are in the notebook and PDF. Biggest single finding: the CRM's "Interested" tag is *negatively* associated with actual conversion — a data-quality issue worth flagging independent of the model.

Full reasoning and caveats are in the PDF.
