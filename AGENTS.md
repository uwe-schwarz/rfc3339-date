# Cloudflare Workers

Consult current official Cloudflare documentation for the APIs, configuration, compatibility, or limits affected by the task. Reuse relevant documentation already checked during the task; unrelated edits do not require a documentation pass.

## Docs

- https://developers.cloudflare.com/workers/
- MCP: `https://docs.mcp.cloudflare.com/mcp`

For all limits and quotas, retrieve from the product's `/platform/limits/` page. eg. `/workers/platform/limits`

## Commands

| Command | Purpose |
|---------|---------|
| `pnpm run dev` | Local development |
| `pnpm run deploy` | Deploy to Cloudflare |
| `pnpm run cf-typegen` | Generate TypeScript types (`cf workers types`) |
| `pnpm run checks` | Run all quality gates (`typecheck`, native `test`, Worker `build`) |

Worker configuration lives in `cloudflare.config.ts` (with Wrangler bundler settings in `wrangler.config.ts`); the project uses the `cf` CLI. Run `pnpm run cf-typegen` after changing bindings; generated types go to the ignored `.cloudflare/types/`.

## Required Checks Workflow

- Run focused checks while iterating, then `pnpm run checks` once against the final code or dependency state before commit or push. Reuse the result for that unchanged state; Git events alone do not require another run.
- Rerun affected checks after relevant edits. Do not commit or push with failing required checks. For documentation-only edits, validate the changed content and formatting.

## Test Requirements

- Cover new runtime behavior with automated tests when existing behavioral tests do not establish the result. Typecheck validates syntax and types; they do not prove runtime behavior.
- Do not rely on manual-only verification for new feature behavior. Avoid tests that merely mirror implementation details.

## Static Site and Maintenance

- Edit `public/` assets directly. Do not restore frontend generators, bundled fonts, styling frameworks, or test frameworks.
- Hono remains the only runtime dependency. Preserve all date, API, MCP/WebMCP, Markdown negotiation and GitHub proxy behavior.
- `pnpm run deploy` updates every dependency to its latest release (including majors) locally, validates, then uploads. Dependabot proposes weekly npm and GitHub Actions updates. Do not update dependencies or deploy from hosted CI.
- `public/openapi.json` is canonical. Run `docs:update` and `docs:check` only after contract changes; publish Scalar explicitly when documentation changes. Its pinned CLI is a separate on-demand tool.
- Use the small native contract suite for Worker changes and browser acceptance for UI changes. Asset-routing changes also require the contracts against local workerd using `RFC3339_TEST_URL`.

## Technology Usage

- Prefer the current feature set of the packages, runtimes, standards, and platform APIs this project already uses. Do not add compatibility workarounds for older versions unless a task explicitly asks for that support.
- Use semantic HTML according to the element's meaning. For inline technical text, use `<code>` for code, paths, commands, and config; `<var>` for variables, parameters, placeholders, and runtime values; `<kbd>` for user-entered input; and `<samp>` for sample output or live command/API output.

## Node.js Compatibility

https://developers.cloudflare.com/workers/runtime-apis/nodejs/

## Errors

- **Error 1102** (CPU/Memory exceeded): Retrieve limits from `/workers/platform/limits/`
- **All errors**: https://developers.cloudflare.com/workers/observability/errors/

## Product Docs

Retrieve API references and limits from:
`/kv/` · `/r2/` · `/d1/` · `/durable-objects/` · `/queues/` · `/vectorize/` · `/workers-ai/` · `/agents/`
