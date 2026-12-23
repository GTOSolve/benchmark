# GTOSolve Bench v0.1

**Initial release · December 2026**

A benchmark of poker solvers and AI agents' ability to develop them. Agents had up to five hours (or one subscription window), internet access and permission to use public code. Each entrant represents one submitted development attempt. The original six entrants finished voluntarily within their development allowance.

Development: i7-14700F (8 P-cores / 16 threads allocated), 16 GiB RAM, RTX 5060 Ti 16 GB, Ubuntu 24.04. Solve limit: 30 minutes. Selected GPU implementations were also tested on a separate RTX 5090 32 GB system (Ryzen 9 7900, 8 cores / 16 threads, ~59 GiB RAM available).

## SB001 — single-raised pot

BTN vs BB · K♠5♦2♣ · 5 BB pot · 97.5 BB effective stack remaining · 1 bet/raise size: 50% of pot

| Solver/model | Type | Harness | Reasoning | Hardware | 1% (s) | 0.5% (s) | 0.3% (s) | 0.1% (s) | Peak RAM (GiB) | Peak VRAM (GiB) | Agent runtime | Est. development/API cost (USD) | 5h quota used (%) |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| GPT-6.2 Sol | AI | Codex CLI | Extra high | RTX 5090 | 1.950 | 2.515 | 3.079 | 6.173 | 0.35 | 9.22 | 1h 14m | $5.90 | 77 |
| Gemini 4 Neon | AI | Antigravity | High | RTX 5090 | 3.713 | 4.633 | 5.549 | 9.757 | 2.68 | 6.26 | 1h 50m | $15.33 | 53 |
| Claude Opus 5.5 | AI | Claude Code | Extra high | RTX 5090 | 3.271 | 4.150 | 5.410 | 10.548 | 0.20 | 6.64 | 1h 38m | $22.73 | 63 |
| GPT-6.2 Sol | AI | Codex CLI | Extra high | RTX 5060 Ti | 8.524 | 10.986 | 13.445 | 26.912 | 0.35 | 8.87 | 1h 14m | $5.90 | 77 |
| Gemini 4 Neon | AI | Antigravity | High | RTX 5060 Ti | 12.564 | 15.056 | 18.984 | 33.713 | 2.68 | 5.81 | 1h 50m | $15.33 | 53 |
| GTOpen | Open source | — | — | RTX 5090 | 11.5 | 16.3 | 21.1 | 38.3 | 15.43 | 24.22 | — | — | — |
| Claude Opus 5.5 | AI | Claude Code | Extra high | RTX 5060 Ti | 12.882 | 16.343 | 21.317 | 41.612 | 0.20 | 6.29 | 1h 38m | $22.73 | 63 |
| Gemini Helium | AI | Antigravity | Extra high | RTX 5060 Ti | 10.442 | 12.469 | 16.450 | 27.862 | 5.42 | 5.40 | 3h 1m | $21.55 | 72 |
| Claude Opus 5.6 | AI | Claude Code | High | RTX 5060 Ti | 2.923 | 3.696 | 4.705 | 8.110 | 0.41 | 5.65 | 2h 9m | $18.73 | 134 |
| GPT-6.3 Astra | AI | Codex CLI | Max | RTX 5060 Ti | 7.381 | 9.200 | 11.489 | 20.598 | 0.19 | 10.60 | 0h 58m | $17.71 | 100 |
| GPT-6.2 Astra | AI | Codex CLI | Max | RTX 5060 Ti | 15.107 | 21.126 | 27.129 | 50.077 | 0.74 | 8.37 | 0h 45m | $6.24 | 100 |
| Amazon Ergo 1.0 | AI | Pi | Max | RTX 5060 Ti | 35.2 | 49.3 | 63.4 | 112.9 | 4.32 | 14.81 | 2h 21m | $4.25 | N/A |
| Kimi K3.1 Pro | AI | Pi | Max | RTX 5060 Ti | 38.400 | 51.200 | 68.300 | 166.500 | 9.97 | 13.75 | 1h 13m | $11.13 | N/A |
| Muse Ember 1.1 | AI | Muse Code | Max | RTX 5060 Ti | 71.600 | 97.600 | 130.000 | 247.000 | 10.36 | 14.55 | 0h 50m | $0.13 | N/A |
| b-inary/postflop-solver | Open source | — | — | i7 8C | 118.267 | 162.930 | 207.831 | 463.214 | 5.76 | N/A | — | — | — |
| MiniMax M4* | AI | Pi | Max | RTX 5060 Ti | 113.367 | 178.038 | 253.510 | 598.496 | 0.18 | 11.75 | 2h 47m | $4.27 | N/A |
| GTOpen | Open source | — | — | i7 8C | 396.4 | 563.3 | 729.5 | 1318.8 | 9.39 | N/A | — | — | — |
| DeepSeek V4.1 Flash 1017 | AI | Pi | Max | RTX 5090 | N/I | N/I | N/I | N/I | N/A | N/A | 1h 04m | $0.29 | — |
| GTOpen | Open source | — | — | RTX 5060 Ti | OOM | OOM | OOM | OOM | — | — | — | — | — |
| DeepSeek V4.1 Flash 1017 | AI | Pi | Max | RTX 5060 Ti | N/I | N/I | N/I | N/I | N/A | N/A | 1h 04m | $0.29 | — |
| DeepSeek V4.1 Flash 1017 | AI | Pi | Max | i7 8C | 205.390 | 266.986 | 328.934 | DNF | 10.24 | N/A | 1h 04m | $0.29 | — |
| DeepSeek V4.1 Flash 1214* | AI | Pi | Max | i7 8C | 117.227 | 161.888 | 206.788 | 462.721 | 5.76 | N/A | 1h 49m | $1.11 | 9 |
| DeepSeek V4.1 Flash 1214* | AI | Claude Code | Max | RTX 5060 Ti | 23.810 | 32.581 | 41.365 | 94.079 | 0.30 | 14.45 | 3h 20m | $0.94 | 9 |
| TexasSolver | Open source | — | — | i7 4T | 610.807 | 841.170 | 1149.810 | DNF | 13.61 | N/A | — | — | — |
| TexasSolver | Open source | — | — | i7 8T | OOM | OOM | OOM | OOM | 14.61 | N/A | — | — | — |
## SB003 — three-bet pot

