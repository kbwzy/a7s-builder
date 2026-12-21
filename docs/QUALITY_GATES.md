# Tiered Quality Gates

A7s Builder has three gates. Pick the lightest tier whose scope covers the diff; when in doubt or touching release/shared behavior, move up a tier. Commands are defined once in `package.json` and summarized in [AGENTS.md](../AGENTS.md#tiered-quality-gates).

## Gates

1. **Gate 1 — Release consistency + root tests**: `pnpm release:check && pnpm test` (version/changeset/CHANGELOG consistency, generator, docs links, asset headers, runtime hardening).
2. **Gate 2 — Website**: `pnpm --dir website install --frozen-lockfile && pnpm --dir website test && pnpm --dir website build && pnpm --dir website test:e2e` (website generation, unit tests, build, Playwright E2E).
3. **Gate 3 — Generated full-module smoke test**: `node --test scripts/media-launch.integration.mjs` plus a full `launch-assistant` starter generated into a disposable directory outside the repo with `--add marketing,media,credit-packs,sandbox`, then `install --frozen-lockfile`, `lint`, `typecheck`, `build`, `test:core`, `test:commerce`, `test:marketing`, `test:sandbox`, `test:media` (with `STARTER_COMMERCE_FIXTURE`), and `deploy:check`. Both Launch renders require Python 3, ffprobe and FFmpeg with libass, libx264, libmp3lame and AAC.

## Tiered Matrix

| Tier | Change type | Command | Gates / checks | E2E | Gate 3 |
| --- | --- | --- | --- | --- | --- |
| **Light** | Docs/copy only: `*.md`, `docs/`, `guides/`, comments, README/AGENTS/CONTRIBUTING wording, translations with no code/config/asset changes | `pnpm verify:light` | `release:check` + doc/link/README/asset-header root tests (`scripts/wish-entry.test.mjs`, `scripts/asset-headers.test.mjs`) | Skip | Skip |
| **Standard** | Scoped code changes in `scripts/`, `template/`, `modules/`, `website/`, or tests (one module/route/component/script) | `pnpm verify:standard` | Gate 1 (`release:check && test`) + website install/test/build; run `pnpm --dir website test:e2e` when website runtime/UI or template browser flows change | Skip only when no website UI/runtime and no generated-project browser flow changed; otherwise required | Skip unless the change touches generator/release/media renderer/migrations/multi-module |
| **Release** | Before any release/tag or merging large/cross-cutting changes | `pnpm verify:release` | Gate 1 + Gate 2 (incl. E2E) + Launch rendering integration + Gate 3 in one command | Required | Required |

- **Never relax the release gate**: pushing a `vX.Y.Z` tag or deploying `builder.a7s.ai` requires `pnpm verify:release` to pass with zero skipped steps.
- **Always use the Release tier** when touching: release/version tooling (`scripts/release/`, version files, `CHANGELOG.md`, `.changesets/`), `scripts/create.mjs`, `scripts/base-upgrade.mjs`, `scripts/media-launch.integration.mjs`, media launch renderer or sample assets, `modules/commerce/commerce/migrations/0001..0008` or ledger/billing invariants, the shared `template/` base, or several modules/areas at once.
- **Light tier is valid only** when no executable code, config, template, module, website source/asset, or test logic changed. If a docs edit also modifies a script or test, use Standard.
- **Gate 3 is required** for the Release tier and for changes affecting module generation/composition, `base-upgrade.mjs`, commerce ledger/migrations, media/launch rendering, or template base behavior; it may be skipped for ordinary scoped template/script changes covered by Gate 1.
- **E2E may be skipped** for changes confined to root `scripts/` tests/docs that cannot affect website pages or generated-project browser routes, and for template changes covered by non-browser unit/contract tests when no UI/route rendering changed. Run it whenever `website/` UI/content/layout or `template/` routes/components/browser contracts change.

## Commands

```sh
pnpm verify:light      # docs/copy tier
pnpm verify:standard   # scoped code tier (Gate 1 + website test/build)
pnpm verify:release    # pre-release tier (Standard + website E2E + Gate 3)
pnpm verify:smoke      # Gate 3 alone (Launch render integration + generated starter)
```

Each script reuses existing npm scripts (`release:check`, `test`, website `test`/`build`/`test:e2e`, `create:starter`) and propagates failures with non-zero exit codes; CI and release workflow behavior is unchanged. Root test runs use `node --test --test-reporter=dot` for compact output with identical tests and exit codes.

## Reporting & Context Rules

- Report only failed items and summary counts from gate runs; never paste full logs.
- Read large docs such as [START.md](../START.md) (160 KB+) by section/heading only, never whole-file.
- If a gate fails, fix the failure and rerun the affected tier; do not downgrade the tier to get green.
