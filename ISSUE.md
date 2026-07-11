# `pnpm peers check` crashes with "Cannot read properties of undefined (reading 'devDependencies')" when `sharedWorkspaceLockfile: false`

### pnpm version

11.11.0

### Which area(s) of pnpm are affected? (leave empty if unsure)

Command line interface (`pnpm peers check`)

### Link to the code that reproduces this issue or a replay of the bug

https://github.com/Anoesj/pnpm-peers-check-repro

(clone, `pnpm install`, `pnpm peers check` — the `packageManager` field pins pnpm 11.11.0)

### Reproduction steps

Minimal workspace (4 files):

**`package.json`**
```json
{
  "name": "pnpm-peers-check-repro",
  "private": true,
  "version": "0.0.0",
  "packageManager": "pnpm@11.11.0"
}
```

**`pnpm-workspace.yaml`**
```yaml
packages:
  - packages/*

sharedWorkspaceLockfile: false
```

**`packages/a/package.json`**
```json
{ "name": "@repro/a", "version": "0.0.0", "dependencies": { "is-odd": "3.0.1" } }
```

**`packages/b/package.json`**
```json
{ "name": "@repro/b", "version": "0.0.0", "dependencies": { "is-even": "1.0.0" } }
```

Then:

```bash
pnpm install
pnpm peers check
```

### Expected behavior

`pnpm peers check` reports peer dependency issues (or "No peer dependency issues found") and exits, the same as it does when `sharedWorkspaceLockfile` is left at its default. It should not crash.

### Actual behavior

```
[ERROR] Cannot read properties of undefined (reading 'devDependencies')

pnpm: Cannot read properties of undefined (reading 'devDependencies')
    at .../@pnpm/exe/dist/pnpm.mjs:162455:75
    at Array.map (<anonymous>)
    at lockfileWalkerGroupImporterSteps (.../pnpm.mjs:162452:22)
    at checkPeerDependenciesFromLockfile (.../pnpm.mjs:240062:23)
    at checkPeerDependencies (.../pnpm.mjs:240053:18)
    at async checkCmd (.../pnpm.mjs:240382:18)
    ...
```

Exit code `1`.

### Root cause

With `sharedWorkspaceLockfile: false`, each workspace project gets its own lockfile
(`packages/a/pnpm-lock.yaml`, `packages/b/pnpm-lock.yaml`) and the root
`pnpm-lock.yaml` contains only the `.` importer. No single lockfile contains the
`packages/a` / `packages/b` importer keys.

`checkPeerDependenciesFromLockfile` loads one lockfile but still walks it with the
full set of workspace importer ids. In `lockfileWalkerGroupImporterSteps`:

```js
// ../lockfile/walker/lib/index.js
function lockfileWalkerGroupImporterSteps(lockfile, importerIds, opts3) {
  const walked = new Set(...);
  return importerIds.map((importerId) => {
    const projectSnapshot = lockfile.importers[importerId];   // undefined for `packages/a`
    const entryNodes = Object.entries({
      ...projectSnapshot.devDependencies,                     // <-- throws here (162455)
      ...projectSnapshot.dependencies,
      ...projectSnapshot.optionalDependencies
    })...
```

`lockfile.importers[importerId]` is `undefined` because the loaded lockfile does not
contain that importer (the importer lives in its own per-project lockfile), so the
subsequent `.devDependencies` access throws.

**Control (confirms the trigger):** the exact same workspace with
`sharedWorkspaceLockfile: false` removed produces a single root lockfile whose
`importers:` map contains `.`, `packages/a`, and `packages/b`; `pnpm peers check`
then prints `No peer dependency issues found` and exits `0`.

Suggested fix: `pnpm peers check` should either read each project's own lockfile when
`sharedWorkspaceLockfile` is `false`, or guard against a missing importer snapshot in
`lockfileWalkerGroupImporterSteps` instead of assuming every requested importer id is
present in the loaded lockfile.

### Environment

- pnpm: 11.11.0 (resolved via the `packageManager` field)
- Node.js: v24.15.0
- OS: Ubuntu 22.04.5 LTS (Linux 6.8.0 x86_64)
