# Agent handoff: fleet-standards-2026-12-16

- Status: complete
- Provider/agent: claude
- Objective: close the fleet-standards gaps: site check before every land, root CONTEXT.md with the class declaration, README glyph, handoff backfill and enforcement
- Worktree and branch: `../throughline-site-wt-2026-12-16-fleet-standards-2026-12-16`, `agent/claude/2026-12-16-fleet-standards-2026-12-16`
- Base and head commits: base `d4e6416`; head recorded at merge.
- Owned paths: `tools`, `tests`, `CONTEXT.md`, `README.md`, `.gitignore`, `.agents/repository-policy.json`, `.agents/handoffs`, `.intent/INTENT.md`
- Changed paths: `tools/site_check.py`, `tools/CONTEXT.md`, `tests/test_site_check.py`, `tests/CONTEXT.md`, `CONTEXT.md`, `.intent/INTENT.md`, `README.md`, `.gitignore`, `.agents/repository-policy.json`, `.agents/handoffs/2026-10-02-claude-shard-ignore.md`, `.agents/handoffs/2026-10-31-claude-name-purge-record.md`, `.agents/handoffs/2026-11-23-claude-site-wording-2026-11-23.md`, and this session's own handoff and task record
- Canonical inputs: the fleet bar of 2026-12-16 (session kit 49) and the audit of this repo against it; the site check and its tests in the sibling repo `Core/products/lodestone-site/`, copied as the pattern; the intent file of `Core/products/parallax-site/`, copied for the class block and the Witness line
- Generated outputs: none
- External reads: `Core/products/lodestone-site/`, `Core/products/parallax-site/`, `Core/products/throughline/CONTEXT.md` (read only)
- External writes: none
- Checks and results: `python3 tools/site_check.py` on the tree as found exited 1 on the em dash in `README.md` line 2, and exits 0 after the fix (9 files read). `python3 tests/test_site_check.py`: 32 tests, all pass. Two hand mutations of a copy of the real page were refused with exit 1: the robots meta tag removed, and `robots.txt` given an empty Disallow. `.agents/bin/portability-check`: ok, exit 0. `agent_repo_audit.py --check`: no findings, exit 0.
- Decisions made: (1) The site check is the lodestone-site check with one rule added, a refusal of a home folder path or a workspace root path in any page or note, because the audit of this repo asked for it and the repo is public. The finding names the file, line and kind, never the path, since land output is kept in logs. (2) The class and compliance block is written in both `CONTEXT.md` (where the audit asked for it) and `.intent/INTENT.md` (where the harness spec puts it and where the Witness recorder check reads `witness_actions`). (3) `"handoff": {"enforce": true}` is on, so a land with a blank handoff field is refused from now on. (4) Three older handoffs had their blank Objective and Changed paths filled from git log only; where git says nothing, the field says so. (5) The README gets the one-character fix only, no frontmatter, to keep the visitor's view as it was.
- Unresolved risks or decisions: none that blocks. Two things to know. The page and the product are kept in step by hand; no generator or check compares them. The sibling site repos that already run a site check (lodestone-site, pulse-site) do not carry the local path rule added here, so the copies of the check now differ by that one rule.
- Safest next action: none needed for this repo. If the page is ever made public, change `index.html`, `robots.txt` and `tools/site_check.py` in one commit.
- Signal: none, every decision here is written into the file it shaped (the site check header, CONTEXT.md and the policy), and the two notes under unresolved are facts for the next reader, not open questions for the owner
