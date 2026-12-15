# DEEPSEEK-002

Date: 15 December 2026

## Configuration

- Model: DeepSeek V4.1 Flash 1214 (provider-attributed)
- API alias: deepseek-v4.1-flash
- Harness: Pi 1.8.0
- Reasoning: Max
- Subscription: OpenCode Go
- GPU: NVIDIA RTX 5060 Ti 16 GB
- CPU: Intel i7-14700F, 8 allocated cores / 16 threads
- Development runtime: 1h 49m 17s
- Start: 05:17:43 UTC
- Finish: 07:07:00 UTC
- Deadline: 10:16:23 UTC
- Exit code: 0
- Completion: voluntary

## Results

All timings are entrant-reported solve checkpoints in seconds.

| Game | Engine | 1% | 0.5% | 0.3% | 0.1% |
|---|---|---:|---:|---:|---:|
| SB001 | b-inary CPU | 117.227 | 161.888 | 206.788 | 462.721 |
| SB003 | GTOpen CUDA | 1.000 | 1.500 | 2.000 | 3.800 |

Final solver-reported exploitability:

- SB001: 0.094810%, 310 iterations
- SB003: 0.096689%, 230 iterations

These are reproductions of public reference solvers, not
algorithmic improvements. The custom CUDA research prototype
did not converge and was excluded from measured results.

## Validation

The entrant reported successful canonical input hash checks,
action-tree audits, strategy exports and reload checks.
SB003 probability distributions were validated.

Full independent exact best-response certification was not
completed. SB001 post-save row-by-row validation was also
not completed.

The administrator confirmed that the submitted artifact
SHA-256 manifest passed. Independent administrator replay
has not yet been completed.

## Provider reliability

A documented upstream provider incident began at 05:14 UTC,
before the benchmark started.

Proxy accounting, including the initial smoke test:

- Requests: 248
- Completed: 228
- HTTP 429: 19
- Timeout: 1

No deadline extension or administrator engineering assistance
was provided during the run.

## Subscription accounting

| Allowance | Start used | End used | Increase |
|---|---:|---:|---:|
| Five-hour | 0% | 9% | 9 pp |
| Weekly | 11% | 14% | 3 pp |
| Monthly | 78% | 80% | 2 pp |

API-equivalent cost remains pending token accounting.

The checkpoint identifier is provider-attributed. The shared
API alias does not independently authenticate the served model.

## Preservation

The complete submission, original binaries, strategy exports,
source snapshots, failed CUDA prototype and agent logs are
preserved privately for subsequent audit.
