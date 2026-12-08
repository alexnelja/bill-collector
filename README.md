# bill-collector

A prototype expense receipt scanner. It takes a photo or PDF of a bill or receipt from WhatsApp, Telegram, email or a direct upload, reads it with Claude Vision, matches the vendor and cost centre against the accounting system, and saves the result to QuickBooks Online or Xero as an unpaid bill or a paid expense.

## Status

**8 December 2026: archived.** No further work is planned. Nothing replaces it.

The default branch (`main`) holds only this README and the licence. **All the work sits on the branch `claude/expense-receipt-scanner-lqrkA`**: four commits, all dated 27 March 2026, never merged.

```bash
git fetch origin
git checkout claude/expense-receipt-scanner-lqrkA
```

That branch has 585 files. Of these, 38 are the application and its project files (TypeScript source, tests, Docker files, one implementation plan). The other 547 are under `.claude/`: bundled third-party commands, skills, agents and hook examples for Claude Code (Superpowers, Claude Command Suite, UI/UX Pro Max). They are not part of the scanner.

## What exists on the branch

- An Express server with a WhatsApp webhook (Twilio), a Telegram bot handler, an IMAP email listener and a direct upload route (`POST /api/upload`).
- Extraction with Claude Vision, validated with Zod; image resizing before upload; duplicate detection by content hash; a queue that limits concurrent jobs.
- Classification as invoice (saved as an unpaid bill) or receipt (saved as a paid expense), fuzzy vendor matching, and a cost-centre suggestion from past transactions.
- QuickBooks Online and Xero integrations with OAuth routes.
- A processing history API (`GET /api/history`).
- Jest tests: the last commit reports 19 passing across 5 suites.

It was built in one day, and the repository holds no evidence that it was run against live accounts. Treat it as a prototype:

- Processing history is held in memory and is lost on restart.
- No authentication or webhook signature check was found on the upload and webhook routes.
- The branch's own README describes the first commit; it does not cover the hardening added in the last one.

## How to run it

From the branch (not verified for this README):

```bash
npm install
cp .env.example .env    # fill in the keys; never commit this file
npm run dev             # server on http://localhost:3000
npm test
```

`.env.example` lists the variables: the Anthropic key, the Twilio, Telegram and IMAP settings for the input channels, and the QuickBooks and Xero client settings. At least one input channel and one accounting provider must be configured. `docker compose up --build` is the container route.

## Where the main parts live (on the branch)

| Path | Holds |
|---|---|
| `src/index.ts` | Server entry point |
| `src/pipeline/processor.ts` | The pipeline: extract, match, allocate, save |
| `src/services/ocr/` | Claude Vision extraction, schemas, image preprocessing |
| `src/services/channels/` | WhatsApp, Telegram and email handlers |
| `src/services/accounting/` | QuickBooks Online and Xero |
| `src/services/` | Duplicate detection, queue, history |
| `src/routes/` | Webhooks, upload, history and OAuth routes |
| `docs/superpowers/plans/` | The phase 2 hardening plan |
| `.claude/` | Bundled third-party Claude Code content |

## Data and privacy

The scanner would handle financial documents and hold OAuth tokens for an accounting system. No such data is in the repository. Keys and tokens belong in `.env` only.

## Roadmap

There is none. The only plan document is `docs/superpowers/plans/2026-03-27-phase2-production-hardening.md` on the branch.

## Licence

MIT. See `LICENSE`. The content under `.claude/` on the branch belongs to its own authors.
