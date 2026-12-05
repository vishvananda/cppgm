# index-cpp benchmarks

Compiler checkout: `187a6d5ff7e981de3ed79821fc3d38606f5175db` · CPU: AMD EPYC 7763 64-Core Processor

Unchanged upstream: `79e0b423094d420da37fb714f20c53fc35eeb2a3`. All 50 checksums pass with cppgm, GCC and Clang. Full runtime inputs, paired ABBA/BAAB blocks with A/A calibration. Speeds are reference time / cppgm time: higher is better. The aggregate gives all 50 workloads equal weight and is separate from the public suite.

| Measurement | vs GCC | vs Clang |
|---|---:|---:|
| Generated code | 1.070× | 1.063× |
| Compile CPU | 6.356× | 5.837× |

| Compiler | Executable bytes | .text bytes | Compile peak RSS (KiB) |
|---|---:|---:|---:|
| cppgm | 632,056 | 328,626 | 231,886 |
| gcc | 540,112 | 280,921 | 486,076 |
| clang | 513,720 | 264,561 | 318,908 |

| Workload | cppgm seconds | GCC seconds | Clang seconds | vs GCC | vs Clang | A/A warning |
|---|---:|---:|---:|---:|---:|---|
| Base64::Decode | 1.383 | 1.185 | 1.194 | 0.856× | 0.865× | — |
| Base64::Encode | 1.724 | 1.421 | 1.270 | 0.823× | 0.738× | — |
| Binarytrees::Arena | 2.324 | 2.377 | 2.466 | 1.024× | 1.066× | — |
| Binarytrees::Obj | 1.530 | 1.430 | 1.806 | 0.930× | 1.168× | gcc, clang |
| Brainfuck::Array | 2.571 | 2.805 | 2.841 | 1.096× | 1.106× | — |
| Brainfuck::Recursion | 1.777 | 1.735 | 1.712 | 0.977× | 0.965× | — |
| CLBG::Fannkuchredux | 1.004 | 1.142 | 0.976 | 1.145× | 0.977× | — |
| CLBG::Mandelbrot | 1.364 | 1.349 | 1.334 | 0.989× | 0.978× | — |
| CLBG::Nbody | 1.037 | 1.054 | 1.056 | 1.015× | 1.020× | — |
| CLBG::Spectralnorm | 1.092 | 1.139 | 1.736 | 1.044× | 1.589× | — |
| CSV::Parse | 1.200 | 1.083 | 1.144 | 0.898× | 0.953× | — |
| Calculator::Ast | 0.994 | 0.957 | 0.980 | 0.961× | 0.984× | — |
| Calculator::Interpreter | 1.344 | 1.254 | 1.349 | 0.933× | 0.990× | — |
| Compress::ArithDecode | 0.942 | 0.944 | 1.601 | 1.002× | 1.700× | — |
| Compress::ArithEncode | 1.071 | 0.980 | 1.109 | 0.914× | 1.034× | — |
| Compress::BWTDecode | 0.639 | 0.646 | 0.655 | 1.011× | 1.026× | gcc |
| Compress::BWTEncode | 1.102 | 1.115 | 1.353 | 0.995× | 1.212× | gcc |
| Compress::HuffDecode | 0.603 | 0.776 | 0.512 | 1.285× | 0.849× | — |
| Compress::HuffEncode | 0.975 | 1.226 | 1.030 | 1.260× | 1.058× | — |
| Compress::LZWDecode | 0.732 | 0.727 | 0.697 | 0.991× | 0.951× | — |
| Compress::LZWEncode | 1.348 | 1.273 | 1.308 | 0.942× | 0.964× | — |
| Distance::Jaro | 1.207 | 1.169 | 1.147 | 0.968× | 0.950× | — |
| Distance::NGram | 1.353 | 1.323 | 1.284 | 0.978× | 0.947× | — |
| Etc::CacheSimulation | 1.127 | 1.098 | 1.117 | 0.964× | 0.986× | clang |
| Etc::GameOfLife | 1.199 | 1.115 | 1.183 | 0.924× | 0.984× | — |
| Etc::LogParser | 0.519 | 1.951 | 0.663 | 3.716× | 1.270× | gcc |
| Etc::NeuralNet | 1.248 | 1.103 | 1.080 | 0.928× | 0.865× | gcc |
| Etc::Sieve | 1.462 | 1.885 | 1.538 | 1.242× | 0.998× | gcc, clang |
| Etc::TextRaytracer | 1.045 | 1.022 | 1.339 | 0.979× | 1.280× | — |
| Etc::Words | 1.311 | 1.273 | 1.327 | 0.975× | 1.010× | — |
| Graph::AStar | 1.135 | 1.300 | 1.042 | 1.146× | 0.923× | — |
| Graph::BFS | 1.414 | 1.135 | 1.074 | 0.825× | 0.774× | clang |
| Graph::DFS | 1.338 | 1.171 | 1.216 | 0.873× | 0.907× | — |
| Hash::CRC32 | 0.293 | 0.804 | 0.914 | 2.746× | 3.119× | — |
| Hash::SHA256 | 0.452 | 1.472 | 1.375 | 3.259× | 3.050× | — |
| Json::Generate | 1.133 | 1.134 | 1.144 | 1.000× | 1.010× | — |
| Json::ParseDom | 1.253 | 1.188 | 1.182 | 0.952× | 0.945× | — |
| Json::ParseMapping | 1.191 | 1.128 | 1.129 | 0.948× | 0.949× | — |
| Matmul::Single | 1.380 | 1.385 | 1.383 | 1.003× | 1.002× | — |
| Matmul::T16 | 2.614 | 2.617 | 2.644 | 0.997× | 1.013× | — |
| Matmul::T4 | 1.353 | 1.352 | 1.352 | 0.999× | 1.000× | — |
| Matmul::T8 | 1.372 | 1.367 | 1.375 | 0.997× | 1.000× | gcc |
| Maze::AStar | 1.139 | 1.064 | 1.152 | 0.953× | 0.991× | gcc, clang |
| Maze::BFS | 1.135 | 1.318 | 1.272 | 1.184× | 1.125× | gcc, clang |
| Maze::Generator | 1.188 | 1.243 | 1.224 | 1.044× | 1.025× | — |
| Sort::Merge | 0.856 | 1.123 | 1.022 | 1.309× | 1.194× | — |
| Sort::Quick | 1.344 | 1.231 | 1.248 | 0.915× | 0.930× | — |
| Sort::Self | 1.256 | 1.204 | 1.226 | 0.958× | 0.977× | — |
| Template::Parse | 1.209 | 1.195 | 1.187 | 0.949× | 0.984× | gcc, clang |
| Template::Regex | 1.266 | 1.343 | 1.442 | 1.030× | 1.148× | clang |

A/A warnings flag variation above 2%; no cases are dropped. Small timing differences need confirmation.
Compile gcc A/A CPU ratio: 0.999×.
Compile clang A/A CPU ratio: 1.012×.

Hardware counters: unavailable: perf is not installed on this host.

## Toolchains

- **cppgm**: cppgm 0.13.1 (host configuration: g++)
- **gcc**: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- **clang**: Ubuntu clang version 21.1.8 (6ubuntu1)

[Results](results.json) · [Provenance and header hashes](metadata.json) · [Raw compile observations](compile-observations.jsonl) · [Raw runtime observations](runtime-observations.jsonl)

[CI run and complete artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361)
