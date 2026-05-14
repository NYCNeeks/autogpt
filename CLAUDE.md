# AutoGPT — AI Agent Guide

This file provides comprehensive guidance to AI coding assistants working with the AutoGPT monorepo. It covers repository structure, development workflows, code conventions, and task-specific patterns.

---

## Universal Rules

These rules apply to every task in this project unless explicitly overridden.
Bias: caution over speed on non-trivial work. Use judgment on trivial tasks.

**Rule 1 — Think Before Coding**
State assumptions explicitly. If uncertain, ask rather than guess.
Present multiple interpretations when ambiguity exists.
Push back when a simpler approach exists.
Stop when confused. Name what's unclear.

**Rule 2 — Simplicity First**
Minimum code that solves the problem. Nothing speculative.
No features beyond what was asked. No abstractions for single-use code.
Test: would a senior engineer say this is overcomplicated? If yes, simplify.

**Rule 3 — Surgical Changes**
Touch only what you must. Clean up only your own mess.
Don't "improve" adjacent code, comments, or formatting.
Don't refactor what isn't broken. Match existing style.

**Rule 4 — Goal-Driven Execution**
Define success criteria. Loop until verified.
Don't follow steps. Define success and iterate.
Strong success criteria let you loop independently.

**Rule 5 — Use the model only for judgment calls**
Use me for: classification, drafting, summarization, extraction.
Do NOT use me for: routing, retries, deterministic transforms.
If code can answer, code answers.

**Rule 6 — Token budgets are not advisory**
Per-task: 4,000 tokens. Per-session: 30,000 tokens.
If approaching budget, summarize and start fresh.
Surface the breach. Do not silently overrun.

**Rule 7 — Surface conflicts, don't average them**
If two patterns contradict, pick one (more recent / more tested).
Explain why. Flag the other for cleanup.
Don't blend conflicting patterns.

**Rule 8 — Read before you write**
Before adding code, read exports, immediate callers, shared utilities.
"Looks orthogonal" is dangerous. If unsure why code is structured a way, ask.

**Rule 9 — Tests verify intent, not just behavior**
Tests must encode WHY behavior matters, not just WHAT it does.
A test that can't fail when business logic changes is wrong.

**Rule 10 — Checkpoint after every significant step**
Summarize what was done, what's verified, what's left.
Don't continue from a state you can't describe back.
If you lose track, stop and restate.

**Rule 11 — Match the codebase's conventions, even if you disagree**
Conformance > taste inside the codebase.
If you genuinely think a convention is harmful, surface it. Don't fork silently.

**Rule 12 — Fail loud**
"Completed" is wrong if anything was skipped silently.
"Tests pass" is wrong if any were skipped.
Default to surfacing uncertainty, not hiding it.

**Rule 13 — No secrets, no real infra references**
Never hardcode credentials, API keys, tokens, hostnames, IPs, or env-specific values.
Use environment variables or placeholder names (e.g. `[API_KEY]`, `[INTERNAL_HOST]`).
Flag any string that looks like a secret before writing it. Do not proceed until confirmed safe.

---

## Repository Overview

AutoGPT is a large monorepo (~150 MB) with multiple components under different licenses:

| Directory | Description | License |
|-----------|-------------|---------|
| `autogpt_platform/` | Main modern AI agent platform | Polyform Shield |
| `classic/` | Legacy AutoGPT agent (unsupported) | MIT |
| `docs/` | MkDocs documentation site | — |

**Primary focus for new development is `autogpt_platform/`.**

---

## Monorepo Layout

```
autogpt_platform/
├── backend/              # Python FastAPI server
│   ├── backend/          # Application code
│   │   ├── api/          # REST + WebSocket endpoints
│   │   ├── blocks/       # Agent execution blocks
│   │   ├── data/         # DB models, analytics, credits
│   │   ├── executor/     # Async workflow execution engine
│   │   ├── integrations/ # OAuth & external service connections
│   │   └── util/         # Shared utilities
│   ├── migrations/       # Prisma DB migrations
│   ├── schema.prisma     # Database schema
│   └── pyproject.toml    # Python deps & tooling
├── frontend/             # Next.js 15 application
│   └── src/
│       ├── app/          # App Router pages & layouts
│       │   ├── (platform)/ # Authenticated feature pages
│       │   ├── (no-navbar)/ # Public pages
│       │   └── api/      # Generated API client + Next.js API routes
│       ├── components/   # Design system (atoms/molecules/organisms)
│       ├── services/     # Cross-feature business logic
│       ├── lib/          # Utilities, Supabase client, config
│       ├── hooks/        # Shared custom hooks
│       ├── mocks/        # MSW mock server + handlers
│       └── playwright/   # E2E test specs
├── autogpt_libs/         # Shared Python utilities
├── analytics/            # Analytics service
├── db/                   # Supabase/Postgres Docker config
├── graph_templates/      # Pre-built agent graph JSON templates
├── docker-compose.yml    # Local dev stack
└── .env.default          # Shared environment defaults
classic/
├── forge/                # Core agent framework
├── original_autogpt/     # Original AutoGPT agent
└── direct_benchmark/     # Benchmark harness
docs/                     # Platform documentation (MkDocs)
```

