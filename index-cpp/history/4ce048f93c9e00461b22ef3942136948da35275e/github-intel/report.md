# index-cpp benchmarks

Compiler checkout: `4ce048f93c9e00461b22ef3942136948da35275e` · CPU: Intel(R) Xeon(R) 6975P-C

Unchanged upstream: `79e0b423094d420da37fb714f20c53fc35eeb2a3`. All 50 checksums pass with cppgm, GCC and Clang. Full runtime inputs, paired ABBA/BAAB blocks with A/A calibration. Speeds are reference time / cppgm time: higher is better. The aggregate gives all 50 workloads equal weight and is separate from the public suite.

| Measurement | vs GCC | vs Clang |
|---|---:|---:|
| Generated code | 1.092× | 1.082× |
| Compile CPU | 6.335× | 5.039× |

| Compiler | Executable bytes | .text bytes | Compile peak RSS (KiB) |
|---|---:|---:|---:|
| cppgm | 632,056 | 328,626 | 232,076 |
| gcc | 540,112 | 280,921 | 486,096 |
| clang | 513,720 | 264,561 | 319,176 |

| Workload | cppgm seconds | GCC seconds | Clang seconds | vs GCC | vs Clang | A/A warning |
|---|---:|---:|---:|---:|---:|---|
| Base64::Decode | 0.984 | 0.734 | 0.840 | 0.751× | 0.855× | — |
| Base64::Encode | 0.906 | 1.005 | 0.792 | 1.110× | 0.873× | — |
| Binarytrees::Arena | 1.813 | 1.831 | 1.967 | 1.041× | 1.089× | clang |
| Binarytrees::Obj | 0.921 | 0.836 | 1.129 | 0.923× | 1.213× | clang |
| Brainfuck::Array | 1.518 | 1.645 | 1.699 | 1.086× | 1.117× | — |
| Brainfuck::Recursion | 1.147 | 1.200 | 1.422 | 1.044× | 1.248× | — |
| CLBG::Fannkuchredux | 0.881 | 0.960 | 0.832 | 1.092× | 0.944× | — |
| CLBG::Mandelbrot | 0.946 | 0.977 | 0.972 | 1.033× | 1.026× | — |
| CLBG::Nbody | 0.659 | 0.622 | 0.635 | 0.945× | 0.964× | — |
| CLBG::Spectralnorm | 0.897 | 0.936 | 1.318 | 1.044× | 1.468× | — |
| CSV::Parse | 0.839 | 0.779 | 0.923 | 0.929× | 1.098× | — |
| Calculator::Ast | 0.790 | 0.774 | 0.778 | 0.976× | 0.967× | — |
| Calculator::Interpreter | 1.169 | 1.098 | 1.171 | 0.946× | 0.995× | gcc |
| Compress::ArithDecode | 0.893 | 1.011 | 1.493 | 1.134× | 1.669× | — |
| Compress::ArithEncode | 1.002 | 0.995 | 1.076 | 0.995× | 1.073× | — |
| Compress::BWTDecode | 1.308 | 1.308 | 1.312 | 1.000× | 1.002× | — |
| Compress::BWTEncode | 0.756 | 0.778 | 0.926 | 1.030× | 1.224× | — |
| Compress::HuffDecode | 0.420 | 0.730 | 0.392 | 1.734× | 0.927× | — |
| Compress::HuffEncode | 0.811 | 0.928 | 0.834 | 1.146× | 1.031× | — |
| Compress::LZWDecode | 0.569 | 0.571 | 0.554 | 1.011× | 0.974× | clang |
| Compress::LZWEncode | 0.968 | 0.946 | 0.958 | 0.977× | 0.988× | — |
| Distance::Jaro | 1.157 | 1.190 | 1.206 | 1.029× | 1.040× | — |
| Distance::NGram | 1.171 | 1.187 | 1.126 | 1.013× | 0.960× | — |
| Etc::CacheSimulation | 0.823 | 0.799 | 0.815 | 0.972× | 0.990× | — |
| Etc::GameOfLife | 1.105 | 1.116 | 1.096 | 1.009× | 0.993× | — |
| Etc::LogParser | 0.397 | 1.236 | 0.442 | 3.128× | 1.109× | gcc |
| Etc::NeuralNet | 0.781 | 0.726 | 0.712 | 0.929× | 0.910× | — |
| Etc::Sieve | 2.429 | 3.127 | 2.418 | 1.286× | 0.995× | — |
| Etc::TextRaytracer | 0.647 | 0.632 | 0.829 | 0.978× | 1.278× | — |
| Etc::Words | 0.930 | 0.893 | 0.913 | 0.963× | 0.981× | — |
| Graph::AStar | 0.970 | 0.992 | 0.958 | 1.126× | 0.921× | gcc, clang |
| Graph::BFS | 0.692 | 0.640 | 0.674 | 0.947× | 0.966× | gcc, clang |
| Graph::DFS | 0.992 | 0.879 | 0.962 | 0.977× | 0.948× | gcc |
| Hash::CRC32 | 0.244 | 0.715 | 1.006 | 2.930× | 4.106× | — |
| Hash::SHA256 | 0.335 | 0.913 | 0.780 | 2.725× | 2.326× | — |
| Json::Generate | 0.866 | 0.865 | 0.861 | 1.000× | 0.992× | — |
| Json::ParseDom | 1.018 | 0.980 | 0.974 | 0.965× | 0.955× | — |
| Json::ParseMapping | 0.965 | 0.929 | 0.927 | 0.965× | 0.961× | — |
| Matmul::Single | 0.752 | 0.763 | 0.768 | 1.009× | 1.014× | — |
| Matmul::T16 | 1.622 | 1.621 | 1.621 | 1.007× | 0.998× | — |
| Matmul::T4 | 0.781 | 0.776 | 0.779 | 0.997× | 0.996× | — |
| Matmul::T8 | 0.829 | 0.827 | 0.835 | 0.999× | 1.002× | — |
| Maze::AStar | 0.899 | 0.868 | 0.846 | 0.965× | 0.951× | gcc |
| Maze::BFS | 0.722 | 0.712 | 0.751 | 0.999× | 1.037× | — |
| Maze::Generator | 1.221 | 1.240 | 1.345 | 1.108× | 1.073× | gcc, clang |
| Sort::Merge | 0.724 | 1.054 | 0.849 | 1.456× | 1.172× | — |
| Sort::Quick | 1.112 | 1.143 | 1.124 | 1.030× | 1.009× | — |
| Sort::Self | 1.175 | 1.082 | 1.103 | 0.922× | 0.937× | — |
| Template::Parse | 1.115 | 1.043 | 1.101 | 0.936× | 0.988× | — |
| Template::Regex | 0.919 | 0.955 | 1.096 | 1.040× | 1.194× | — |

A/A warnings flag variation above 2%; no cases are dropped. Small timing differences need confirmation.
Compile gcc A/A CPU ratio: 0.994×.
Compile clang A/A CPU ratio: 1.005×.

Hardware counters: unavailable: perf is not installed on this host.

## Toolchains

- **cppgm**: cppgm 0.13.12 (host configuration: g++)
- **gcc**: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- **clang**: Ubuntu clang version 21.1.8 (6ubuntu1)

[Results](results.json) · [Provenance and header hashes](metadata.json) · [Raw compile observations](compile-observations.jsonl) · [Raw runtime observations](runtime-observations.jsonl)

[CI run and complete artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238)
