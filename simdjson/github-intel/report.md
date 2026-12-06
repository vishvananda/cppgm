# simdjson benchmarks

Compiler: `7168d7432d2f4b6a49eb97a5e5077f339001dbc9` · CPU: Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz

Unmodified simdjson v5.1.1 (`40a686ab89dc5ee58ec10d0514dd5c99abbc472b`), C++17 `-O3 -g0 -DNDEBUG`. Each backend is compiled separately; the SSE profile enables `-mpopcnt` for all three compilers. Compile times cover `src/simdjson.cpp` to an object; runtime covers repeated DOM parsing of hot input with a reused parser. One GCC-built driver per backend isolates library code generation. All three libraries produce identical canonical JSON for both inputs.

Ratios are reference time / cppgm time: **higher is better**. Medians of paired ABBA/BAAB block ratios; A/A calibration before and after each comparison.

| Backend | Measurement | vs GCC CPU | vs Clang CPU | vs GCC wall | vs Clang wall |
|---|---|---:|---:|---:|---:|
| scalar | Compile | 6.834× | 3.286× | 6.731× | 3.229× |
| scalar | twitter.json | 1.025× | 0.986× | 1.025× | 0.986× |
| scalar | citm_catalog.json | 1.042× | 1.077× | 1.041× | 1.077× |
| sse | Compile | 6.728× | 3.411× | 6.547× | 3.350× |
| sse | twitter.json | 1.035× | 0.995× | 1.035× | 0.995× |
| sse | citm_catalog.json | 1.018× | 1.006× | 1.018× | 1.006× |

Calibration variation above 2%: scalar twitter.json clang cpu A/A before: 1.022×; scalar twitter.json clang wall A/A before: 1.022×. No observations are dropped.

## Toolchains

- cppgm: cppgm 0.13.2 (host configuration: g++)
- gcc: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- clang: Ubuntu clang version 21.1.8 (6ubuntu1)

[Results and per-block ratios](results.json) · [Provenance and header hashes](metadata.json) · [Compile observations](compile-observations.jsonl) · [Runtime observations](runtime-observations.jsonl)

[CI run and complete artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173)
