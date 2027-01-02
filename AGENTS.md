# AGENTS.md — GitHub Profile README (`travisjneuman`)

Canonical agent instructions for Travis J. Neuman's **public** GitHub profile repo (`CLAUDE.md` is a thin `@AGENTS.md` import). Follow active Owner Core Rules first. Every committed file, comment, and asset is public-facing.

Docs: `README.md` (live profile), `showcase/README.md` (facts CLI, schema, privacy/evidence contracts), `scripts/cards/README.md`.

## Content model & Public Copy Style (owner rule, 2026-10-05)

- `README.md` is project-first (products, tools, OSS, honest private boundaries; Lazy Golfing is flagship). Do not recreate `README2.md` drafts unless asked. Keep career concise (link portfolio/LinkedIn).
- **Travis's voice:** No em dashes (`—`) or spaced en dashes anywhere public (use `:`, `,`, `()`, or sentences). First person, plain words, short sentences. No slogans, "Philosophy:" blocks, emoji headings, "not X but Y" setups, or filler ("leverage", "seamless", "robust", "showcase", "demonstrates").
- **Verified facts only:** Employers stay unnamed ("my company"); AI Catalyst line states selection and role only. Plain project headings (`### [Name](url)`) keep simple slug anchors — update `showcase/registry.json` if renamed.

## Showcase facts & cards

- Public projects own `showcase.json`; reviewed public-safe local snapshots live in `showcase/local/<id>.json` (`showcase/registry.json` owns card/table/`showcase:prose-<id>` templates). Metric `source` strings are inert provenance, never commands.
- Sync via `node scripts/showcase/sync-showcase.mjs` (offline default; `--source-file=id=<abs>`, `--profile-only` explicit opt-out; never hand-edit generated outputs). Keep fail-closed `SHOWCASE_DENYLIST` / `SHOWCASE_DENYLIST_JSON_FILES` outside repo; guard proposed public files via `--public-file=<abs>`.
- `tjn.claude/` counts are owned solely by `~/.claude/scripts/generate-counts.mjs` (`portfolio:false`, no generic Claude card).
- Preserve `<picture>` (`prefers-color-scheme`) cards/SVGs and descriptive `alt` text; do not replace visuals during copy edits.

## Public safety, automation & verification

- **Zero leaks:** Never expose private repo URLs, IPs, hostnames, topology, deployment commands, production config, credentials, or unapproved employer/customer details.
- **Workflows:** `.github/workflows/snake.yml` (daily `0 0 * * *` / `workflow_dispatch`, shallow checkout, `contents: write`) is approved; do not alter its triggers or add new Actions/CI/schedules without explicit approval.
- **Zero testing (Owner Rule 7):** Review diffs, Markdown, and links directly; run checks/builds/recounts only when Travis explicitly asks. Publish via `repo-sync push-safe`.