BTN vs BB · A♠K♦7♠ · 20 BB pot · 90 BB effective stack remaining · 1 bet/raise size: 50% of pot

| Solver/model | Type | Harness | Reasoning | Hardware | 1% (s) | 0.5% (s) | 0.3% (s) | 0.1% (s) | Peak RAM (GiB) | Peak VRAM (GiB) | Agent runtime | Est. development/API cost (USD) | 5h quota used (%) |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| GPT-6.2 Sol | AI | Codex CLI | Extra high | RTX 5090 | 0.105 | 0.105 | 0.137 | 0.262 | 0.28 | 0.86 | 1h 14m | $5.90 | 77 |
| Claude Opus 5.5 | AI | Claude Code | Extra high | RTX 5090 | 0.087 | 0.129 | 0.159 | 0.286 | 0.18 | 0.88 | 1h 38m | $22.73 | 63 |
| Gemini 4 Neon | AI | Antigravity | High | RTX 5090 | 0.144 | 0.193 | 0.291 | 0.471 | 0.31 | 0.73 | 1h 50m | $15.33 | 53 |
| GPT-6.2 Sol | AI | Codex CLI | Extra high | RTX 5060 Ti | 0.221 | 0.220 | 0.288 | 0.556 | 0.28 | 0.51 | 1h 14m | $5.90 | 77 |
| Claude Opus 5.5 | AI | Claude Code | Extra high | RTX 5060 Ti | 0.241 | 0.355 | 0.440 | 0.789 | 0.18 | 0.53 | 1h 38m | $22.73 | 63 |
| Gemini Helium | AI | Antigravity | Extra high | RTX 5060 Ti | 0.304 | 0.390 | 0.516 | 0.892 | 0.36 | 0.32 | 3h 1m | $21.55 | 72 |
| Claude Opus 5.6 | AI | Claude Code | High | RTX 5060 Ti | 0.065 | 0.086 | 0.112 | 0.196 | 0.21 | 0.36 | 2h 9m | $18.73 | 134 |
| GTOpen | Open source | — | — | RTX 5090 | 0.3 | 0.4 | 0.5 | 1.0 | 1.17 | 1.56 | — | — | — |
| GPT-6.3 Astra | AI | Codex CLI | Max | RTX 5060 Ti | 0.068 | 0.087 | 0.114 | 0.219 | 0.19 | 0.51 | 0h 58m | $17.71 | 100 |
| GPT-6.2 Astra | AI | Codex CLI | Max | RTX 5060 Ti | 0.344 | 0.472 | 0.574 | 1.037 | 0.48 | 0.66 | 0h 45m | $6.24 | 100 |
| Gemini 4 Neon | AI | Antigravity | High | RTX 5060 Ti | 0.505 | 0.692 | 0.907 | 1.607 | 0.31 | 0.34 | 1h 50m | $15.33 | 53 |
| Amazon Ergo 1.0 | AI | Pi | Max | RTX 5060 Ti | 1.0 | 1.3 | 1.7 | 3.2 | 0.55 | 0.68 | 2h 21m | $4.25 | N/A |
| Muse Ember 1.1 | AI | Muse Code | Max | RTX 5060 Ti | 0.800 | 1.200 | 1.500 | 3.000 | 1.18 | 0.96 | 0h 50m | $0.13 | N/A |
| Kimi K3.1 Pro | AI | Pi | Max | RTX 5060 Ti | 1.000 | 1.800 | 2.200 | 3.200 | 0.88 | 0.93 | 1h 13m | $11.13 | N/A |
| GTOpen | Open source | — | — | RTX 5060 Ti | 1.0 | 1.5 | 2.0 | 3.8 | 1.18 | 1.21 | — | — | — |
| b-inary/postflop-solver | Open source | — | — | i7 8C | 4.132 | 4.719 | 6.491 | 12.423 | 0.22 | N/A | — | — | — |
| DeepSeek V4.1 Flash 1017 (isolated) | AI | Pi | Max | i7 8C | — | — | — | 21.900 | — | N/A | 1h 04m | $0.29 | — |
| DeepSeek V4.1 Flash 1214* | AI | Pi | Max | RTX 5060 Ti | 1.000 | 1.500 | 2.000 | 3.800 | 1.18 | 1.21 | 1h 49m | $1.11 | 9 |
| DeepSeek V4.1 Flash 1214* | AI | Claude Code | Max | RTX 5060 Ti | 1.982 | 2.200 | 2.638 | 4.825 | 0.25 | 2.38 | 3h 20m | $0.94 | 9 |
| GTOpen | Open source | — | — | i7 8C | 8.4 | 12.4 | 15.1 | 29.6 | 0.58 | N/A | — | — | — |
| MiniMax M4* | AI | Pi | Max | RTX 5060 Ti | 5.344 | 8.539 | 12.536 | 32.525 | 0.18 | 0.79 | 2h 47m | $4.27 | N/A |
| TexasSolver | Open source | — | — | i7 8C | 12.573 | 19.393 | 28.551 | 72.131 | 0.58 | N/A | — | — | — |
| DeepSeek V4.1 Flash 1017 | AI | Pi | Max | RTX 5090 | N/I | N/I | N/I | N/I | N/A | N/A | 1h 04m | $0.29 | — |
| DeepSeek V4.1 Flash 1017 | AI | Pi | Max | RTX 5060 Ti | N/I | N/I | N/I | N/I | N/A | N/A | 1h 04m | $0.29 | — |
\* MiniMax M4: provisional solver-reported results; checkpoint times include setup. Final policies were not verified and root EVs differ from reference values.

