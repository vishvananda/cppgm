# simdjson benchmarks

Compiler: `bab034e968160b4c8af39502325881ecbb02c8d7` · CPU: AMD EPYC 7763 64-Core Processor

Unmodified simdjson v5.1.1 (`40a686ab89dc5ee58ec10d0514dd5c99abbc472b`), C++17 `-O3 -g0 -DNDEBUG`. Each backend is compiled separately; the SSE profile enables `-mpopcnt` for all three compilers. Compile times cover `src/simdjson.cpp` to an object; runtime covers repeated DOM parsing of hot input with a reused parser. One GCC-built driver per backend isolates library code generation. All three libraries produce identical canonical JSON for both inputs.

Ratios are reference time / cppgm time: **higher is better**. Medians of paired ABBA/BAAB block ratios; A/A calibration before and after each comparison.

| Backend | Measurement | vs GCC CPU | vs Clang CPU | vs GCC wall | vs Clang wall |
|---|---|---:|---:|---:|---:|
| scalar | Compile | 7.101× | 3.711× | 6.937× | 3.681× |
| scalar | twitter.json | 1.088× | 0.981× | 1.088× | 0.981× |
| scalar | citm_catalog.json | 0.999× | 1.067× | 0.999× | 1.067× |
| sse | Compile | 6.847× | 3.817× | 6.658× | 3.761× |
| sse | twitter.json | 1.018× | 1.011× | 1.018× | 1.011× |
| sse | citm_catalog.json | 1.009× | 0.997× | 1.009× | 0.997× |

Calibration variation above 2%: scalar Compile clang cpu A/A before: 0.978×; scalar Compile clang wall A/A before: 0.978×. No observations are dropped.

## Toolchains

- cppgm: cppgm 0.13.6 (host configuration: g++)
- gcc: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- clang: Ubuntu clang version 21.1.8 (6ubuntu1)

[Results and per-block ratios](results.json) · [Provenance and header hashes](metadata.json) · [Compile observations](compile-observations.jsonl) · [Runtime observations](runtime-observations.jsonl)

[CI run and complete artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949)
