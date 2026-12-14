# simdjson benchmarks

Compiler: `4c83c8436fad08d87e00bebb36a32d46545c559e` · CPU: Intel(R) Xeon(R) 6975P-C

Unmodified simdjson v5.1.1 (`40a686ab89dc5ee58ec10d0514dd5c99abbc472b`), C++17 `-O3 -g0 -DNDEBUG`. Each backend is compiled separately; the SSE profile enables `-mpopcnt` for all three compilers. Compile times cover `src/simdjson.cpp` to an object; runtime covers repeated DOM parsing of hot input with a reused parser. One GCC-built driver per backend isolates library code generation. All three libraries produce identical canonical JSON for both inputs.

Ratios are reference time / cppgm time: **higher is better**. Medians of paired ABBA/BAAB block ratios; A/A calibration before and after each comparison.

| Backend | Measurement | vs GCC CPU | vs Clang CPU | vs GCC wall | vs Clang wall |
|---|---|---:|---:|---:|---:|
| scalar | Compile | 6.522× | 2.993× | 6.183× | 2.891× |
| scalar | twitter.json | 1.022× | 0.919× | 1.022× | 0.919× |
| scalar | citm_catalog.json | 1.075× | 1.054× | 1.075× | 1.054× |
| sse | Compile | 6.376× | 3.048× | 6.124× | 2.968× |
| sse | twitter.json | 1.025× | 0.990× | 1.025× | 0.990× |
| sse | citm_catalog.json | 0.996× | 1.027× | 0.996× | 1.027× |

Calibration variation above 2%: none. No observations are dropped.

## Toolchains

- cppgm: cppgm 0.13.10 (host configuration: g++)
- gcc: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- clang: Ubuntu clang version 21.1.8 (6ubuntu1)

[Results and per-block ratios](results.json) · [Provenance and header hashes](metadata.json) · [Compile observations](compile-observations.jsonl) · [Runtime observations](runtime-observations.jsonl)

[CI run and complete artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349)