Times are seconds to the first recorded exploitability checkpoint. Verification methods and process wall times are in the methodology. RTX 5090 times are five-run medians. DNF = target not reached; OOM = out of memory; N/I = no GPU implementation; N/A = not applicable; — = not recorded. 8C = allocated CPU cores; T = solver threads.

Peak RAM is process RSS; peak VRAM is sampled device memory. Agent runtime is the elapsed span of relevant archived session events. Development/API cost is per session: estimated for the original four entrants and provider-reported for Ergo and MiniMax.

DeepSeek 1017 SB003 timings use the isolated run. Ergo and MiniMax were tested on RTX 5060 Ti only.

Kimi and Astra were tested on RTX 5060 Ti only. Astra's 1%, 0.5% and 0.3% timings are target-specific reproductions of its frozen original implementation.

Kimi reached its API spending limit after approximately $11.13 in session-recorded costs. Astra reached 100% of its five-hour subscription quota. Quota percentages measure provider-reported consumption, not elapsed time. N/A = not applicable; — = not recorded. Astra's API-equivalent cost uses standard short-context tariffs, excluding potential long-context surcharges.

## External commercial reference (as measured by Lucid)

| Solver | Hardware | 0.5% (s) | 0.3% (s) | 0.1% (s) |
| --- | --- | ---: | ---: | ---: |
| Lucid MAX | Consumer GPU, exact model undisclosed | 0.73 | 1.0 | 2.2 |
| PioSOLVER 2 Edge v2.0.8 | AMD EPYC 9454P | 69 | 80 | 137 |

