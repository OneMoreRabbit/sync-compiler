# sync-compiler — TODO / Future Work

Consolidated list of deferred work, parked in scope discussions, or extracted from prior architecture briefs. Not commitments — just where ideas live so they don't get lost.

---

## High-value next-pass UX

### `sync-compile add-drive` — promote a snapshot entry into `<org>.yml`
Today, after `discover` writes the snapshot, humans manually copy YAML from `.compiled/<org>.cloud.yml` into `sync/<org>.yml`. A helper that does this would be a real ergonomic win:

```bash
sync-compile add-drive --org arc --account drive --id 0NEW... [--enabled]
```

Reads the snapshot, finds the entry, appends it under the matching account in `<org>.yml` with `enabled: false` (or `true` if `--enabled` is passed), uses ruamel round-trip to preserve comments. Future GUI obviates this need, but a CLI helper is a cheap interim win.

### `sync-compile migrate` — auto-migrate v0.2 → v0.3 on disk
v0.3 currently detects v0.2 layout and fails with manual instructions. A `migrate` command could:

1. Read `sync/<org>.yml` (v0.2) + `sync/<org>.cloud.yml`
2. Merge drives into the main file under the matching account
3. Bump `meta.version` → `"0.3"`
4. Delete `sync/<org>.cloud.yml`
5. Optionally run `discover` to produce the v0.3 snapshot in `.compiled/`

Out of scope for v0.3 because there's exactly one operator with two orgs — manual is faster than building the migrator. Useful if/when more orgs come online.

### Snapshot retention / history
Right now `discover` overwrites `.compiled/<org>.cloud.yml` atomically each run. A small history (timestamped previous snapshots) would let operators diff "what changed in the cloud since last week." Probably stored under `.compiled/snapshots/<org>/<timestamp>.yml`, with a configurable retention count.

### `sync-compile diff` — preview compile output changes
Compare the current `compiled_sync_plan_<org>.yml` against what a fresh compile would produce. Useful pre-apply review:

```bash
sync-compile diff --org arc
# shows: 1 sync_instance added, 1 enabled→disabled, schedule changed on 2 drives
```

### `sync-compile status` — runtime view
Read `/var/lib/rclone-sync/status/*.json` (written by the sync wrapper) and present per-drive last-run / errors / bytes-transferred. Read-only, fits the pure-transformation model. Originally in the v0.1 brief, deferred for v0.2 and v0.3.

---

## Pending contract notes

Things owed to `compiled-sync-plan` at its **next revision for another reason** —
not worth a version of their own. Recorded here because a note that lives only in
a hub message expires silently.

### Until the vault pins method 1.36.3: two interim rules when archiving
From arch, hub #17715. The method seat fixed the validator's blind spot for
archive subfolders and the needs view's archived-answer link in 1.36.3, which
is prepared but not released.

Until our vault pins it:
- **Check `[[links]]` by hand** when archiving into a dated folder. The
  validator reads `archive/*.md` only, not `archive/<dated folder>/*.md`, so it
  gives a false clean.
- **Archive contracts directly into `docs/provides/archive/`, never into a
  subfolder there** — two method readers look only at its top level.

Verified 2026-12-01: every archive under `components/sync-compile/` is flat,
and all twelve archived contracts sit at the top level of
`docs/provides/archive/`. So this component already complies; the rule matters
the next time something is archived, not retrospectively.

### component.md: beaver's version and the limit being in force
From arch, hub #14760. Fold into the **next vault PR raised for another
reason**; arch said no PR for this alone.

Two facts to write:
- beaver runs **v0.4.8 since 2026-11-17 14:22 UTC**, with the estate's count
  check for one-way runs. Install, compile of all orgs and apply all exited 0;
  `MAX_DELETE=50` on arc's five one-way syncs; nothing refused.
- **The one-way delete limit is now in force.** Both halves exist for the
  first time: this compiler emits the count, and the estate's wrapper reads it
  and refuses a run above it. Until 14:22 UTC the number was emitted and
  unread. The page should not leave a reader thinking it has been enforced
  since v0.4.8 was tagged.

### architecture 0.6 diagram: the seat bind path moved
From arch, hub #16514. Seat data folders are bound at
`/home/dev/work/data/<name>` from seat-data-sharing-design 0.4 (the operator's
word, 2026-11-18). Arch has already repaired my links to the design itself.

One place of mine still carries the old path, and it is a diagram label, not
prose: `sync-compile-architecture-v0_6.md` line 204 reads
`ARC GIS seat<br/>~/data/ai_data`. Change it to
`/home/dev/work/data/ai_data` at that document's **next version**. Arch said
nothing to build and no version for this alone.

The archived 0.5 carries the same label and is left alone: an archived
version is byte-identical, and supersession is recorded only in the successor.

### §3: a flag that quiets rclone's output makes every one-way run refused
From arch, hub #14686, found by estate-manage reviewing the estate's count check.

