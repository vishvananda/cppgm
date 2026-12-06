# simdjson benchmarks

Compiler: `1bfec8c765cff252346424b2f743f84c8091b0d1` · CPU: Intel(R) Xeon(R) 6973P-C

Unmodified simdjson v5.1.1 (`40a686ab89dc5ee58ec10d0514dd5c99abbc472b`), C++17 `-O3 -g0 -DNDEBUG`. Each backend is compiled separately; the SSE profile enables `-mpopcnt` for all three compilers. Compile times cover `src/simdjson.cpp` to an object; runtime covers repeated DOM parsing of hot input with a reused parser. One GCC-built driver per backend isolates library code generation. All three libraries produce identical canonical JSON for both inputs.

Ratios are reference time / cppgm time: **higher is better**. Medians of paired ABBA/BAAB block ratios; A/A calibration before and after each comparison.

| Backend | Measurement | vs GCC CPU | vs Clang CPU | vs GCC wall | vs Clang wall |
|---|---|---:|---:|---:|---:|
| scalar | Compile | 6.608× | 2.970× | 6.374× | 2.924× |
| scalar | twitter.json | 1.028× | 0.981× | 1.027× | 0.981× |
| scalar | citm_catalog.json | 1.077× | 1.053× | 1.077× | 1.053× |
| sse | Compile | 6.439× | 3.051× | 6.246× | 2.996× |
| sse | twitter.json | 0.973× | 0.985× | 0.973× | 0.985× |
| sse | citm_catalog.json | 1.050× | 1.039× | 1.050× | 1.039× |

Calibration variation above 2%: scalar Compile gcc cpu A/A before: 1.064×; scalar Compile gcc cpu A/A after: 1.067×; scalar Compile gcc wall A/A before: 1.065×; scalar Compile gcc wall A/A after: 1.071×; scalar Compile clang cpu A/A before: 0.968×; scalar Compile clang wall A/A before: 0.963×; scalar twitter.json gcc cpu A/A after: 1.030×; scalar twitter.json gcc wall A/A after: 1.030×; scalar twitter.json clang cpu A/A before: 1.040×; scalar twitter.json clang cpu A/A after: 0.979×; scalar twitter.json clang wall A/A before: 1.039×; scalar twitter.json clang wall A/A after: 0.979×; scalar citm_catalog.json gcc cpu A/A before: 0.950×; scalar citm_catalog.json gcc wall A/A before: 0.950×; scalar citm_catalog.json clang cpu A/A before: 1.036×; scalar citm_catalog.json clang wall A/A before: 1.036×; sse Compile gcc cpu A/A before: 1.031×; sse Compile gcc wall A/A before: 1.034×; sse Compile clang cpu A/A before: 1.026×; sse Compile clang cpu A/A after: 1.063×; sse Compile clang wall A/A before: 1.030×; sse Compile clang wall A/A after: 1.060×; sse twitter.json gcc cpu A/A after: 1.036×; sse twitter.json gcc wall A/A after: 1.036×; sse citm_catalog.json gcc cpu A/A before: 0.926×; sse citm_catalog.json gcc wall A/A before: 0.926×. No observations are dropped.

## Toolchains

- cppgm: cppgm 0.13.4 (host configuration: g++)
- gcc: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- clang: Ubuntu clang version 21.1.8 (6ubuntu1)

[Results and per-block ratios](results.json) · [Provenance and header hashes](metadata.json) · [Compile observations](compile-observations.jsonl) · [Runtime observations](runtime-observations.jsonl)

[CI run and complete artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433)