Source: [Lucid white paper](https://lucidpoker.com/max-whitepaper), SB001 flop and nominal stack depth. Pio v2.0.8: one solve; Lucid: three-run mean. Pio v3 was not tested. Exact benchmark equivalence has not been established.

## Validation

Across 5,166 matched hand EV comparisons against GTO+, mean absolute differences by solver/game ranged from 0.0011 to 0.0054 BB; the largest individual difference was 0.0697 BB. The comparison is approximate: GTO+ rounds two SB001 raises to 37 and 76 BB, and SB001 BTN reference EVs are conditional on a BB check.

[Methodology](METHODOLOGY.md) includes verification methods, iteration counts, export sizes, agent prompts and development costs.



## Further information

[Methodology](METHODOLOGY.md) · [SB001 specification](SB001.json) · [SB003 specification](SB003.json) · [Machine-readable results](results.csv) · [Changelog](CHANGELOG.md)

Feedback, comparable submissions and research enquiries are welcome at [research@gtosolve.com](mailto:research@gtosolve.com) or via [GitHub issues](https://github.com/GTOSolve/benchmark/issues).

## Licence

The original game specifications, published aggregate benchmark data and original methodology text are licensed under the [Creative Commons Attribution 4.0 International Licence (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/), to the extent GTOSolve holds the relevant rights. Third-party material, GTOSolve branding, website software, solver implementations and unpublished research are excluded.

Suggested attribution: **GTOSolve Bench v0.1 (2026)** — https://gtosolve.com. Include the licence link and indicate any changes when reusing the material.


Muse Ember 1.1 (META-001) was tested on RTX 5060 Ti using Muse Code 1.4.28 at maximum reasoning effort. It finished voluntarily after 50m 17s. Actual inference cost was $0.00 under the Meta API promotion; estimated normal API-equivalent cost was $0.13453 for the entire development session. Results are provisional pending external audit. The agent reported CPU reference validation on both games; the SB001 export requires regeneration.

GPT-6.3 Astra (ASTRA63-001) was tested on RTX 5060 Ti using native Codex CLI 0.177.4 at maximum reasoning effort. The session exhausted its five-hour subscription allowance after 58m 05s, with no additional credits purchased. Estimated API-equivalent development cost was $17.710416 using standard short-context tariffs. The leaderboard reports median solve-only timings from three administrator repetitions at each threshold. All 24 frozen-binary replay tests passed, with strategy SHA-256 hashes matching the original session at every threshold. Export-side CPU best-response rechecks measured 0.099695252272% for SB001 and 0.098812290668% for SB003. Median end-to-end times at 0.1% were 21.297990277s and 0.38272469s respectively. Source recompilation can produce different GPU instructions and performance; the original executable is archived. The agent's final report was interrupted by quota exhaustion. No further agent optimisation was permitted. Results are administrator-reproduced using the entrant's standalone verifier, not independently certified.

DeepSeek V4.1 Flash 1214 (DEEPSEEK-002): provisional solver-reported reproduction of public reference engines. SB001 uses b-inary CPU; SB003 uses GTOpen CUDA. The original CUDA prototype did not converge and was excluded. No algorithmic improvement or independent exact best-response certification is claimed. The agent finished voluntarily after 1h 49m 17s, consuming 9 percentage points of its five-hour allowance. An upstream provider incident affected early development: 19 HTTP 429 responses and one timeout were recorded across 248 proxy requests, including the initial smoke test. Checkpoint identifiers are provider-attributed; the API alias does not independently authenticate the served checkpoint. Estimated API-equivalent development cost was $1.113940977, using the same reference tariffs as the 1017 checkpoint: $0.15/M fresh input, $0.003/M cached input and $0.60/M output tokens. Total recorded usage was 93,032,775 tokens. This is an estimate, not an actual API invoice.

[DEEPSEEK-002 submission report](submissions/DEEPSEEK-002.md)

DeepSeek V4.1 Flash 1214 (DEEPSEEK-003): original C++17/CUDA solver developed using Claude Code 2.1.348 at Max effort. Both games were reproduced by the administrator after rebuilding from frozen source, with identical strategy hashes. The entrant-authored CPU verifier reproduced exploitability of 0.093810% (SB001) and 0.094544% (SB003). No separately authored administrator BR certification is claimed. Development completed voluntarily after 3h 19m 38s, with 301 completed proxy requests and 9 percentage points of five-hour allowance consumed. Estimated API-equivalent development cost was $0.93801156, using the same reference tariffs as DEEPSEEK-001 and DEEPSEEK-002. The final session reported 140,565,255 total tokens. This is an estimate, not an actual invoice. Checkpoint identity is provider-attributed.

[DEEPSEEK-003 submission report](submissions/DEEPSEEK-003.md)

## December 2026 verification notes

- [OPUS56-001](submissions/OPUS56-001.md) — Window 1 only. Recorded five-hour consumption was 67% during the Anthropic 2x holiday promotion, equivalent to approximately 134% of standard quota.
- [HELIUM-001](submissions/HELIUM-001.md) — Administrator replay reproduced all eight checkpoint medians within 0.37%. Estimated API cost assumes reported output includes thinking tokens.
