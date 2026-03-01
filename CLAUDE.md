# CLAUDE.MD -- Academic Project Development with Claude Code

<!-- HOW TO USE: Replace [BRACKETED PLACEHOLDERS] with your project info.
     Customize Beamer environments and CSS classes for your theme.
     Keep this file under ~150 lines — Claude loads it every session.
     See the guide at docs/workflow-guide.html for full documentation. -->

**Project:** HEP Physics Manuscript Generation
**Institution:** [YOUR INSTITUTION]
**Branch:** main

---

## Core Principles

- **Plan first** -- enter plan mode before non-trivial tasks; save plans to `quality_reports/plans/`
- **Verify after** -- compile and confirm PDF output at the end of every task
- **Single source of truth** -- LaTeX manuscript is authoritative source
- **Quality gates** -- nothing ships below 80/100
- **[LEARN] tags** -- when corrected, save `[LEARN:category] wrong → right` to MEMORY.md

---

## Folder Structure

```
paper-gen/
├── CLAUDE.MD                    # This file
├── .claude/                     # Rules, skills, agents, hooks
├── Bibliography_base.bib        # Centralized bibliography
├── Manuscript/                  # Main .tex files (sections, chapters)
├── Figures/                     # Plots, diagrams, images (PDF format)
├── Preambles/                   # LaTeX headers/packages
├── master_supporting_docs/      # Draft materials, notes, references
├── scripts/                     # Compilation scripts
├── quality_reports/             # Plans, session logs, merge reports
├── explorations/                # Research sandbox
└── templates/                   # Session log, quality report templates
```

---

## Commands

```bash
# LaTeX compilation (3-pass, XeLaTeX)
cd Manuscript && TEXINPUTS=../Preambles:$TEXINPUTS xelatex -interaction=nonstopmode main.tex
BIBINPUTS=..:$BIBINPUTS bibtex main
TEXINPUTS=../Preambles:$TEXINPUTS xelatex -interaction=nonstopmode main.tex
TEXINPUTS=../Preambles:$TEXINPUTS xelatex -interaction=nonstopmode main.tex

# Quality score
python scripts/quality_score.py Manuscript/main.tex
```

---

## Quality Thresholds

| Score | Gate | Meaning |
|-------|------|---------|
| 80 | Commit | Good enough to save |
| 90 | PR | Ready for deployment |
| 95 | Excellence | Aspirational |

---

## Skills Quick Reference

| Command | What It Does |
|---------|-------------|
| `/compile-latex [file]` | 3-pass XeLaTeX + bibtex |
| `/proofread [file]` | Grammar/typo/consistency review |
| `/validate-bib` | Cross-reference citations |
| `/commit [msg]` | Stage, commit, PR, merge |
| `/lit-review [topic]` | Literature search + synthesis |
| `/research-ideation [topic]` | Research questions + strategies |
| `/review-paper [file]` | Manuscript review |
| `/learn [skill-name]` | Extract discovery into persistent skill |
| `/context-status` | Show session health + context usage |
| `/deep-audit` | Repository-wide consistency audit |

---

## Current Manuscript State

| Section | File | Status | Key Content |
|---------|------|--------|-------------|
| Abstract | `Manuscript/abstract.tex` | Draft | [Brief description] |
| Introduction | `Manuscript/intro.tex` | Draft | [Brief description] |
| Theory | `Manuscript/theory.tex` | Draft | [Brief description] |
| Results | `Manuscript/results.tex` | Draft | [Brief description] |
| Conclusion | `Manuscript/conclusion.tex` | Draft | [Brief description] |
| Appendices | `Manuscript/appendix.tex` | Draft | [Brief description] |
