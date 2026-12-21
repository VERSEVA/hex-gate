# Day-1 Onboarding: hex-gate

Target time: **5 minutes** from clone to green check and PR readiness (for both human engineers and AI sessions).

## 1. Prerequisites

- **Runtime:** `Node 18+ (tested across Node 18, 20, and 22)`
- **Tools:** `git` (`2.25+` for worktrees), `gh` (authenticated to GitHub)
- **Windows line-ending guard:** run `git config --global core.autocrlf false` before cloning so scripts and fixtures preserve LF endings (enforced by `.gitattributes`).

## 2. Clone and Environment Setup

```bash
gh repo clone verseva/hex-gate
cd hex-gate
```

`@verseva/hex-gate` has zero runtime or dev dependencies and uses no local `.env` variables.

Environment variables used in CI only (never stored locally or committed):

| Variable | Scope | Purpose |
|---|---|---|
| `NPM_TOKEN` / `NODE_AUTH_TOKEN` | GitHub Actions (`publish.yml`) | Public `@verseva/hex-gate` npm registry publish on GitHub Releases |

## 3. Run the Single Check

Every PR is gated on `npm test`. Run it once clean before editing code, reading the exit code directly:

```bash
npm test; echo "exit $?"
```

## 4. Isolated Worktrees and First PR

Never work two tickets in the same checkout. Create one worktree per issue under `.worktrees/<issue>/` (gitignored):

```bash
git fetch origin --prune
git worktree add -b feat/<issue>-short-description .worktrees/<issue> origin/staging
cd .worktrees/<issue>
```

1. Read [`AGENTS.md`](../AGENTS.md), [`docs/ARCHITECTURE.md`](./ARCHITECTURE.md), and [`docs/verify/README.md`](./verify/README.md).
2. Write the failing test first (`RED`), implement the minimal fix (`GREEN`), and run `npm test` to exit `0`.
3. Drive the CLI checks in [`docs/verify/README.md`](./verify/README.md).
4. Push your branch, open a PR using `.github/PULL_REQUEST_TEMPLATE.md`, obtain an independent `Code Reviewer` pass (different model family if AI-reviewed), and delete the worktree/branch after merge.
