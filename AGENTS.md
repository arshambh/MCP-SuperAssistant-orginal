# AGENTS.md

Guidance for coding agents (Codex / Cursor / Copilot / Claude Code) working in this repository. Read this before making changes.

## What this repo is

`mcp-superassistant` is a **Chrome + Firefox (Manifest V3) browser extension** that brings the Model Context Protocol (MCP) to web AI chat UIs. The AI writes a tool call as a `jsonl` block; the extension detects it, renders a compact tool card, and (on user click or auto-execute) runs the tool through a local MCP proxy server, then inserts the result back into the conversation.

Supported sites live in `chrome-extension/manifest.ts` `content_scripts` (ChatGPT, Claude, Gemini, Perplexity, Grok/X, Google AI Studio, OpenRouter, DeepSeek, T3 Chat, Mistral, GitHub Copilot, Kimi, Qwen, Z.ai, Kagi).

- **Upstream:** https://github.com/srbhptl39/MCP-SuperAssistant (MIT)
- **Built on:** the Chrome Extension Boilerplate (React + Vite + Turborepo) by Jonghakseo.

## Repository layout (pnpm + Turborepo monorepo)

```
.
├── chrome-extension/        # The extension itself
│   ├── manifest.ts          # MV3 manifest (source of truth: permissions, content_scripts, host_permissions)
│   ├── src/
│   │   ├── background/       # service worker: browser-tools, remote config (Firebase)
│   │   └── mcpclient/        # MCP client core: McpClient, PluginRegistry, transports (SSE, streamable-http, websocket)
│   ├── public/               # icons, static assets copied into the bundle
│   └── vite.config.mts
├── pages/
│   ├── content/             # per-platform content scripts / adapters (tool-call detection & rendering)
│   └── options/             # extension options page (React + Tailwind)
├── packages/                # shared workspace packages
│   ├── shared/              # hooks, HOC, logger, utils, toolCall types (shared/src/types/toolCall.ts)
│   ├── storage/             # storage abstractions (browserBridgeStorage, telemetryStorage, ...)
│   ├── ui/                  # shared React components + global.css
│   ├── dev-utils/ env/ hmr/ i18n/ module-manager/ tailwind-config/ tsconfig/ vite-config/ zipper/
├── bash-scripts/            # env setup, version bump
├── scripts/
├── turbo.json / pnpm-workspace.yaml / tsconfig.json
└── package.json             # root scripts (all real work is delegated to turbo)
```

Workspaces (`pnpm-workspace.yaml`): `chrome-extension`, `pages/*`, `packages/*`, `tests/*`.

## Prerequisites

- **Node.js >= 22.12.0** (see `engines`)
- **pnpm 9.15.1** — run `corepack enable` first

## Commands (run from repo root)

```bash
pnpm install            # install (postinstall runs build:eslint + copy_env)
pnpm dev                # dev build + watch for Chrome (CLI_CEB_DEV=true)
pnpm dev:firefox        # dev build for Firefox
pnpm build              # production build for Chrome
pnpm build:firefox      # production build for Firefox
pnpm zip                # build + zip for store upload
pnpm zip:firefox        # Firefox build + zip
pnpm type-check         # turbo type-check
pnpm lint               # turbo lint (with --fix)
pnpm lint:fix
pnpm prettier           # turbo prettier
pnpm e2e / pnpm e2e:firefox
pnpm clean              # clean bundles + turbo + node_modules
```

Output bundles go to `dist/` (turbo `outputs: ["../../dist/**", "dist/**"]`). Env vars use the `CEB_*` / `CLI_CEB_*` prefixes (declared in `turbo.json` `globalEnv`); `.env` is generated from `.example.env` by `bash-scripts/copy_env.sh`.

Load the built `dist/` via `chrome://extensions` → Developer mode → Load unpacked.

## Coding conventions

- **TypeScript** everywhere; strictness comes from `packages/tsconfig/*.json`. Don't weaken it locally.
- **ESLint (flat config)** is in `eslint.config.ts` (Airbnb TS + import + react + tailwind + prettier). **Prettier** is `.prettierrc`. Always format via `pnpm prettier` / lint-staged; don't hand-format.
- React 19 + Tailwind 3 for all UI (`pages/options`, `pages/content`, `packages/ui`). Reuse `packages/ui` components before adding new ones.
- Cross-package imports use the workspace package names (e.g. `@extension/shared`), never deep relative paths across packages.
- Keep the **content-script ↔ background ↔ MCP client** boundary typed. Shared message/tool types belong in `packages/shared/src/types/toolCall.ts` or `chrome-extension/src/mcpclient/types/`.
- **Manifest changes** (`chrome-extension/manifest.ts`) are high-impact: adding a site means adding both `host_permissions` and a `content_scripts` entry; adding a permission must be justified in the PR.
- Commits: small, focused, imperative messages. Husky + lint-staged run on commit.

## MCP / tool-call invariants

- The wire format the model emits is `jsonl` with `function_call_start` / `description` / `parameter` (repeatable) / `function_call_end` groups and incrementing `call_id`s. Don't change this contract without updating the instructions prompt and the parser in `pages/content`.
- Transport plugins implement `ITransportPlugin` (`chrome-extension/src/mcpclient/plugins/`): SSE, streamable-http, websocket. New transports must follow that interface and be registered in `PluginRegistry`.
- Tool results are JSON; errors must carry a consistent shape.
- Never execute a destructive tool without explicit user action/confirmation; auto-execute is opt-in and must respect the existing toggles.

## Telemetry & privacy (do not regress)

- Analytics fire only when `CEB_POSTHOG_KEY` and/or `CEB_GA_MEASUREMENT_ID` + `CEB_GA_API_SECRET` are set. **Local builds and forks must send nothing by default.** Do not add new outbound calls that bypass this gate.
- Never log or transmit chat content, page content, URLs, page titles, tool names/args/results. `telemetryStorage.ts` and `background/` are the only places telemetry should live.
- Keep `host_permissions` and `optional_host_permissions` (`<all_urls>` is optional) minimal and justified.

## Validation before handing off

1. `pnpm type-check` passes.
2. `pnpm lint` passes (or `lint:fix` applied).
3. `pnpm build` succeeds and the extension loads unpacked in Chrome (MV3). For manifest/permission/content-script changes, also verify in Firefox (`pnpm build:firefox`).
4. Manually exercise the changed flow: connect to a local proxy (`npx -y @srbhptl39/mcp-superassistant-proxy --config ./config.json --outputTransport sse`), trigger a tool call, run it, confirm the result inserts back into the chat.

## Don't

- Don't commit secrets, tokens, or a filled-in `.env`.
- Don't reformat unrelated files or mix a large refactor with a feature in one PR.
- Don't change the `jsonl` tool-call contract or the telemetry gate without calling it out explicitly in the PR description.

## Contributing

Fork → feature branch → clear PR against `main`. Open an issue first for large or behavior-changing work. Upstream author: Saurabh Patel (srbhptl39).
