# bill-collector

Prototype expense receipt scanner: WhatsApp, Telegram, email or upload, to Claude Vision extraction, to QuickBooks Online or Xero. TypeScript, Express, Jest.

Status, 8 December 2026: archived. No further work is planned. This file exists so the prototype can be found and resumed.

## Where the work sits

- The default branch holds only `README.md`, `LICENSE` and this file. There is no code on it.
- All the work is on `claude/expense-receipt-scanner-lqrkA`: 4 commits ahead of `main`, 0 behind, all dated 27 March 2026, never merged. 585 files, of which 38 are the application and 547 are bundled Claude Code content under `.claude/`.

## Read first (on the branch)

- `README.md`: the pipeline and the quick start. It predates the last commit.
- `docs/superpowers/plans/2026-03-27-phase2-production-hardening.md`: the hardening plan that the last commit implements in part.
- The four commit messages: they are the only record of what was done.

## Gotchas worth keeping

- Checking out the branch brings 547 third-party files under `.claude/` (244 commands, 149 skills, 132 agents, 22 hook files) from Superpowers, Claude Command Suite and UI/UX Pro Max. Claude Code will load the commands, skills and agents from that folder. Review them, or remove the folder, before working there. The hook files are examples and scripts; no `.claude/settings.json` registers them.
- The processing history store is in memory. It is lost on restart.
- No authentication or webhook signature check was found on `/api/upload` or `/webhook/whatsapp`. Do not deploy the server on a public address as it stands.
- Keys and the QuickBooks and Xero OAuth tokens are configured through environment variables. `.env.example` lists the names; `.env` is gitignored. Never commit keys or tokens.
- `tests/setup.ts` sets a dummy Anthropic key when none is present, so the tests do not need a real one.
- Commit `82afc98` reports 19 passing tests across 5 suites. Nothing was rerun since.
- The plan lists notification replies as a goal; the last commit message does not list them as done.
