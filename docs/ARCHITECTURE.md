# Architecture: hex-gate

Concise system map for humans and AI roles (`Software Architect`, `Software Engineer`, `Security Specialist`). Update this file whenever CLI options, exit codes, or file-scanning boundaries change.

## 1. System Overview

- **Primary surface:** `CLI / npm Package (@verseva/hex-gate, binary verseva-hex-gate)`
- **Core responsibility:** `Scans CSS, SCSS, HTML, JS, TS, JSX, and TSX files and exits 1 whenever a hex color literal is not authorized by the configured --tokens CSS file(s) or an inline hex-ok marker. Delegates contrast, spacing, typography, and application build orchestration to upstream design gates or CI pipelines.`

## 2. Directory Map

| Path | Owns | Boundary Rule |
|---|---|---|
| `bin/hex-gate.mjs` | Single-file Node ESM CLI implementation and argument parser | Node 18+ standard library only; zero external dependencies; findings print to `stderr`, clean summary to `stdout` |
| `test/` | Node built-in test runner suites and positive/negative CSS/TSX fixtures | Every CLI flag, exit code (`0`, `1`, `2`), and edge case carries fixture tests |
| `.agents/` | Descriptive AI role cards, repo skills, enforced rules | Vendor-neutral Markdown only |

## 3. Security Invariants

- **Identity source:** `Public stateless local CLI tool (no network calls, user sessions, or database)`
- **Filesystem safety:** `Read-only directory traversal; skips symlinked directories (preventing directory loops), node_modules, and generated build folders`
- **Privileged credentials:** `No runtime secrets; npm publish token (NPM_TOKEN) exists only inside GitHub Actions publish.yml on hosted ubuntu-latest runners`

## 4. Concurrency Hotspots

| Path / Feature | Mechanism | Proof Test |
|---|---|---|
| `Not applicable (stateless read-only CLI)` | `Pure per-invocation filesystem scan with zero shared state` | `test/hex-gate.test.mjs` |

## 5. External Integrations & Environment Variables

List variable **names only** (never values):

| Integration | Env Var Names | Failure / Timeout Posture |
|---|---|---|
| `npm Registry (release CI only)` | `NPM_TOKEN`, `NODE_AUTH_TOKEN` | `Fails closed in publish.yml if npm test exits non-zero` |

## 6. One-Way Doors (Owner Approval Required)

- Changing CLI exit-code semantics (`0` clean, `1` off-token findings, `2` usage/argument error)
- Removing or renaming `--tokens`, `--allow`, `--help`, `--version`, or the `hex-ok` inline suppression contract
- Adding any runtime dependency to `package.json`
- Publishing a new semver release to the public npm registry
