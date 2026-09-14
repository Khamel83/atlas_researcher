# LLM-OVERVIEW — atlas_researcher
> Current compressed briefing. Updated 2026-09-13. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Atlas Researcher is a Next.js 15 multi-agent AI research system that executes structured research workflows using OpenRouter LLM endpoints. It breaks down complex queries into subtopics, searches for sources, evaluates source credibility, and synthesizes comprehensive markdown reports with citation tracking and progressive state saving.

## Machine & Host Ownership
- **Homelab project contract (`homelab.yaml`)**: Registered as service `atlas-researcher` (`lifecycle: development`, `owner: homelab`).
- **Production Host**: Target host is unspecified (`unknown`), managed unit `atlas-researcher`, observability routed to `homelab-api:/observations`.
- **No additional host metadata**: No multi-host deployment topology is defined in active configuration files.

## What is actually built
- **Core Framework & Runtime**: Built with Next.js `15.5.4` (App Router), React `19.1.0`, Tailwind CSS `v4`, DOMPurify, and Marked for rendering reports. Configured with `--turbopack` builds (`next.config.ts` bypasses TypeScript and ESLint build errors).
- **Multi-Agent Pipeline**:
  - `PlannerAgent` (`src/lib/agents/planner.ts`): Deconstructs questions into structured research subtopics.
  - `SearcherAgent` (`src/lib/agents/searcher.ts`): Queries web search endpoints to collect raw source data.
  - `EvaluatorAgent` (`src/lib/agents/evaluator.ts`): Assesses source credibility and extracts pertinent information (`EvaluationResult[]`).
  - `SynthesizerAgent` (`src/lib/agents/synthesizer.ts`): Compiles findings into full research reports with section generation, key findings, and citation lists.
- **LLM Routing & Client**:
  - `src/lib/openrouter.ts`: OpenRouter API client for dynamic LLM requests.
  - `src/lib/models.ts`: Dynamic model routing strategy (`modelRouter`) supporting free/upgraded LLM tiers.
- **Session & Storage Management**:
  - `src/lib/research-session.ts`: Manages session lifecycle (`pending`, `planning`, `searching`, `evaluating`, `synthesizing`, `completed`, `failed`), progressive phase snapshots, token counts, and source stats.
  - `src/lib/storage.ts` & `src/lib/storage-vercel.ts`: Local filesystem storage targeting `public/reports/index.json` alongside Vercel-compatible storage abstractions.
- **API Endpoints**:
  - `POST /api/research`: Initiates research execution stream, handling normal (10 sources/subtopic) vs. max (30+ sources/subtopic) modes.
  - `GET /api/reports`: Lists saved reports with pagination limit check (`<= 100`).
  - `GET /api/reports/[filename]`: Retrieves specific markdown report contents and metadata with filename pattern validation (`/^[\d\w\-_]+\.md$/`).
- **Helper Scripts**:
  - `start-production.sh`: Production startup helper script.
  - `bin/setup-1password-service.sh`, `bin/setup-archon.sh`: Infrastructure bootstrap scripts.

## Canonical entry points
- **Development Server**: `npm run dev` (`next dev --turbopack`)
- **Production Build**: `npm run build` (`next build --turbopack`)
- **Production Start**: `npm run start` (`next start`)
- **Linter**: `npm run lint` (`eslint`)
- **API Entry Routes**: `src/app/api/research/route.ts`, `src/app/api/reports/route.ts`
