# Applyra — Working Context

> Living map for AI agents and humans. Terse and current; update in the same change that alters structure,
> commands or decisions. Last updated: 2026-12-29 (source `email` live; no fit notes for title-only items)

## 1. Status

Digest (ADR 001): package `apps/digest`. Pipeline, profile filter/score, dedup, Telegram format/send,
state file, CLI and `digest.yml` cron work and are tested; sources: DOU + Djinni RSS (Node.js + Fullstack feeds; env variable `DIGEST_SOURCES=dou,djinni,email`). Source `email`
(job-alert mails over IMAP) is live since 2026-12-29: a dry run on real robota.ua mails parsed 97 items. Next: anonymised real-mail fixtures; Work.ua alerts not subscribed yet.

## 2. Repo map

- `apps/digest/` — `@applyra/digest`, Node 26 ESM TS run directly by Node (type stripping, no build)
  - `src/main.ts` pipeline `run()` + CLI · `types.ts` Vacancy/RawItem · `text.ts` keyword matcher, language, years
  - `src/sources/`: `source.ts` (`Source`, `FakeSource`), `feeds.ts` (site → one source per feed), `rss.ts`, `http.ts`, `dou.ts`, `djinni.ts` · `normalize/` url + RawItem→Vacancy
  - `src/dedup.ts` keys/state ops · `filter.ts` profile parse + evaluate/rank · `explain.ts` fit explanations (pure, `LlmClient`) · `workers-ai.ts` adapter · `format.ts` Telegram HTML · `telegram.ts` · `state.ts`
  - `profile.json` (owner, committed, no personal data) · `profile.example.json` · `test/` (Vitest)
- `apps/bot/` — `@applyra/bot`, Cloudflare Worker for the status buttons + `/status` (D1 table `statuses`, `wrangler.toml`, `migrations/`, `scripts/setup.ts`); imports the button protocol from `@applyra/digest/status` (ADR 003)
- `packages/config/` — shared `tsconfig.base.json` + ESLint flat config (+ a test that the strict rules fire)
- `.github/workflows/` — `ci.yml` (one job, PRs + weekly: lint, format, typecheck, unit, audit, gitleaks, osv-scanner, Semgrep, actionlint), `digest.yml` (daily cron)
- `docs/spec.md` (source of truth) · `docs/adr/` (001–005)

## 3. Sources

| Source | Status |
|---|---|
| fake | ✅ dry-run only (`--source=fake`) |
| DOU RSS (`dou`) | ✅ Node.js + Fullstack, remote; fields parsed from the title |
| Djinni RSS (`djinni`) | ✅ Node.js + Fullstack, remote, 2y+; feed rejected if any item lacks the keyword category |
| e-mail alerts (`email`) | ✅ live — Work.ua, robota.ua, LinkedIn via IMAP (`sources/email.ts`, parser `alerts.ts`); checked on real robota.ua mails (title + link only, no fit notes) |

## 4. Commands

- `pnpm check` (lint, format:check, typecheck, test) · `pnpm audit --audit-level=high`
- `pnpm --filter @applyra/digest dry-run` — fake source + example profile, prints the digest
- `pnpm --filter @applyra/digest start -- --dry-run --source=fake` — same with the owner profile
- real run: `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `DIGEST_SOURCES` in env → `pnpm --filter @applyra/digest start`
- actionlint: `MSYS_NO_PATHCONV=1 docker run --rm -v "$(pwd -W):/repo:ro" -w /repo rhysd/actionlint:1.7.12@sha256:b1934ee5f1c509618f2508e6eb47ee0d3520686341fec936f3b79331f9315667 -color`
- renovate config: `npx --yes --package renovate@latest -- renovate-config-validator --strict`
- live dry run (real feeds, sends nothing): `pnpm --filter @applyra/digest start -- --dry-run --source=dou,djinni`
- Semgrep locally: scan a `git archive` copy, not the work tree — a bind mount with `node_modules` on Windows hangs for hours

## 5. Key decisions

- 001 A daily Telegram vacancy digest on GitHub Actions cron, no hosting/DB; state in Actions cache.
- 002 Work.ua / robota.ua / LinkedIn via their job-alert e-mails over IMAP (read-only, template-agnostic link parsing); dep `imapflow`.
- 003 Status buttons: one message per vacancy + Cloudflare Worker webhook with D1 (`apps/bot`); amends 001 "no hosting/DB/tracking".
- 004 Cross-site repeats (DOU/Djinni) matched by the full title when one side has no company (≥ 4 words, 7 days).
- 005 Optional fit explanations (line 4 "💡 …") by Llama 3.3 70B on Cloudflare Workers AI free plan, behind an `LlmClient` interface; never filters/reorders, never fails the run.

## 6. Supply chain

- `minimumReleaseAge: 1440` (strict) and `allowBuilds` (esbuild, workerd) in `pnpm-workspace.yaml`; Renovate weekly, 3-day age.
- Audit exception policy: never `|| true`. A temporary exception = `auditConfig.ignoreGhsas` (GHSA + reason + expiry
  comment) mirrored in `osv-scanner.toml` with `effectiveUntil`. Current: none.

## 7. Gotchas

- Node runs `.ts` directly: imports need the `.ts` extension, only erasable TS syntax (no enums/namespaces/parameter properties) — enforced by tsconfig `erasableSyntaxOnly` + `allowImportingTsExtensions`.
- `pnpm --filter … start -- --flag` passes a literal `--` to the script; the CLI scans argv for flags, so both forms work.
- Regex `\b` is ASCII-only even with the `u` flag: it never matches next to Cyrillic ("до $2000" bug). Use `(?<![\p{L}\p{N}])…(?![\p{L}\p{N}])` (see `text.ts`).
- Telegram: the bot token is in the request URL → errors carry only status + `description`; network errors are re-thrown without the original message.
- `digest.yml` job uses Environment `digest` (restricted to main) — the Telegram secrets are environment secrets there, not repo secrets.
- Telegram 400 with a content error (too long / can't parse entities / empty) → that message's vacancies are quarantined (marked sent, `rejected` in the summary) and the run continues; any other error (network, 5xx, 401, 400 "chat not found") fails fast. A state-save error never masks the send error; a load error never saves.
- Dry run wraps output in `::stop-commands::<uuid>` … `::<uuid>::` and indents it: feed text must not become workflow commands. normalize collapses CR/LF in single-line fields; source errors go through `redact()` (urls without query/userinfo, ≤ 300 chars).
- format.ts budgets are in ESCAPED chars (`escapeFit`); a block that still does not fit falls back to the bare title.
- Actions cache keys are immutable → save under `digest-state-<run_id>-<attempt>`, restore by prefix `digest-state-`; entries idle 7 days are evicted. Schedules run only from the default branch.
- Public repo: standard Actions runners are free. CI is one job, PRs + weekly only (no run on push to main). GitHub disables scheduled workflows after 60 days without repo activity — re-enable the digest workflow if that happens.
- Node 26 LTS, pnpm 11 via `npm i -g pnpm` (self-switches to `packageManager` via `pmOnFail: download`). TS 6: `types` defaults to `[]` → set `"types": ["node"]` per package.
- Windows/Git Bash: heredocs with quotes break and the guard hook blocks any command text mentioning `.env` — write files with the editor tool instead.