The check counts the deletes a dry run reports, and a flag that quiets or moves
rclone's output made it count **zero**. The check now refuses any dry run that
printed no summary. So one of these in `overrides.sync_flags` (or an account's
`sync_flags`) on a one-way sync means **every run of that sync is refused**:

    -q / --quiet, --log-file, --log-level ERROR, --use-json-log

Checked against the estate's registry copy 2026-11-17: **0 such flags in use**
across arc, job and top (arc has 5 sync_flags, none of them these).

The compiler is **not** being asked to refuse these flags — arch said so
explicitly. Only to say it in §3, so a registry author learns it from the
contract rather than from a sync that never runs.

## Known hazards

### FIXED in v0.4.7 — `_merge_list` corrupting a flag written as two items
Found by arch reviewing v0.4.6 (hub #14436). `_merge_list` deduped tokens, so
`--max-age 7d --max-age 30d` became `--max-age 7d 30d`, leaving `30d` as a
stray positional argument rclone reads as a path.

Fixed by `_merge_flags`: repeats within the registry's own flags are kept
(rclone takes the last value) and only an exact repeat of a compiler baseline
flag is removed. `_merge_list` is still used for exclude patterns, where a
repeat is a harmless no-op. Kept here rather than deleted, because the reason
for the asymmetry between the two merges is the useful part.

## Provider support

### Dropbox / OneDrive
v0.2 / v0.3 hard-code `provider: drive`. `cloud.py` is structured around a `CloudProvider` protocol so adding new adapters is non-disruptive. Each new provider needs:
- Its own auth shape (Dropbox is OAuth refresh token, not service account)
- A `list_drives` analogue (Dropbox: list shared folders; OneDrive: list drives)
- Provider-specific rclone backend or API client

### OAuth flows
Required for Dropbox. **Done for Google (v0.4.2):** `auth.type: oauth` names a token
file path for a personal org, used by the `job` org. Dropbox still needs its own
refresh-token code path.

---

## Agent / fileserver integration

### Per-agent inbox/outbox syncs
Bulk org syncs (current scope) handle `arc/dropbox` → `/mnt/raid/arc/dropbox`. Agent-specific cloud→local→cloud flows (`Agents/agent_X/inbox`, `Agents/agent_X/outbox`) follow a similar pattern at finer granularity. Likely a separate tool or a subcommand — design before implementing.

### Bidirectional sync
**Done (v0.4.1 agent surfaces, v0.4.2 org Drive folders).** `mode: bisync` covers an
agent's `scratch`/`memory` and an org Drive folder (`drive_folders:`). This entry used
to read "never wanted for bulk data" — that judgement was overtaken by ADR-0010 and the
seat-data-sharing design. Every two-way run carries a delete bound: `MAX_DELETE` as a
file count for the estate wrapper, plus rclone's 90% backstop.

---

## Schema / platform

### `meta.schema_version` on compiled plan
Already present in v0.2/v0.3 plan output. Lets future GUI / consumers negotiate format. If you ever ship a v0.4 plan shape, bump this and let consumers branch on it.

### Future schema migrations
Whenever schema bumps, follow the v0.2 → v0.3 pattern: detect old layout, fail-fast with operator-friendly migration instructions in the error message.

### Plan diff / drift detection
A future mode could compare the compiled plan against actual live system state (rclone.conf managed section, enabled systemd timers, present env files). Separate tool, but could share the compiler's model code.

---

## GUI / web UI

### Importable Python API
`sync_compiler.operations.compile_for_org` / `discover` / `validate` already return structured result objects rather than printing. A future web UI calls these directly.

### Structured error fields
Errors carry `file`, `line`, `field`, `message` (see `errors.RegistryError`). A GUI can render them as inline annotations rather than reformatting from string.

### Cross-tool unified registry view
Eventually the GUI presents `rbac-compile` + `sync-compile` as one config surface. Both tools share `~/registry/` already; the UI is the next layer. Until then, two parallel CLIs.

---

## Maintenance / operational

### Pre-commit hook example
`sync-compile validate --org <org>` is offline and fast. Worth documenting as a pre-commit hook example in the README.

### CI for the registry repo
Lint check (`ruff`), `sync-compile validate` for every org file on push. Catches schema regressions before they reach beaver.

### Status JSON schema
If `sync-compile status` is implemented, the JSON schema for `/var/lib/rclone-sync/status/<org>-<local_name>.json` (currently written by the wrapper script) should be formalised — there's an example in the v0.1 brief.

---

## Cleanups

### `cloud.py` vs `registry.py` module split
Provider adapter stays in `cloud.py`. Pure classify/diff stays in `registry.py`. Don't conflate. (Was noted as a v0.3 brief item to push back on.)

### Drop `--yes` deprecation path
Originally proposed as "deprecate for one release" in the v0.3 brief draft. Decision: keep `--yes` as a first-class flag (matches v0.2 ergonomics, supports both interactive and scripted invocations).
