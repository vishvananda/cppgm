# index-cpp benchmarks

Compiler checkout: `1bfec8c765cff252346424b2f743f84c8091b0d1` · CPU: AMD EPYC 7763 64-Core Processor

Unchanged upstream: `79e0b423094d420da37fb714f20c53fc35eeb2a3`. All 50 checksums pass with cppgm, GCC and Clang. Full runtime inputs, paired ABBA/BAAB blocks with A/A calibration. Speeds are reference time / cppgm time: higher is better. The aggregate gives all 50 workloads equal weight and is separate from the public suite.

| Measurement | vs GCC | vs Clang |
|---|---:|---:|
| Generated code | 1.067× | 1.058× |
| Compile CPU | 6.363× | 5.768× |

| Compiler | Executable bytes | .text bytes | Compile peak RSS (KiB) |
|---|---:|---:|---:|
| cppgm | 632,056 | 328,626 | 232,000 |
| gcc | 540,112 | 280,921 | 485,856 |
| clang | 513,720 | 264,561 | 318,144 |

| Workload | cppgm seconds | GCC seconds | Clang seconds | vs GCC | vs Clang | A/A warning |
|---|---:|---:|---:|---:|---:|---|
| Base64::Decode | 1.409 | 1.206 | 1.215 | 0.856× | 0.863× | — |
| Base64::Encode | 1.772 | 1.453 | 1.310 | 0.825× | 0.738× | — |
| Binarytrees::Arena | 2.355 | 2.417 | 2.507 | 1.021× | 1.067× | — |
| Binarytrees::Obj | 1.632 | 1.651 | 1.724 | 1.014× | 1.022× | gcc, clang |
| Brainfuck::Array | 2.575 | 2.806 | 2.766 | 1.122× | 1.072× | — |
| Brainfuck::Recursion | 1.778 | 1.736 | 1.701 | 0.975× | 0.964× | — |
| CLBG::Fannkuchredux | 1.000 | 1.141 | 0.974 | 1.143× | 0.970× | — |
| CLBG::Mandelbrot | 1.363 | 1.348 | 1.334 | 0.989× | 0.979× | — |
| CLBG::Nbody | 1.036 | 1.054 | 1.056 | 1.019× | 1.020× | — |
| CLBG::Spectralnorm | 1.092 | 1.139 | 1.737 | 1.043× | 1.589× | — |
| CSV::Parse | 1.207 | 1.085 | 1.147 | 0.906× | 0.950× | — |
| Calculator::Ast | 0.998 | 0.958 | 0.980 | 0.960× | 0.978× | — |
| Calculator::Interpreter | 1.433 | 1.332 | 1.429 | 0.915× | 0.990× | — |
| Compress::ArithDecode | 0.942 | 0.945 | 1.600 | 1.003× | 1.701× | — |
| Compress::ArithEncode | 1.071 | 0.978 | 1.108 | 0.915× | 1.035× | — |
| Compress::BWTDecode | 0.647 | 0.650 | 0.663 | 1.013× | 1.014× | — |
| Compress::BWTEncode | 1.131 | 1.128 | 1.360 | 0.999× | 1.211× | — |
| Compress::HuffDecode | 0.608 | 0.782 | 0.515 | 1.297× | 0.846× | — |
| Compress::HuffEncode | 0.977 | 1.226 | 1.034 | 1.254× | 1.057× | — |
| Compress::LZWDecode | 0.738 | 0.730 | 0.702 | 0.990× | 0.953× | — |
| Compress::LZWEncode | 1.360 | 1.285 | 1.299 | 0.946× | 0.961× | — |
| Distance::Jaro | 1.207 | 1.169 | 1.146 | 0.968× | 0.949× | — |
| Distance::NGram | 1.353 | 1.314 | 1.289 | 0.971× | 0.952× | — |
| Etc::CacheSimulation | 1.139 | 1.101 | 1.113 | 0.968× | 0.971× | — |
| Etc::GameOfLife | 1.300 | 1.183 | 1.260 | 0.916× | 0.979× | — |
| Etc::LogParser | 0.522 | 1.935 | 0.669 | 3.684× | 1.277× | gcc |
| Etc::NeuralNet | 1.245 | 1.099 | 1.083 | 0.888× | 0.867× | gcc |
| Etc::Sieve | 1.546 | 1.968 | 1.538 | 1.273× | 0.994× | gcc |
| Etc::TextRaytracer | 1.045 | 1.022 | 1.337 | 0.977× | 1.279× | — |
| Etc::Words | 1.331 | 1.279 | 1.339 | 0.961× | 1.009× | — |
| Graph::AStar | 1.168 | 1.325 | 1.079 | 1.127× | 0.925× | — |
| Graph::BFS | 1.571 | 1.260 | 1.196 | 0.798× | 0.766× | gcc, clang |
| Graph::DFS | 1.406 | 1.200 | 1.253 | 0.848× | 0.894× | gcc |
| Hash::CRC32 | 0.293 | 0.805 | 0.914 | 2.747× | 3.119× | — |
| Hash::SHA256 | 0.451 | 1.473 | 1.373 | 3.261× | 3.037× | — |
| Json::Generate | 1.141 | 1.134 | 1.143 | 0.993× | 1.002× | — |
| Json::ParseDom | 1.264 | 1.194 | 1.192 | 0.938× | 0.942× | — |
| Json::ParseMapping | 1.204 | 1.139 | 1.136 | 0.948× | 0.946× | — |
| Matmul::Single | 1.381 | 1.385 | 1.382 | 1.003× | 1.001× | — |
| Matmul::T16 | 2.625 | 2.623 | 2.619 | 1.007× | 0.996× | — |
| Matmul::T4 | 1.354 | 1.352 | 1.352 | 0.998× | 0.999× | — |
| Matmul::T8 | 1.371 | 1.375 | 1.375 | 1.000× | 1.001× | — |
| Maze::AStar | 1.404 | 1.325 | 1.510 | 0.916× | 1.067× | clang |
| Maze::BFS | 1.536 | 1.731 | 1.709 | 1.109× | 1.108× | gcc, clang |
| Maze::Generator | 1.284 | 1.351 | 1.311 | 1.050× | 1.017× | clang |
| Sort::Merge | 0.861 | 1.126 | 1.026 | 1.311× | 1.194× | — |
| Sort::Quick | 1.347 | 1.232 | 1.250 | 0.915× | 0.928× | — |
| Sort::Self | 1.258 | 1.207 | 1.228 | 0.959× | 0.977× | — |
| Template::Parse | 1.671 | 1.603 | 1.522 | 0.972× | 0.954× | gcc |
| Template::Regex | 1.504 | 1.512 | 1.724 | 0.986× | 1.149× | — |

A/A warnings flag variation above 2%; no cases are dropped. Small timing differences need confirmation.
Compile gcc A/A CPU ratio: 1.000×.
Compile clang A/A CPU ratio: 0.999×.

Hardware counters: unavailable: perf is not installed on this host.

## Toolchains

- **cppgm**: cppgm 0.13.4 (host configuration: g++)
- **gcc**: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- **clang**: Ubuntu clang version 21.1.8 (6ubuntu1)

[Results](results.json) · [Provenance and header hashes](metadata.json) · [Raw compile observations](compile-observations.jsonl) · [Raw runtime observations](runtime-observations.jsonl)

[CI run and complete artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433)
