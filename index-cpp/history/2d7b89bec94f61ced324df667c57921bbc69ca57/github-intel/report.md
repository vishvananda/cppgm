# index-cpp benchmarks

Compiler checkout: `2d7b89bec94f61ced324df667c57921bbc69ca57` · CPU: Intel(R) Xeon(R) 6975P-C

Unchanged upstream: `79e0b423094d420da37fb714f20c53fc35eeb2a3`. All 50 checksums pass with cppgm, GCC and Clang. Full runtime inputs, paired ABBA/BAAB blocks with A/A calibration. Speeds are reference time / cppgm time: higher is better. The aggregate gives all 50 workloads equal weight and is separate from the public suite.

| Measurement | vs GCC | vs Clang |
|---|---:|---:|
| Generated code | 1.102× | 1.091× |
| Compile CPU | 6.330× | 5.155× |

| Compiler | Executable bytes | .text bytes | Compile peak RSS (KiB) |
|---|---:|---:|---:|
| cppgm | 632,056 | 328,626 | 231,848 |
| gcc | 540,112 | 280,921 | 486,024 |
| clang | 513,720 | 264,561 | 318,310 |

| Workload | cppgm seconds | GCC seconds | Clang seconds | vs GCC | vs Clang | A/A warning |
|---|---:|---:|---:|---:|---:|---|
| Base64::Decode | 0.984 | 0.784 | 0.887 | 0.805× | 0.904× | gcc, clang |
| Base64::Encode | 0.938 | 1.046 | 0.827 | 1.163× | 0.868× | gcc, clang |
| Binarytrees::Arena | 1.982 | 2.099 | 2.169 | 1.061× | 1.080× | clang |
| Binarytrees::Obj | 1.041 | 0.957 | 1.242 | 0.924× | 1.194× | gcc |
| Brainfuck::Array | 1.526 | 1.655 | 1.703 | 1.086× | 1.120× | — |
| Brainfuck::Recursion | 1.152 | 1.216 | 1.425 | 1.054× | 1.241× | — |
| CLBG::Fannkuchredux | 0.886 | 0.966 | 0.835 | 1.082× | 0.937× | — |
| CLBG::Mandelbrot | 0.948 | 0.980 | 0.973 | 1.033× | 1.026× | — |
| CLBG::Nbody | 0.662 | 0.625 | 0.637 | 0.944× | 0.962× | — |
| CLBG::Spectralnorm | 0.899 | 0.939 | 1.317 | 1.043× | 1.468× | — |
| CSV::Parse | 0.853 | 0.796 | 0.931 | 0.935× | 1.093× | — |
| Calculator::Ast | 0.881 | 0.847 | 0.871 | 0.966× | 0.982× | — |
| Calculator::Interpreter | 1.465 | 1.371 | 1.530 | 0.927× | 1.057× | — |
| Compress::ArithDecode | 0.897 | 1.013 | 1.494 | 1.128× | 1.669× | — |
| Compress::ArithEncode | 1.006 | 0.998 | 1.076 | 0.993× | 1.070× | — |
| Compress::BWTDecode | 1.314 | 1.312 | 1.317 | 0.998× | 1.004× | — |
| Compress::BWTEncode | 0.757 | 0.784 | 0.925 | 1.032× | 1.221× | — |
| Compress::HuffDecode | 0.424 | 0.730 | 0.395 | 1.708× | 0.925× | — |
| Compress::HuffEncode | 0.811 | 0.933 | 0.837 | 1.151× | 1.035× | — |
| Compress::LZWDecode | 0.571 | 0.573 | 0.553 | 1.011× | 0.964× | — |
| Compress::LZWEncode | 0.972 | 0.948 | 0.956 | 0.973× | 0.986× | — |
| Distance::Jaro | 1.157 | 1.188 | 1.208 | 1.026× | 1.045× | — |
| Distance::NGram | 1.179 | 1.191 | 1.127 | 1.011× | 0.954× | — |
| Etc::CacheSimulation | 0.815 | 0.790 | 0.808 | 0.967× | 0.991× | — |
| Etc::GameOfLife | 1.135 | 1.152 | 1.126 | 1.019× | 0.990× | — |
| Etc::LogParser | 0.398 | 1.194 | 0.442 | 3.020× | 1.103× | gcc |
| Etc::NeuralNet | 0.782 | 0.728 | 0.711 | 0.929× | 0.910× | — |
| Etc::Sieve | 2.444 | 3.141 | 2.430 | 1.288× | 0.994× | — |
| Etc::TextRaytracer | 0.649 | 0.634 | 0.831 | 0.975× | 1.282× | — |
| Etc::Words | 0.931 | 0.901 | 0.911 | 0.965× | 0.973× | — |
| Graph::AStar | 1.044 | 1.228 | 1.077 | 1.180× | 1.021× | — |
| Graph::BFS | 0.980 | 0.965 | 0.970 | 1.013× | 0.968× | — |
| Graph::DFS | 1.054 | 1.020 | 1.043 | 0.974× | 0.975× | — |
| Hash::CRC32 | 0.245 | 0.717 | 1.007 | 2.921× | 4.119× | — |
| Hash::SHA256 | 0.338 | 0.915 | 0.778 | 2.704× | 2.310× | — |
| Json::Generate | 0.859 | 0.859 | 0.855 | 1.002× | 0.998× | — |
| Json::ParseDom | 1.018 | 0.984 | 0.974 | 0.969× | 0.958× | — |
| Json::ParseMapping | 0.963 | 0.934 | 0.929 | 0.969× | 0.966× | — |
| Matmul::Single | 0.756 | 0.765 | 0.770 | 1.006× | 1.011× | — |
| Matmul::T16 | 1.631 | 1.621 | 1.621 | 0.998× | 0.990× | — |
| Matmul::T4 | 0.772 | 0.766 | 0.766 | 0.992× | 0.998× | — |
| Matmul::T8 | 0.833 | 0.831 | 0.831 | 0.999× | 1.001× | — |
| Maze::AStar | 1.526 | 1.566 | 1.581 | 1.020× | 1.039× | gcc, clang |
| Maze::BFS | 0.952 | 0.996 | 1.110 | 1.095× | 1.156× | gcc, clang |
| Maze::Generator | 1.504 | 1.889 | 1.902 | 1.267× | 1.239× | clang |
| Sort::Merge | 0.728 | 1.062 | 0.851 | 1.460× | 1.169× | — |
| Sort::Quick | 1.119 | 1.149 | 1.127 | 1.029× | 1.008× | — |
| Sort::Self | 1.183 | 1.089 | 1.104 | 0.920× | 0.935× | — |
| Template::Parse | 1.334 | 1.264 | 1.282 | 0.974× | 0.883× | clang |
| Template::Regex | 0.968 | 1.008 | 1.208 | 1.065× | 1.194× | gcc |

A/A warnings flag variation above 2%; no cases are dropped. Small timing differences need confirmation.
Compile gcc A/A CPU ratio: 1.005×.
Compile clang A/A CPU ratio: 0.996×.

Hardware counters: unavailable: perf is not installed on this host.

## Toolchains

- **cppgm**: cppgm 0.13.3 (host configuration: g++)
- **gcc**: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- **clang**: Ubuntu clang version 21.1.8 (6ubuntu1)

[Results](results.json) · [Provenance and header hashes](metadata.json) · [Raw compile observations](compile-observations.jsonl) · [Raw runtime observations](runtime-observations.jsonl)

[CI run and complete artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975)
