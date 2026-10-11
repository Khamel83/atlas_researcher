# LLM-OVERVIEW — atlas_researcher
> Current compressed briefing. Updated 2026-10-04. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is

Atlas Researcher is a Next.js 15.5.4 multi-agent AI research platform that orchestrates a four-stage pipeline (Planner → Searcher → Evaluator → Synthesizer) to produce evidence-based research reports with citations. It uses OpenRouter's free AI models for all agent operations and persists reports to a file-based storage system under `public/reports/`. The application supports progressive saving with 30-second auto-save intervals, session resumption from any pipeline phase, and two research depth modes (normal: 10 sources/subtopic, max: 30+ sources/subtopic).

## Machine & Host Ownership

No multi-host information available. The homelab.yaml contract specifies `lifecycle: development` with `monitoring.state: standby` and `runtime.production.host: unknown`, indicating no production deployment is currently active. The repository is configured for Vercel deployment (vercel.json present) but no live production host is identified in the available evidence.

## What is actually built

### Core Application Framework
- **Runtime**: Next.js 15.5.4 with Turbopack, React 19.1.0, TypeScript 5.x
- **Styling**: Tailwind CSS v4 via PostCSS
- **Build configuration**: ESLint and TypeScript errors ignored during builds (next.config.ts)
- **Deployment**: Vercel-ready with vercel.json and start-production.sh

### Multi-Agent Research Pipeline
The system implements four specialized AI agents orchestrated through `/api/research/route.ts`:

1. **PlannerAgent** (`src/lib/agents/planner.ts`): Decomposes research questions into subtopics
2. **SearcherAgent** (`src/lib/agents/searcher.ts`): Executes web search APIs to find sources
3. **EvaluatorAgent** (`src/lib/agents/evaluator.ts`): Assesses source credibility and extracts key information, returns `EvaluationResult[]`
4. **SynthesizerAgent** (`src/lib/agents/synthesizer.ts`): Generates comprehensive markdown reports with citations, returns `ResearchReport`

### API Surface
- `POST /api/research`: Main research execution endpoint. Accepts question and researchMode ('normal' | 'max'), streams progress via SSE, orchestrates the full agent pipeline
- `GET /api/reports?limit=N`: Returns paginated report index (max 100), reads from `public/reports/index.json`
- `GET /api/reports/[filename]`: Retrieves individual report content and metadata, validates filename against directory traversal

### Data Models & Storage
- **ResearchSession** (`src/lib/research-session.ts`): Tracks research state with fields for status (pending/planning/searching/evaluating/synthesizing/completed/failed), progress (0-100), currentPhase, and progressive data storage (planningResult, searchResults, evaluationResults, synthesisResult)
- **ReportStorage** (`src/lib/storage.ts`): File-based persistence using `public/reports/` directory with `index.json` for metadata. Generates timestamped filenames, tracks wordCount, models_used, query
- **VercelReportStorage** (`src/lib/storage-vercel.ts`): Alternative storage implementation for Vercel deployment (blob storage integration)
- **ReportMetadata**: filename, timestamp, query, wordCount, models_used[]

### External Integrations
- **OpenRouter** (`src/lib/openrouter.ts`): AI model API client for all agent operations
- **Model Router** (`src/lib/models.ts`): Model selection and routing logic
- **Web Search**: SearcherAgent integrates with search APIs (implementation in src/lib/agents/searcher.ts)

### Frontend Components
- Report viewer with React hooks (useEffect dependency fixes in commit history)
- Professional report styling with marked + dompurify for safe markdown rendering
- Progressive UI updates during research execution

### Session Management & Recovery
- 30-second auto-save interval
- Phase-based recovery: resume from planning, searching, evaluating, or synthesizing
- Browser timeout protection via persistent session state
- Session ID-based tracking with full state serialization

### Security & Configuration
- API key management via environment variables (security fix in commit be23f81)
- Filename validation regex to prevent directory traversal: `/^[\d\w\-_]+\.md$/`
- DOMPurify for XSS prevention in report rendering
- ESLint 9 with flat config (eslint.config.mjs)

### Homelab Integration
- homelab.yaml defines project contract with schema `homelab.project/v1`
- Monitoring state: standby
- Event sink: homelab-api:/observations
- Evidence policy: sanitized
- No required dependencies or secrets references

## Canonical entry points

- **Development**: `npm run dev` (next dev --turbopack)
- **Production build**: `npm run build` (next build --turbopack)
- **Production start**: `npm run start` (next start) or `./start-production.sh`
- **Linting**: `npm run lint` (eslint)
- **Primary API**: `POST /api/research` with JSON body `{ question: string, researchMode?: 'normal' | 'max' }`
- **Report retrieval**: `GET /api/reports` for index, `GET /api/reports/[filename]` for content
- **Configuration**: `next.config.ts`, `tsconfig.json`, `vercel.json`, `homelab.yaml`
- **Agent implementations**: `src/lib/agents/{planner,searcher,evaluator,synthesizer}.ts`
- **Storage layer**: `src/lib/storage.ts` (filesystem), `src/lib/storage-vercel.ts` (Vercel blob)
- **Session management**: `src/lib/research-session.ts`

<!-- janitor:brief-provenance
{"body_sha256": "9538abdb95a56503e816adffd304300139b511b96a8ede4d11c283d8a38bc7e1", "default_branch": "main", "generated_at": "2026-10-04T12:05:50+00:00", "input_dirty": false, "input_hashes": {"LLM-OVERVIEW.md": "be315dbcb43a85b6de8abf35a2901a8247c9263e95cf0dbeef3ea6020da12c59", "README.md": "408d63b9eb0e883debd5ba2c8d9d5e8c0f114335c0dbf481f5c063f105b87345", "homelab.yaml": "2f4a2aa1ad59c292a5f6417ffa410dfb3e24437fdc2bc7c79d3370c1d50c033e", "next.config.ts": "57b03d52838d03df817a43d1b1df65b79160679617f8749b987fde87cbc5ae1c", "package.json": "402613731120a5a5cc98d46fc9a6eb8ea33c60549bd7c99dff6bcda38813b97f", "src/app/api/reports/[filename]/route.ts": "f12ba1dfde13f192430aa3dc2458f746e2abc79dc382cbe28e04b70256d5e588", "src/app/api/reports/route.ts": "06a69b891af377888b950924a6a1d0737cd4559a4cdf4881b74ec434be1d7a62", "src/app/api/research/route.ts": "9bf5516f474868c7783ceeaed21dca80ee0cfdad28d38ed1d64c9e84d7f29deb", "src/lib/research-session.ts": "10bcc773c144d2790715eaa9f203528a9cc7e07e3781b8ca7d872bbfc2c754cf", "src/lib/storage.ts": "3b0f733632eecbd2532c1924015aabe9fb1f174f0c4a188b8e5041a9392bb1ff"}, "lifecycle": "archived", "observed_default_branch_sha": "2cd60996c7d0f445cc6ae51c5246cdbb84ff765c", "origin_repository": "Khamel83/atlas_researcher", "prompt_sha256": "0dcfcea4839fe2e278b8ffc33ad2d4fdd6df2f42e0135c1c4cce940e051b78bd", "repository": "Khamel83/atlas_researcher", "repository_id": "R_kgDOP7J-gg", "schema": "janitor.brief/v1", "source_observed_at": "2026-10-04T12:05:15+00:00", "source_sha": "3fe199d17007119397c99537beeca2497804b124", "source_status": "local_commit", "visibility": "public"}
-->
