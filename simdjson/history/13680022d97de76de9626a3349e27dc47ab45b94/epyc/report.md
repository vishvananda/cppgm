# simdjson benchmarks

Compiler: `13680022d97de76de9626a3349e27dc47ab45b94` · CPU: AMD EPYC 7763 64-Core Processor

Unmodified simdjson v5.1.1 (`40a686ab89dc5ee58ec10d0514dd5c99abbc472b`), C++17 `-O3 -g0 -DNDEBUG`. Each backend is compiled separately; the SSE profile enables `-mpopcnt` for all three compilers. Compile times cover `src/simdjson.cpp` to an object; runtime covers repeated DOM parsing of hot input with a reused parser. One GCC-built driver per backend isolates library code generation. All three libraries produce identical canonical JSON for both inputs.

Ratios are reference time / cppgm time: **higher is better**. Medians of paired ABBA/BAAB block ratios; A/A calibration before and after each comparison.

| Backend | Measurement | vs GCC CPU | vs Clang CPU | vs GCC wall | vs Clang wall |
|---|---|---:|---:|---:|---:|
| scalar | Compile | 7.180× | 3.654× | 7.018× | 3.626× |
| scalar | twitter.json | 1.114× | 0.995× | 1.114× | 0.995× |
| scalar | citm_catalog.json | 1.002× | 1.069× | 1.001× | 1.069× |
| sse | Compile | 7.095× | 3.866× | 6.736× | 3.749× |
| sse | twitter.json | 1.014× | 1.013× | 1.014× | 1.013× |
| sse | citm_catalog.json | 1.014× | 0.999× | 1.014× | 0.999× |

Calibration variation above 2%: scalar twitter.json gcc cpu A/A before: 0.979×; scalar twitter.json gcc wall A/A before: 0.979×. No observations are dropped.

## Toolchains

- cppgm: cppgm 0.13.8 (host configuration: g++)
- gcc: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- clang: Ubuntu clang version 21.1.8 (6ubuntu1)

[Results and per-block ratios](results.json) · [Provenance and header hashes](metadata.json) · [Compile observations](compile-observations.jsonl) · [Runtime observations](runtime-observations.jsonl)

[CI run and complete artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003)
