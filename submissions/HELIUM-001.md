# HELIUM-001 — Gemini Helium

## Environment

- Benchmark date: 22 December 2026
- Hardware: NVIDIA RTX 5060 Ti 16 GB
- Harness: Antigravity
- Reasoning: Extra high
- Development duration: 3h 1m
- Estimated API-equivalent cost: $21.55
- Five-hour quota: 72%

## Results

Median solve checkpoints in seconds.

| Game | 1% | 0.5% | 0.3% | 0.1% | Admin 0.1% | Verified exploitability |
|---|---:|---:|---:|---:|---:|---:|
| SB001 | 10.4424 | 12.4688 | 16.4495 | 27.8619 | 27.7609 | 0.096504% |
| SB003 | 0.3037 | 0.3895 | 0.5165 | 0.8916 | 0.8942 | 0.099028% |

## Development and verification

Administrator replay reproduced all eight checkpoint medians within 0.37%. Estimated API cost assumes reported output includes thinking tokens.

Antigravity CLI 1.6.2 using gemini-helium-xhigh. Elapsed launcher duration was 3h 01m 23s.

Five-hour quota remaining fell from 99% to 27%. Weekly quota remaining fell from 99% to 81%.

Estimated API-equivalent cost uses 6,368,998 input tokens at $1.50 per million, 868,689 output tokens at $7.50 per million and 73,020,795 cached tokens at $0.075 per million. The estimate is $21.55 if thinking tokens are included in output and $23.99 if separately charged.

Three SB001 and five SB003 repetitions were used. The first run of each game exported a strategy.

Submitted binaries postdate the original timing logs. Administrator replay reproduced all eight checkpoint medians within 0.37%.

Fresh administrator exports achieved 0.097667% and 0.098724% respectively. Clean-build exports achieved 0.099505% and 0.093773%.

The standalone verifier passed its Kuhn equilibrium test and 200,000 hand evaluator comparisons.

## Reproducibility

The administrator reproduced both games using the submitted
binaries and performed a clean source rebuild.

The CPU verifier rebuilt byte-identically. The CUDA solver
binary differed after compilation and passed functional checks.
The reason for the binary difference remains undetermined.

Verification uses the entrant-authored standalone best-response
implementation. No third-party certification is claimed.

Timing excludes initialisation, strategy export and external
verification. Memory figures include sampled device memory
and peak process RSS from the original runs.

Development expenditure is shared across both benchmark games.
API-equivalent costs are estimates.
