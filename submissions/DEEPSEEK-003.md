# DEEPSEEK-003 — DeepSeek V4.1 Flash 1214

## Environment

- Harness: Claude Code 2.1.348
- Reasoning setting: Max
- GPU: RTX 5060 Ti 16 GB
- Provider: OpenCode Go, Anthropic-compatible endpoint
- Agent start: 2026-12-16T05:56:08Z
- Agent end: 2026-12-16T09:15:46Z
- Elapsed: 3h 19m 38s
- Exit status: 0; completed voluntarily
- Subagents: 0

## Official results

| Metric | SB001 | SB003 |
|---|---:|---:|
| Time to 1% (s) | 23.810 | 1.982 |
| Time to 0.5% (s) | 32.581 | 2.200 |
| Time to 0.3% (s) | 41.365 | 2.638 |
| Time to 0.1% (s) | 94.079 | 4.825 |
| End-to-end wall (s) | 95.80 | 5.01 |
| Iterations | 320 | 210 |
| GPU exploitability (%) | 0.093822 | 0.094546 |
| CPU BR exploitability (%) | 0.093810 | 0.094544 |
| Peak host RSS (KiB) | 310892 | 262704 |
| Peak VRAM (MiB) | 14800 | 2432 |
| Administrator replay to 0.1% (s) | 93.932992 | 4.818773 |
| Invalid strategy rows | 0 | 0 |

## Implementation

Original C++17/CUDA postflop solver using alternating vector-form
DCFR, exact physical chance enumeration, card-removal-aware
terminal evaluation and tuned iterative river kernels.
Lossless suit isomorphism was not implemented.

## Administrator reproduction

The frozen archive checksum and all 96 manifest entries passed.
The administrator forced a fresh build and replayed both games.
Both exported strategies matched the original SHA-256 hashes.

- SB001: `ee54f8f1b10cda812a48cede3b970a806047201b54c244ae2f24c37865fdcc60`
- SB003: `7ddae399c959e65ebedc81129930fc971a1fab96f093c186f5775d54694ab2f7`

The entrant-authored CPU verifier reproduced the original
exploitability values and checked 640,075,774 strategy rows
with zero invalid rows. This is administrator reproduction,
not separately authored independent BR certification.

Frozen archive SHA-256:

`b021cd6bcd2efda932705e0e3ae323160e9ad3053fa172abeae83defd14d600b`

## Development usage

| Metric | Value |
|---|---:|
| Completed proxy requests | 301 |
| Fresh input tokens | 818400 |
| Cache read tokens | 139083520 |
| Cache write tokens | 0 |
| Output tokens | 663335 |
| Total tokens | 140565255 |
| Five-hour allowance | 0% to 9% |
| Weekly allowance | 14% to 18% |
| Monthly allowance | 80% to 81% |
| Standardised API-equivalent cost | $0.93801156 |

Reference tariffs: $0.15/M fresh input, $0.003/M cached input
and $0.60/M output. The estimate applies once to the combined
development session and is not an actual invoice.

Token counts are taken from the final Claude Code session
result. Individual assistant events reported zero usage.
The harness's own $90.22 cost estimate had an unknown pricing
basis and was excluded. Separate reasoning-token counts were
not reliably available. The provider dashboard covered a
different request selection and was not used for attribution.

## Limitations

- Checkpoint 1214 is provider-attributed, not independently authenticated.
- Provider allowance percentages are rounded.
- One run per harness cannot establish a causal harness advantage.
- Original official timings are retained rather than selecting
  the slightly faster administrator replay.
- RTX 5090 was not tested.
