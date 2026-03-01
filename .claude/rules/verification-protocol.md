---
paths:
  - "Manuscript/**/*.tex"
  - "Figures/**"
---

# Task Completion Verification Protocol

**At the end of EVERY task, Claude MUST verify the output works correctly.** This is non-negotiable.

## For LaTeX Manuscripts:
1. Compile with xelatex (3 passes) and bibtex
2. Check for compilation errors and warnings
3. Open the PDF to verify:
   - Figures render correctly
   - Equations display properly
   - Cross-references resolve (sections, equations, figures, tables)
   - Citations appear correctly
   - Page breaks are reasonable
4. Check for overfull hbox warnings (> 10pt)
5. Verify bibliography completeness
6. Report verification results

## For LaTeX/Beamer Slides:
1. Compile with xelatex and check for errors
2. Open the PDF to verify figures render (`open` on macOS, `xdg-open` on Linux)
3. Check for overfull hbox warnings

## For TikZ Diagrams in Manuscripts:
1. TikZ diagrams compile to PDF (no SVG conversion needed)
2. Verify diagrams render correctly in final PDF
3. Check label positioning and overlap
4. Verify consistency with text notation

## Common Pitfalls:
- **Missing figure files**: Verify all \includegraphics paths resolve
- **Broken cross-references**: Check all \ref{} and \eqref{} commands
- **Assuming success**: Always verify output files exist AND contain correct content

## Verification Checklist:
```
[ ] LaTeX compilation successful (3 passes + bibtex)
[ ] No critical errors or warnings
[ ] PDF opens and displays correctly
[ ] All figures render (no missing files)
[ ] All equations display properly
[ ] All cross-references resolve
[ ] All citations appear in bibliography
[ ] Overfull hbox < 10pt
[ ] Reported results to user
```
