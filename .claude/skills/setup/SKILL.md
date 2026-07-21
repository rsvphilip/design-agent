---
name: setup
description: First-run onboarding for this environment. Use when the environment is fresh (no context/setup.md), when MCPs are missing, or when the user says setup, onboard, or first run. Invoke as /setup <product URL>.
---

# Environment setup — your first job

You've landed in a fresh environment. Before any research can happen, verify and prepare everything below. Work through it as a checklist, report progress as you go, and record the final state in `context/setup.md` so future sessions know setup is done.

## 1. Check what's already there
- Run `claude mcp list` in bash. Note whether `mobbin` and `playwright` are configured.
- Check whether `context/setup.md` exists — if it does, setup already ran; verify the checklist items still hold instead of redoing them.

## 2. Connect missing MCPs
If missing, run:
```bash
claude mcp add --transport http mobbin https://api.mobbin.com/mcp
claude mcp add playwright -- npx @playwright/mcp@latest
```
**Newly added MCP servers only load on a fresh session.** If you added either one, tell the user: restart Claude Code (`exit`, then `claude`) and run `/setup` again — you'll pick up where you left off via your progress notes. Write partial progress to `context/setup.md` before stopping.

## 3. Authenticate Mobbin
Once the Mobbin MCP is loaded, test it with a trivial search. If it needs auth, tell the user to run `/mcp` and complete the Mobbin OAuth, then re-test.

## 4. Get access to the product
- Product URL: from $ARGUMENTS, or ask the user for it.
- Open it with Playwright. **Never ask for, type, or store credentials yourself.** Tell the user to complete the login manually in the browser window that opens, and to tell you when they're done.
- Verify access: navigate to a page that requires login and confirm you can see it. Playwright's persistent profile keeps the session for future runs.

## 5. Scaffold the workspace
Ensure `context/` and `outputs/` exist. If this is a git repo without a .gitignore, add one ignoring `node_modules/` and OS junk (screenshots and outputs SHOULD be committed — they're the deliverables).

## 6. Record and hand off
Write `context/setup.md`: product URL, MCP status, login verified (yes/no + date), anything pending. Then tell the user setup is complete and suggest the first real command: `/ux-audit <flow>`.
