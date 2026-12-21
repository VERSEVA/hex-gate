# Verification Map: hex-gate

Executable verification contract used by human engineers and the `QA Verifier` role to prove a PR's head SHA preserves CLI behavior and exit codes across Node 18+.

## Contract

| Part | Specification |
|---|---|
| **Primary surface** | `CLI Binary (bin/hex-gate.mjs)` |
| **Single check** | `npm test` (run directly, exit 0 required before merge) |
| **Launch (local prod)** | `node bin/hex-gate.mjs --tokens test/fixtures/tokens.css test/fixtures/proj-clean` |
| **Preview target** | `Local Node 18+ CLI invocation pinned to head SHA` |
| **Doctor check** | `node bin/hex-gate.mjs --version && node bin/hex-gate.mjs --help` |
| **Harness & handles** | `node --test test/*.test.mjs` asserting stdout, stderr, and exact exit codes (`0`, `1`, `2`) |
| **Evidence path** | `.verify/<head-sha>/` locally (gitignored) + command output attached to the PR body |
| **Cleanup** | `not applicable (single-shot CLI process; zero background daemons)` |

## Core User Journeys

Add one file per user-facing feature under [`features/`](./features/) (copy [`features/_template.md`](./features/_template.md)).

| Feature | Journey File | Auth Required? | Side Effect Asserted |
|---|---|---|---|
| `Token authorization & off-token exit codes` | `test/hex-gate.test.mjs` | No | Clean tree exits `0` on stdout; off-token hex exits `1` on stderr; bad flags exit `2` |
