# LLM-OVERVIEW — atlas_researcher
> Current compressed briefing. Updated 2026-09-27. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Atlas Researcher (`atlas-researcher`) is a multi-agent autonomous research application built on Next.js 15 and React 19. It accepts user research questions, decomposes them into subtopics, queries web search APIs, evaluates source credibility, and compiles citation-backed markdown research reports using OpenRouter AI model routing. The system is managed under the `homelab.project/v1` schema as a development service with features for progressive autosaving (every 30 seconds), session recovery across research phases, depth mode configuration (`normal` vs `max`), and local or Vercel-based report storage.

## Machine & Host Ownership
No multi-host deployment information is available; `homelab.yaml` records the production host and manager as `unknown` (systemd unit `atlas-researcher`), and live status probing is disabled.

## What is actually built
- **Core Runtime & Web Framework**: Next.js 15.5.4 (App Router, Turbopack enabled), React 19.1.0, TypeScript 5, and Tailwind CSS 4 (`@tailwindcss/postcss`). The Next.js configuration (`next.config.ts`) bypasses build blockers with `eslint.ignoreDuringBuilds: true` and `typescript.ignoreBuildErrors: true`.
- **Multi-Agent Pipeline (`src/lib/agents/`)**:
  - `PlannerAgent` (`src/lib/agents/planner.ts`): Breaks down input questions into structured research subtopics.
  - `SearcherAgent` (`src/lib/agents/searcher.ts`): Executes web queries to gather candidate sources, adjusting query density by mode (`normal` targets ~10 sources per subtopic; `max` targets 30+ sources per subtopic).
  - `EvaluatorAgent` (`src/lib/agents/evaluator.ts`): Assesses source credibility and filters content to extract evidence.
  - `SynthesizerAgent` (`src/lib/agents/synthesizer.ts`): Compiles findings, citations, section breakdowns, and word counts into unified markdown reports.
- **Model Routing & AI Client (`src/lib/`)**:
  - `src/lib/openrouter.ts`: Client wrapper for OpenRouter API interactions.
  - `src/lib/models.ts`: `modelRouter` for selecting and routing across available free and configured models.
- **Session & State Management (`src/lib/research-session.ts`)**:
  - `ResearchSession`: State model capturing phases (`pending`, `planning`, `searching`, `evaluating`, `synthesizing`, `completed`, `failed`), execution progress percentage, error states, and execution metadata (`totalTokens`, `modelsUsed`, `subtopicsInvestigated`, `sourcesEvaluated`).
  - Holds intermediate results (`planningResult`, `searchResults`, `evaluationResults`, `synthesisResult`) to support auto-saving every 30 seconds and mid-pipeline recovery against timeouts.
- **Storage Subsystems (`src/lib/storage.ts`, `src/lib/storage-vercel.ts`)**:
  - `ReportStorage`: Filesystem-backed storage saving markdown reports to `public/reports/` and indexing metadata (`filename`, `timestamp`, `query`, `wordCount`, `models_used`) in `public/reports/index.json`.
  - `VercelReportStorage`: Specialized adapter implementing report persistence for serverless/Vercel runtime environments.
- **HTTP API Surface (`src/app/api/`)**:
  - `POST /api/research` (`src/app/api/research/route.ts`): Orchestrates execution via `executeResearchWithProgression`, streaming real-time status and phase updates through response streams while managing progressive session persistence.
  - `GET /api/reports` (`src/app/api/reports/route.ts`): Retrieves metadata listings from `ReportStorage.getReportsIndex()`, enforcing pagination up to a maximum limit of 100. Disallows POST (405).
  - `GET /api/reports/[filename]` (`src/app/api/reports/[filename]/route.ts`): Fetches markdown content and metadata for a specific report. Uses regex validation (`/^[\d\w\-_]+\.md$/`) to prevent path traversal attacks.
- **UI & Markdown Pipeline**: Client components using `marked` (^16.3.0) for parsing markdown reports and `dompurify` (^3.2.7) for sanitizing rendered HTML output.
- **Service Integration & Configuration**:
  - `homelab.yaml`: Declares project identity `atlas-researcher`, lifecycle state `development`, monitoring on `standby`, and secret broker consumer configuration.
  - Deployment scripts: `start-production.sh`, `bin/setup-1password-service.sh`, `bin/setup-archon.sh`, and `vercel.json`.

## Canonical entry points
- **Development Server**: `npm run dev` (executes `next dev --turbopack`)
- **Production Build**: `npm run build` (executes `next build --turbopack`)
- **Production Server**: `npm run start` (executes `next start`) or `./start-production.sh`
- **Linting**: `npm run lint` (executes `eslint`)
- **Research Execution API**: `src/app/api/research/route.ts`
- **Report Index API**: `src/app/api/reports/route.ts`
- **Report Viewer API**: `src/app/api/reports/[filename]/route.ts`
- **Agent Definitions**: `src/lib/agents/planner.ts`, `src/lib/agents/searcher.ts`, `src/lib/agents/evaluator.ts`, `src/lib/agents/synthesizer.ts`
- **Contract & Deployment Specs**: `homelab.yaml`, `vercel.json`
