# Prozync AI

**Security-assistance application with conversational AI, task orchestration and isolated execution environments.**

[Web application](https://prozync-ai.vercel.app/) · [Prozync Innovations](https://prozync.in/)

Prozync AI packages a Next.js application for security-related analysis, code review and research into a conversational interface. It is designed for legitimate, authorized assessment and defensive engineering. The repository includes chat and longer-running agent workflows, session management, persistence, execution environments, and tests.

> **Project status:** A development application with a hosted web entry point. Provider integrations, paid entitlements, desktop releases and sandbox behavior depend on configuration and have not been independently verified end to end. This is not a security certification or a guarantee of findings.

## Capabilities

- Conversational support for understanding security issues and reviewing code.
- Longer-running tasks with status, cancellation, resumption and approval handling.
- Persistent conversations, messages, projects and shared chat snapshots.
- Optional isolated execution environments and a desktop/local-sandbox codebase.
- Authentication, rate limiting, account/team entitlements, billing and file-storage integrations.

Use only on assets you own or have explicit authorization to assess. Review generated findings and recommendations independently. Keep real credentials, personal information and third-party confidential data out of prompts and development fixtures.

## Architecture

```mermaid
flowchart LR
    U["User"] --> W["Next.js / React interface"]
    W --> A["Authenticated API routes"]
    A --> C["Chat handler and agent lifecycle"]
    C --> P["Model provider adapter"]
    C --> B["Background task orchestration"]
    C --> D["Convex persistence"]
    B --> D
    B -. "Configured execution" .-> S["Sandbox adapter"]
    C --> W
    A --> I["Identity, entitlements and rate limits"]
```

The web server implements request validation and streams conversation responses through the API layer. Agent lifecycle handlers coordinate work and persist state, while provider and execution concerns sit behind separate adapters. The diagram describes the main code paths rather than deployment topology.

| Layer | Implementation |
| --- | --- |
| Web | Next.js 16, React 19, TypeScript, Tailwind CSS, Radix UI |
| AI | Vercel AI SDK, OpenRouter/OpenAI client integrations, LangChain packages |
| Persistence | Convex |
| Background tasks | Trigger.dev |
| Execution | E2B integrations and local sandbox package |
| Authentication | WorkOS AuthKit, session and authorization helpers |
| Integrations | AWS S3-compatible storage, Upstash/Redis, Centrifugo, Stripe, PostHog |
| Desktop | Tauri workspace |
| Quality | Jest, Playwright, ESLint, TypeScript |

### Repository organization

| Path | Responsibility |
| --- | --- |
| [`app/`](app/) | App Router pages, interface components and API route handlers |
| [`lib/api/`](lib/api/) | Request validation, chat handling and agent lifecycle |
| [`lib/ai/`](lib/ai/) | Model adapters, tool contracts and subagent coordination |
| [`convex/`](convex/) | Schema, persistence logic and authorization-related actions |
| [`trigger/`](trigger/) | Background tasks |
| [`packages/`](packages/) | Desktop client and local runtime workspaces |
| [`e2b/`](e2b/) and [`docker/`](docker/) | Execution-environment build definitions |
| [`__tests__/`](__tests__/), [`e2e/`](e2e/) | Test suites |
| [`third_party/`](third_party/) | Vendored components and upstream metadata |

## Local development

The CI workflow uses Node.js 20 and the manifest specifies pnpm 10.33.2. Use a current Node 20 release, or a compatible supported runtime, and pnpm matching the manifest. Create separate development resources for any service-backed features; never point local testing at production.

```bash
git clone https://github.com/PreethamGowda-B/Prozync-AI.git
cd Prozync-AI
pnpm install --frozen-lockfile
cp .env.local.example .env.local
```

Fill in the relevant settings from [`.env.local.example`](.env.local.example) with credentials for your own development resources. The repository also provides an interactive `pnpm setup` command that installs dependencies and helps configure development services; inspect [`scripts/setup.ts`](scripts/setup.ts) before running it.

```bash
pnpm dev
```

The `dev` script runs the Next.js server alongside Convex development. Open [http://localhost:3000](http://localhost:3000). If running the services separately, the manifest provides `pnpm dev:next` and `pnpm dev:convex`.

### Configuration map

The following groups identify representative environment variable **names**, not secret values. Consult the template and provider documentation for the full configuration. Do not commit local environment files; values exposed through the `NEXT_PUBLIC_` prefix must not be secret.

| Area | Representative variables |
| --- | --- |
| Identity | `WORKOS_API_KEY`, `WORKOS_CLIENT_ID`, `WORKOS_COOKIE_PASSWORD`, `NEXT_PUBLIC_WORKOS_REDIRECT_URI` |
| Persistence | `CONVEX_DEPLOYMENT`, `NEXT_PUBLIC_CONVEX_URL`, `CONVEX_SERVICE_ROLE_KEY` |
| Model providers | `OPENROUTER_API_KEY`, `OPENAI_API_KEY` |
| Execution | `E2B_API_KEY`, `E2B_TEMPLATE` |
| Background tasks | `TRIGGER_PROJECT_ID`, `TRIGGER_SECRET_KEY` |
| File storage | `AWS_S3_REGION`, `AWS_S3_BUCKET_NAME`, server-side storage credentials |
| Site | `NEXT_PUBLIC_BASE_URL` |

The main API route families include chat and conversation management, the agent lifecycle, billing/team operations, identity integrations and health checks. See the source under [`app/api/`](app/api/) for the implemented request contracts; a separate public OpenAPI specification was not found.

## Testing and quality

```bash
pnpm typecheck
pnpm lint
pnpm test
pnpm test:ci
```

- The [test workflow](.github/workflows/test.yml) installs from the lockfile, type-checks and runs `test:ci`, which includes the skills synchronization check, Jest and a Node-based research runner test.
- Playwright scenarios are available through `pnpm test:e2e`; they require appropriately isolated test accounts and services.
- To validate the deployment build, use `pnpm build` with the required development or deployment configuration. The build also invokes a source-map upload script; review its configuration when running locally.

These commands describe repository-provided checks; this documentation review did not execute the application test suite or exercise live integrations.

## Deployment and engineering limitations

The configuration includes [Vercel settings](vercel.json), [Trigger.dev settings](trigger.config.ts) and separate workflows for desktop and execution-environment builds. Configure service credentials through the relevant deployment platform, use separate staging resources, and verify the full authenticated flow before publishing a release.

Priorities before describing the system as production-ready include:

- Validate authorization, tool-approval boundaries and environment isolation across the supported runtime modes.
- Verify provider fallback behavior, session lifecycle, billing, data retention and external-service configuration.
- Run the CI suite and an isolated end-to-end acceptance pass.
- Review dependency risk and repository provenance; automated tests are not a substitute for a security review.

## Attribution and licensing

The source tree contains components that retain **HackerAI** naming (including desktop/local workspace metadata). It also includes vendored Strix skills with upstream provenance in [`third_party/strix-skills/UPSTREAM.json`](third_party/strix-skills/UPSTREAM.json) and their [Apache-2.0 license](third_party/strix-skills/LICENSE). These notices should be preserved. No repository-wide license file is currently present; the third-party license is not a license for the entire application. Establish and document the upstream origin and applicable reuse rights before redistribution.

[Repository](https://github.com/PreethamGowda-B/Prozync-AI)
