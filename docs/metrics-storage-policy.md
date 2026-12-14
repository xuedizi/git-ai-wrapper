# Git AI storage and retention

## Default behavior

Local statistics use source rows in the SQLite `metrics` table. Enterprise
delivery uses a separate inbox and a per-destination outbox. Releasing an
inbox reservation leaves the source metric and its local statistics intact.
The default enterprise retention period remains 30 days.

Local history keeps its 365-day cutoff. Each transaction examines at most
500 IDs and preserves unprojected inbox sources. The worker resumes an
unfinished scan using a persisted cursor and upper bound. Corrupt session
frames are retained for investigation. No automatic database compaction runs.

## Optional identity filtering

Follow the [publisher instructions](enterprise-metrics.md#identity-filtering-opt-in)
to preview incomplete identity snapshots and inspect exclusions before
enabling any removal. The defaults are `filter_missing_identity=false` and
`identity_cleanup="off"`. Filtering records a loss by reason and never
acknowledges delivery. Preserve the original source and event IDs on rollback.

Compare counts by reason, pending deliveries and acknowledgments before and
after each rollout. The following values should agree on a consistent snapshot.

```sql
SELECT bytes AS charged_bytes,
       (SELECT COALESCE(SUM(bytes), 0) FROM enterprise_inbox) AS expected_bytes
FROM enterprise_usage WHERE id = 1;
```

## Isolated session compression pilot

Normal builds can read legacy TEXT and checksummed GAS v1 zlib frames.
They do not run the migration writer. **Older clients can fail to read
compressed sessions.** Run the pilot only on an isolated Unix database copy
with a verified backup and compatible readers and writers.

1. Apply the patches to the pinned upstream tag and build with the Cargo
   feature `metrics-storage-pilot`. Start the isolated daemon with
   `TAC_GIT_AI_SESSION_STORAGE=compress` for one scan. Sessions older than
   seven days are eligible at 4 KiB through 8 MiB. The full frame must save
   at least 20% and decode to the exact original bytes.
2. Check errors, lock retries, free space and WAL growth. Each batch scans
   at most 100 rows. Insufficient disk headroom, a large WAL, persistent lock
   contention or decoding errors stop the scan. Investigate before restarting.
3. Compare overall and per-repository usage for 1, 7, 30 and 365 days and all
   history with a fixed clock. Check tokens, costs, attribution, recovery,
   retry payloads and acknowledgments. Stop on any discrepancy.
4. For rollback, stop compression and run the same pilot build with
   `TAC_GIT_AI_SESSION_STORAGE=restore`. Verify integrity and the statistics
   again. Before downgrading, confirm that this query returns zero and remove
   any unsupported publisher settings.

```sql
SELECT COUNT(*) FROM metrics WHERE typeof(event_json) = 'blob';
```

Track logical queue bytes, reusable SQLite pages and disk space separately.
Include the WAL and shared-memory files when measuring disk usage. Only
consider offline compaction after stopping all database users, verifying
a restorable backup and checking temporary disk space.

## Reproduction

Run `bash scripts/test-patched-git-ai.sh` and
`python3 -B -m unittest discover -s scripts -p '*_test.py'` from the wrapper.
For the opt-in synthetic benchmark, use an isolated HOME and the patched
upstream checkout with `cargo test --locked --lib storage_migration_benchmark -- --ignored --nocapture`.
Synthetic savings depend on payload compressibility.
