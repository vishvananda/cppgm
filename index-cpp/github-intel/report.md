# index-cpp benchmarks

Compiler checkout: `bab034e968160b4c8af39502325881ecbb02c8d7` · CPU: INTEL(R) XEON(R) PLATINUM 8573C

Unchanged upstream: `79e0b423094d420da37fb714f20c53fc35eeb2a3`. All 50 checksums pass with cppgm, GCC and Clang. Full runtime inputs, paired ABBA/BAAB blocks with A/A calibration. Speeds are reference time / cppgm time: higher is better. The aggregate gives all 50 workloads equal weight and is separate from the public suite.

| Measurement | vs GCC | vs Clang |
|---|---:|---:|
| Generated code | 1.101× | 1.082× |
| Compile CPU | 6.162× | 5.168× |

| Compiler | Executable bytes | .text bytes | Compile peak RSS (KiB) |
|---|---:|---:|---:|
| cppgm | 632,056 | 328,626 | 232,030 |
| gcc | 540,112 | 280,921 | 485,974 |
| clang | 513,720 | 264,561 | 319,180 |

| Workload | cppgm seconds | GCC seconds | Clang seconds | vs GCC | vs Clang | A/A warning |
|---|---:|---:|---:|---:|---:|---|
| Base64::Decode | 1.484 | 1.296 | 1.495 | 0.872× | 1.001× | gcc, clang |
| Base64::Encode | 1.465 | 1.457 | 1.218 | 0.992× | 0.844× | clang |
| Binarytrees::Arena | 2.584 | 2.457 | 2.777 | 0.961× | 1.090× | gcc |
| Binarytrees::Obj | 1.492 | 1.369 | 1.921 | 0.924× | 1.288× | — |
| Brainfuck::Array | 1.957 | 2.409 | 2.240 | 1.227× | 1.147× | — |
| Brainfuck::Recursion | 1.514 | 1.570 | 1.499 | 1.041× | 0.989× | — |
| CLBG::Fannkuchredux | 1.185 | 1.314 | 1.117 | 1.112× | 0.939× | — |
| CLBG::Mandelbrot | 1.367 | 1.360 | 1.347 | 0.994× | 0.984× | — |
| CLBG::Nbody | 0.885 | 0.839 | 0.865 | 0.949× | 0.972× | — |
| CLBG::Spectralnorm | 1.179 | 1.215 | 1.702 | 1.031× | 1.446× | — |
| CSV::Parse | 1.174 | 1.081 | 1.190 | 0.910× | 1.017× | — |
| Calculator::Ast | 1.169 | 1.151 | 1.145 | 0.991× | 0.970× | — |
| Calculator::Interpreter | 1.973 | 1.968 | 1.854 | 0.978× | 0.926× | gcc, clang |
| Compress::ArithDecode | 1.170 | 1.327 | 1.945 | 1.129× | 1.664× | — |
| Compress::ArithEncode | 1.329 | 1.317 | 1.410 | 0.990× | 1.062× | — |
| Compress::BWTDecode | 1.773 | 1.706 | 1.699 | 0.959× | 0.959× | clang |
| Compress::BWTEncode | 0.974 | 1.035 | 1.208 | 1.070× | 1.234× | — |
| Compress::HuffDecode | 0.570 | 0.960 | 0.502 | 1.686× | 0.880× | — |
| Compress::HuffEncode | 1.078 | 1.294 | 1.072 | 1.193× | 0.993× | gcc |
| Compress::LZWDecode | 0.785 | 0.808 | 0.768 | 1.035× | 0.971× | — |
| Compress::LZWEncode | 1.264 | 1.240 | 1.247 | 0.984× | 0.986× | — |
| Distance::Jaro | 1.573 | 1.603 | 1.750 | 1.022× | 1.111× | — |
| Distance::NGram | 1.551 | 1.583 | 1.492 | 1.021× | 0.961× | — |
| Etc::CacheSimulation | 1.078 | 1.043 | 1.069 | 0.965× | 0.992× | — |
| Etc::GameOfLife | 1.528 | 1.641 | 1.546 | 1.065× | 0.998× | gcc, clang |
| Etc::LogParser | 0.524 | 1.530 | 0.621 | 2.891× | 1.186× | gcc, clang |
| Etc::NeuralNet | 1.034 | 0.954 | 0.938 | 0.919× | 0.907× | — |
| Etc::Sieve | 2.857 | 3.736 | 2.752 | 1.314× | 0.969× | clang |
| Etc::TextRaytracer | 0.865 | 0.851 | 1.102 | 0.985× | 1.275× | — |
| Etc::Words | 1.208 | 1.161 | 1.190 | 0.963× | 0.975× | — |
| Graph::AStar | 1.266 | 1.465 | 1.250 | 1.162× | 0.990× | — |
| Graph::BFS | 1.076 | 1.093 | 1.070 | 1.017× | 0.985× | — |
| Graph::DFS | 1.226 | 1.192 | 1.219 | 0.974× | 0.991× | — |
| Hash::CRC32 | 0.320 | 0.925 | 1.292 | 2.900× | 4.036× | — |
| Hash::SHA256 | 0.448 | 1.340 | 1.120 | 2.993× | 2.503× | — |
| Json::Generate | 1.180 | 1.187 | 1.185 | 1.003× | 1.002× | — |
| Json::ParseDom | 1.425 | 1.482 | 1.430 | 1.014× | 0.999× | gcc, clang |
| Json::ParseMapping | 1.354 | 1.401 | 1.356 | 1.022× | 1.002× | gcc, clang |
| Matmul::Single | 0.943 | 0.957 | 0.942 | 1.016× | 1.004× | — |
| Matmul::T16 | 1.970 | 2.016 | 2.017 | 1.010× | 1.019× | clang |
| Matmul::T4 | 0.971 | 0.968 | 0.968 | 0.995× | 1.001× | clang |
| Matmul::T8 | 1.031 | 1.035 | 1.023 | 0.988× | 1.005× | gcc, clang |
| Maze::AStar | 1.929 | 1.996 | 2.079 | 1.046× | 1.066× | — |
| Maze::BFS | 1.548 | 1.572 | 1.591 | 1.008× | 1.007× | — |
| Maze::Generator | 1.862 | 2.074 | 2.003 | 1.120× | 1.049× | — |
| Sort::Merge | 0.943 | 1.406 | 1.103 | 1.492× | 1.171× | — |
| Sort::Quick | 1.560 | 1.527 | 1.485 | 0.978× | 0.952× | — |
| Sort::Self | 1.579 | 1.436 | 1.464 | 0.910× | 0.920× | — |
| Template::Parse | 2.469 | 2.481 | 2.473 | 1.004× | 1.041× | clang |
| Template::Regex | 1.894 | 1.852 | 2.034 | 0.971× | 1.092× | clang |

A/A warnings flag variation above 2%; no cases are dropped. Small timing differences need confirmation.
Compile gcc A/A CPU ratio: 1.003×.
Compile clang A/A CPU ratio: 1.013×.

Hardware counters: unavailable: perf is not installed on this host.

## Toolchains

- **cppgm**: cppgm 0.13.6 (host configuration: g++)
- **gcc**: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- **clang**: Ubuntu clang version 21.1.8 (6ubuntu1)

[Results](results.json) · [Provenance and header hashes](metadata.json) · [Raw compile observations](compile-observations.jsonl) · [Raw runtime observations](runtime-observations.jsonl)

[CI run and complete artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949)
