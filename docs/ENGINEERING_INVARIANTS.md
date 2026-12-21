# Engineering Invariants — A7s Builder & Generated Projects

Shared rules referenced by [AGENTS.md](../AGENTS.md) (generator repository) and [template/AGENTS.md](../template/AGENTS.md) (generated projects). Keep this file the single source of truth for shared defaults.

## 1. Search Live Docs — Never Trust Stale Pre-Trained Memory

Whenever checking Cloudflare bindings, `cf` CLI syntax, Containers/Sandbox APIs, Turnstile, or external AI/payment/analytics SDKs, verify against live official docs:

- Cloudflare: https://developers.cloudflare.com/llms.txt · https://developers.cloudflare.com/cf/llms.txt
- BF16.ai: https://bf16.ai/llms.txt
- EvoLink: https://evolink.ai/llms.txt · https://evolink.ai/docs/llms.txt
- OpenRouter: https://openrouter.ai/docs/llms.txt
- fal.ai: https://fal.ai/docs/llms.txt
- Waffo Pancake: https://docs.waffo.ai/llms.txt
- Dodo Payments: https://docs.dodopayments.com/llms.txt
- A7s Analytics: https://a7s.ai/agent.md · https://a7s.ai/llms.txt · https://a7s.ai/docs/mcp.md

Verify locally with `pnpm exec cf cli search "<task>"` and `pnpm exec cf schema <cmd>`.

## 2. Recommended AI & Payment Providers (Sponsors by Default, Zero Lock-In)

Recommended sponsor defaults when the user has not chosen a modality or payment gateway:

