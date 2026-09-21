# LLM-OVERVIEW — atlas_researcher
> Current compressed briefing. Updated 2026-09-19. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Atlas Researcher (`atlas_researcher` / `atlas-researcher`) is a Next.js 15 multi-agent autonomous research service. It orchestrates specialized AI agents via OpenRouter LLMs to decompose complex research questions, query web sources, assess credibility, and synthesize formatted research reports with citations. It features progressive session state management with 30-second auto-saving for phase-based recovery against browser timeouts, alongside configurable research depth modes (`normal` with 10 sources per subtopic; `max` with 30+ sources).

## Machine & Host Ownership
No multi-host information is available; configuration in `homelab.yaml` lists production host and manager as `unknown` with systemd unit `atlas-researcher`.

## What is actually built
- **Core Framework & Runtime**:
  - Next.js 15.5.4 (App Router, Turbopack enabled) on React 19.1.0 (`react`, `react-dom`) and TypeScript 5.
  - Tailwind CSS 4 using `@tailwindcss/postcss` and `postcss.config.mjs`.
  - Build configuration (`next.config.ts`) explicitly ignores ESLint errors (`eslint.ignoreDuringBuilds: true`) and TypeScript type errors (`typescript.ignoreBuildErrors: true`) during production builds.
  - Linting configured via ESLint 9 (`eslint.config.mjs`, `@eslint/eslintrc`, `eslint-config-next`).
- **Multi-Agent Pipeline Subsystem (`src/lib/agents/`)**:
  - `PlannerAgent` (`src/lib/agents/planner.ts`): Deconstructs user research prompts into discrete research subtopics.
  - `SearcherAgent` (`src/lib/agents/searcher.ts`): Executes web searches for each subtopic, retrieving 10 sources per subtopic in `normal` mode or 30+ sources in `max` mode.
  - `EvaluatorAgent` (`src/lib/agents/evaluator.ts`): Filters findings, evaluates source credibility, and extracts structured evidence into `EvaluationResult` objects.
  - `SynthesizerAgent` (`src/lib/agents/synthesizer.ts`): Merges evaluated evidence into structured `ResearchReport` artifacts containing full markdown text, word count, section breakdowns, key findings, citations, and model attribution.
- **LLM Integration & Routing Layer (`src/lib/`)**:
  - `openrouter.ts`: `createOpenRouterClient` manages HTTP communication with OpenRouter endpoints using `axios` (^1.12.2).
  - `models.ts`: `modelRouter` selects and balances routing across configured and free OpenRouter models.
- **Session & Recovery State Engine (`src/lib/research-session.ts`)**:
  - `ResearchSession` interface tracks execution lifecycle across discrete phases: `pending`, `planning`, `searching`, `evaluating`, `synthesizing`, `completed`, and `failed`.
  - `researchSessionStorage`: Manages progressive persistence of intermediate execution artifacts (`planningResult`, `searchResults`, `evaluationResults`, `synthesisResult`), automatically saving state every 30 seconds to support resuming interrupted pipelines.
  - Tracks metadata including `totalTokens`, `modelsUsed`, `subtopicsInvestigated`, and `sourcesEvaluated`.
- **Storage Layer (`src/lib/storage.ts`, `src/lib/storage-vercel.ts`)**:
  - `ReportStorage`: Local filesystem implementation. Stores generated markdown reports under `public/reports/[filename].md` and updates a centralized index at `public/reports/index.json` (`ReportsIndex` with `ReportMetadata` tracking `filename`, `timestamp`, `query`, `wordCount`, and `models_used`). Generates filenames and ensures directory and index existence.
  - `VercelReportStorage`: Cloud-compatible storage implementation for serverless/ephemeral Vercel runtime environments.
- **API Surface (`src/app/api/`)**:
  - `POST /api/research` (`src/app/api/research/route.ts`): Executes `executeResearchWithProgression`, streaming real-time Server-Sent Events (SSE) updates (`sendProgress`) across pipeline phases (`planning`, `searching`, `evaluating`, `synthesizing`).
  - `GET /api/reports` (`src/app/api/reports/route.ts`): Reads `public/reports/index.json` via `ReportStorage.getReportsIndex()`. Accepts query parameter `limit` (defaults to 10, returns HTTP 400 if `limit > 100`).
  - `POST /api/reports`: Explicitly returns HTTP 405 Method Not Allowed.
  - `GET /api/reports/[filename]` (`src/app/api/reports/[filename]/route.ts`): Retrieves a single report and its metadata. Validates filenames against `/^[\d\w\-_]+\.md$/` to prevent directory traversal; returns HTTP 400 on format failure and HTTP 404 if not found.
- **Rendering & Content Sanitization**:
  - Report rendering uses `marked` (16.3.0) for markdown parsing and `dompurify` (3.2.7) with `@types/dompurify` for XSS protection in viewer components.
- **Operations & Homelab Contract**:
  - `homelab.yaml`: Conforms to `homelab.project/v1`, registering project ID `atlas-researcher`, lifecycle `development`, monitoring state `standby`, secret broker consumer `atlas-researcher`, and event sink `homelab-api:/observations` under a sanitized evidence policy.
  - Operational scripts: `start-production.sh`, `bin/setup-1password-service.sh`, `bin/setup-archon.sh`.

## Canonical entry points
- **Development Server**: `npm run dev` (`next dev --turbopack`)
- **Production Build**: `npm run build` (`next build --turbopack`)
- **Production Run**: `npm run start` (`next start`) or `./start-production.sh`
- **Linting**: `npm run lint` (`eslint`)
- **Core HTTP Routes**:
  - `src/app/api/research/route.ts` (`POST /api/research`)
  - `src/app/api/reports/route.ts` (`GET /api/reports`)
  - `src/app/api/reports/[filename]/route.ts` (`GET /api/reports/[filename]`)
- **Operations & Service Configs**:
  - `homelab.yaml` (Homelab service contract)
  - `vercel.json` (Vercel deployment configuration)
  - `bin/setup-1password-service.sh` (1Password service credentials setup)
  - `bin/setup-archon.sh` (Archon integration setup)
