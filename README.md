# pnpm `peers check` crash repro (`sharedWorkspaceLockfile: false`)

Minimal reproduction for a crash in `pnpm peers check`. Two-project workspace
(root + `packages/a`), neither with any actual npm dependencies — the crash only
needs more than one workspace importer, not any installed package.

## Repro

```bash
pnpm install
pnpm peers check
```

**Actual:** crashes with `Cannot read properties of undefined (reading 'devDependencies')`.

**Expected:** reports peer dependency issues (or "No peer dependency issues found") and exits, like it does without `sharedWorkspaceLockfile: false`.

The only thing that triggers it is `sharedWorkspaceLockfile: false` in `pnpm-workspace.yaml`
(which gives each workspace project its own lockfile). Remove that line and the same
workspace runs `pnpm peers check` cleanly.

See [`ISSUE.md`](./ISSUE.md) for full analysis and the root cause.
