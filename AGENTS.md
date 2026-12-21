# AGENTS.md (Mistral / non-Claude fallback)

You were opened inside one product repo. Do not open sibling product folders.
1. Read `../AGENTS.md` sections 2-5 (roles, hard rules, handoff protocol).
   If that path is unavailable, read `./CLAUDE.md` and `./HANDOFF.md` and follow their gates.
2. Read `./CLAUDE.md` (repo rules, source of truth) and `./HANDOFF.md` ("Now", "Next", "Needs Eli").
3. `git status -sb`, then continue the first item under "Next". Ask Eli before anything gated
   (main/production, installs, secrets, publishing, new processors, remote migrations, DNS).
4. Before stopping, update `./HANDOFF.md` and flag anything you did without independent QA under
   "Needs Claude re-check". Do not edit `CLAUDE.md`, `.claude/`, `.mcp.json` or the plugin.
