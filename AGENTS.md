# AGENTS.md

Instructions for AI coding agents (Claude Code, Codex, Cursor, Copilot…) working in this repository.
Humans: start with [CONTRIBUTING.md](CONTRIBUTING.md), which covers the same ground in more detail.

## What this is

Order-in-Store: real-time sandwich ordering, point-of-sale and shared stock for the author's shop, Faa Homemade.
Live at https://jojutjan.web.app. Plain HTML/CSS/JavaScript pages (Bootstrap 5, no build step) on Firebase
Hosting, Firestore with security rules, Firebase Auth for staff, and a Cloudflare Worker (`worker/`) that sends
Telegram alerts and looks up bills. **The pages talk to the real production database.**

## Commands

| Task                                        | Command                                       |
| ------------------------------------------- | --------------------------------------------- |
| Firestore rules tests (local emulator only) | `cd tests && npm ci && npm test`              |
| Bilingual docs check                        | `node scripts/check-bilingual.mjs`            |
| Worker build check (no deploy)              | `cd worker && npx wrangler deploy --dry-run`  |
| Worker local dev                            | `cd worker && npx wrangler dev`               |
| Serve the pages locally                     | `firebase emulators:start --only hosting`     |

Requirements: Node.js 24, Java 21+ (Firestore emulator). CI runs the first three on every pull request.

## Where things live

- `public/`: the pages. Customer: `index.html`, `cart.html`. Staff (login): `orders.html`, `products.html`,
  `stock.html`, `summary.html`, `login.html`.
- `public/js/`: shared code: `firebase-config.js`, `staff-auth.js`, `escape-html.js`, `shop-api.js` (calls the Worker).
- `firestore.rules`: who may read/write what. `tests/`: allow + deny tests for every rule.
- `worker/`: Cloudflare Worker. Non-secret config in `wrangler.toml`; secrets via `wrangler secret put`.
- `scripts/check-bilingual.mjs`: keeps README, CONTRIBUTING and SECURITY bilingual.

## Rules (and why)

1. **Never put a secret in `public/` or anywhere in the repo.** The Telegram token, chat ID and bot account live
   only in Cloudflare Worker secrets. Why: the pages are public; a token in `cart.html` once leaked and had to be
   revoked. (The Firebase web API key is public by design and is fine in the pages.)
2. **Every change to `firestore.rules` needs tests in `tests/` for what must be allowed and what must be denied.**
   Why: the database holds customer names and phone numbers; a rule mistake exposes them to anyone.
3. **Never run anything against the real database.** Tests use the emulator with the `demo-jojutjan` project ID.
   Do not click buttons that change data on locally served pages, and never run `firebase deploy` unless the
   maintainer asks. Why: the shop's real orders and stock live there.
4. **Escape every piece of user data before it reaches `innerHTML`** with `escapeHtml()`, and accept only
   `http`/`https` links. Why: customer names are user input (XSS).
5. **Keep the Worker's bot account least-privilege.** It may read orders and set `notified` once; do not widen it.
6. **Media:** resize images to their displayed size before adding them; remove sounds or images the pages no longer
   use. Why: the site was cut from ~307 MB to ~27 MB this way.
7. **Everything on GitHub is bilingual: Thai first, then English.**
   - README.md, CONTRIBUTING.md, SECURITY.md: one file each, English under `<a id="english"></a>`, same headings in
     both languages (`scripts/check-bilingual.mjs` enforces this in CI).
   - PR and issue bodies: Thai, `---`, English. PR/issue templates and label descriptions are bilingual.
   - PR titles and commit subjects: `English / ไทย`, imperative, under ~72 characters. If both do not fit, English
     subject and Thai as the first body line. Commit bodies: Thai, then English. PRs are squash-merged.
   - English only: branch names, label names, CI job names, code comments and this file.
     Dependabot PR titles are English only too; write bilingual comments on them.
   Why: teammates who are not strong in English must be able to follow every change; separate translations drift.
8. **Do not weaken the repository protection.** Keep CI least-privilege (`permissions: contents: read`), without
   secrets or deploy steps, keep actions pinned to full commit SHAs, and do not remove the `check-build` job,
   which the `main` ruleset requires. Why: the repository is public.
9. **Ask the maintainer before anything hard to undo or visible to others**: any `firebase deploy` (rules or pages)
   or `wrangler deploy`, changing Worker secrets, touching the real Firestore data, pushing, force-pushing, deleting
   files or branches, and merging pull requests.
   Explain what will happen and wait for a yes; approval for one action does not cover the next.
   Why: the shop's real orders, stock and customer data live in production; a bad deploy or data change hits
   customers immediately and cannot be undone with a commit.

## Workflow

- Never commit to `main` (a ruleset enforces it). Branch as `feature/…`, `fix/…`, `docs/…` or `chore/…`, then open
  a pull request. PRs are squash-merged; branches are deleted after merge.
- One topic per PR. Fill in the PR template (Thai, then English).
- Deploying is manual and changes the live shop: `firebase deploy --only hosting` (pages), `firebase deploy --only
  firestore:rules` (rules), `cd worker && npx wrangler deploy` (Worker). Never deploy unless the maintainer asks.