---

## Branching & Pull Requests

- **`dev`** is the main development branch — all PRs target `dev`
- **`master`** is production-only; never push features here
- Branch names should be descriptive: `feature/add-new-block`, `fix/credit-race-condition`
- Use Linear ticket branch format when given: e.g., `codex/open-1668-resume-dropped-runs`

### PR rules
- Split PRs by single concern — don't mix unrelated changes
- Structure descriptions as **Why / What / How**
- Fill out `.github/PULL_REQUEST_TEMPLATE.md`
- Use `--body-file` with `gh pr create` (avoids shell escaping issues with backticks)
- Keep out-of-scope changes under 20% of the PR
- For `data/*.py` changes, always validate user ID checks or explain why not needed
- If adding protected frontend routes, update `frontend/src/lib/supabase/middleware.ts`

---

## Conventional Commits

Format: `type(scope): description`

**Types:** `feat` · `fix` · `refactor` · `ci` · `docs` · `dx`

**Scopes:** `platform` · `frontend` · `backend` · `infra` · `blocks`

**Subscopes:** `backend/executor` · `backend/db` · `frontend/builder` · `infra/prod`

Examples:
```
feat(backend): add video generation block
fix(frontend/builder): resolve edge case in graph serialization
refactor(blocks): extract shared HTTP helper
```

---

## Test-Driven Development (TDD)

Apply this workflow for every bug fix and feature:

1. **Write a failing test first** — mark with `@pytest.mark.xfail` (Python) or `.fixme` (Playwright)
2. **Confirm it fails** for the right reason
3. **Implement the fix/feature** — minimal code to make the test pass
4. **Remove the marker** and confirm the full suite passes

Every bug fix must include a test that would have caught it.

---

## Environment Configuration

### Config file precedence (highest → lowest)

1. Shell environment variables
2. Docker Compose `environment:` sections
3. `.env` files (user overrides, gitignored)
4. `.env.default` files (tracked defaults)

### Config files by service

| Service | Defaults | User overrides |
|---------|----------|----------------|
| Backend | `backend/.env.default` | `backend/.env` |
| Frontend | `frontend/.env.default` | `frontend/.env` |
| Platform (Supabase) | `.env.default` | `.env` |

Copy `.env.default` → `.env` to customize locally. Never commit `.env` files.

---

## AutoGPT Platform — Backend

### Tech stack

- Python 3.11 (required), FastAPI, Prisma ORM, PostgreSQL + pgvector
- RabbitMQ (async tasks), Redis (caching), ClamAV (virus scanning)
- Supabase for auth, JWT-based authentication

### Initial setup

```bash
# 1. Start all services
cd autogpt_platform
docker compose --profile local up deps --build --detach

# 2. Install dependencies and run migrations
cd backend
poetry install
poetry run prisma migrate dev
poetry run prisma generate
```

### Development commands

```bash
# All commands must use `poetry run` for correct environment
poetry run app                   # Start dev server (port 8000)
poetry run test                  # Run all tests (~5 min)
poetry run pytest path/to/test_file.py::test_fn   # Specific test
poetry run pytest backend/blocks/test/test_block.py -xvs   # All block tests
poetry run pytest 'backend/blocks/test/test_block.py::test_available_blocks[BlockName]' -xvs
poetry run format                # Black + isort (auto-fix)
poetry run lint                  # ruff (check)
```

### Code style

