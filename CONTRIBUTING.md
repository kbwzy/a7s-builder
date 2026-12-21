# Contributing to A7s Builder · 参与贡献指南

Thank you for helping make **A7s Builder** better! · 感谢你为 **A7s Builder** 贡献代码、文档与反馈！

---

## English

### What We Welcome

- Bug fixes, regression tests, and edge-case hardening across `scripts/`, `template/`, `modules/`, and `website/`.
- New AI model providers (`ProviderRegistry`), payment providers (`registerPaymentProvider` / `registerProviderPolicy`), and transactional mail providers (`MailProvider`).
- Documentation improvements, translations (8 built-in locales), and developer experience enhancements.

### Architectural & Engineering Rules

1. **SOLID Strategy Extensions**: Add new AI, payment, or mail providers via the built-in registries (`template/src/media/ai/registry.ts`, `modules/commerce/src/commerce/providers/`, `modules/commerce/src/commerce/mail/`) rather than hardcoding vendor conditionals into core orchestration.
2. **Official Cloudflare `cf` CLI Only — Zero `wrangler`**:
   - All tooling, templates, tests, and scripts must use the pinned official **`cf` CLI** (`cf@1.0.0`) and `cloudflare.config.ts`.
   - **Never** add `wrangler` to dependencies, lockfiles, scripts, or generated output, and **never** commit `wrangler.toml` or `wrangler.jsonc`.
3. **Runtime Version**: Target **Node.js 24 LTS+** (`>=24.0.0`, compatible with Node 26 LTS) and `pnpm 10.34.5`.
4. **Design Tokens (`--a7s-*`)**: Keep all CSS custom properties strictly under the `--a7s-*` namespace and preserve both Light (warm rice paper `#FAF8F3` + vermilion seal `#8F2429`) and Dark (obsidian inkstone `#141311` + `#C94A4E`) themes.
5. **Protect Existing Commerce Migrations**: Never rewrite existing numbered SQL files in `modules/commerce/commerce/migrations/0001..0008`.
6. **Secret & Privacy Hygiene**: Never commit API keys, webhook secrets, personal local paths, real cloud resource IDs, or unstripped image EXIF/XMP metadata.

### Changesets & Releases

- For any user-visible change, add a card in [`.changesets/`](.changesets/README.md) with `type` (`breaking | feat | fix | docs`) and `bump` (`major | minor | patch`). Skip changesets for internal refactors, tests, or CI-only tweaks.
- Start the body with **one plain-spoken, complete English sentence** ending in `.`, `!`, or `?`, followed by a blank line and optional context or external credit (`Thanks @handle (#12).`).
- Maintainers prepare releases with `pnpm release:prepare` (preview via `--dry-run`), which updates [CHANGELOG.md](CHANGELOG.md) and synchronized version manifests. Pushing a `vX.Y.Z` tag automatically publishes the GitHub Release and deploys `builder.a7s.ai` using the official `cf` CLI.

### Local Quality Gates (Run Before Opening a PR)

Pick the smallest tier that covers the diff; see [docs/QUALITY_GATES.md](docs/QUALITY_GATES.md) for the full matrix, skip rules, and reporting guidance.

```sh
# Light — docs/copy only (no code/config/assets/tests)
pnpm verify:light      # release:check + doc/link/README/asset-header root tests

# Standard — scoped code changes (scripts/, template/, modules/, website/, tests)
pnpm verify:standard   # release:check + root tests + website install/test/build
# Also run website E2E if website UI/runtime or template browser flows changed:
pnpm --dir website test:e2e

# Release — before any release/tag or large/cross-cutting changes (never relax this gate)
pnpm verify:release    # standard + website E2E + Launch render integration + full generated-starter smoke
```

`pnpm verify:release` runs all three gates: release consistency, root tests, website generation/unit/build/E2E, `scripts/media-launch.integration.mjs`, and a full-module generated starter smoke test in a disposable directory outside the repo. Gate 3 needs Python 3, ffprobe, and FFmpeg with libass, libx264, libmp3lame, and AAC. Report only failed items and summary counts; read large docs such as [START.md](START.md) by section, never whole-file.