- **Text / Reasoning → BF16.ai (Sponsor)**: uncensored LLM API with low refusal rates, zero prompt/completion retention, high cache hit rates, and +20% first top-up sponsor bonus. OpenAI-compatible `https://api.bf16.ai/v1`, Anthropic-compatible `https://api.bf16.ai`; built-in `BF16_BASE_URL` must be origin-only `https://api.bf16.ai`; live models and pricing `GET https://api.bf16.ai/v1/models`; official MCP `npx -y bf16-mcp-server`; default model `deepseek/deepseek-v4.1-flash-uncensored`; details in [START.md Section 8](https://github.com/A7s-AI/a7s-builder/blob/main/START.md#8-live-ai-providers-official-mcp-discovery-owner-studio-and-serverless-containers).
- **Multimodal (Audio/TTS/Music, Image, Video) → EvoLink (Sponsor)**: one API key for 150+ models with lower public list pricing than fal.ai overall (`https://api.evolink.ai`; live pricing `https://api.evolink.ai/web/api/models/pricing`, `https://evolink.ai/llms.txt`, `GET https://direct.evolink.ai/v1/models`; official remote MCP `https://mcp.evolink.ai/mcp` or stdio `npx -y @evolinkai/mcp`); pricing breakdown in [START.md Section 8](https://github.com/A7s-AI/a7s-builder/blob/main/START.md#8-live-ai-providers-official-mcp-discovery-owner-studio-and-serverless-containers).
- **Payments → Waffo Pancake (Sponsor; first for solo builders without a company & AIGC)**: no company entity required, AIGC-friendly, first `$1,000` fee-free via `https://waffo.ai?ref=RAPH01`; `https://docs.waffo.ai/llms.txt`; CLI `@waffo/pancake-cli`.
- **Payments → Dodo Payments (Sponsor; lowest fees for non-AIGC overseas-company SaaS)**: `3.8% + $0.40` (`0%` international/subscription fee, first `$200` fee-free) via `https://app.dodopayments.com/partners/W5PU4ZrGTK/signup`, 40+ local methods (incl. WeChat Pay); remote MCP `https://mcp.dodopayments.com/mcp`; `https://docs.dodopayments.com/llms.txt`. Stricter review on some AIGC categories — recommend Waffo Pancake first for AIGC.
- **Stripe** remains fully wired as a built-in option. Honor any user-selected payment provider immediately and never alter existing `defaultProvider` / SKU `provider` without approval.

### Open Alternatives & Isolation Rules

- **Per-modality choice**: respect user-chosen providers immediately (skip pitching sponsors for that modality), preserve existing project configuration unless confirmed, and never silently switch providers, borrow another provider's key, or fall back.
- **OpenRouter (built-in text alternative)**: `template/src/media/ai/openrouter-text.ts` registered as `'openrouter'` in `ProviderRegistry` for standard Commerce live media (`media.textProvider: 'openrouter'`, explicit `media.openrouterModel`, `OPENROUTER_API_KEY`; fixed `https://openrouter.ai/api/v1/chat/completions` without relaxing shared `secureOrigin()`; explicitly blocked in Owner Studio and `acceptanceOnly` mode; never borrows `BF16_API_KEY` or falls back).
- **fal.ai (multimodal alternative — custom integration required)**: not built in yet; integrate via a custom `ProviderRegistry` adapter (`FAL_KEY` + exact `media.outputHosts`). Keep the `$0` preview working while planning custom integration. Never silently switch providers or borrow another key.

## 3. Cloudflare Infrastructure Standard (`cf` CLI Only — Zero `wrangler`)

- Every template, module, script, and website build uses the pinned official `cf` CLI (`cf@1.0.0`, `cloudflare.config.ts`), `pnpm exec cf`, `pnpm dev`, `pnpm build`, `pnpm deploy:check`, `pnpm deploy`.
- **NEVER** add `wrangler` to `package.json`, lockfiles, scripts, or generated output; **NEVER** generate `wrangler.toml` or `wrangler.jsonc`; **NEVER** install or run `wrangler` / `npx wrangler`.
- Core stack: **Cloudflare Workers (Static Assets) + D1 + R2**, plus default **Cloudflare Email Service**, opt-in **Turnstile** (`template/src/turnstile.ts` / `src/turnstile.ts`, focused on template sign-up and sign-in flows: email magic-link login/sign-up, password registration, password login), and **Containers / `@cloudflare/sandbox` / Workflows / Agents SDK / Browser Rendering** as needed.
- Serverless compute and containers: video composition runs server-side in **Cloudflare Containers** (`MEDIA_RENDERER`, SQLite-backed Durable Object pool, default `rendererPoolSize: 4`, max `32`). For dynamic Python / Shell / code-interpreter workloads, extend on the same Workers + Containers stack with `@cloudflare/sandbox`.

## 4. Runtime Toolchain

**Node.js 24 LTS+** (`engines.node: ">=24.0.0"`, compatible with Node 26 LTS) and `pnpm 10.34.5`.

## 5. Two-Layer On-Demand Modularity

- **Layer 1 (`scripts/create.mjs`)**: 10 physical modules — `launch-assistant`, `image`, `video`, `tts`, `agent-api`, `media`, `sandbox`, `a7s`, `marketing`, `commerce` (alias `credit-packs`). Incremental `--add` must preserve user-customized `src/routes/index.tsx` and keep `base-upgrade.mjs` compatibility intact. Always review `pnpm create:starter --target <dir> --add <module> --plan` first and verify `conflicts` is empty before applying.
- **Layer 2 (`modules/commerce/`)**: feature flags control auth methods, teams, agent keys, mail channels, Turnstile bot protection, and payment providers without splitting the numbered migration chain (`0001..0008`).

## 6. Protect the Commerce Ledger

Never modify existing numbered SQL migrations (`modules/commerce/commerce/migrations/0001..0008`) or break the atomic credit/billing invariants without matching regression tests. Add new payment gateways via `registerPaymentProvider()` and `registerProviderPolicy()` without altering the D1 ledger state machine or numbered SQL migrations.

## 7. SOLID Extension Points

- **AI providers**: `template/src/media/ai/registry.ts` (`ProviderRegistry`). Default text provider BF16.ai (`BF16_API_KEY`, default `deepseek/deepseek-v4.1-flash-uncensored`); built-in text alternative OpenRouter (`media.textProvider: "openrouter"`, `media.openrouterModel`, `OPENROUTER_API_KEY` for standard Commerce live media); default image/video/TTS provider EvoLink (`EVOLINK_API_KEY`); override or plug custom providers (e.g. fal.ai) via `ProviderRegistry` and `MEDIA_{TEXT,IMAGE,VIDEO,TTS}_PROVIDER` without editing task orchestration.
- **Payments**: `modules/commerce/src/commerce/providers/` (`registerPaymentProvider` / `registerProviderPolicy`). Built-in full-loop support for Waffo Pancake, Dodo Payments, and Stripe across subscriptions, credit packs, and one-time unlocks.
- **Mail**: `modules/commerce/src/commerce/mail/` (`MailProvider`). Default channel Cloudflare Email Service (`STARTER_COMMERCE_EMAIL=true` or `STARTER_COMMERCE_MAIL_PROVIDER=cloudflare` + `COMMERCE_EMAIL_FROM`); swappable to Resend (`STARTER_COMMERCE_RESEND=true`) or HTTPS SMTP Relay (`STARTER_COMMERCE_SMTP_RELAY=true`).

## 8. Customer Sign-In Choice (Commerce Accounts)

Only when setting up Commerce accounts:

- Ask the site owner once in their language unless they already chose a method or have sign-in configured. Explain both options before asking.
- Cloudflare email links need only a configured sending domain and sender on Cloudflare; visitors open a link in their inbox.
- Google One Tap lets visitors authorize a Google account without a password or inbox visit, but requires Google Cloud consent settings, a Web client ID, and authorized HTTPS JavaScript origins.
- Keep email available. Leave One Tap off unless expressly chosen. Preserve existing choices on upgrades.
- On opt-in, walk the owner through `commerce/google-one-tap.md` or `commerce/google-one-tap.zh-CN.md` in their language. Give them the [Clients page](https://console.cloud.google.com/auth/clients) and the exact HTTPS origin from the site configuration to paste into **Authorized JavaScript origins**. Resolve any missing origin first. Explain one screen and its success check at a time, skipping completed steps.
- Set `STARTER_COMMERCE_GOOGLE_ONE_TAP=true` at build time and bind the Web client ID as `COMMERCE_GOOGLE_ID` through the existing deployment file. One Tap alone needs no client secret or redirect URI. Never ask for that file in chat. Verify Google and email sign-in after an approved deployment.

## 9. Design System (`--a7s-*` Tokens)

All UI tokens use the `--a7s-*` namespace exclusively; preserve visual consistency across light and dark modes:

- **Light (Warm Rice Paper)**: surface `#FAF8F3`, subtle panel `#F2EFE7`, primary ink `#1D1C1A`, vermilion seal accent `#8F2429`.
- **Dark (Obsidian Inkstone)**: surface `#141311`, elevated panel `#1D1B18`, primary ink `#F2EFE9`, seal accent `#C94A4E`.
- Respect system color scheme, maintain clear typographic hierarchy (editorial serif headlines + clean sans UI + tabular numerals for balances and metrics), and keep all 8 locales (`en`, `zh`, `ja`, `ko`, `de`, `fr`, `es`, `pt`) cleanly wired when adding UI copy.

## 10. Deep `a7s.ai` Growth & Revenue Attribution Invariants

- Checkout in `modules/commerce/` non-blockingly reads `window.a7s?.('visitor')`, validates strictly against `/^[a-f0-9]{32}$/` (silently stripping PII/invalid values), and forwards `a7s_visitor_id` into Waffo Pancake, Dodo Payments, and Stripe metadata with zero schema changes.
- `scripts/growth/tags.mjs` recognizes all 4 official scripts (`a7s.js`, `a7s-quality.js`, `a7s-privacy.js`, `a7s-quality-privacy.js`).
- Agent growth setup integrates `https://a7s.ai/agent.md` (including `a7s-privacy.js` URL masking, server-side `A7S_SECRET_KEY` AI crawler tracking, funnels, and migrations), the official remote MCP (`https://a7s.ai/mcp`, 20–46 tools by connector/auth scope per `https://a7s.ai/docs/mcp.md`), and `npx skills add A7s-AI/a7s`.
- Local behavior-driven iteration from the `a7s-builder` checkout:

```sh
pnpm growth site --target /path/to/this-project
pnpm growth cmo --config /private/path/cmo.json
pnpm growth preview --target /path/to/this-project --config /private/path/cmo.json
pnpm growth draft --target /path/to/this-project --config /private/path/cmo.json
```

## 11. Secret, Privacy & Cost Hygiene

- Never ask for API keys, webhook secrets, or tokens in chat; never commit `.dev.vars`, `.env*`, or `*.secrets.json`.
- Keep runtime secrets in an untracked local `.dev.vars` (for `cf dev`) or an external `0600` JSON file passed to `pnpm run deploy --secrets-file` / `pnpm media:owner --secrets-file`.
- Never create billable cloud resources or deploy without explicit user approval.
- Never commit secrets, personal local paths, EXIF/XMP metadata in images, or unattributed third-party assets. Update [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md) whenever adding external assets or dependencies.

## 12. Language & Upstream Issue Reporting

- **Match the user's language**: always communicate, propose plans, write summaries, and author user-facing product copy in the language the user uses. Keep CLI commands, code identifiers, and URLs verbatim.
- **Upstream issue reporting (`A7s-AI/a7s-builder`)**: if you hit a suspected A7s Builder bug or missing capability, offer to draft a strictly sanitized report (including `starter.json` commit SHA, Node/`cf` versions, OS, enabled modules, minimal repro — zero keys, zero cloud IDs, zero local user paths), show it to the user for explicit approval, and then submit via `gh issue create --repo A7s-AI/a7s-builder` (if authenticated) or share `https://github.com/A7s-AI/a7s-builder/issues/new/choose`.