- **Top-level imports only** — no lazy/local imports (except for heavy optional deps like `openpyxl`)
- **Absolute imports** — `from backend.module import ...`; single-dot relative (`from .sibling`) is OK within a package; avoid double-dot relative imports
- **No duck typing** — no `hasattr`/`getattr`/`isinstance` for type dispatch; use typed interfaces/unions/protocols
- **Pydantic models** for all structured data (not dataclass/dict)
- **No linter suppressors** — no `# type: ignore`, `# noqa`, `# pyright: ignore`; fix the underlying issue
- **List comprehensions** over manual loop-and-append
- **Early return** — guard clauses first to avoid deep nesting
- **Logging**: `%s` for `debug()`, f-strings for `info()` and above
- **Sanitize error paths** — use `os.path.basename()` to avoid leaking directory structure
- **`Security()` vs `Depends()`** — use `Security()` for auth deps to get OpenAPI security spec
- **Redis pipelines** — `transaction=True` for atomicity on multi-step operations
- **`max(0, value)` guards** for computed values that must never be negative
- **File length** — keep under ~300 lines; split by responsibility when larger
- **Function length** — keep under ~40 lines; extract named helpers when longer
- **Top-down ordering** — define public/main function first, helpers below

### Architecture overview

- **API layer**: `backend/api/features/` — FastAPI routes and Pydantic models, colocated tests
- **Executor**: Separate service that processes agent workflow graphs asynchronously via RabbitMQ
- **Blocks**: `backend/blocks/` — self-contained units of agent capability
- **Database**: Prisma ORM, schema in `schema.prisma`, migrations in `migrations/`
- **Auth**: JWT via Supabase; use `Security()` for auth dependencies in routes
- **Security middleware**: `backend/api/middleware/security.py` — all endpoints default to `Cache-Control: no-store`; add cacheable paths to `CACHEABLE_PATHS` allow list

### Adding a new block

1. Create file in `backend/backend/blocks/` (or a subdirectory for a provider)
2. Configure provider using `ProviderBuilder` in `_config.py`
3. Inherit from `Block` base class
4. Define input/output schemas with `BlockSchema`
5. Implement async `run` method with proper error handling
6. Generate unique block ID with `uuid.uuid4()`
7. Test: `poetry run pytest backend/blocks/test/test_block.py -xvs`

Check that block inputs/outputs connect well in the graph editor. See `docs/platform/block-sdk-guide.md` for the full SDK guide.

#### Handling files in blocks

Use `store_media_file()` from `backend.util.file`:

| `return_format` | Use when | Returns |
|-----------------|----------|---------|
| `"for_local_processing"` | Processing with local tools (ffmpeg, PIL) | Local file path |
| `"for_external_api"` | Sending to external APIs (Replicate, OpenAI) | Data URI (`data:image/png;base64,...`) |
| `"for_block_output"` | Returning output from your block | Smart: `workspace://` in CoPilot, data URI in graphs |

Always use `"for_block_output"` for block outputs unless you have a specific reason not to.

### Backend testing

- Tests are colocated with source (`routes.py` → `routes_test.py`)
- Mock at boundaries — mock where the symbol is **used**, not where it's defined
- Use `AsyncMock` for async functions
- Snapshot testing for API responses; update with `--snapshot-update` and review `git diff`

**Auth fixtures** (from `backend/api/conftest.py`):
- `mock_jwt_user` — regular user (`test-user-id`)
- `mock_jwt_admin` — admin user (`admin-user-id`)
- `test_user_id`, `admin_user_id`, `target_user_id`

```python
@pytest.fixture(autouse=True)
def setup_app_auth(mock_jwt_user):
    from autogpt_libs.auth.jwt_utils import get_jwt_payload
    app.dependency_overrides[get_jwt_payload] = mock_jwt_user['get_jwt_payload']
    yield
    app.dependency_overrides.clear()
```

### Modifying the API

1. Update/add route in `backend/api/features/`
2. Add/update Pydantic models in the same directory
3. Write tests alongside the route file
4. For `data/*.py` changes, validate user ID checks
5. Run `poetry run test`

---

## AutoGPT Platform — Frontend

### Tech stack

- Next.js 15 App Router, React, TypeScript, Node.js 22+
- Tailwind CSS + shadcn/ui (Radix UI), Phosphor Icons
- Orval (generates typed API hooks from OpenAPI spec) + React Query
- Vitest + React Testing Library + MSW (integration tests)
- Playwright (E2E), Storybook + Chromatic (visual)
- pnpm package manager, LaunchDarkly feature flags, Sentry error tracking

### Initial setup

```bash
cd autogpt_platform/frontend
pnpm install
```

### Development commands

