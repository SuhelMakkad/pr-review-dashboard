# Development

[Back to the README](../README.md)

## Run locally

Use Node.js 24 and pnpm 10. Run commands from the repository root.

```bash
pnpm install --frozen-lockfile
pnpm dev:demo
```

| Command         | UI                                      | API              |
| --------------- | --------------------------------------- | ---------------- |
| `pnpm dev:demo` | [127.0.0.1:4319](http://127.0.0.1:4319) | `127.0.0.1:4320` |
| `pnpm dev`      | [127.0.0.1:4317](http://127.0.0.1:4317) | `127.0.0.1:4318` |

Both commands watch the shared package, API, and Vite app. `pnpm dev` uses your CLI login and the same data directory as `pnpm start`. [Data directory and override details](operations.md#find-and-back-up-your-data).

`pnpm build` typechecks the workspaces and tests, then builds their production outputs. `pnpm start` serves `apps/web/dist` from `apps/server/dist/index.js`.

## Workspaces

| Path | Package | Role |
| --- | --- | --- |
| [apps/web](../apps/web) | `@review-desk/web` | React and Vite frontend with TanStack Router and Query, Tailwind CSS, Radix, and `@pierre/diffs` |
| [apps/server](../apps/server) | `@review-desk/server` | Fastify API, Drizzle over Node SQLite, forge integrations, and background jobs |
| [packages/shared](../packages/shared) | `@review-desk/shared` | Browser-safe contracts and pure domain rules |

In each workspace, `@/` points to its own `src/`. Keep the `.js` extension on Node ESM imports in the server and shared package. The production builds rewrite workspace-local aliases to relative JavaScript imports. Import between workspaces by package name using a `workspace:*` dependency. Common test fixtures are available from `@test/fixtures`.

## Run checks

```bash
pnpm test
pnpm typecheck
pnpm lint
pnpm format:check
pnpm db:check
pnpm e2e
```

Install Chromium for Playwright with `pnpm exec playwright install chromium` if needed. The end-to-end suite builds the app and uses demo fixtures in light and dark mode, with accessibility scans and screenshot checks. On Linux, run `pnpm e2e --ignore-snapshots`. The visual baselines are recorded on macOS. [CI workflow](../.github/workflows/ci.yml).

For an individual package, use `pnpm --filter <package> test`. After building the shared package, `pnpm --filter <package> typecheck` checks the selected workspace and its tests.

End-to-end tests, common fixtures, and the published GitHub GraphQL schema are under [tests](../tests). Every GraphQL document is validated against that schema. The [demo fixtures](../apps/server/src/demo) model commit graphs, force pushes, writes, failure injection, Linear issues, AI responses, and review history without live forge or AI requests.

### Frontend conventions

Use primitives from [ui/motion](../apps/web/src/ui/motion) and [ui](../apps/web/src/ui) for animation and overlays. Keep `motion/react` imports and timing decisions in the motion layer. Timing tokens are defined in `ui/motion/tokens.ts` and mirrored as CSS custom properties in `app.css`. The web architecture tests enforce the boundary and keep the tokens aligned.

Use delayed skeletons for loading and `ErrorState` with retry when available. Panes and pages animate in so keyboard navigation can continue immediately. Inside the diff virtualizer, use opacity changes to preserve row measurements. The motion layer respects reduced motion. Component tests skip animations and use `waitFor` or `findBy` for asynchronous UI changes.

### Database migrations

Edit [schema.ts](../apps/server/src/db/schema.ts), run `pnpm db:generate --name <change>`, and commit the generated folder under [apps/server/drizzle](../apps/server/drizzle). Review Desk applies pending migrations at startup. Generate a new migration for changes to a released schema.

## Benchmarks

`pnpm bench` measures cold and warm sync, inbox and My PRs derivations, and the list route at idle and during a background sync. It also measures large full diffs, rebased interdiffs, concurrent diff builds, and fingerprints using in-memory forge fixtures. Replayed diff responses isolate server-side work. The interdiff benchmark compares in-place patching with cold and warm worker pools.

The benchmark writes `bench-results.json` and checks a route p95 under 100 ms and an event-loop stall under 50 ms. It exits nonzero when a gate fails or is undecided. Use `BENCH_SMOKE=1` for the smaller workload used by unit tests.

`pnpm bench:forge` compares matched GitHub.com requests through `gh api` and direct HTTPS on new connections. It uses your saved GitHub CLI login for both measurements. Run it locally when evaluating CLI overhead.

## Evaluate AI prompts

Each task in [ai/tasks.ts](../apps/server/src/ai/tasks.ts) defines instructions, a schema, a prompt builder, evidence, and a `promptVersion`. [Prompt pins](../apps/server/src/ai/prompt-pins.json) tie versions to digests of instructions, schemas, and rendered sample prompts. A version bump invalidates cached answers and checkpoints. Bump the version for changes to the full-review workspace as well, since `review.json` is outside the digest.

Before promoting a prompt change:

1. Bump `promptVersion` and pin the new digest. CI checks that versions already on the base branch keep their existing digest.
2. In a base-branch worktree, run `pnpm ai:eval <task> --fixtures /absolute/path/to/candidate/tests/fixtures/ai/eval --out /absolute/path/to/baseline.json`. Use absolute paths because the command runs from `apps/server`. If the base predates the evaluation command, use a scratch candidate worktree with the base task definitions and pins.
3. Run the candidate with the same provider, model, effort, and fixtures, writing to `/absolute/path/to/candidate.json`.
4. Run `pnpm ai:eval:compare /absolute/path/to/baseline.json /absolute/path/to/candidate.json`. It lists changed labels and fails on a case that stops passing. The comparison requires complete, matching runs.
5. Attach both reports and the comparison to the pull request.

`pnpm ai:eval <task|all> --provider codex --effort medium --out <report.json>` runs the labeled cases in fresh sessions outside the app’s data. This uses live plan allowance and runs locally.
