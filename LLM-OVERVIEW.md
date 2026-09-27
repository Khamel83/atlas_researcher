<!-- janitor:begin:overview -->
<!-- janitor:fingerprint:overview sha256=f81fdf4103d79a84ff83b3ee204b4583d119dd23811c728c3e8c9bfb33e8fcc1 managed=33aabf937b6b375947f3286ce9e98a4cdf853c99d2533b007fb4376c022a81e9 -->
# LLM-OVERVIEW — atlas_researcher
> Current compressed briefing. Updated 2026-09-25. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Atlas Researcher is a multi-agent AI research web application built on Next.js 15 (App Router, Turbopack) and TypeScript. It accepts research queries, executes an automated 4-stage pipeline (planning, search, credibility evaluation, and synthesis) using external AI and search APIs via OpenRouter and Perplexity, streams progress via Server-Sent Events (SSE), and outputs cited Markdown research reports. The repository also incorporates local development tooling, 1Password CLI integration, and Claude Code slash commands integrated with an Archon MCP task server and OOS shell scripts.

## Machine & Host Ownership
- **Homelab Contract (`homelab.yaml`)**:
  - Registered as `atlas-researcher` under owner `homelab` with `service` kind.
  - Lifecycle: `development`; Monitoring state: `standby`.
  - Production host and manager are marked `unknown` (target unit: `atlas-researcher`). No live deployment or verified active runtime is evidenced.
  - Health checks are unconfigured (`source: homelab-api`, `checks: []`); telemetry sinks to `homelab-api:/observations` with sanitized evidence policy.
- **Hosting Configurations**:
  - `vercel.json` provides edge rewrites, cache/security headers, and a 120-second execution limit for API routes (`app/api/**/*.ts`).
  - Checkout location documented in environment: `/Volumes/2TB_SSD/GitHub/atlas_researcher`.

## What is actually built
- **Web Frontend (`src/app/`, Next.js 15.5.4, React 19, Tailwind CSS 4)**:
  - `src/app/page.tsx`: Client application managing research initiation (`ResearchForm`), live SSE streaming progress (`ProgressDisplay`), session resume alerts, and completed report metadata cards.
  - `src/app/reports/[filename]/page.tsx`: Report viewer rendering synthesized Markdown reports using `marked` and `dompurify` (sanitized against XSS), offering report sharing and `.md` file download. Falls back from `sessionStorage` to the local API.
- **Backend API Endpoints (`src/app/api/`)**:
  - `POST /api/research`: Core streaming endpoint. Coordinates session management (`researchSessionStorage`), executes multi-phase agent tasks, and streams progress chunks (`data: ...\n\n`) over SSE.
  - `GET /api/reports`: Returns JSON listing stored reports via `ReportStorage`.
  - `GET / DELETE /api/reports/[filename]`: Fetches or deletes specific report files from storage with filename path-traversal validation.
- **Agent Orchestration & Storage (`src/lib/`)**:
  - Agents: `PlannerAgent` (subtopic decomposition), `SearcherAgent` (web queries), `EvaluatorAgent` (source quality and credibility ranking), `SynthesizerAgent` (report generation).
  - Storage adapters: `ReportStorage`, `VercelReportStorage`, and `researchSessionStorage` (tracks phase states, supports 30s auto-saves and session resumption).
- **Tooling & CLI Automation (`.claude/commands/`, `bin/`)**:
  - Archon task management integration (`.claude/commands/archon-*.md`, `bin/setup-archon.sh`).
  - Development environment and 1Password service account setup scripts (`bin/setup-1password-service.sh`).

## Canonical entry points
- **Development**: `npm run dev` (starts Next.js development server with Turbopack)
- **Production Build**: `npm run build` (builds Next.js app with Turbopack)
- **Production Start**: `npm run start` (starts built Next.js production server)
- **Linting**: `npm run lint` (runs ESLint via `eslint`)
- **Web Interface**:
  - Research Dashboard: `/` (`src/app/page.tsx`)
  - Report Viewer: `/reports/[filename]` (`src/app/reports/[filename]/page.tsx`)
- **HTTP APIs**:
  - Research Pipeline (SSE): `POST /api/research`
  - Reports Index: `GET /api/reports`
  - Report Detail / Deletion: `GET /api/reports/:filename`, `DELETE /api/reports/:filename`
- **Environment Setup Scripts**:
  - Archon Project Configuration: `./bin/setup-archon.sh`
  - 1Password Service Account Setup: `./bin/setup-1password-service.sh`
<!-- janitor:end:overview -->