---

## 简体中文

### 欢迎贡献的方向

- `scripts/`、`template/`、`modules/` 与 `website/` 的缺陷修复、回归单测与健壮性加固。
- 基于内置策略注册表的新 AI 模型网关（`ProviderRegistry`）、新支付渠道（`registerPaymentProvider` / `registerProviderPolicy`）与新邮件通道（`MailProvider`）。
- 文档完善、8 语种翻译优化与开发者体验改进。

### 工程与架构红线

1. **遵循 SOLID 策略扩展**：新增模型、支付或邮件服务商时，请通过内置注册表扩展，不要把供应商分支硬编码到核心账本或任务编排逻辑中。
2. **仅使用官方 Cloudflare `cf` CLI，严禁引入 `wrangler`**：
   - 全仓统一使用锁定版本官方 `cf` CLI（`cf@1.0.0`）与 `cloudflare.config.ts`。
   - **严禁**在依赖、lockfile、脚本或生成产物中引入 `wrangler`，也不要提交 `wrangler.toml` / `wrangler.jsonc`。
3. **运行时要求**：**Node.js 24 LTS+**（兼容 Node 26 LTS，`>=24.0.0`）与 `pnpm 10.34.5`。
4. **设计令牌规范（`--a7s-*`）**：所有 CSS 变量统一使用 `--a7s-*` 命名空间，保持浅色暖白宣纸（`#FAF8F3` + `#8F2429`）与深色黑曜研墨（`#141311` + `#C94A4E`）双主题一致。
5. **保护账本迁移链**：切勿改写既有编号迁移 `modules/commerce/commerce/migrations/0001..0008`。
6. **密钥与隐私红线**：切勿在代码、Issue 或 PR 中粘贴真实 API Key、Webhook 密钥、本机个人路径、真实云端资源 ID 或带 EXIF/XMP 元数据的图片。

### 变更卡片（Changesets）与发版

- 任何对用户可见的改动，请在 [`.changesets/`](.changesets/README.md) 新增卡片（纯内部重构、测试补充或 CI 调整无需填写）。正文首行须为**单句完整、说人话的英文**（以 `.`、`!` 或 `?` 结尾），空一行后可附补充说明或外部致谢 `Thanks @handle (#12).`。
- 维护者发版时运行 `pnpm release:prepare` 更新 [CHANGELOG.md](CHANGELOG.md) 与全仓版本号，推送 `vX.Y.Z` tag 后将自动发布 GitHub Release 并通过官方 `cf` CLI 部署 `builder.a7s.ai`。

### 提交 PR 前必跑质检

请按改动类型选择最小而足够的分级（完整矩阵与跳过规则见 [docs/QUALITY_GATES.md](docs/QUALITY_GATES.md)）：

- **轻量 `pnpm verify:light`**：仅文档/文案改动（无代码、配置、资源或测试变化）。
- **标准 `pnpm verify:standard`**：`scripts/`、`template/`、`modules/`、`website/` 或测试的局部代码改动；若改到网站界面/运行时或生成项目的浏览器流程，再补跑 `pnpm --dir website test:e2e`。
- **发布 `pnpm verify:release`**：发版/打 tag 或大范围跨模块改动前必须全量通过（`release:check`、根测试、`website/` 测试构建与 E2E、`scripts/media-launch.integration.mjs`、生成完整模块的 smoke test）；**发布前门禁不得放宽**。

两项 Launch 渲染及完整模块 smoke test 需要 Python 3、ffprobe 和支持 libass、libx264、libmp3lame 及 AAC 的 FFmpeg。只回报失败项与统计数字，不要贴全量日志；大文档（如 [START.md](START.md)）按章节读，不要整篇读。

Need help or reporting a security issue? See [SECURITY.md](SECURITY.md) or email `builder@a7s.ai`.
