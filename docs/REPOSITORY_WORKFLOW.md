# Repository Workflow — Layout, Canonical Docs, Changesets & Releases

Contributor workflow for the A7s Builder generator repository. Shared rules live in [AGENTS.md](../AGENTS.md), [ENGINEERING_INVARIANTS.md](ENGINEERING_INVARIANTS.md), and [QUALITY_GATES.md](QUALITY_GATES.md).

## Repository Layout

- `.changesets/` & `CHANGELOG.md` — changeset cards (`.changesets/*.md`) and the authoritative English release history consumed by tag-driven releases.
- `scripts/` — generator CLI (`create.mjs`), base upgrade safety (`base-upgrade.mjs`), growth/CMO CLI (`growth.mjs`), release tooling (`scripts/release/`), and root test suites (`*.test.mjs`).
- `template/` — base Cloudflare Workers + TanStack Start application template, including `template/AGENTS.md` and `template/CLAUDE.md` shipped into every generated project.
- `modules/commerce/` — optional accounts, teams, credits ledger, multi-channel mail, and Waffo Pancake / Dodo Payments / Stripe payment integration.
- `modules/marketing/` — optional 8-language `/landing`, `/pricing`, `/blog`, `/changelog`, and `/waitlist` shell.
- `guides/` & `docs/` — installation, configuration, analytics admin, growth/CMO guides, and engineering rule docs.
- `website/` — multi-language static marketing site and Cloudflare Worker (`builder.a7s.ai`).

## Canonical Documentation Rules

- `START.md` is the **single canonical agent onboarding guide**, synced byte-for-byte to `website/public/start.md` during `website/` builds (verified by website tests and release deploy checks).
- Every non-anchor link in `START.md` must be an absolute `https://` URL; repository links must use `https://github.com/A7s-AI/a7s-builder/blob/main/...` and point to existing files and headings.
- Keep `docs/assets/ai-liuxiaopai-qr.png` pixel-lossless and metadata-free; `website/generate.mjs` publishes it to the fixed unhashed path `/assets/ai-liuxiaopai-qr.png` with `Cache-Control: public, max-age=3600, must-revalidate`.
- Never commit secrets, personal local paths, EXIF/XMP metadata in images, or unattributed third-party assets. Update [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md) whenever adding external assets or dependencies.
- Relative links in repository Markdown must resolve to existing files, and heading anchors must match GitHub-style anchors (checked by `scripts/wish-entry.test.mjs`).
- Read large docs such as [START.md](../START.md) by section/heading only; never load the whole file into context.

## Release & Changeset Workflow

- **When to add a changeset**: any user-visible change (CLI, templates, modules, website, or public docs) needs a Markdown card under `.changesets/<slug>.md` with YAML frontmatter (`type: breaking | feat | fix | docs` and `bump: major | minor | patch`). Skip changesets for internal-only refactors, test-only changes, or CI maintenance.
- **Writing rules**:
  - The first body line must be **exactly one plain-spoken, complete English sentence** ending with `.`, `!`, or `?` (validated via `Intl.Segmenter('en', { granularity: 'sentence' })`).
  - Leave a blank line before optional additional context, upgrade notes, or external contributor credit (`Thanks @handle (#12).`).
  - `type: breaking` requires `bump: major`, and any `bump: major` card is grouped under `### Breaking Changes`.
- **Cutting a release**:
  1. Preview with `pnpm release:prepare --dry-run`, then run `pnpm release:prepare` to consume `.changesets/*.md`, bump synchronized version files, and prepend `CHANGELOG.md`.
  2. Run `pnpm verify:release` (the full Gate 1–3 release gate; never relax it, including the Launch rendering check) before committing and pushing an annotated `vX.Y.Z` tag.
  3. Pushing `v*` triggers `.github/workflows/release.yml`, which extracts English notes from `CHANGELOG.md` to publish the GitHub Release and deploys `builder.a7s.ai` via the official `cf` CLI (`CLOUDFLARE_API_TOKEN` + `CLOUDFLARE_ACCOUNT_ID`).
- Generated-project workflows (incremental `--add`, project verification/deploy commands, analytics growth loop) live in [template/AGENTS.md](../template/AGENTS.md) and [template/README.md](../template/README.md).
