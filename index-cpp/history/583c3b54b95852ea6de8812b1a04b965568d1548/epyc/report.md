# index-cpp benchmarks

Compiler checkout: `583c3b54b95852ea6de8812b1a04b965568d1548` · CPU: AMD EPYC 7763 64-Core Processor

Unchanged upstream: `79e0b423094d420da37fb714f20c53fc35eeb2a3`. All 50 checksums pass with cppgm, GCC and Clang. Full runtime inputs, paired ABBA/BAAB blocks with A/A calibration. Speeds are reference time / cppgm time: higher is better. The aggregate gives all 50 workloads equal weight and is separate from the public suite.

| Measurement | vs GCC | vs Clang |
|---|---:|---:|
| Generated code | 1.073× | 1.048× |
| Compile CPU | 6.308× | 5.787× |

| Compiler | Executable bytes | .text bytes | Compile peak RSS (KiB) |
|---|---:|---:|---:|
| cppgm | 632,056 | 328,626 | 232,032 |
| gcc | 540,112 | 280,921 | 485,956 |
| clang | 513,720 | 264,561 | 319,224 |

| Workload | cppgm seconds | GCC seconds | Clang seconds | vs GCC | vs Clang | A/A warning |
|---|---:|---:|---:|---:|---:|---|
| Base64::Decode | 1.411 | 1.206 | 1.218 | 0.858× | 0.858× | — |
| Base64::Encode | 1.774 | 1.472 | 1.311 | 0.835× | 0.738× | — |
| Binarytrees::Arena | 2.446 | 2.502 | 2.619 | 1.023× | 1.060× | — |
| Binarytrees::Obj | 1.490 | 1.419 | 1.693 | 0.949× | 1.158× | gcc |
| Brainfuck::Array | 2.553 | 2.810 | 2.770 | 1.202× | 1.085× | clang |
| Brainfuck::Recursion | 1.780 | 1.735 | 1.704 | 0.975× | 0.960× | — |
| CLBG::Fannkuchredux | 1.006 | 1.148 | 0.982 | 1.146× | 0.980× | — |
| CLBG::Mandelbrot | 1.364 | 1.348 | 1.334 | 0.989× | 0.979× | — |
| CLBG::Nbody | 1.036 | 1.055 | 1.055 | 1.019× | 1.017× | — |
| CLBG::Spectralnorm | 1.093 | 1.138 | 1.737 | 1.042× | 1.589× | — |
| CSV::Parse | 1.179 | 1.075 | 1.129 | 0.910× | 0.955× | — |
| Calculator::Ast | 1.006 | 0.969 | 0.984 | 0.964× | 0.982× | — |
| Calculator::Interpreter | 1.458 | 1.319 | 1.417 | 0.938× | 0.940× | gcc |
| Compress::ArithDecode | 0.940 | 0.946 | 1.600 | 1.005× | 1.701× | — |
| Compress::ArithEncode | 1.071 | 0.979 | 1.108 | 0.914× | 1.034× | — |
| Compress::BWTDecode | 0.643 | 0.651 | 0.659 | 1.015× | 1.008× | — |
| Compress::BWTEncode | 1.131 | 1.118 | 1.353 | 0.988× | 1.218× | — |
| Compress::HuffDecode | 0.608 | 0.776 | 0.514 | 1.278× | 0.842× | — |
| Compress::HuffEncode | 0.976 | 1.226 | 1.033 | 1.257× | 1.056× | — |
| Compress::LZWDecode | 0.738 | 0.728 | 0.702 | 0.985× | 0.951× | — |
| Compress::LZWEncode | 1.350 | 1.283 | 1.297 | 0.947× | 0.963× | — |
| Distance::Jaro | 1.207 | 1.168 | 1.147 | 0.968× | 0.949× | — |
| Distance::NGram | 1.351 | 1.314 | 1.284 | 0.980× | 0.947× | — |
| Etc::CacheSimulation | 1.129 | 1.083 | 1.112 | 0.953× | 0.995× | — |
| Etc::GameOfLife | 1.360 | 1.204 | 1.319 | 0.948× | 0.971× | clang |
| Etc::LogParser | 0.519 | 1.960 | 0.653 | 3.764× | 1.256× | — |
| Etc::NeuralNet | 1.252 | 1.157 | 1.079 | 0.921× | 0.824× | gcc, clang |
| Etc::Sieve | 1.538 | 1.960 | 1.438 | 1.227× | 0.989× | gcc |
| Etc::TextRaytracer | 1.045 | 1.019 | 1.337 | 0.975× | 1.278× | — |
| Etc::Words | 1.321 | 1.288 | 1.329 | 0.974× | 1.003× | — |
| Graph::AStar | 1.232 | 1.361 | 1.131 | 1.115× | 0.924× | — |
| Graph::BFS | 1.741 | 1.398 | 1.316 | 0.804× | 0.718× | gcc |
| Graph::DFS | 1.495 | 1.270 | 1.338 | 0.851× | 0.875× | — |
| Hash::CRC32 | 0.293 | 0.805 | 0.914 | 2.746× | 3.121× | — |
| Hash::SHA256 | 0.451 | 1.472 | 1.376 | 3.264× | 3.050× | — |
| Json::Generate | 1.145 | 1.143 | 1.113 | 1.002× | 0.975× | — |
| Json::ParseDom | 1.268 | 1.179 | 1.188 | 0.952× | 0.938× | — |
| Json::ParseMapping | 1.208 | 1.123 | 1.136 | 0.955× | 0.938× | — |
| Matmul::Single | 1.380 | 1.385 | 1.382 | 1.005× | 1.003× | — |
| Matmul::T16 | 2.642 | 2.631 | 2.624 | 1.002× | 0.991× | — |
| Matmul::T4 | 1.354 | 1.353 | 1.352 | 0.999× | 0.998× | — |
| Matmul::T8 | 1.373 | 1.369 | 1.376 | 0.996× | 1.002× | — |
| Maze::AStar | 1.535 | 1.328 | 1.490 | 0.943× | 0.911× | gcc, clang |
| Maze::BFS | 1.641 | 1.700 | 1.720 | 1.127× | 1.040× | gcc, clang |
| Maze::Generator | 1.427 | 1.444 | 1.505 | 1.062× | 0.973× | clang |
| Sort::Merge | 0.861 | 1.127 | 1.029 | 1.309× | 1.193× | — |
| Sort::Quick | 1.348 | 1.232 | 1.257 | 0.914× | 0.928× | — |
| Sort::Self | 1.258 | 1.208 | 1.232 | 0.961× | 0.978× | — |
| Template::Parse | 1.426 | 1.389 | 1.414 | 1.023× | 0.919× | gcc, clang |
| Template::Regex | 1.453 | 1.393 | 1.595 | 1.082× | 1.072× | gcc, clang |

A/A warnings flag variation above 2%; no cases are dropped. Small timing differences need confirmation.
Compile gcc A/A CPU ratio: 1.000×.
Compile clang A/A CPU ratio: 1.018×.

Hardware counters: unavailable: perf is not installed on this host.

## Toolchains

- **cppgm**: cppgm 0.13.11 (host configuration: g++)
- **gcc**: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- **clang**: Ubuntu clang version 21.1.8 (6ubuntu1)

[Results](results.json) · [Provenance and header hashes](metadata.json) · [Raw compile observations](compile-observations.jsonl) · [Raw runtime observations](runtime-observations.jsonl)

[CI run and complete artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049)
