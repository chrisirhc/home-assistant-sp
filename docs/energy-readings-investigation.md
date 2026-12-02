# Intermittent SP energy readings: investigation and trial proposal

## Status

2026-12-01, Singapore time. Branch: `investigate/intermittent-energy-readings`.

**Trial files restored to their originals on 2026-12-02 at the operator's
request; runtime rollback is pending a restart.** HA has not been restarted
since trial activation, so its running process still has the candidate modules
loaded. No database restore or Energy configuration change was performed as
part of rollback. See [file rollback and dashboard source](#file-rollback-and-dashboard-source)
for the distinction and restart risk.

The live trial was approved and activated on 2026-12-01. Immediate acceptance
checks passed. The investigation and simulations preceding approval were
read-only. See [live trial outcome](#live-trial-outcome) for actual writes,
recovery evidence, health checks, and the bounded observer.

The pre-existing edit to `docs/selector-form-validator-experiment.md` is unrelated
and remains untouched by this work.

## Findings

### 1. Thirty-minute resolution is not thirty-minute publication

HA history shows the latest published slot advancing in approximately four-hour
blocks. Examples for December 1 (all times SGT):

| Received by HA | Latest interval published by SP |
| --- | --- |
| 08:42 | 03:30 |
| 13:13 | 07:30 |
| 17:13 | 11:30 |

A direct AMI read confirmed individual half-hour values through 11:30, followed
by zero-filled slots. Single-day and month-long requests returned identical
December 1 nonzero rows, including the same latest interval and values.
Successful HA polling continued every thirty minutes, with no current error or
failed optional reads in the diagnostics sample.

This supports upstream batch publication as the cause of the intermittent
latest-slot sensor. It does not prove that every app view uses the same request
or freshness policy. The app's half-hour chart resolution alone is not evidence
of half-hour publication. The latest-slot sensor records receipt-time state
changes; it cannot represent all eight readings received together.

### 2. The timestamp watermark drops late readings

Recorder statistics contained November 30 hours 00:00–15:00, followed by a
December 1 midnight point. November 30 16:00–23:00 were absent, even though the
SP response contained all 48 nonzero half-hour slots for that day.

The importer only submitted points later than its newest previously submitted
timestamp. After midnight, the daily fallback advances that timestamp before
the previous evening's delayed half-hours arrive. Later polls therefore skip
the evening, and also skip correcting the midnight cumulative total.

Three regressions failed against the original implementation: delayed evening
hours, completion of an already imported hour, and a historical correction's
subsequent cumulative totals. The deployed `client.py`, `mapper.py`,
`history.py`, and `coordinator.py` hashes matched this branch's starting code.

### 3. Blindly rewriting the whole window is unsafe

As SP's half-hour window rolls forward, an older day's source changes from
hourly readings to one daily point at midnight. Recorder still holds that day's
hourly rows. Replacing just its midnight hour with the whole day's cumulative
total creates a negative jump at 01:00.

An initial read-only replay caught this on October 31: midnight would have
changed from 5879.1892 to 5893.1792 while the next hour remained 5879.7992.
The final candidate preserves those existing hourly increments instead.

The database already contains 17 negative hourly transitions on October 14–30.
The final replay leaves them unchanged and creates no additional negative
transitions. **This patch prevents further coarsening; it does not reconstruct
already damaged archived hours.** Historical repair needs separately verified
source data or recovery evidence, not invented/interpolated consumption.

## Candidate design

Runtime changes are limited to:

- `custom_components/sp_group/history.py`
- `custom_components/sp_group/coordinator.py`

Candidate file identities (SHA-256):

```text
9b331e16f1a01c7b019aec5f486ad0772ceec258a0e2c5c1b23c5bd5ae351ae2  history.py
c17ecf14e7c4d786fb79d818fc05b58f3d51a80e98b67adf313c4340181905ae  coordinator.py
```

No polling interval, credentials, endpoint requests, entity identity, tariff,
HA image, dependency, or household automation is changed.

1. Compare each emitted statistic's timestamp **and value**, rather than using
   only a latest-timestamp watermark. Submit missing rows and revised values,
   including downstream cumulative totals. Unchanged polls enqueue nothing.
2. On the first electricity import for an entry/premise, read existing statistics
   through HA's recorder API/executor. Keep the loaded window and its latest
   predecessor. A failed read is retried, not marked loaded.
3. When the source falls back to daily but recorder has finer hourly rows for
   that day, retain those recorded hourly **increments**. Recompute cumulative
   totals so corrections before that day still flow through it. Finer data wins
   over a conflicting coarse daily total, matching the existing source priority.
4. Use the predecessor to preserve the cumulative origin when old periods leave
   the loaded window. Bound the cache to that window plus one predecessor.
5. Derive cost points from the reconciled electricity series. A price change
   invalidates only the cost submission cache. Bills can also be corrected at
   an already imported timestamp.
6. Update the submission cache only after a synchronous recorder enqueue
   succeeds. This cache is not a database commit acknowledgement; an
   asynchronous recorder failure still needs investigation/reload.

### Alternatives considered

- **Poll more often / force sensor updates:** cannot fetch unpublished slots or
  backfill Energy history. Would add traffic or receipt-time duplicates.
- **Resend an arbitrary recent overlap:** handles some late rows, but misses
  older corrections and their downstream sums. It also leaves daily/hourly
  boundary corruption unless finer recorded history is preserved.
- **Resend the full loaded window blindly:** unnecessary writes and can replace
  archived hourly midnight rows with daily totals.
- **Value reconciliation plus recorded-detail preservation:** selected because
  it repairs late data without discarding finer history and suppresses
  unchanged writes. It adds a one-time recorder read per entry load. That read
  currently queries this electricity statistic's history from the epoch, then
  retains only the loaded window and predecessor; startup cost grows with the
  stored series even though the persistent in-memory cache is bounded.

## Validation completed

- Baseline lightweight suite: **280 passed, 4 skipped**.
- Final lightweight suite: **292 passed, 14 skipped**. The skipped tests require
  an installed HA runtime: four existing form tests and ten coordinator tests.
- All **10 candidate coordinator tests passed** using installed HA
  **2026.11.0 / Python 3.14.10** in a separate `docker exec` Python process.
  Candidate modules were compiled in memory, not copied into `/config`.
  Recorder writes and the HA instance were mocked; no production HA methods or
  services were invoked. These tests cover the full midnight repair path,
  unchanged polls, synchronous enqueue retry, history-read retry, bounded cache,
  premise changes, and cost option changes.
- Ruff lint, Ruff formatting, mypy, and `git diff --check` passed.
- Tests used `.venv/bin/*`: the installed `uv` is 0.12.5 while this project
  requires `>=0.12.14,<0.13`. No dependency or toolchain change was made.

### Final read-only replay against real SP and recorder data

At 19:35 SGT on December 1, source data produced 1067 graph points. Preserving
archived hourly detail produced 1481 reconciliation points.

| Result | Original watermark | Candidate |
| --- | ---: | ---: |
| Rows submitted in the simulated repair | 0 | 9 |
| Missing November 30 hours restored | 0 | 8 |
| December 1 midnight total corrected | No | Yes |
| Identical second replay submissions | 0 | 0 |
| Additional negative transitions | — | 0 |
| October 31 hourly values changed | — | 0 |

The missing 16:00–23:00 hours total **17.2898 kWh**. Midnight changes from
**7144.4145** to **7163.5743 kWh**, accounting for the missing evening plus the
December 1 00:00–00:30 consumption. Existing negative transitions remain
unchanged, rather than being treated as successfully repaired.

Replay used SP's read-only chart endpoint and a SQLite connection opened with
`mode=ro` and `PRAGMA query_only=ON`. All proposed changes were merged into an
in-memory dictionary; nothing was written to recorder.

## Approved live trial: SP AMI reconciliation trial v1

The operator explicitly approved this named two-file trial, fresh backup, and
controlled HA restart in the conversation after reviewing the candidate results.
The procedure below records that scope; it is not approval for another restart,
a historical data repair, a whole-database restore, or an image upgrade.

### Preparation

1. Freeze and record the two candidate file hashes. Recheck deployed hashes,
   active HA version/container identity, SP entry state, and current statistics.
   Stop if deployed SP files changed since investigation; do not overwrite
   unreviewed runtime edits.
2. Create and verify a fresh HA backup including recorder data using the homelab
   backup procedure. Separately preserve the deployed SP integration directory
   and baseline SP statistic rows under a private NAS trial directory. Keep
   secrets and backups outside Git and the static artifact bucket.
3. Record baseline gaps, latest published interval, cumulative totals, existing
   negative-transition timestamps, and active electricity/cost selection.
   Confirm the approved downtime window and existing HA recovery procedure.

### Activation

4. Install only the reviewed `history.py` and `coordinator.py`, preserving their
   ownership/permissions. Verify candidate hashes. Do not deploy the unrelated
   form experiment, modify `.storage`, pull an image, recreate the stack, or
   change any automation.
5. Perform one controlled HA process/container restart within the approved
   window, preserving active image and mounts. An entry reload alone does not
   reliably reload edited Python modules. Verify HA readiness and important
   household integrations after the restart.

### Acceptance

6. Confirm the November 30 missing hours appear, the midnight sum is corrected,
   the October 31 archived hours are unchanged, and no new negative transitions
   or duplicate statistic timestamps appear. Compare actual writes to a fresh
   pre-activation replay; upstream may publish another batch before trial.
7. Observe at least one SP publication batch and one Singapore midnight. Verify
   late previous-day hours import without another reload and unchanged polls
   do not rewrite the window. Review recorder/SP logs for read/import failures.
8. Check cost totals if configured, sensor availability, Energy display, and
   household HA health. The latest-slot sensor may still advance in batches;
   that is not a failed acceptance if SP itself has not published newer slots.

### Rollback boundary

- Preserve candidate logs and newly written state before rollback.
- Restoring the two original Python files plus an approved HA restart reverses
  the **code** change only. It does not undo statistics already written.
- Do not restore an entire old database, `.storage`, image, or HA backup blindly:
  that can discard unrelated household history/configuration. Any data rollback
  needs a separately reviewed, scoped repair or explicit recovery/loss approval.
- Old archived negative transitions are outside this trial's automatic repair
  scope; retain the evidence for a separate historical repair investigation.

## Live trial outcome

### Recovery and preflight

Private NAS trial directory:

```text
/volume1/lab/backups/homeassistant/20261201-sp-ami-trial-v1-1142/
```

It is outside live `/config`, mode **0700**. It contains the original full SP
integration directory, candidate copies, before/after container inspections,
baseline SP statistic rows and source-file hashes, installation receipt,
startup logs, verification results, and the bounded observer output. No backup,
credential, token, full configuration, or private runtime log was published.

The approved source hashes still matched before installation. Free space was
approximately **18.9 TB**. A fresh `backup.create` was issued at **11:42:17 UTC**.
The HTTP client timed out after 60 seconds, but the backup continued; the request
was **not retried**. The archive grew and the backup manager returned to `idle`
by **11:47:37 UTC**. Initial metadata inspection assumed `backup.json`; the
actual tar member is `./backup.json`. Correcting that read-only observer path
allowed verification before any code replacement or outage.

Verified archive:

```text
Custom_backup_2026.11.0_2026-12-01_19.42_17378382.tar
356843520 bytes
```

Its metadata reports HA **2026.11.0**, `exclude_database: false`, and
`protected: false`. The source and private NAS copy have matching SHA-256 hashes;
`SHA256SUMS` and `backup-verification.json` are retained beside it. Existing
protected automatic backups were unchanged. **Recovery status: fresh backup,
restore unverified.** No restore drill, off-host copy, database rollback, image
change, or container recreation was performed. The same container retains its
installed writable-layer dependencies.

### Activation timing and scope

| Event | UTC | Singapore |
| --- | --- | --- |
| Graceful stop requested | 11:49:13 | 19:49:13 |
| Graceful stop completed | 11:49:43 | 19:49:43 |
| Existing container started | 11:49:50 | 19:49:50 |
| First successful SP poll | 11:50:31 | 19:50:31 |
| HA `RUNNING` observed | 11:50:43 | 19:50:43 |
| Recorder acceptance checked | 11:51:19 | 19:51:19 |

The stop/start envelope until observed `RUNNING` was **about 90 seconds**; HTTP
readiness was sampled, so this is not an exact measured frontend outage.
Both approved files were compiled and hash-checked before replacement. Their
UID/GID/mode were preserved. A post-start comparison against all original
non-bytecode integration files confirms **only `history.py` and `coordinator.py`
changed**, matching the frozen candidate hashes above.

The same HA container remained:

```text
0997521e2e437df8c42235725e3b4e239f0fd7c615caf1c62994d0db34026907
image sha256:c0f062fa32399e6634896e396726287ed238589a7726ed247ac60ad4e76fdb2f
```

All before/after running container names, IDs, and images match, including HA's
unchanged image and dependencies. HA reports **2026.11.0**, `RUNNING`, no OOM;
Docker's automatic restart counter remains zero (the deliberate stop/start is
recorded above and does not increment that counter).

### Actual recorder results

Read-only comparison with the saved pre-trial rows confirmed:

- Electricity rows: **1503 → 1511**.
- Exactly **eight inserted hours**, November 30 **16:00–23:00 SGT**.
- Exactly **one revised row**, December 1 **00:00 SGT**, cumulative sum
  **7144.4145 → 7163.5743 kWh**.
- No deleted rows or duplicate timestamps.
- All **24 October 31 hourly rows unchanged**.
- Existing **17 negative electricity transitions unchanged**, including their
  timestamps and amounts; no new negative transitions.
- Gas and bill statistics unchanged. No external electricity-cost series was
  configured/present in this instance, so live cost-series acceptance is not
  applicable; price handling passed the isolated coordinator tests.

This is actual recorder-write evidence, not just the earlier in-memory replay.

### HA health and remaining acceptance

- Verified-TLS HTTPS frontend, metrics, and authenticated config API returned
  **200**; HA state is `RUNNING`.
- SP diagnostics: successful poll at **19:50:31 SGT**, **3667 ms**, `last_error:
  null`, `failed_reads: {}`. Latest published AMI slot remained **11:30 SGT**;
  lack of an upstream batch during restart is not a failure.
- All five monitored Matter availability series match baseline: **three
  available, two already unavailable**. No physical household action was
  exercised or implied to pass.
- No SP statistics-import or recorder failure appeared in the inspected startup
  log. The standard custom-integration warning and optional
  `/frosty/graphql` **Unauthorized** warning were present. No entitlement or
  authentication setting was changed to suppress them.
- Browser Energy-dashboard visual acceptance remains **unverified**: the browse
  tool had no connected browser. API/recorder data and frontend reachability
  passed; they are not a claim that the chart was visually reviewed.

### Bounded read-only observation

An isolated `docker exec` Python observer samples the recorder with
`mode=ro`/`PRAGMA query_only=ON` every **15 minutes**, from **2026-12-01
19:53 SGT** until **2026-12-02 09:00 SGT**. It is a transient process, not an HA
automation, system service, scheduled recurring job, or write/repair agent. It
exits at the deadline; another HA container stop would also end it. It does not
restart HA, call SP, refresh credentials, or modify the database/configuration.

Private evidence files under the trial directory:

- `observations.jsonl`: start/deadline, latest sensor interval, recent daily hour
  coverage/sums, new/changed statistic counts between samples, and any new
  negative-transition timestamps.
- `observer.stderr`: process errors, empty at launch verification.
- `observer.pid`: the dev-side Docker client PID; the Python process reported
  container PID **148**. A `kill -0` check on the dev-side PID returned permission
  denied because the `doas` client is privileged. The observer's own start line
  and completed first sample verified launch; it was **not launched twice**.

The first completed sample at **19:53:47 SGT** showed the repaired series, latest
slot **11:30 SGT**, the same **17** pre-existing negative transitions, and no new
negative timestamps. This proves launch only, not future success. Review later
samples after midnight/the next publication batch before marking the trial fully
accepted. There is no automatic notification or automatic rollback.

## File rollback and dashboard source

On December 2 the operator requested restoring the deployed files without
rolling back data, to separate an incorrect dashboard source from importer bugs.
Both original files were recovered from the private trial backup and their
original SHA-256 hashes were verified:

```text
6f1c4f4d33663c490904b23e353a2bd69112797584c44e1afee64476147fa3fd  history.py
6da3876857bc67cc14be8d160ec398e6491e9bb860e7e564039e34b3dfb3eb46  coordinator.py
```

Ownership/mode were preserved, and the rollback receipt is retained as
`file-rollback-receipt.json` in the private trial directory. All 24 November 30
hourly electricity rows remain in recorder. No database backup was restored,
no statistic was manually removed/rewritten, and no Energy setting was changed
by this rollback operation. The transient observer had already exited when
checked; its output remains available but has not been reviewed for full
midnight/batch acceptance.

**This is a file rollback, not yet an activated runtime rollback.** HA was still
running with `StartedAt: 2026-12-01T11:49:50.310282351Z` at the December 2
09:56 UTC verification. It retains the candidate modules in memory until a
restart/reload actually replaces them. No further restart was performed because
the original importer's first cold import blindly re-sends its loaded window;
the earlier replay demonstrated that it can overwrite an archived hourly
midnight row with a daily total. The code file rollback does not itself undo
that known risk. Plan activation explicitly rather than claiming original
runtime behavior has already been restored.

The dashboard mismatch is separately confirmed: its previous grid source was
`sensor.66_duchess_ave_03_09_singapore_269204_electricity_cumulative`, whose
receipt-time history had no 08:00–15:00 SGT rows on November 30. The imported
`sp_group:2000773523_electricity` series has all 24 hourly rows. At the December 2
09:56 UTC read-only check, Energy configuration selected that external statistic.
The investigator did not change that selection.

External historical statistics are a supported HA pattern (also used by the
installed Opower and Tibber integrations); they need not be entities. The
competing rolling-window cumulative sensor's `total_increasing` classification
is misleading, but changing/removing that sensor is a separate recommendation,
not part of this candidate. Selecting the wrong dashboard series explains the
visible daytime gap; it does not negate the separately reproduced eight-hour
late-import gap in the external statistic.

