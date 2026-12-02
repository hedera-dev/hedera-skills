---
name: Quality Gates
description: This skill should be used when the user wants to set up linting, configure auto-checking after edits, create a deploy checklist, set up pre-push checks, configure a CI pipeline, add quality gates, set up a hook for typechecking, enable post-edit validation, or auto-validate code changes. Triggered by phrases like "set up linting", "auto check after edits", "deploy checklist", "pre-push checks", "CI pipeline", "quality gates", "hook for typecheck", "post-edit validation", "auto-validate".
---

# Quality Gates

## Purpose

Automatic quality validation at every stage of development — from individual file edits to full deployments. Quality gates catch errors early when they're cheapest to fix.

## PostToolUse Hooks

The most powerful quality gate: automatic validation every time a file is edited or created.

### How It Works
1. Agent uses `Edit` or `Write` to modify a file
2. PostToolUse hook fires automatically
3. Validation script detects the file type and runs the appropriate checker
4. Output is shown to the agent immediately
5. Agent sees errors and can fix them in the same session

### Setting Up
The plugin includes a ready-to-use hook in `hooks/hooks.json` that runs `scripts/post-edit-check.sh`. When installed as a plugin, this works automatically.

For manual setup in a project, add to `.claude/settings.json`:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "bash .claude/scripts/post-edit-check.sh"
          }
        ]
      }
    ]
  }
}
```

**Important:** The command must be exactly `bash .claude/scripts/post-edit-check.sh` — do not add arguments. The script reads `$CLAUDE_TOOL_INPUT` from the environment automatically.

See `references/hook-patterns.md` for stack-specific hook examples.

## Deploy Checklist

Before deploying any application, run through these 5 verification stages:

| Stage | What | Gate |
|-------|------|------|
| 1. Code Quality | Lint + Typecheck + Tests | All pass |
| 2. Build | Full build succeeds | Artifacts exist |
| 3. Environment | Required env vars present | All set (never read values) |
| 4. Container | Image builds and starts | No errors |
| 5. Post-Deploy | Health endpoint, logs | 200 OK, clean logs |

See `references/deploy-checklist.md` for complete verification commands per stack.

## CI Pre-Push Gate

Run the full quality suite locally before pushing to remote:

```
Lint → Build → Test → Security Scan
```

**Key rules:**
- Run stages sequentially
- Exit on first failure
- Target under 2 minutes total
- Don't skip stages
- Save results to `.claude/reports/ci/`

On Hedera projects, the Security Scan stage can also run `apix verify` — see "Hedera-specific checks (optional): APIX" below.

See `references/ci-pipeline.md` for the full pipeline template.

## Hedera-specific checks (optional): APIX

The Security Scan stage above catches generic problems (dependency advisories, secrets in source). On a Hedera project, [APIX](https://www.npmjs.com/package/apix-hedera) adds checks that generic tools miss:

- private keys read in browser code (for example a key behind a `NEXT_PUBLIC_` / `VITE_` variable)
- HBAR priced in Ethereum units (`1 ether` instead of tinybars) in Solidity
- open mints and other authority left on the deployer/operator key
- token settings that contradict the team's `apix.yaml` (keys, supply, decimals)
- the chain's actual key holders drifting from what the map declares

It is optional and never required. The pre-push gate runs it only when the project installed it and skips cleanly otherwise:

```bash
if [ -x node_modules/.bin/apix ]; then
  npx --no-install apix verify        # exit 1 on blockers
else
  echo "apix-hedera not installed — skipping Hedera checks"
fi
```

Install it as a dev dependency (never a required one):

```bash
npm install --save-dev apix-hedera@next
```

`apix verify` runs scan + map validate + check and returns one verdict. Always call it as `npx --no-install apix` (the project's own binary), never `npx apix` — an unrelated package owns that name. Install `apix-hedera@next` (2.3.0 beta); plain `apix-hedera` once 2.3.0 is released.

The post-edit hook is left unchanged: `apix verify` is a pre-push/CI check, not a per-file one. A project that wants a per-edit Hedera check can run `npx --no-install apix scan` on `.sol` files from its own `.claude` hook.

## Stack Detection

The quality gates system auto-detects your project stack to run the right validators.

### Detection Priority

| Check | Detected Stack | Primary Validator |
|-------|---------------|-------------------|
| `tsconfig.json` exists | TypeScript | `npx tsc --noEmit` |
| `package.json` exists (no tsconfig) | JavaScript | `npx eslint` |
| `pyproject.toml` or `setup.py` exists | Python | `ruff check` |
| `Cargo.toml` exists | Rust | `cargo check` |
| `go.mod` exists | Go | `go vet ./...` |

### File Extension Fallback

When editing individual files, detect by extension:

| Extension | Validator |
|-----------|-----------|
| `.ts`, `.tsx` | TypeScript checker |
| `.js`, `.jsx` | ESLint (if configured) |
| `.py` | ruff or py_compile |
| `.rs` | cargo check |
| `.go` | go vet |
| Other | Silent pass |

## Workflow Integration

### During Development
- PostToolUse hooks catch errors on every edit
- Agent fixes issues immediately before they compound

### Before Pushing
- Run the CI pipeline locally: lint → build → test → security
- All stages must pass before pushing

### Before Deploying
- Run through the deploy checklist
- Verify build, environment, and health endpoints
- Ensure rollback plan is ready

## Cross-References

- `references/hook-patterns.md` — PostToolUse hook examples for every stack
- `references/deploy-checklist.md` — 5-stage pre-deploy verification
- `references/ci-pipeline.md` — Local CI pipeline pattern