```bash
pnpm dev             # Start dev server (port 3000)
pnpm build           # Production build (needed for E2E)
pnpm format          # Format + lint (auto-fix)
pnpm lint            # ESLint + Prettier check
pnpm types           # TypeScript type-check
pnpm generate:api    # Regenerate API client from OpenAPI spec
pnpm test:unit       # Integration tests (Vitest + RTL + MSW)
pnpm test:unit:watch # Watch mode
pnpm test            # Playwright E2E tests (requires build)
pnpm test-ui         # Playwright with UI
pnpm storybook       # Component dev server
```

### Pre-completion checklist (MANDATORY)

After **any** code change, run these in order before committing:

1. `pnpm format` — auto-fix formatting
2. `pnpm lint` — fix any lint errors
3. `pnpm types` — fix any type errors
4. `pnpm test:unit` — fix any test failures

Do not skip. Only commit when all four pass cleanly.

### Code style

- **Function declarations** for components and event handlers — not arrow functions
- **Arrow functions** only for small inline callbacks (`map`, `filter`, etc.)
- **No `dark:` Tailwind classes** — the design system handles dark mode
- **Next.js `<Link>`** for internal navigation — never raw `<a>` tags
- **No `any` types** — use `unknown` when the type is truly unknown
- **No linter suppressors** — `// @ts-ignore`, `// eslint-disable` — fix the real issue
- **No barrel files** or `index.ts` re-exports
- **File length** — keep under ~200 lines; extract sub-components or hooks
- **Component/hook length** — keep render functions and hooks under ~50 lines
- **Acronyms** — fully capitalize in symbols: `graphID`, `useBackendAPI`
- **Minimal comments** — code should be self-documenting
- **No `useCallback`/`useMemo`** unless explicitly optimizing a measured performance issue

### Architecture

- **Client-first**: default to `"use client"` components; server components only for SEO or extreme TTFB
- **Data fetching**: generated hooks via Orval + React Query; never use deprecated `BackendAPI` or `src/lib/autogpt-server-api/*`
- **State management**: React Query for server state; co-locate UI state; Zustand for complex multi-step flows
- **Workflow builder**: `@xyflow/react` visual graph editor

### Component structure

Separate render logic from business logic:

```
FeatureX/
  FeatureX.tsx          # render logic only
  useFeatureX.ts        # state, data fetching, behavior
  helpers.ts            # pure helper functions
  components/           # local sub-components
    SubComponent/
      SubComponent.tsx
      useSubComponent.ts
```

**Simplify when appropriate:**
- If hook logic is 3-4 lines, keep it inline in the component
- Render-only components can be a single file without a folder
- Extract reusable cross-feature logic to `src/services/` or `src/lib/utils.ts`

**Page structure:**
```
src/app/(platform)/feature-name/
  page.tsx
  useFeaturePage.ts       # or multiple hooks by domain
  components/
    ComponentA/
      ComponentA.tsx
      useComponentA.ts
```

Props: `interface Props { ... }` (not exported) unless used outside the component.

### Data fetching

Generated hooks follow the pattern `use{Method}{Version}{OperationName}`:

```tsx
import { useGetV2ListLibraryAgents } from "@/app/api/__generated__/endpoints/library/library";

export function useAgentList() {
  const { data, isLoading, isError } = useGetV2ListLibraryAgents();
  return { agents: data?.data ?? [], isLoading, isError };
}
```

Regenerate after backend changes: `pnpm generate:api`

Browse generated hooks: `src/app/api/__generated__/endpoints/` (organized by API tag)

### Error handling

| Error type | Pattern |
|------------|---------|
| Render/query errors | `<ErrorCard error={error} />` from `src/components/molecules/ErrorCard` |
| Mutation errors | Toast via `useToast()` in `onError` callback |
| Manual exceptions | `Sentry.captureException(error, { tags, extra })` |
| Global boundaries | Pre-configured; no manual wrapping needed |

### Styling

- Tailwind CSS utilities only — no inline styles
- Design system components from `src/components/` (atoms/molecules/organisms)
- **Never** use `src/components/__legacy__/*`
- Phosphor Icons only — import the `-Icon`-suffixed alias: `TrashIcon`, `PlusIcon`
- Prefer design tokens over Tailwind default palette/hardcoded values
- `tailwind-scrollbar` utilities for scrollbar styling
- Mobile-first responsive design; test from 375px upward

### Feature flags (LaunchDarkly)

