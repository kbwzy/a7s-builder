# AGENTS.md — A7s Builder Engineering & Contribution Rules

**A7s Builder** (MIT, A7s.ai) rules for contributors and coding agents (**Codex**, **Orca**, **Claude Code**, **Antigravity**).

> Building a product? Read [START.md](START.md) (`https://builder.a7s.ai/start.md`) first; don't edit this generator repo for product work.

## Working Rules

- Report only failed items and summary counts; never paste full logs.
- Read large docs ([START.md](START.md)) by section, never whole-file.
- Match the user's language; keep commands, identifiers, URLs verbatim.
- Verify APIs via live docs ([index](docs/ENGINEERING_INVARIANTS.md)); local `pnpm exec cf cli search` / `cf schema`.

## Iron Rules & Invariants

- **Cloudflare `cf` CLI only — zero `wrangler`**: pinned `cf@1.0.0` + `cloudflare.config.ts`; never add `wrangler` to manifests/lockfiles/scripts/output or create `wrangler.toml`/`wrangler.jsonc`.
- **Protect the commerce ledger**: never modify `modules/commerce/commerce/migrations/0001..0008` or break atomic credit/billing invariants without matching regression tests.
- **Sponsor defaults, zero lock-in**: BF16.ai (text), EvoLink (multimodal), Waffo Pancake (first for AIGC/solo), Dodo Payments (non-AIGC SaaS), Stripe wired; honor user picks; never silently switch providers/borrow keys or alter existing `defaultProvider`/SKU `provider` without approval. OpenRouter built-in; fal.ai custom.
- **Two-layer modularity**: `scripts/create.mjs` (10 modules; `--add` keeps customized `src/routes/index.tsx` + `base-upgrade.mjs`); `modules/commerce/` flags cover auth, teams, keys, mail, Turnstile, payments without splitting migrations.
- **SOLID points**: AI `template/src/media/ai/registry.ts`; payments `modules/commerce/src/commerce/providers/`; mail `modules/commerce/src/commerce/mail/`.
- **Design & runtime**: `--a7s-*` tokens (light `#FAF8F3`/`#8F2429`, dark `#141311`/`#C94A4E`); Node.js 24 LTS+ + `pnpm 10.34.5`.
- **`a7s.ai` attribution**: checkout non-blockingly validates `window.a7s?.('visitor')` (`/^[a-f0-9]{32}$/`) and forwards `a7s_visitor_id` to Waffo/Dodo/Stripe metadata; `scripts/growth/tags.mjs` covers 4 official scripts; growth setup uses `a7s.ai/agent.md`, `a7s.ai/mcp`, `npx skills add A7s-AI/a7s`.
- **Canonical docs & hygiene**: [START.md](START.md) is canonical, synced byte-for-byte to `website/public/start.md`; non-anchor links absolute `https://` (repo links via `github.com/A7s-AI/a7s-builder/blob/main/...`). No secrets, personal paths, EXIF/XMP, or unattributed assets; update [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for new assets/deps.

## Tiered Quality Gates

Pick the smallest tier covering the diff; never skip gates required by touched files or release. Rules: [docs/QUALITY_GATES.md](docs/QUALITY_GATES.md).

| Tier | Use for | Command | E2E | Gate 3 smoke |
| --- | --- | --- | --- | --- |
| Light | Docs/copy only (no code/config/assets) | `pnpm verify:light` | Skip | Skip |
| Standard | Scoped code (`scripts/`, `template/`, `modules/`, `website/`, tests) | `pnpm verify:standard` | Only if website UI/runtime/template browser flow changed | Skip unless generator/release/media/migrations/multi-module |
| Release | Before release/tag or large/cross-cutting changes | `pnpm verify:release` | Required | Required |

`verify:release` is the non-relaxable release gate: Gate 1 (`release:check && test`), Gate 2 (website install/test/build/E2E), Launch render (`scripts/media-launch.integration.mjs`), Gate 3 (generated starter smoke; needs Python 3, ffprobe, FFmpeg). Use it when in doubt or touching release files, generator, `base-upgrade.mjs`, media renderer, migrations/ledger, or shared `template/`.

## Command Quick Reference

```sh
pnpm verify:light      # release check + doc/asset tests
pnpm verify:standard   # release check + root + website tests/build
pnpm verify:release    # standard + E2E + Launch render + full-module smoke
pnpm verify:smoke      # Gate 3 alone
pnpm release:check     # changesets + versions + CHANGELOG
pnpm test              # root node:test suites (dot)
pnpm --dir website test|test:e2e   # website tests / E2E
```

## Release & Changesets

- User-visible changes add `.changesets/<slug>.md` (`type: breaking|feat|fix|docs`, `bump: major|minor|patch`); skip internal-only/test/CI. First body line: one plain English sentence ending `.`/`!`/`?`; blank line before optional context. `breaking` needs `major`; `major` cards group under Breaking Changes.
- Release: `pnpm release:prepare --dry-run` → `pnpm release:prepare` → `pnpm verify:release` before an annotated `vX.Y.Z`; pushing `v*` runs `.github/workflows/release.yml` (GitHub Release + `builder.a7s.ai` deploy via `cf`).

## Docs Index

- [docs/ENGINEERING_INVARIANTS.md](docs/ENGINEERING_INVARIANTS.md) · [docs/QUALITY_GATES.md](docs/QUALITY_GATES.md) · [docs/REPOSITORY_WORKFLOW.md](docs/REPOSITORY_WORKFLOW.md) — invariants, gates, release workflow.
- Also: [template/AGENTS.md](template/AGENTS.md) · [CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md) · [README.md](README.md).
