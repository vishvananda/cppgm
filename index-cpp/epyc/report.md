# index-cpp benchmarks

Compiler checkout: `7168d7432d2f4b6a49eb97a5e5077f339001dbc9` · CPU: AMD EPYC 7763 64-Core Processor

Unchanged upstream: `79e0b423094d420da37fb714f20c53fc35eeb2a3`. All 50 checksums pass with cppgm, GCC and Clang. Full runtime inputs, paired ABBA/BAAB blocks with A/A calibration. Speeds are reference time / cppgm time: higher is better. The aggregate gives all 50 workloads equal weight and is separate from the public suite.

| Measurement | vs GCC | vs Clang |
|---|---:|---:|
| Generated code | 1.070× | 1.060× |
| Compile CPU | 6.403× | 5.852× |

| Compiler | Executable bytes | .text bytes | Compile peak RSS (KiB) |
|---|---:|---:|---:|
| cppgm | 632,056 | 328,626 | 231,870 |
| gcc | 540,112 | 280,921 | 485,960 |
| clang | 513,720 | 264,561 | 319,320 |

| Workload | cppgm seconds | GCC seconds | Clang seconds | vs GCC | vs Clang | A/A warning |
|---|---:|---:|---:|---:|---:|---|
| Base64::Decode | 1.382 | 1.187 | 1.194 | 0.858× | 0.863× | — |
| Base64::Encode | 1.728 | 1.415 | 1.269 | 0.820× | 0.734× | — |
| Binarytrees::Arena | 2.327 | 2.385 | 2.470 | 1.022× | 1.059× | — |
| Binarytrees::Obj | 1.454 | 1.402 | 1.725 | 0.949× | 1.190× | — |
| Brainfuck::Array | 2.572 | 2.808 | 2.869 | 1.102× | 1.120× | clang |
| Brainfuck::Recursion | 1.777 | 1.738 | 1.705 | 0.978× | 0.960× | clang |
| CLBG::Fannkuchredux | 1.002 | 1.149 | 0.980 | 1.155× | 0.977× | — |
| CLBG::Mandelbrot | 1.363 | 1.349 | 1.334 | 0.989× | 0.978× | — |
| CLBG::Nbody | 1.036 | 1.056 | 1.056 | 1.020× | 1.018× | — |
| CLBG::Spectralnorm | 1.093 | 1.140 | 1.737 | 1.043× | 1.590× | — |
| CSV::Parse | 1.204 | 1.081 | 1.147 | 0.901× | 0.951× | — |
| Calculator::Ast | 1.002 | 0.991 | 0.984 | 0.995× | 0.985× | — |
| Calculator::Interpreter | 1.337 | 1.238 | 1.344 | 0.926× | 1.004× | — |
| Compress::ArithDecode | 0.941 | 0.945 | 1.600 | 1.005× | 1.699× | — |
| Compress::ArithEncode | 1.072 | 0.980 | 1.109 | 0.914× | 1.034× | — |
| Compress::BWTDecode | 0.638 | 0.647 | 0.656 | 1.011× | 1.027× | — |
| Compress::BWTEncode | 1.125 | 1.128 | 1.350 | 1.010× | 1.194× | — |
| Compress::HuffDecode | 0.605 | 0.772 | 0.514 | 1.278× | 0.849× | — |
| Compress::HuffEncode | 0.976 | 1.226 | 1.030 | 1.255× | 1.057× | — |
| Compress::LZWDecode | 0.736 | 0.726 | 0.702 | 0.993× | 0.951× | — |
| Compress::LZWEncode | 1.355 | 1.281 | 1.296 | 0.945× | 0.961× | — |
| Distance::Jaro | 1.207 | 1.168 | 1.146 | 0.968× | 0.949× | — |
| Distance::NGram | 1.352 | 1.315 | 1.286 | 0.968× | 0.949× | — |
| Etc::CacheSimulation | 1.135 | 1.097 | 1.105 | 0.969× | 0.979× | — |
| Etc::GameOfLife | 1.180 | 1.099 | 1.155 | 0.928× | 0.960× | gcc |
| Etc::LogParser | 0.520 | 2.003 | 0.666 | 3.860× | 1.269× | gcc |
| Etc::NeuralNet | 1.248 | 1.099 | 1.141 | 0.863× | 0.911× | clang |
| Etc::Sieve | 1.464 | 1.969 | 1.535 | 1.380× | 0.939× | gcc, clang |
| Etc::TextRaytracer | 1.045 | 1.020 | 1.337 | 0.978× | 1.279× | — |
| Etc::Words | 1.313 | 1.269 | 1.320 | 0.963× | 1.003× | clang |
| Graph::AStar | 1.120 | 1.276 | 1.038 | 1.141× | 0.914× | — |
| Graph::BFS | 1.361 | 1.089 | 1.042 | 0.807× | 0.748× | — |
| Graph::DFS | 1.302 | 1.125 | 1.177 | 0.859× | 0.890× | gcc |
| Hash::CRC32 | 0.293 | 0.804 | 0.914 | 2.746× | 3.119× | — |
| Hash::SHA256 | 0.452 | 1.470 | 1.377 | 3.256× | 3.054× | — |
| Json::Generate | 1.139 | 1.131 | 1.136 | 0.996× | 1.000× | — |
| Json::ParseDom | 1.255 | 1.192 | 1.191 | 0.950× | 0.949× | — |
| Json::ParseMapping | 1.196 | 1.130 | 1.129 | 0.949× | 0.945× | — |
| Matmul::Single | 1.380 | 1.383 | 1.381 | 1.003× | 1.001× | — |
| Matmul::T16 | 2.619 | 2.646 | 2.624 | 1.007× | 0.996× | — |
| Matmul::T4 | 1.353 | 1.350 | 1.349 | 0.997× | 0.998× | — |
| Matmul::T8 | 1.372 | 1.371 | 1.375 | 0.999× | 0.996× | gcc |
| Maze::AStar | 1.128 | 1.005 | 1.118 | 0.900× | 0.966× | gcc, clang |
| Maze::BFS | 1.078 | 1.201 | 1.203 | 1.120× | 1.116× | gcc, clang |
| Maze::Generator | 1.160 | 1.194 | 1.213 | 1.047× | 1.035× | — |
| Sort::Merge | 0.857 | 1.125 | 1.023 | 1.313× | 1.192× | — |
| Sort::Quick | 1.345 | 1.229 | 1.248 | 0.914× | 0.928× | — |
| Sort::Self | 1.256 | 1.204 | 1.227 | 0.959× | 0.977× | — |
| Template::Parse | 1.181 | 1.175 | 1.165 | 0.988× | 0.984× | gcc |
| Template::Regex | 1.245 | 1.276 | 1.463 | 1.025× | 1.170× | gcc, clang |

A/A warnings flag variation above 2%; no cases are dropped. Small timing differences need confirmation.
Compile gcc A/A CPU ratio: 1.001×.
Compile clang A/A CPU ratio: 0.995×.

Hardware counters: unavailable: perf is not installed on this host.

## Toolchains

- **cppgm**: cppgm 0.13.2 (host configuration: g++)
- **gcc**: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- **clang**: Ubuntu clang version 21.1.8 (6ubuntu1)

[Results](results.json) · [Provenance and header hashes](metadata.json) · [Raw compile observations](compile-observations.jsonl) · [Raw runtime observations](runtime-observations.jsonl)

[CI run and complete artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173)
