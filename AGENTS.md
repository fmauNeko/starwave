# AGENTS

## Project Snapshot

| Aspect      | Details                                                             |
| ----------- | ------------------------------------------------------------------- |
| Type        | Turborepo + pnpm workspaces monorepo                                |
| Structure   | `apps/*` (deployables), `packages/*` (shared libs)                  |
| Active Apps | `apps/bot` - NestJS Discord bot · `apps/web` - Vue 3 SPA (scaffold) |
| Stack       | TypeScript (ESM), Node >=24, pnpm 11+                               |
| Toolchain   | mise (`mise.toml`): Node, pnpm, cocogitto, Helm                     |
| Testing     | Vitest (unit); bot e2e via Vitest, web e2e via Playwright           |
| Linting     | ESLint 10 flat config + Prettier; oxlint also on `apps/web`         |
| Commits     | Conventional Commits via Husky + Cocogitto (`cog`)                  |
| CI/CD       | GitHub Actions → GHCR (Docker + Helm)                               |

Each app/package maintains its own AGENTS.md with domain-specific guidance. Always use the nearest one.

## Quick Reference

```bash
# Setup (install mise first: https://mise.jdx.dev/getting-started.html)
mise install              # Node, pnpm, cocogitto, Helm (pinned in mise.toml)
pnpm install

# Development
pnpm run start:dev        # All apps in watch mode
pnpm run build            # Build all
pnpm run lint             # Lint all
pnpm run test             # Unit tests all
pnpm run test:e2e         # E2E tests all
pnpm run format           # Prettier format all

# Package-specific (faster iteration)
cd apps/bot && pnpm run start:dev   # Bot in watch mode
cd apps/bot && pnpm run test        # Bot unit tests only
cd apps/web && pnpm run start:dev   # Web dev server (Vite, port 5173)
```

## Universal Conventions

### Code Style

- Prettier-formatted, ESLint-clean (run both before committing)
- TypeScript strict mode, ESM modules
- No `as any`, `@ts-ignore`, or `@ts-expect-error`

### ESLint Disables

**ESLint disables should be used as a last resort.** Before adding a disable:

1. First, try to fix the code to satisfy the rule
2. If the rule is overly strict for a specific case, consider if the code can be restructured
3. Only disable when the rule genuinely cannot be satisfied without compromising code quality

When eslint rules must be disabled, use **line-level** or **block-level** disables targeting only the specific code that needs it. Never use file-level disables (`/* eslint-disable rule */` at file top).

Disables should only be used in non-production code (tests, mocks, stubs). If you need to disable a rule in production code, reconsider the approach or discuss with the team first.

```typescript
// ✅ Good: Line-level disable in test file
// eslint-disable-next-line @typescript-eslint/no-extraneous-class
class StubProvider {}

// ✅ Good: Block-level disable for multiple related lines in test
/* eslint-disable @typescript-eslint/unbound-method */
vi.mocked(service.method).mockReturnValue([]);
vi.mocked(service.otherMethod).mockReturnValue({});
/* eslint-enable @typescript-eslint/unbound-method */

// ❌ Bad: File-level disable at top of file
/* eslint-disable @typescript-eslint/no-extraneous-class */

// ❌ Bad: Disabling rules in production code
```

### File Organization

- Tests alongside source (`*.spec.ts`) or under `test/` for e2e
- Config files at package root, not in `src/`
- Never commit `dist/` outputs

### Dependencies

- Prefer existing packages over new dependencies
- Security-sensitive deps (Discord tokens, API keys) via config files or env vars, never hardcoded

### Toolchain

