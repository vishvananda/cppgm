# index-cpp benchmarks

Compiler checkout: `fb7c0f3c49e78888d85be07a1b7bc18f0a46dcae` · CPU: Intel(R) Xeon(R) 6975P-C

Unchanged upstream: `79e0b423094d420da37fb714f20c53fc35eeb2a3`. All 50 checksums pass with cppgm, GCC and Clang. Full runtime inputs, paired ABBA/BAAB blocks with A/A calibration. Speeds are reference time / cppgm time: higher is better. The aggregate gives all 50 workloads equal weight and is separate from the public suite.

| Measurement | vs GCC | vs Clang |
|---|---:|---:|
| Generated code | 1.102× | 1.071× |
| Compile CPU | 6.299× | 5.148× |

| Compiler | Executable bytes | .text bytes | Compile peak RSS (KiB) |
|---|---:|---:|---:|
| cppgm | 632,056 | 328,626 | 231,956 |
| gcc | 540,112 | 280,921 | 486,052 |
| clang | 513,720 | 264,561 | 319,264 |

| Workload | cppgm seconds | GCC seconds | Clang seconds | vs GCC | vs Clang | A/A warning |
|---|---:|---:|---:|---:|---:|---|
| Base64::Decode | 0.980 | 0.754 | 0.843 | 0.771× | 0.862× | gcc |
| Base64::Encode | 0.909 | 1.025 | 0.791 | 1.111× | 0.871× | gcc |
| Binarytrees::Arena | 1.926 | 2.093 | 2.082 | 1.057× | 1.104× | clang |
| Binarytrees::Obj | 0.982 | 0.928 | 1.216 | 0.904× | 1.253× | clang |
| Brainfuck::Array | 1.529 | 1.663 | 1.714 | 1.088× | 1.120× | — |
| Brainfuck::Recursion | 1.160 | 1.208 | 1.427 | 1.048× | 1.230× | — |
| CLBG::Fannkuchredux | 0.885 | 0.970 | 0.835 | 1.095× | 0.943× | — |
| CLBG::Mandelbrot | 0.955 | 0.982 | 0.974 | 1.031× | 1.021× | — |
| CLBG::Nbody | 0.665 | 0.627 | 0.637 | 0.943× | 0.960× | — |
| CLBG::Spectralnorm | 0.903 | 0.942 | 1.323 | 1.044× | 1.465× | — |
| CSV::Parse | 0.854 | 0.798 | 0.929 | 0.933× | 1.090× | — |
| Calculator::Ast | 0.855 | 0.842 | 0.785 | 0.965× | 0.928× | clang |
| Calculator::Interpreter | 1.361 | 1.371 | 1.165 | 0.972× | 0.953× | clang |
| Compress::ArithDecode | 0.899 | 1.019 | 1.497 | 1.131× | 1.667× | — |
| Compress::ArithEncode | 1.009 | 1.004 | 1.078 | 0.995× | 1.071× | — |
| Compress::BWTDecode | 1.310 | 1.316 | 1.308 | 1.007× | 1.002× | — |
| Compress::BWTEncode | 0.758 | 0.784 | 0.925 | 1.036× | 1.222× | — |
| Compress::HuffDecode | 0.423 | 0.730 | 0.389 | 1.714× | 0.923× | — |
| Compress::HuffEncode | 0.819 | 0.934 | 0.835 | 1.140× | 1.026× | — |
| Compress::LZWDecode | 0.571 | 0.574 | 0.550 | 1.012× | 0.960× | — |
| Compress::LZWEncode | 0.978 | 0.955 | 0.957 | 0.974× | 0.980× | — |
| Distance::Jaro | 1.163 | 1.199 | 1.211 | 1.027× | 1.039× | — |
| Distance::NGram | 1.185 | 1.198 | 1.132 | 1.013× | 0.956× | — |
| Etc::CacheSimulation | 0.819 | 0.794 | 0.804 | 0.968× | 0.983× | — |
| Etc::GameOfLife | 1.125 | 1.137 | 1.095 | 1.016× | 0.984× | — |
| Etc::LogParser | 0.400 | 1.195 | 0.441 | 3.071× | 1.098× | gcc, clang |
| Etc::NeuralNet | 0.786 | 0.731 | 0.712 | 0.930× | 0.908× | — |
| Etc::Sieve | 2.430 | 3.140 | 2.410 | 1.289× | 0.995× | — |
| Etc::TextRaytracer | 0.652 | 0.639 | 0.829 | 0.979× | 1.273× | — |
| Etc::Words | 0.932 | 0.907 | 0.911 | 0.973× | 0.978× | — |
| Graph::AStar | 1.032 | 1.222 | 1.035 | 1.178× | 1.019× | clang |
| Graph::BFS | 0.945 | 0.950 | 0.699 | 0.990× | 0.911× | clang |
| Graph::DFS | 1.043 | 1.014 | 0.982 | 0.960× | 0.954× | clang |
| Hash::CRC32 | 0.246 | 0.724 | 1.008 | 2.937× | 4.102× | — |
| Hash::SHA256 | 0.339 | 0.922 | 0.782 | 2.717× | 2.314× | — |
| Json::Generate | 0.856 | 0.863 | 0.859 | 1.006× | 1.004× | — |
| Json::ParseDom | 1.014 | 0.985 | 0.972 | 0.969× | 0.960× | — |
| Json::ParseMapping | 0.960 | 0.937 | 0.924 | 0.969× | 0.965× | — |
| Matmul::Single | 0.762 | 0.766 | 0.756 | 1.001× | 0.993× | — |
| Matmul::T16 | 1.632 | 1.638 | 1.626 | 1.006× | 1.000× | — |
| Matmul::T4 | 0.782 | 0.780 | 0.780 | 0.995× | 0.999× | — |
| Matmul::T8 | 0.835 | 0.840 | 0.831 | 0.999× | 0.998× | — |
| Maze::AStar | 1.425 | 1.498 | 0.873 | 1.024× | 0.701× | clang |
| Maze::BFS | 0.782 | 1.070 | 0.751 | 1.130× | 1.007× | gcc, clang |
| Maze::Generator | 1.422 | 1.853 | 1.268 | 1.265× | 1.013× | clang |
| Sort::Merge | 0.729 | 1.063 | 0.851 | 1.456× | 1.169× | — |
| Sort::Quick | 1.119 | 1.155 | 1.125 | 1.028× | 1.009× | — |
| Sort::Self | 1.184 | 1.093 | 1.103 | 0.921× | 0.936× | — |
| Template::Parse | 1.155 | 1.263 | 1.111 | 0.966× | 0.989× | gcc, clang |
| Template::Regex | 0.931 | 1.016 | 1.102 | 1.042× | 1.187× | clang |

A/A warnings flag variation above 2%; no cases are dropped. Small timing differences need confirmation.
Compile gcc A/A CPU ratio: 1.006×.
Compile clang A/A CPU ratio: 1.002×.

Hardware counters: unavailable: perf is not installed on this host.

## Toolchains

- **cppgm**: cppgm 0.13.0 (host configuration: g++)
- **gcc**: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- **clang**: Ubuntu clang version 21.1.8 (6ubuntu1)

[Results](results.json) · [Provenance and header hashes](metadata.json) · [Raw compile observations](compile-observations.jsonl) · [Raw runtime observations](runtime-observations.jsonl)

[CI run and complete artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872)
