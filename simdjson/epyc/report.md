# simdjson benchmarks

Compiler: `fb7c0f3c49e78888d85be07a1b7bc18f0a46dcae` · CPU: AMD EPYC 7763 64-Core Processor

Unmodified simdjson v5.1.1 (`40a686ab89dc5ee58ec10d0514dd5c99abbc472b`), C++17 `-O3 -g0 -DNDEBUG`. Each backend is compiled separately; the SSE profile enables `-mpopcnt` for all three compilers. Compile times cover `src/simdjson.cpp` to an object; runtime covers repeated DOM parsing of hot input with a reused parser. One GCC-built driver per backend isolates library code generation. All three libraries produce identical canonical JSON for both inputs.

Ratios are reference time / cppgm time: **higher is better**. Medians of paired ABBA/BAAB block ratios; A/A calibration before and after each comparison.

| Backend | Measurement | vs GCC CPU | vs Clang CPU | vs GCC wall | vs Clang wall |
|---|---|---:|---:|---:|---:|
| scalar | Compile | 6.942× | 3.613× | 6.582× | 3.462× |
| scalar | twitter.json | 1.092× | 0.997× | 1.093× | 0.997× |
| scalar | citm_catalog.json | 1.014× | 1.068× | 1.014× | 1.068× |
| sse | Compile | 6.751× | 3.790× | 6.476× | 3.671× |
| sse | twitter.json | 1.018× | 1.015× | 1.018× | 1.015× |
| sse | citm_catalog.json | 1.010× | 0.999× | 1.010× | 0.999× |

Calibration variation above 2%: sse citm_catalog.json clang cpu A/A after: 0.979×; sse citm_catalog.json clang wall A/A after: 0.979×. No observations are dropped.

## Toolchains

- cppgm: cppgm 0.13.0 (host configuration: g++)
- gcc: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- clang: Ubuntu clang version 21.1.8 (6ubuntu1)

[Results and per-block ratios](results.json) · [Provenance and header hashes](metadata.json) · [Compile observations](compile-observations.jsonl) · [Runtime observations](runtime-observations.jsonl)

[CI run and complete artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872)