- [mise](https://mise.jdx.dev/) pins the dev tools in `mise.toml`: Node, pnpm, cocogitto (`cog`) and Helm. The develop CI workflow installs the same versions with `jdx/mise-action`
- `mise.lock` records each tool's download URL and checksum per platform, and CI installs from it in locked mode. Renovate refreshes it with tool bumps; after editing `mise.toml` by hand, run `mise lock`
- Run `mise install` after cloning and whenever `mise.toml` changes. Activate mise in your shell (`mise activate`) or put its shims directory on `PATH` so these versions win over global installs
- pnpm is pinned twice, in `mise.toml` and in the `packageManager` field of `package.json` (which the bot's Dockerfile installs): change both together; Renovate updates them in one PR
- Personal tool overrides go in `mise.local.toml`, which is gitignored

### Commit Messages

- [Conventional Commits](https://www.conventionalcommits.org/), checked by the Husky `commit-msg` hook with [cocogitto](https://docs.cocogitto.io/) (`cog verify`, configured in `cog.toml`)
- The hook runs `mise exec cocogitto -- cog verify`, so it uses the `cog` pinned in `mise.toml` and installs it on first use; without mise on `PATH`, every commit is rejected
- Commit with plain `git commit`, or let cog build the message: `cog commit feat "add queue command" bot` from a mise-activated shell (or prefixed with `mise exec --`). Not on Windows yet: it fails with `os error 193` while any git hook is installed, see [cocogitto#556](https://github.com/cocogitto/cocogitto/issues/556)
- Types: `build`, `chore`, `ci`, `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`, `test`
- Git's merge messages and `fixup!`/`squash!`/`amend!` commits pass as-is; git's default `Revert "..."` message does not, so reword it as `revert: ...`

## Branching & PR Workflow

| Branch      | Purpose             | Merges To            |
| ----------- | ------------------- | -------------------- |
| `main`      | Production releases | -                    |
| `develop`   | Integration branch  | `main` (via release) |
| `feature/*` | New features        | `develop`            |
| `fix/*`     | Bug fixes           | `develop`            |

### PR Requirements

1. Branch from `develop`
2. Conventional commit messages
3. All checks pass: `pnpm run lint && pnpm run test && pnpm run test:e2e && pnpm run build`
4. Update relevant AGENTS.md if behavior/structure changes
5. Update `config.example.json` if adding config keys

## Security & Secrets

| Secret        | Storage                                                 | Never                    |
| ------------- | ------------------------------------------------------- | ------------------------ |
| Discord token | `config.json` (gitignored) or env `BOT__DISCORD__TOKEN` | Commit to git            |
| Guild IDs     | `config.json` or env vars                               | Log in CI output         |
| Role IDs      | `config.json` per guild                                 | Expose in error messages |

Local setup: Copy `apps/bot/config.example.json` → `apps/bot/config.json` and fill values.

## Package Index

| Package        | Path               | AGENTS.md                                              | Description                    |
| -------------- | ------------------ | ------------------------------------------------------ | ------------------------------ |
| bot            | `apps/bot/`        | [apps/bot/AGENTS.md](apps/bot/AGENTS.md)               | NestJS Discord bot with Necord |
| web            | `apps/web/`        | [apps/web/AGENTS.md](apps/web/AGENTS.md)               | Vue 3 + Vite SPA (scaffold)    |
| starwave chart | `charts/starwave/` | [charts/starwave/AGENTS.md](charts/starwave/AGENTS.md) | Helm chart for K8s deployment  |
| (packages)     | `packages/*`       | Add per package                                        | Shared libraries (none active) |

## Search Patterns

Use these patterns with grep/glob tools to find code quickly:

| Find                   | Pattern                                   | Tool                                  |
| ---------------------- | ----------------------------------------- | ------------------------------------- |
| NestJS modules         | `class.*Module`                           | grep in `apps/*/src`                  |
| Discord event handlers | `@(On\|Once)`                             | grep in `apps/bot/src/discord`        |
| Slash commands         | `@SlashCommand`                           | grep in `apps/bot/src`                |
| Config usage           | `configService.get`                       | grep in `apps/bot/src`                |
| Test files             | `*.spec.ts`                               | glob                                  |
| Vitest describes       | `describe\(`                              | grep in `apps/*/src` or `apps/*/test` |
| Guards/Filters         | `implements CanActivate\|ExceptionFilter` | grep                                  |

## CI/CD Pipeline

### On Push to `develop` / PR to non-main

File: `.github/workflows/develop.yaml`

```
lint → unit-tests ─┬→ docker build+push (dev tags)
      e2e-tests ───┘
```

- Runs: lint, unit tests (with coverage), e2e tests
- Tools: Node and pnpm from `mise.toml` via `jdx/mise-action`; the pnpm store is cached with `actions/cache`
- Turbo cache: each job keeps `.turbo/cache` in `actions/cache`, so packages whose inputs did not change replay their lint and test results instead of re-running them. `mise.toml` is a turbo global dependency, so a tool bump re-runs everything
- Builds: Docker image per app via matrix, pushes to GHCR with branch tags
- Matrix: Auto-discovers apps via `turbo ls --filter=./apps/*`, builds `./apps/<app>/Dockerfile`
- `apps/bot` ships a production Dockerfile; `apps/web` has only a placeholder stub Dockerfile (not a real image yet, and not Helm-deployed)

### On Push to `main` (Release)

Files: `.github/workflows/release-please.yaml`, `docker-release.yaml`, `helm-release.yaml`

- Release Please manages changelogs and version bumps
- Docker images tagged with semver
- Helm chart packaged and pushed to GHCR

## Definition of Done

Before marking work complete:

- [ ] `pnpm run lint` passes
- [ ] `pnpm run test:cov` passes (runs tests with coverage report)
- [ ] `pnpm run test:e2e` passes
- [ ] `pnpm run build` succeeds
- [ ] No secrets in committed code
- [ ] `config.example.json` updated if config changed
- [ ] Relevant AGENTS.md updated if behavior/structure changed
- [ ] Conventional commit message used

### Coverage Requirements

Test coverage thresholds are enforced in CI. **Always run `pnpm run test:cov` when finishing a feature** to verify coverage thresholds are met before considering work complete.

1. Run `pnpm run test:cov` to check coverage (not just `pnpm run test`)
2. Ensure all thresholds are met (configured per-package in `vitest.config.ts`)
3. New code should have tests - coverage should not decrease
