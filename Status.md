# Status, release history and architecture overview

Repository: [noetl/gui](https://github.com/noetl/gui). Sources for this page: `README.md`, `CHANGELOG.md`, `package.json`, `Dockerfile`, `nginx.conf`, `.releaserc.json`, `.github/workflows/*`, `src/` and `landing/`.

## 1. Status as of Dec 12 2026 (PST)

| Item | Value |
|---|---|
| Latest release | [v1.16.0](https://github.com/noetl/gui/releases/tag/v1.16.0), Dec 12 2026, 11:31 PM PST (git tag and CHANGELOG date are UTC: 2026-12-13) |
| `main` HEAD | `fdeb388` chore(release): version 1.16.0 |
| `package.json` version | 1.16.0 |
| Open PRs | none |
| Open issues | one: [#15](https://github.com/noetl/gui/issues/15) |

Issue #15 is mostly implemented on the GUI side. Done: playbook run dialog, schema-driven form, `exposed_in_ui` gating (via `ui_schema`), markdown description, terminal step output in the result panel (falls back to the latest `step.exit`, hidden on failed runs, capped at 20,000 characters), playbooks paging (`--page`, `--limit`), and the result panel following the gateway per-execution event stream with polling as fallback (PR #61, v1.16.0). Still open: Mcp tab, add-MCP-server wizard, `# ui:` directives (server side).

Recent merges (newest first):

- PR #61 `feat(catalog)`: follow run results over the gateway execution stream, polling as fallback. Released as v1.16.0.
- PR #60 `test(catalog)`: tighten the result panel render assertions (no release).
- PR #59 `test(catalog)`: render tests for the run result panel (no release).
- PR #58 `fix(catalog)`: hide the terminal step output on failed runs and cap its size. Released as v1.15.1.
- PR #57 `ci`: the arm64 build script picks up the Spark registries config automatically (no release).
- PR #56 `ci`: release image is built for `linux/amd64` only; native arm64 build script for the Spark box (no release).
- PR #55 `feat(prompt)`: paging for the `playbooks` terminal command. Released as v1.15.0.
- PR #54 `feat(catalog)`: terminal step output in the run result panel. Released as v1.14.0.
- PR #53 `feat(catalog)`: block the run form when `exposed_in_ui` is false, render the description as markdown. Tagged v1.13.0 (see image state below).

### Image state on ghcr.io/noetl/gui (checked Dec 12 2026, 11:37 PM PST)

| Tag | Platforms |
|---|---|
| `v1.16.0`, `1.16.0`, `1.16`, `1`, `latest` | amd64 + arm64 |
| `v1.15.1`, `1.15.1`, `v1.15.0`, `v1.14.0` | amd64 + arm64 |
| `1.15` | amd64 only (superseded by `1.16`) |
| `v1.13.0`, `1.13` | no image, intentionally skipped (owner decision, Dec 12 2026). The original multi-arch build hung in QEMU and was cancelled |

arm64 policy (owner-approved Dec 12 2026): after every release, run the CI amd64 build, then `scripts/build-arm64-spark.sh <vX.Y.Z> --aliases` on the Spark box, which adds arm64 to the version tags and to `latest`, `<major>` and `<major>.<minor>`. `v1.13.0` is not built.

### Result panel and the event stream

Since PR [#61](https://github.com/noetl/gui/pull/61) (v1.16.0) the run dialog subscribes, in gateway mode, to the gateway's per-execution stream `GET /events/executions/{execution_id}` ([noetl/gateway#75](https://github.com/noetl/gateway/pull/75)). The stream is used as a signal: each `playbook/state` frame triggers a `GET /executions/{id}` fetch, so the panel still renders the full REST execution and the failed-run and 20,000-character rules are unchanged. It falls back to the 2 second polling on `stream/end`, a stream error (older gateway, refusals), 75 seconds without frames or pings, and always polls in direct mode. One 5 minute deadline covers the run.

## 2. Release history

All releases: <https://github.com/noetl/gui/releases>. Patch releases are grouped under their minor version.

| Minor | Date (CHANGELOG) | Added | Patch releases |
|---|---|---|---|
| 1.0 | 2026-03-02 | Initial import of the GUI app with image release automation | 1.0.1 to 1.0.7: drop build-time gateway env from Dockerfile, `build_on_release` workflow and semantic-release config, canonical workload/status execution APIs, terminal workspace panes, Kubernetes MCP terminal |
| 1.1 | 2026-04-27 | MCP terminal commands routed through agents | 1.1.1: remove direct MCP proxy from GUI; 1.1.2: quieter nginx and login logs |
| 1.2 | 2026-04-28 | Dark and light themes rebuilt around a nushell.sh look | none |
| 1.3 | 2026-04-29 | Catalog playbook run dialog backed by `/ui_schema` | 1.3.1: review follow-up on #16; 1.3.2: action-chip labels on one line |
| 1.4 | 2026-04-30 | Generic MCP workspace calls in the prompt | 1.4.1: MCP tools as terminal tables; 1.4.2: prefer latest MCP terminal agents |
| 1.5 | 2026-05-04 | Bare route names work as `cd <route>` shortcuts | none |
| 1.6 | 2026-05-04 | GatewayAssistant clickable connection diagnostic popover | none |
| 1.7 | 2026-05-04 | GatewayAssistant direct-mode submit path (no gateway required) | none |
| 1.8 | 2026-05-08 | Widget renderer for NoetlPrompt | none |
| 1.9 | 2026-05-09 | Rewrite localhost API base for LAN access; auto-render widgets after run | 1.9.1: pass catalog version from prompt `run` |
| 1.10 | 2026-05-09 | `travel` verb in prompt, widget render in travel canvas | 1.10.1 to 1.10.4: travel agent playbook path, canvas form submit, in-place reruns, button click propagation |
| 1.11 | 2026-05-10 | `app:form` button template substitution with `{fieldId}` placeholders | 1.11.1: recover credential View/Edit for pre-wallet records |
| 1.12 | 2026-09-24 | EHDB record browser and playbook pre-flight; noetl.ai landing site (simulated demo, waitlist, feedback, showcase tiles, text to playbook) | 1.12.1, 1.12.2: landing layout and questionnaire fixes; 1.12.3: designer retired tool kinds; 1.12.4: catalog latest version only |
| 1.13 | 2026-12-06 | Run form blocked when `exposed_in_ui` is false; markdown description (#53). No image was published | none |
| 1.14 | 2026-12-07 | Terminal step output in the run result panel (#54) | none |
| 1.15 | 2026-12-08 | `--page` / `--limit` for the `playbooks` terminal command (#55) | 1.15.1: hide step output on failed runs, cap result size (#58) |
| 1.16 | 2026-12-13 | Result panel follows the gateway execution event stream, polling as fallback (#61) | none |

### How releases work

- **semantic-release** runs on pushes to `main` (`.releaserc.json`: `branches: ["main"]`). Plugins: `commit-analyzer` and `release-notes-generator` with the `conventionalcommits` preset, `github`, `changelog` (writes `CHANGELOG.md`), `exec` (`npm version <next> --no-git-tag-version`), and `git` (commits `package.json`, `package-lock.json`, `CHANGELOG.md` as `chore(release): version X [skip ci]`).
- No custom `releaseRules` are configured, so the preset defaults apply: `feat:` gives a minor release, `fix:` a patch release. `refactor:`, `docs:`, `chore:` and similar types do not create a release or a CHANGELOG entry.
- Workflows in `.github/workflows/`:
  - `validate.yml` ("Validate GUI"): on every pull request and push to `main`. Node 20, `npm ci`, `npm run type-check`, `npm run build`, then a Docker Buildx build of the `Dockerfile` without push (tag `noetl/gui:validate-<sha>`). Timeout 15 minutes.
  - `release.yml` ("Semantic Release"): on push to `main`. Creates a GitHub App token from `SEMANTIC_RELEASE_APP_ID` / `SEMANTIC_RELEASE_PRIVATE_KEY` and runs `cycjimmy/semantic-release-action@v4` with semantic-release 24.2.3. This creates the tag `v<version>` and the GitHub Release.
  - `build_on_release.yml` ("Build image on Release"): on a published GitHub Release, or manual `workflow_dispatch` with a `version` input (for example `v1.2.3`). Since PR [#56](https://github.com/noetl/gui/pull/56) it builds `linux/amd64` only (no QEMU) and pushes to `ghcr.io/noetl/gui` with tags `v<version>`, `<version>`, `<major>.<minor>`, `<major>`, plus `latest` on release events only. Passes `APP_VERSION` as a build arg, uses the GitHub Actions cache (scope `gui-image`), timeout 60 minutes. A manual dispatch for an old version also moves `<major>.<minor>` and `<major>`, so avoid it for old tags.
  - **arm64 image:** built natively on the Spark box by `scripts/build-arm64-spark.sh <tag> [--aliases]` (rootless podman, token piped over ssh stdin, never on a command line). It pushes `<tag>-arm64` and `<tag>-amd64`, verifies a staged `<tag>-multiarch` list, then promotes `<version>` and `v<version>` (plus `<major>.<minor>`, `<major>` and `latest` with `--aliases`, newest release only). Until it runs for a release, that release's tags are amd64-only. See the README section "arm64 image (Spark box)".

## 3. Architecture overview

### Tech stack (from `package.json`)

| Area | Package | Version range |
|---|---|---|
| UI | `react`, `react-dom` | ^18.3.1 |
| Routing | `react-router-dom` | ^6.26.0 |
| Components | `antd` / `@ant-design/icons` | ^5.19.1 / ^6.0.0 |
| Code editor | `@monaco-editor/react` | ^4.7.0 |
| Flow graphs | `@xyflow/react` | ^12.8.2 |
| HTTP, YAML | `axios`, `js-yaml` | ^1.12.0, ^4.1.0 |
| Build | `vite`, `@vitejs/plugin-react`, `typescript`, `less` | ^7.0.8, ^4.3.1, ^5.5.0, ^4.2.1 |
| Tests | `vitest` | ^4.1.5 |

Container: `node:20-alpine` build stage, `nginx:1.27-alpine` runtime stage, listening on port 8080.

### Source layout

- `src/main.tsx`: app shell, router, theme, terminal/dashboard split panes, role-based menu.
- `src/components/`: `Catalog.tsx`, `Credentials.tsx`, `Editor.tsx`, `EhdbRecords.tsx`, `Execution.tsx`, `ExecutionDetail.tsx`, `FlowVisualization.tsx`, `GatewayAssistant.tsx`, `GatewayLogin.tsx`, `NoetlPrompt.tsx`, `PlaybookDesigner.tsx`, `PlaybookRunDialog.tsx`, `PlaybookTestLab.tsx`, `UserManagement.tsx`, `ViewToolbarContext.tsx`, `WidgetRenderer.tsx`, `types.ts`.
- `src/components/nodes/`: designer node types (`duckdbnode`, `endnode`, `httpnode`, `loopnode`, `playbooksnode`, `postgresnode`, `pythonnode`, `startnode`, `workbooknode`), registered via `src/components/nodeTypes/`.
- `src/components/widgets/`: widget renderer and 36 `App*` widgets (forms, tables, markdown, carousel, quiz and others).
- `src/services/`: `api.ts`, `api.types.ts`, `gatewayAuth.ts`, `gatewayBaseUrl.ts`, `runtimeEnv.ts`, `catalogVersions.ts`, `playbookPreflight.ts`, `agentResult.ts`, `ehdb.types.ts`, plus vitest files (`*.test.ts`).
- `src/types/`, `src/styles/` (per-view CSS), `static/css/main.css` (theme variables).

### Talking to the backend

- **Gateway mode** (default): API base is `<gateway>/noetl`. The gateway URL comes from `VITE_GATEWAY_URL`; otherwise `http://localhost:8090` on a local host, or a `gateway.<zone>` hostname inferred from the browser host.
- **Direct mode** (`VITE_API_MODE=direct`): calls the NoETL server at `<VITE_API_BASE_URL>/api`, default `http://localhost:8082`, or the page origin on a non-local host.
- Localhost API URLs are rewritten for LAN access when the page is opened from another host (v1.9.0).
- **Runtime env injection**: `docker/env.sh` runs at container start, writes `/env-config.js` defining `window.__NOETL_ENV__`, and adds a cache-busting query to its script tag in `index.html`. `src/services/runtimeEnv.ts` (`readAppEnv`) reads that object first and falls back to Vite build-time `import.meta.env`. Variables: `VITE_API_MODE`, `VITE_API_BASE_URL`, `VITE_ALLOW_SKIP_AUTH`, `VITE_GATEWAY_URL`, `VITE_AUTH0_DOMAIN`, `VITE_AUTH0_CLIENT_ID`, `VITE_AUTH0_REDIRECT_URI`, `VITE_APP_VERSION`.
- **nginx** (`nginx.conf`) serves static files only, with SPA fallback to `index.html` and `no-store` caching for `/env-config.js`. It does not proxy API traffic; the browser calls the gateway or server directly.
- The GUI never calls MCP servers directly. MCP terminal commands discover registered catalog resources and launch NoETL agent playbooks.

### Auth and roles

Login goes through the gateway with Auth0 settings (`GatewayLogin.tsx`, `gatewayAuth.ts`). `VITE_ALLOW_SKIP_AUTH` allows skipping login on local/private hosts. Two roles: **admin** sees everything (catalog, execution, records, edit, secrets, users); a **regular user** sees only `/travel` (GatewayAssistant).

### Main screens

- **Catalog** (`/catalog`): playbook list (latest version per path), run dialog with schema form (`PlaybookRunDialog.tsx`).
- **Editor** (`/editor`): Monaco editor plus `PlaybookDesigner.tsx` / `FlowVisualization.tsx` on xyflow.
- **Execution** (`/execution`, `/execution/:id`): execution list and detail.
- **Records** (`/ehdb`): EHDB record browser.
- **Secrets** (`/credentials`) and **Users** (`/users`).
- **GatewayAssistant** (`/travel`): assistant/canvas, works in gateway or direct mode.
- **NoetlPrompt**: terminal pane above the dashboard. Verbs include `help`, `ls`, `cd`, `open`, `context`, `status`, `tools`, `call`, `mcp` (`discover`, `register`, `status`, `tools`), `kube`/`kubectl`, `playbooks`/`catalog`, `executions`/`ps`, `run`, `rerun`, `stop`, `report`, `fix`/`diagnose`, `travel`, `clear`. MCP workspaces live under `/mcp/<name>`.
- **Widgets**: `WidgetRenderer` renders widget payloads from playbook results in the prompt and canvas.

### landing/ (noetl.ai)

A separate static site for the public noetl.ai page: simulated demos, text to playbook, waitlist and feedback questionnaires. Plain files in `landing/public/` (no bundler) and Cloudflare Pages Functions in `landing/functions/api/` writing to a KV namespace. It is deployed with `wrangler pages deploy` (after `./stamp.sh`) to its own Pages project, not through the GUI image. It does not bundle the GUI and makes no calls to the NoETL control plane. Landing fixes still go through the repo's semantic-release, which is why v1.12.0 to v1.12.2 are mostly landing changes.

### Local development

```bash
npm ci
npm run dev          # Vite on http://localhost:3001, gateway mode, http://localhost:8090
npm run dev:kind     # direct mode, skip auth, server at http://localhost:8082
npm run type-check   # tsc --noEmit
npm test             # vitest run
npm run build        # output in dist/
```

## Known gaps

- [#15](https://github.com/noetl/gui/issues/15): Mcp tab, add-MCP-server wizard, `# ui:` directives.
