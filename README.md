# UX Research Agent — setup

A Claude Code project that audits a product flow, researches patterns on Mobbin, writes a redesign proposal, and builds a prototype.

## 1. Drop into your repo

For a first run, drop this into a **clean repo** — the agent reads `context/` at the start (empty is fine) and fills it from the audit: `context/product.md` and `context/users.md` capture what the product is and who it's for, so every later run and competitor shortlist starts from accumulated knowledge.

For a repo that **already has context and a CLAUDE.md**: delete the kit's root `CLAUDE.md` and add this single line to your existing one:

```
@.claude/ux-researcher-mindset.md
```

CLAUDE.md files concatenate rather than override each other, and `@path` imports pull a file into context — so your product context and the researcher mindset load together, with no duplicate root files fighting.

Then:

```bash
cd your-repo
claude
```

## 2. Let the agent set itself up

```
/setup https://your-product-url.com
```

Setting up is the agent's first job: it checks the environment, adds the Mobbin and Playwright MCPs, walks you through the two things only you can do (restarting the session after MCPs are added, Mobbin OAuth via `/mcp`, and logging into your product in the browser window — the agent never touches credentials), verifies it can reach a logged-in page, and records everything in `context/setup.md`. Future sessions read that file and skip setup.

## 3. Run it

```
/ux-audit onboarding flow
```

It starts by reading your repo's product/business/user context (Phase 0), then audits. It pauses after Phase 3 (proposed direction) and wait for your approval before doing detailed research and the prototype.

## What's in here

- `.claude/ux-researcher-mindset.md` — how the agent thinks: evidence-driven, repetition = mental models, never satisfied, detail-oriented, visual fidelity
- `CLAUDE.md` — thin pointer that imports the mindset (delete if your repo has its own; add the import line instead)
- `.claude/skills/ux-audit/SKILL.md` — the `/ux-audit` command that orchestrates everything
- `.claude/agents/product-auditor.md` — browser subagent (read-only in your product)
- `.claude/agents/pattern-researcher.md` — Mobbin subagent
- `outputs/` — one folder per audited flow: audit → flow patterns → component patterns → proposal → prototype

## Tune after the first run

Expect the first run to be mediocre — that's normal. Edit the prompts based on what it got wrong: too few Mobbin examples → raise the counts in `pattern-researcher.md`; audit too shallow → add what "deep" means to `product-auditor.md`; wrong comparable products → name your actual competitors in `CLAUDE.md`.
