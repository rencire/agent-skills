# Twelve-Factor checklist

Adapted from [The Twelve-Factor App](https://12factor.net/). Use the questions
to identify assumptions about the host. Record exceptions and their operational
consequences. A single-host daemon and a replicated API have different needs.

| Factor | What to verify |
| --- | --- |
| Codebase | Can an operator trace each deployed artifact to a reviewed source revision? |
| Dependencies | Are libraries, runtime tools and required host capabilities declared and reproducible on a clean machine? |
| Config | Can operators change deployment settings without rebuilding? Validate environment variables, mounted files or secret references at startup. |
| Backing services | Can operators change database, broker or remote API endpoints and credentials without editing code? Check compatibility before switching. |
| Build, release, run | Promote an immutable artifact with versioned configuration references. Record the release identity and rollback procedure. |
| Processes | Identify state that must survive process replacement. Keep temporary caches disposable and assign durable data an explicit owner. |
| Port binding | For network services, make the listen address configurable and limit exposure. A queue consumer may need no inbound port. |
| Concurrency | Check which processes can run concurrently, what limits capacity and which operations require coordination. |
| Disposability | Measure startup and drain time against supervisor deadlines. Kill the process mid-operation and verify recovery. |
| Dev/prod parity | Exercise production-relevant database, queue, permission and timeout behavior in tests. Document differences in local substitutes. |
| Logs | Emit structured events to a stream the host collects. Verify redaction, retention and access controls. |
| Admin processes | Run migrations, backfills and repairs with compatible release code and scoped credentials. Make interruption, restart and concurrent execution safe. |

## Example: single-host SQLite service

Keep the database on persistent storage outside the replaceable application
directory. Document which instance owns it, how writers coordinate and how
to handle lock contention. Use a SQLite-aware backup procedure, especially
in WAL mode where copying the main file alone can miss committed writes.
Restore a backup and exercise a representative query before relying on it.

Replacing the process should preserve records. Losing the host requires a
separate recovery plan. Adding replicas with independent local files creates
divergent state unless the application explicitly manages that distribution.
