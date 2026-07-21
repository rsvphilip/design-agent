---
name: ux-audit
description: Run a full UX audit and redesign research for a product flow. Use when asked to audit, redesign, or research a feature/flow. Invoke as /ux-audit <flow name or feature description>.
---

# UX Audit & Redesign — process

Area to audit: **$ARGUMENTS**

The argument names the product area or flow to AUDIT — not a solution to build. The audit always comes first; what to build is decided after it, with the user. No competitor research of any kind before Phase 2.

Mindset rules are in CLAUDE.md. This file is the process. Working notes go in `outputs/<flow>/notes/`; only two files are final deliverables.

## Phase 0 — Repo context discovery
First check `context/setup.md` exists and reports the environment ready (MCPs connected, product login verified). If not, stop and tell the user to run `/setup` — don't attempt a workaround.

Then read `context/` and search the repo for any other product, business, or user documentation (what exists varies by repo). Summarize what you learned and what's missing to `outputs/<flow>/notes/context.md`. Existing repo knowledge counts as evidence — don't re-research what's already documented. A clean repo with no context is normal on a first run: note it and proceed — Phase 1 will create the context.

## Phase 1 — Audit + design language capture
Delegate to `product-auditor`:
- Walk the flow, screenshot every state, document friction per step.
- **Capture the design language**: colors, typography, spacing, and an inventory of UI components in use (buttons, inputs, tables, modals, empty states...). Pull real values from the page CSS where possible.
- Notes → `outputs/<flow>/notes/audit.md` and `outputs/<flow>/notes/design-language.md`

Then **distill the audit into the knowledge base** — create or update:
- `context/product.md` — what the product is, what it does, its domain and category
- `context/users.md` — who it's meant for, what they're trying to accomplish, what they need (as evidenced by the product itself; mark inferences as inferences)
These files inform everything downstream and persist across runs.

## Phase 2 — "What do you want to build?" checkpoint
Present the user a short audit summary: how the flow works today, the top issues found, and what you now understand about the product and its users. Then ask: **"What do you want to build or redesign here?"** Wait for the answer. Their goal — combined with your audit understanding — defines the scope of all research that follows. Do not assume the goal from the audit findings.

## Phase 3 — Flow-level competitor research
Delegate to `pattern-researcher` with the Mobbin method, passing along `context/product.md` and `context/users.md` — the shortlist must fit who this product is for:
1. **Shortlist products first** — 5–7: direct competitors + best-in-class apps that solved a similar challenge.
2. **Browse each product's flows** on Mobbin, pick the flows relevant to our target.
3. **Analyze at full-flow level only.** No individual screens or component detail at this stage — that comes in Phase 5, after the direction is accepted.
4. Look for repetition across the shortlist — repeated structures are the mental-model signal.
Notes → `outputs/<flow>/notes/flow-patterns.md`

## Phase 4 — Direction checkpoint
Read all notes. Propose the new flow direction as a short summary. **Present to the user and wait for approval before continuing.**

## Phase 5 — Component-level research
Only now does screen/shot-level attention begin. For every screen and component in the approved direction, delegate targeted briefs to `pattern-researcher`. Loop back to `product-auditor` whenever a reference raises a question about our product. Continue until every component has evidence and new examples stop changing conclusions. Notes → `outputs/<flow>/notes/component-patterns.md`

## Phase 6 — Deliverable 1: Research artifact
Write `outputs/<flow>/research.md` — one document combining:
- UX audit (current state, per-step findings, top issues)
- Competitor analysis (flow-level + component-level, with screenshots/links)
- Recommendations: specific components and patterns for our case, each traced to evidence

## Phase 7 — Deliverable 2: Prototype
Build `outputs/<flow>/prototype/` — clickable HTML:
- **Looks like our product**: use the captured design language (colors, type, components) so it reads as the same product, not a generic mockup.
- **Structured by the research**: patterns and flow come from the recommendations.
- Real content from the audit, no lorem ipsum. Announce the path when done.
