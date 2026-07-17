# LLM Clinical-Extraction Validation

Published site for a behavioral validation of an LLM summarizer against a human
annotator on **14 structured clinical findings** across **200 de-identified**
breast imaging/pathology cases, scored element-by-element against the source.

**Live:** https://robertjam954.github.io/llm-validation-results/

Three cross-linked pages:

| Page | What it is |
|------|-----------|
| [`index.html`](index.html) | Interactive results dashboard — Human vs AI accuracy, dumbbell/forest views, per-element paired-outcome drill-downs, missingness. |
| [`methods.html`](methods.html) | Reproducibility walk-through — the 7-stage pipeline, four defects caught while running it, and the statistics behind every number. |
| [`guidelines.html`](guidelines.html) | The publication figure standard every figure here was built to. |

## Scope & data

- Aggregate, **de-identified** results only. No patient-level data lives here.
- Statistics: per-element accuracy over source-present cases, Agresti–Coull 95%
  CIs, paired McNemar's test, and an MCAR/MAR/MNAR missingness audit.
- The analysis code lives in the private research repo `llm_summarizer_validation`.

## Custom domain

To serve from your own domain: add a `CNAME` file with the domain, point a DNS
`CNAME` at `robertjam954.github.io`, and set the custom domain under
Settings → Pages.
