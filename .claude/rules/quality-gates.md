---
paths:
  - "Manuscript/**/*.tex"
---

# Quality Gates & Scoring Rubrics

## Thresholds

- **80/100 = Commit** -- good enough to save
- **90/100 = PR** -- ready for deployment
- **95/100 = Excellence** -- aspirational

## LaTeX Manuscripts (.tex)

| Severity | Issue | Deduction |
|----------|-------|-----------|
| Critical | Compilation failure | -100 |
| Critical | Broken citation | -15 |
| Critical | Undefined equation reference | -15 |
| Critical | Missing figure file | -10 |
| Critical | Inconsistent notation (e.g., \mu vs \mu_i) | -10 |
| Major | Figure without caption | -5 |
| Major | Table without caption | -5 |
| Major | Overfull hbox > 10pt | -5 |
| Major | Abstract > 250 words (PRL limit) | -3 |
| Minor | Spacing inconsistency | -1 |
| Minor | Long lines (>100 chars) | -1 (EXCEPT equations) |

## Beamer Slides (.tex)

| Severity | Issue | Deduction |
|----------|-------|-----------|
| Critical | XeLaTeX compilation failure | -100 |
| Critical | Undefined citation | -15 |
| Critical | Overfull hbox > 10pt | -10 |

## Enforcement

- **Score < 80:** Block commit. List blocking issues.
- **Score < 90:** Allow commit, warn. List recommendations.
- User can override with justification.

## Quality Reports

Generated **only at merge time**. Use `templates/quality-report.md` for format.
Save to `quality_reports/merges/YYYY-MM-DD_[branch-name].md`.

## Tolerance Thresholds (HEP Physics)

| Quantity | Tolerance | Rationale |
|----------|-----------|-----------|
| Cross sections | 1% | Experimental precision |
| Coupling constants | 1e-4 | Theoretical precision |
| Mass parameters | 0.1 GeV | Typical uncertainty |
| Branching ratios | 1e-3 | Measurement precision |
