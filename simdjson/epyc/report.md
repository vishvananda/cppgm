# simdjson benchmarks

Compiler: `c72c4052d513f47a4e45dd34afdf11e177b19612` · CPU: AMD EPYC 7763 64-Core Processor

Unmodified simdjson v5.1.1 (`40a686ab89dc5ee58ec10d0514dd5c99abbc472b`), C++17 `-O3 -g0 -DNDEBUG`. Each backend is compiled separately; the SSE profile enables `-mpopcnt` for all three compilers. Compile times cover `src/simdjson.cpp` to an object; runtime covers repeated DOM parsing of hot input with a reused parser. One GCC-built driver per backend isolates library code generation. All three libraries produce identical canonical JSON for both inputs.

Ratios are reference time / cppgm time: **higher is better**. Medians of paired ABBA/BAAB block ratios; A/A calibration before and after each comparison.

| Backend | Measurement | vs GCC CPU | vs Clang CPU | vs GCC wall | vs Clang wall |
|---|---|---:|---:|---:|---:|
| scalar | Compile | 7.011× | 3.642× | 6.691× | 3.517× |
| scalar | twitter.json | 1.089× | 1.000× | 1.089× | 1.001× |
| scalar | citm_catalog.json | 1.016× | 1.070× | 1.016× | 1.070× |
| sse | Compile | 6.779× | 3.825× | 6.612× | 3.761× |
| sse | twitter.json | 1.022× | 1.010× | 1.022× | 1.010× |
| sse | citm_catalog.json | 1.014× | 0.998× | 1.014× | 0.998× |

Calibration variation above 2%: none. No observations are dropped.

## Toolchains

- cppgm: cppgm 0.13.7 (host configuration: g++)
- gcc: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- clang: Ubuntu clang version 21.1.8 (6ubuntu1)

[Results and per-block ratios](results.json) · [Provenance and header hashes](metadata.json) · [Compile observations](compile-observations.jsonl) · [Runtime observations](runtime-observations.jsonl)

[CI run and complete artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664)