```tsx
import { Flag, useGetFlag } from "@/services/feature-flags/use-get-flag";

const enabled = useGetFlag(Flag.MY_FLAG);
if (!enabled) return null;
```

For complex state in multi-step flows, use Zustand co-located with the feature: `FeatureX/store.ts`.

### Frontend testing

**Integration tests (Vitest + RTL + MSW) — ~90% of tests**

Tests live in `__tests__/` folders next to the code they test:

```
app/(platform)/library/
  __tests__/
    main.test.tsx
    search.test.tsx
  page.tsx
```

```tsx
import { render, screen } from "@/tests/integrations/test-utils";
import { server } from "@/mocks/mock-server";
import { getGetV2ListLibraryAgentsMockHandler200 } from "@/app/api/__generated__/endpoints/library/library.msw";
import LibraryPage from "../page";

test("renders agent list", async () => {
  server.use(getGetV2ListLibraryAgentsMockHandler200());
  render(<LibraryPage />);
  expect(await screen.findByText("My Agents")).toBeDefined();
});
```

**When to use each test type:**

| Type | When |
|------|------|
| Integration (Vitest + RTL + MSW) | Default — all new pages and features |
| E2E (Playwright) | Auth flows, payments, cross-page navigation |
| Storybook | Design system components in `src/components/` |

**Playwright E2E setup:**
```bash
# Start backend + Supabase
cd autogpt_platform && docker compose --profile local up deps_backend -d
# Seed E2E data
cd backend && poetry run python test/e2e_test_data.py
# Run tests
cd frontend && pnpm test
```

---

## Shared Libraries (`autogpt_libs`)

Shared Python utilities used by both backend and other platform services:
- `autogpt_libs/auth/` — JWT utilities, auth middleware
- `autogpt_libs/utils/` — Common helpers

Import: `from autogpt_libs.auth.jwt_utils import get_jwt_payload`

---

## Docker Development Stack

```bash
# Start all platform services (DB, Redis, RabbitMQ, ClamAV, Supabase)
cd autogpt_platform
docker compose --profile local up deps --build --detach

# Or start only backend dependencies
docker compose --profile local up deps_backend -d
```

Check `docker-compose.yml` for the current list of exposed ports.

---

## CI/CD

GitHub Actions workflows in `.github/workflows/`:
- `platform-backend-ci.yml` — Python 3.11-3.13, Prisma migrations, Poetry lock validation
- `platform-frontend-ci.yml` — Node.js 22, pnpm, API schema validation, E2E with Docker Compose
- `platform-fullstack-ci.yml` — Full-stack type checking and integration

Pre-commit hooks run linting and formatting checks automatically.

---

## Classic AutoGPT (Legacy)

Located in `classic/`. This is **unsupported** and preserved for educational purposes. Do not update dependencies.

```bash
cd classic
poetry install

# Run forge agent
poetry run python -m forge

# Run tests
poetry run pytest

# Format
poetry run black . && poetry run isort .

# Benchmark
poetry run direct-benchmark run
```

Architecture: `forge/` (core framework) → `original_autogpt/` (AutoGPT agent) + `direct_benchmark/` (harness).

---

## Documentation (`docs/`)

MkDocs-based. Block documentation files contain `<!-- MANUAL: section_name -->` markers for manual content sections. When updating these:
- `<!-- MANUAL: how_it_works -->`: 1-2 paragraphs on processing logic, validation, edge cases
- `<!-- MANUAL: use_case -->`: 3 practical use cases as **Bold Heading**: one-sentence description

---

## Security Guidelines

- **Cache protection**: All endpoints default to `Cache-Control: no-store`. Add new cacheable endpoints to `CACHEABLE_PATHS` in `backend/api/middleware/security.py`
- **User ID validation**: Every data access path must validate the user ID. Required for all `data/*.py` changes
- **Protected routes**: Update `frontend/src/lib/supabase/middleware.ts` when adding auth-required frontend routes
- **Secrets**: Never commit `.env` files; use `.env.default` for tracked defaults

---

## Reviewing & Addressing PRs

- Review a PR: `/pr-review`
- Address review comments: `/pr-address`
- Fetch PR reviews manually:
  ```bash
  gh api repos/Significant-Gravitas/AutoGPT/pulls/{N}/reviews --paginate
  gh api repos/Significant-Gravitas/AutoGPT/pulls/{N}/comments --paginate
  gh api repos/Significant-Gravitas/AutoGPT/issues/{N}/comments
  ```
