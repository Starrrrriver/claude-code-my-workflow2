# My Claude Code Setup

> **Work in progress.** This is an adaptation of the academic workflow for HEP physics manuscript generation. Originally designed for econometrics lecture slides, this workflow has been customized for writing and revising physics papers.

**Live site:** [psantanna.com/claude-code-my-workflow](https://psantanna.com/claude-code-my-workflow/)
**Last Updated:** 2026-03-01

A ready-to-fork foundation for AI-assisted academic work. You describe what you want — a research paper, literature review, data analysis — and Claude plans the approach, runs specialized agents, fixes issues, verifies quality, and presents results. Like a contractor who handles the entire job. Adapted from a production PhD course workflow and customized for HEP physics manuscript writing.

---

## Quick Start (5 minutes)

### 1. Fork & Clone

```bash
# Fork this repo on GitHub (click "Fork" on the repo page), then:
git clone https://github.com/YOUR_USERNAME/claude-code-my-workflow.git my-project
cd my-project
```

Replace `YOUR_USERNAME` with your GitHub username.

### 2. Start Claude Code and Paste This Prompt

```bash
claude
```

**Using VS Code?** Open the Claude Code panel instead. Everything works the same — see the [full guide](https://psantanna.com/claude-code-my-workflow/workflow-guide.html#sec-setup) for details.

Then paste the [starter prompt](https://psantanna.com/claude-code-my-workflow/workflow-guide.html#sec-first-session) from the guide, filling in your project details:

> I am starting to work on **[PROJECT NAME]** in this repo. **[Describe your project in 2–3 sentences.]** I've set up the Claude Code academic workflow for HEP physics manuscript generation. Please read the configuration files and adapt them for my project. Enter plan mode and start.

The [full guide](https://psantanna.com/claude-code-my-workflow/workflow-guide.html#sec-first-session) has the complete starter prompt with all the details.

**What this does:** Claude reads all the configuration files, fills in your project name, institution, and preferences, then enters contractor mode — planning, implementing, reviewing, and verifying autonomously. You approve the plan and Claude handles the rest.

---

## How It Works

### Contractor Mode

You describe a task. For complex or ambiguous requests, Claude first creates a requirements specification with MUST/SHOULD/MAY priorities and clarity status (CLEAR/ASSUMED/BLOCKED). You approve the spec, then Claude plans the approach, implements it, runs specialized review agents, fixes issues, re-verifies, and scores against quality gates — all autonomously. You see a summary when the work meets quality standards. Say "just do it" and it auto-commits too.

### Specialized Agents

Instead of one general-purpose reviewer, focused agents each check one dimension:

- **proofreader** — grammar/typos
- **domain-reviewer** — HEP physics correctness (theoretical soundness, derivations, phenomenology)
- **verifier** — compilation and output verification

Each is better at its narrow task than a generalist would be. The same pattern extends to any academic artifact — manuscripts, proposals, reviews.

### Adversarial QA

Two agents work in opposition: the **critic** identifies issues in the manuscript, and the **fixer** implements exactly what the critic found. They loop until the critic says "APPROVED" (or 5 rounds max). This catches errors that single-pass review misses.

### Quality Gates

Every file gets a score (0–100). Scores below threshold block the action:
- **80** — commit threshold
- **90** — PR threshold
- **95** — excellence (aspirational)

### Context Survival

Plans, specifications, and session logs survive auto-compression and session boundaries. The PreCompact hook saves a context snapshot before Claude's auto-compression triggers, ensuring critical decisions are never lost. MEMORY.md accumulates learning across sessions, so patterns discovered in one session inform future work.

---

## The Guide

For a comprehensive walkthrough, read the **[full guide](https://psantanna.com/claude-code-my-workflow/workflow-guide.html)** (or see the [source](guide/workflow-guide.qmd)).

It covers:
1. **Why This Workflow Exists** — the problem and the vision
2. **Getting Started** — fork, paste one prompt, and Claude sets up the rest
3. **The System in Action** — specialized agents, adversarial QA, quality scoring
4. **The Building Blocks** — CLAUDE.md, rules, skills, agents, hooks, memory
5. **Workflow Patterns** — slides, research, reproducibility, presentation rhetoric, and more
6. **The Ecosystem** — extensions by clo-author, claudeblattman, MixtapeTools, and others
7. **Customizing for Your Domain** — creating your own reviewers and knowledge bases

---

## Use Cases

| Academic Task | How This Workflow Helps |
|---------------|----------------------|
| Research papers (HEP physics) | Manuscript drafting, literature review, domain-specific review |
| Literature review | Search, synthesis, gap identification |
| Manuscript review | Simulated peer review with HEP-specific lenses |
| Research proposals | Structured drafting with adversarial critique |

**Note:** This workflow was originally designed for lecture slides (Beamer/Quarto) and has been adapted for manuscript generation. Slide-specific features have been removed.

---

## What's Included

<details>
<summary><strong>Core agents, skills, rules, and hooks for manuscript generation</strong> (click to expand)</summary>

### Agents (`.claude/agents/`)

| Agent | What It Does |
|-------|-------------|
| `proofreader` | Grammar, typos, consistency review |
| `domain-reviewer` | HEP physics substance review (theoretical soundness, derivations, phenomenology) |
| `verifier` | End-to-end task completion verification |

**Note:** Slide-specific agents (slide-auditor, pedagogy-reviewer, tikz-reviewer, beamer-translator, quarto-critic, quarto-fixer) have been removed as they are not applicable to manuscript projects.

### Skills (`.claude/skills/`)

| Skill | What It Does |
|-------|-------------|
| `/compile-latex` | 3-pass XeLaTeX compilation with bibtex |
| `/proofread` | Launch proofreader on a file |
| `/validate-bib` | Cross-reference citations against bibliography |
| `/commit` | Stage, commit, create PR, and merge to main |
| `/lit-review` | Literature search, synthesis, and gap identification |
| `/research-ideation` | Generate research questions and empirical strategies |
| `/review-paper` | Manuscript review with HEP-specific lenses |
| `/learn` | Extract non-obvious discoveries into persistent skills |
| `/context-status` | Show session health and context usage |
| `/deep-audit` | Repository-wide consistency audit |

**Note:** Slide-specific skills (/deploy, /extract-tikz, /visual-audit, /pedagogy-review, /qa-quarto, /slide-excellence, /translate-to-quarto, /create-lecture) have been removed.

### Research Workflow

| Feature | What It Does |
|---------|-------------|
| Exploration folder | Structured `explorations/` sandbox with graduate/archive lifecycle |
| Fast-track workflow | 60/100 quality threshold for rapid prototyping |
| Simplified orchestrator | implement → verify → score → done (no multi-round reviews) |
| Enhanced session logging | Structured tables for changes, decisions, verification |
| Merge-only reporting | Quality reports at merge time only |
| Math line-length exception | Long lines acceptable for equations |
| Workflow quick reference | One-page cheat sheet at `.claude/WORKFLOW_QUICK_REF.md` |

### Rules (`.claude/rules/`)

Rules use path-scoped loading: **always-on** rules load every session (~100 lines total); **path-scoped** rules load only when Claude works on matching files.

**Always-on** (no `paths:` frontmatter — load every session):

| Rule | What It Enforces |
|------|-----------------|
| `plan-first-workflow` | Plan mode for non-trivial tasks + context preservation |
| `orchestrator-protocol` | Contractor mode: implement → verify → review → fix → score |
| `session-logging` | Three logging triggers: post-plan, incremental, end-of-session |
| `meta-governance` | Template vs. working project distinctions |

**Path-scoped** (load only when working on matching files):

| Rule | Triggers On | What It Enforces |
|------|------------|-----------------|
| `verification-protocol` | `Manuscript/**/*.tex`, `Figures/` | Task completion checklist for manuscripts |
| `quality-gates` | `Manuscript/**/*.tex` | 80/90/95 scoring + HEP-specific tolerance thresholds |
| `exploration-folder-protocol` | `explorations/` | Structured sandbox for experimental work |
| `exploration-fast-track` | `explorations/` | Lightweight exploration workflow (60/100 threshold) |

**Note:** Slide-specific rules (beamer-quarto-sync, no-pause-beamer, tikz-visual-quality) have been removed or marked inactive.

### Templates (`templates/`)

| Template | What It Does |
|----------|-------------|
| `session-log.md` | Structured session logging format |
| `quality-report.md` | Merge-time quality report format |
| `exploration-readme.md` | Exploration project README template |
| `archive-readme.md` | Archive documentation template |
| `requirements-spec.md` | MUST/SHOULD/MAY requirements framework with clarity status |
| `constitutional-governance.md` | Template for defining non-negotiable principles vs. preferences |
| `skill-template.md` | Academic skill creation template with domain-specific examples |

</details>

---

## Prerequisites

| Tool | Required For | Install |
|------|-------------|---------|
| [Claude Code](https://code.claude.com/docs/en/overview) | Everything | `npm install -g @anthropic-ai/claude-code` |
| XeLaTeX | LaTeX compilation | [TeX Live](https://tug.org/texlive/) or [MacTeX](https://tug.org/mactex/) |
| [gh CLI](https://cli.github.com/) | PR workflow | `brew install gh` (macOS) |

Not all tools are needed — install only what your project uses. Claude Code is the only hard requirement.

**Note:** Quarto, R, and pdf2svg are not required for manuscript-only projects.

---

## Adapting for Your Field

1. **Fill in CLAUDE.md** with your project name, institution, and manuscript structure
2. **Customize the domain reviewer** (`.claude/agents/domain-reviewer.md`) — currently configured for HEP physics, adapt the 5 review lenses for your field
3. **Update tolerance thresholds** in `.claude/rules/quality-gates.md` for your domain-specific quantities
4. **Customize the workflow quick reference** (`.claude/WORKFLOW_QUICK_REF.md`) with your non-negotiables and preferences
5. **Set up the exploration folder** (`explorations/`) for experimental work

**Note:** This workflow has been adapted from a lecture slide workflow. If you need slide generation features, refer to the original repository.

---

## Additional Resources

- [Claude Code Documentation](https://code.claude.com/docs/en/overview)
- [Writing a Good CLAUDE.md](https://code.claude.com/docs/en/memory) — official guidance on project memory

---

## Origin

This infrastructure was adapted from **Econ 730: Causal Panel Data** at Emory University, developed by Pedro Sant'Anna using Claude Code. The original workflow produced 6 complete PhD lecture decks with 800+ slides, interactive Quarto versions, and full R replication packages. This version has been customized for HEP physics manuscript generation, removing slide-specific features and adapting quality gates and review agents for physics papers. The patterns are domain-agnostic: the same orchestrator, plan-first workflow, and quality gates work for any academic project.

---

## Community & Extensions

This repo is the foundation. Others have extended it for specific workflows:

- **[clo-author](https://github.com/hsantanna88/clo-author)** by Hugo Sant'Anna (UAB) — Paper-centric research workflows with 15 adversarial worker-critic agent pairs, simulated blind peer review, AEA replication compliance, and full research lifecycle management
- **[claudeblattman](https://github.com/chrisblattman/claudeblattman)** by Chris Blattman (U Chicago) — Comprehensive guide for non-technical academics: executive assistant workflows, proposal writing, agent debates, and self-improving configuration
- **[MixtapeTools](https://github.com/scunning1975/MixtapeTools)** by Scott Cunningham (Baylor) — The Rhetoric of Decks: philosophy and practice of beautiful, rhetorically effective academic presentations

See the [guide's ecosystem section](https://psantanna.com/claude-code-my-workflow/workflow-guide.html#sec-ecosystem) for detailed descriptions, design principles, and more resources.

---

## License

MIT License. See [LICENSE](LICENSE).
