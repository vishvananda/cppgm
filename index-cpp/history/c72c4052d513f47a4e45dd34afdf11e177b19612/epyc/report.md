# index-cpp benchmarks

Compiler checkout: `c72c4052d513f47a4e45dd34afdf11e177b19612` · CPU: AMD EPYC 7763 64-Core Processor

Unchanged upstream: `79e0b423094d420da37fb714f20c53fc35eeb2a3`. All 50 checksums pass with cppgm, GCC and Clang. Full runtime inputs, paired ABBA/BAAB blocks with A/A calibration. Speeds are reference time / cppgm time: higher is better. The aggregate gives all 50 workloads equal weight and is separate from the public suite.

| Measurement | vs GCC | vs Clang |
|---|---:|---:|
| Generated code | 1.065× | 1.060× |
| Compile CPU | 6.388× | 5.847× |

| Compiler | Executable bytes | .text bytes | Compile peak RSS (KiB) |
|---|---:|---:|---:|
| cppgm | 632,056 | 328,626 | 232,064 |
| gcc | 540,112 | 280,921 | 485,986 |
| clang | 513,720 | 264,561 | 319,090 |

| Workload | cppgm seconds | GCC seconds | Clang seconds | vs GCC | vs Clang | A/A warning |
|---|---:|---:|---:|---:|---:|---|
| Base64::Decode | 1.405 | 1.209 | 1.216 | 0.859× | 0.865× | — |
| Base64::Encode | 1.762 | 1.460 | 1.305 | 0.829× | 0.746× | — |
| Binarytrees::Arena | 2.380 | 2.425 | 2.514 | 1.021× | 1.054× | gcc |
| Binarytrees::Obj | 1.442 | 1.433 | 1.677 | 0.970× | 1.149× | clang |
| Brainfuck::Array | 2.562 | 2.809 | 2.809 | 1.105× | 1.107× | clang |
| Brainfuck::Recursion | 1.778 | 1.739 | 1.708 | 0.979× | 0.959× | gcc, clang |
| CLBG::Fannkuchredux | 1.004 | 1.136 | 0.984 | 1.128× | 0.984× | — |
| CLBG::Mandelbrot | 1.364 | 1.349 | 1.336 | 0.989× | 0.982× | — |
| CLBG::Nbody | 1.037 | 1.054 | 1.056 | 1.017× | 1.018× | — |
| CLBG::Spectralnorm | 1.093 | 1.139 | 1.735 | 1.042× | 1.587× | — |
| CSV::Parse | 1.182 | 1.075 | 1.136 | 0.913× | 0.964× | — |
| Calculator::Ast | 1.007 | 0.967 | 0.985 | 0.961× | 0.982× | clang |
| Calculator::Interpreter | 1.421 | 1.309 | 1.460 | 0.890× | 1.033× | — |
| Compress::ArithDecode | 0.943 | 0.946 | 1.601 | 1.003× | 1.697× | — |
| Compress::ArithEncode | 1.071 | 0.980 | 1.108 | 0.914× | 1.035× | — |
| Compress::BWTDecode | 0.647 | 0.653 | 0.661 | 1.015× | 1.025× | — |
| Compress::BWTEncode | 1.102 | 1.097 | 1.348 | 0.995× | 1.224× | — |
| Compress::HuffDecode | 0.609 | 0.785 | 0.518 | 1.289× | 0.855× | — |
| Compress::HuffEncode | 0.976 | 1.228 | 1.032 | 1.258× | 1.059× | — |
| Compress::LZWDecode | 0.737 | 0.749 | 0.700 | 1.022× | 0.950× | — |
| Compress::LZWEncode | 1.348 | 1.280 | 1.300 | 0.953× | 0.953× | — |
| Distance::Jaro | 1.207 | 1.169 | 1.146 | 0.968× | 0.949× | — |
| Distance::NGram | 1.355 | 1.315 | 1.288 | 0.975× | 0.957× | — |
| Etc::CacheSimulation | 1.137 | 1.095 | 1.119 | 0.971× | 0.984× | gcc |
| Etc::GameOfLife | 1.301 | 1.199 | 1.341 | 0.908× | 0.985× | clang |
| Etc::LogParser | 0.524 | 1.965 | 0.664 | 3.757× | 1.273× | gcc |
| Etc::NeuralNet | 1.272 | 1.101 | 1.102 | 0.869× | 0.841× | — |
| Etc::Sieve | 1.379 | 1.819 | 1.378 | 1.322× | 1.000× | — |
| Etc::TextRaytracer | 1.045 | 1.022 | 1.339 | 0.977× | 1.281× | — |
| Etc::Words | 1.314 | 1.274 | 1.324 | 0.966× | 1.013× | — |
| Graph::AStar | 1.162 | 1.305 | 1.066 | 1.137× | 0.918× | — |
| Graph::BFS | 1.540 | 1.221 | 1.195 | 0.818× | 0.759× | gcc, clang |
| Graph::DFS | 1.385 | 1.178 | 1.240 | 0.854× | 0.877× | — |
| Hash::CRC32 | 0.293 | 0.805 | 0.915 | 2.747× | 3.121× | — |
| Hash::SHA256 | 0.452 | 1.473 | 1.377 | 3.261× | 3.048× | — |
| Json::Generate | 1.150 | 1.143 | 1.118 | 0.995× | 0.973× | — |
| Json::ParseDom | 1.258 | 1.171 | 1.188 | 0.931× | 0.947× | — |
| Json::ParseMapping | 1.195 | 1.122 | 1.139 | 0.941× | 0.951× | — |
| Matmul::Single | 1.382 | 1.386 | 1.385 | 1.003× | 1.001× | — |
| Matmul::T16 | 2.621 | 2.648 | 2.625 | 1.006× | 1.003× | — |
| Matmul::T4 | 1.355 | 1.352 | 1.353 | 0.998× | 0.999× | — |
| Matmul::T8 | 1.375 | 1.370 | 1.375 | 0.993× | 0.999× | — |
| Maze::AStar | 1.422 | 1.254 | 1.470 | 0.899× | 0.976× | gcc |
| Maze::BFS | 1.514 | 1.546 | 1.673 | 1.075× | 1.084× | — |
| Maze::Generator | 1.273 | 1.327 | 1.345 | 1.049× | 1.051× | — |
| Sort::Merge | 0.863 | 1.131 | 1.030 | 1.308× | 1.195× | — |
| Sort::Quick | 1.350 | 1.233 | 1.255 | 0.915× | 0.927× | — |
| Sort::Self | 1.260 | 1.208 | 1.233 | 0.962× | 0.976× | — |
| Template::Parse | 1.512 | 1.465 | 1.567 | 0.926× | 0.944× | clang |
| Template::Regex | 1.461 | 1.460 | 1.695 | 0.990× | 1.128× | gcc, clang |

A/A warnings flag variation above 2%; no cases are dropped. Small timing differences need confirmation.
Compile gcc A/A CPU ratio: 1.002×.
Compile clang A/A CPU ratio: 1.004×.

Hardware counters: unavailable: perf is not installed on this host.

## Toolchains

- **cppgm**: cppgm 0.13.7 (host configuration: g++)
- **gcc**: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- **clang**: Ubuntu clang version 21.1.8 (6ubuntu1)

[Results](results.json) · [Provenance and header hashes](metadata.json) · [Raw compile observations](compile-observations.jsonl) · [Raw runtime observations](runtime-observations.jsonl)

[CI run and complete artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664)
