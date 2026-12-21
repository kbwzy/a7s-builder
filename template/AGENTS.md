# AGENTS.md — Engineering Rules for This A7s Builder Project

This project was generated with **A7s Builder v1.1.3** (MIT, by A7s.ai, `https://github.com/A7s-AI/a7s-builder`). Follow these rules whenever you extend, test, or deploy it with **Codex**, **Orca**, **Claude Code**, **Antigravity**, or any other coding agent.

Shared defaults, URL indexes, and full checklists: [Engineering Invariants](https://github.com/A7s-AI/a7s-builder/blob/main/docs/ENGINEERING_INVARIANTS.md) · [Quality Gates](https://github.com/A7s-AI/a7s-builder/blob/main/docs/QUALITY_GATES.md). Read only the section you need; report only failed items and summary counts, never full logs; read large docs (e.g. `START.md`) by section.

## 1. Ground Rules

- **Match the User's Language**: communicate, propose plans, write summaries, and author user-facing product copy in the language the user uses. Keep CLI commands, code identifiers, and URLs verbatim.
- **Search Live Docs — Never Trust Stale Pre-Trained Memory**: verify Cloudflare (`cf` CLI, Workers, D1, R2, Containers, Sandbox SDK, Workflows, Agents SDK, Email, Turnstile) and AI/payment APIs against live official docs (Cloudflare, BF16.ai, EvoLink, OpenRouter, fal.ai, Waffo, Dodo URL index in [Engineering Invariants](https://github.com/A7s-AI/a7s-builder/blob/main/docs/ENGINEERING_INVARIANTS.md)); locally use `pnpm exec cf cli search "<task>"` / `pnpm exec cf schema <cmd>`.
- **Recommended AI & Payment Providers (Sponsors by Default, Zero Lock-In)**: defaults when undecided: **BF16.ai** (text; `BF16_API_KEY`, default `deepseek/deepseek-v4.1-flash-uncensored`), **EvoLink** (multimodal; `EVOLINK_API_KEY`, `https://api.evolink.ai`), **Waffo Pancake** (payments first for solo/AIGC), **Dodo Payments** (non-AIGC overseas-company SaaS), **Stripe** wired. Honor user-selected providers, preserve existing config unless confirmed, and **never silently switch providers, borrow another provider's key, or fall back**. OpenRouter is the built-in text alternative; fal.ai needs a custom `ProviderRegistry` adapter only (details in invariants).
- **All Infrastructure → Cloudflare (`cf` CLI Only — Never `wrangler`)**: pinned `cf@1.0.0` + `cloudflare.config.ts` only (`pnpm exec cf`, `pnpm dev/build/deploy:check/deploy`). **NEVER** install/run `wrangler` or `npx wrangler`; **NEVER** create `wrangler.toml`/`wrangler.jsonc`. Stack: **Workers (Static Assets) + D1 + R2**, **Cloudflare Email Service**, opt-in **Turnstile** (`src/turnstile.ts`, sign-up/sign-in flows), **Containers / `@cloudflare/sandbox` / Workflows / Agents SDK / Browser Rendering** as needed.
- **Runtime Toolchain**: **Node.js 24 LTS+** (Node 26 compatible, `engines.node: ">=24.0.0"`) and `pnpm 10.34.5`.
- **Secret & Cost Hygiene**: never ask for keys/secrets/tokens in chat; never commit `.dev.vars`, `.env*`, `*.secrets.json`. Keep runtime secrets in an untracked local `.dev.vars` or an external `0600` JSON file for `--secrets-file` (`pnpm run deploy` / `pnpm media:owner`). Never create billable cloud resources or deploy without explicit approval.

## 2. Architecture & SOLID Extension Points

- **AI (`src/media/ai/registry.ts`)**: default text BF16.ai; built-in text alt OpenRouter (`media.textProvider: "openrouter"`, `media.openrouterModel`, `OPENROUTER_API_KEY`; blocked in Owner Studio/`acceptanceOnly`); default image/video/TTS EvoLink. Override/plug providers via `ProviderRegistry` + `MEDIA_{TEXT,IMAGE,VIDEO,TTS}_PROVIDER` without editing orchestration.
- **Payments (`src/commerce/providers/`)**: full-loop Waffo Pancake, Dodo Payments, Stripe (subscriptions, credit packs, one-time unlocks); add gateways via `registerPaymentProvider()` / `registerProviderPolicy()` without altering the D1 ledger or `commerce/migrations/0001..0008`.
- **Customer sign-in choice** (Commerce only): ask the owner once in their language unless chosen/configured; explain email links vs Google One Tap first. Keep email, leave One Tap off unless chosen, preserve choices on upgrade. On opt-in walk through `commerce/google-one-tap.md` or `commerce/google-one-tap.zh-CN.md`; set `STARTER_COMMERCE_GOOGLE_ONE_TAP=true` at build time + `COMMERCE_GOOGLE_ID` via the existing deployment file (no client secret/redirect URI); never ask for that file in chat; verify Google/email sign-in after approved deploy. Full checklist: [Engineering Invariants](https://github.com/A7s-AI/a7s-builder/blob/main/docs/ENGINEERING_INVARIANTS.md).
- **Mail (`src/commerce/mail/`)**: default **Cloudflare Email Service** (`STARTER_COMMERCE_EMAIL=true` or `STARTER_COMMERCE_MAIL_PROVIDER=cloudflare` + `COMMERCE_EMAIL_FROM`); Resend (`STARTER_COMMERCE_RESEND=true`) or SMTP Relay (`STARTER_COMMERCE_SMTP_RELAY=true`) via `MailProvider`.
- **Containers**: video composition in **Cloudflare Containers** (`MEDIA_RENDERER`, SQLite-backed DO pool, default `rendererPoolSize: 4`, max `32`); Python/Shell/code-interpreter workloads via `@cloudflare/sandbox`.

## 3. Design System (`--a7s-*` Tokens)

Use `--a7s-*` exclusively: **Light** surface `#FAF8F3`, subtle `#F2EFE7`, ink `#1D1C1A`, accent `#8F2429`; **Dark** surface `#141311`, elevated `#1D1B18`, ink `#F2EFE9`, accent `#C94A4E`. Respect system color scheme; editorial serif headlines + clean sans UI + tabular numerals; wire all 8 locales (`en`, `zh`, `ja`, `ko`, `de`, `fr`, `es`, `pt`) for new UI copy.

## 4. Adding Modules Incrementally (`--add`)

Add optional modules without overwriting customized `src/routes/index.tsx` by running from your `a7s-builder` checkout:

```sh
cd /path/to/a7s-builder
pnpm create:starter --target /path/to/this-project --add marketing --plan
pnpm create:starter --target /path/to/this-project --add marketing
cd /path/to/this-project
pnpm install --frozen-lockfile
```

Available modules: `launch-assistant`, `image`, `video`, `tts`, `agent-api`, `media`, `sandbox`, `marketing`, `a7s`, `commerce` (alias: `credit-packs`). Review `--plan` first and verify `conflicts` is empty.

## 5. Verification, Deployment, Growth & Upstream Issues

Run inside this project directory:

```sh
pnpm run lint              # Biome
pnpm run typecheck         # route gen + tsc --noEmit
pnpm run build             # cf build
pnpm run test:core         # core runtime & Turnstile
pnpm run test:media        # when media installed
pnpm run test:commerce     # when commerce installed
pnpm run test:marketing    # when marketing installed
pnpm run test:sandbox      # when sandbox installed
pnpm run deploy:check --profile default
pnpm run deploy --profile default --remote-check --url "$ORIGIN" --secrets-file "$SECRET_FILE"
```

- Pick the smallest relevant checks for small edits; run full `pnpm test` (build + typecheck + suites + E2E) before deployment or large changes. Report only failures and summary counts; read large docs by section.
- **A7s Analytics (optional)**: payment attribution forwards validated `a7s_visitor_id` to Waffo/Dodo/Stripe metadata; follow `https://a7s.ai/agent.md`, MCP `https://a7s.ai/mcp` (20–46 tools, `https://a7s.ai/docs/mcp.md`), skills `npx skills add A7s-AI/a7s`; local `pnpm growth site|cmo|preview|draft` from `a7s-builder`. Details: [Engineering Invariants](https://github.com/A7s-AI/a7s-builder/blob/main/docs/ENGINEERING_INVARIANTS.md).
- **Upstream Issues (`A7s-AI/a7s-builder`)**: offer a sanitized draft (`starter.json` SHA, Node/`cf` versions, OS, modules, minimal repro — no keys/cloud IDs/local paths), get explicit approval, then `gh issue create --repo A7s-AI/a7s-builder` or `https://github.com/A7s-AI/a7s-builder/issues/new/choose`.

See [README.md](README.md) and [cloudflare.md](cloudflare.md) for full deployment, recovery, and testing details.
