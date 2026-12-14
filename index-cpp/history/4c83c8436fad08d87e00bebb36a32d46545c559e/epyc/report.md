# index-cpp benchmarks

Compiler checkout: `4c83c8436fad08d87e00bebb36a32d46545c559e` · CPU: AMD EPYC 9V45 96-Core Processor

Unchanged upstream: `79e0b423094d420da37fb714f20c53fc35eeb2a3`. All 50 checksums pass with cppgm, GCC and Clang. Full runtime inputs, paired ABBA/BAAB blocks with A/A calibration. Speeds are reference time / cppgm time: higher is better. The aggregate gives all 50 workloads equal weight and is separate from the public suite.

| Measurement | vs GCC | vs Clang |
|---|---:|---:|
| Generated code | 1.057× | 1.066× |
| Compile CPU | 6.391× | 5.313× |

| Compiler | Executable bytes | .text bytes | Compile peak RSS (KiB) |
|---|---:|---:|---:|
| cppgm | 632,056 | 328,626 | 232,060 |
| gcc | 540,112 | 280,921 | 486,070 |
| clang | 513,720 | 264,561 | 318,474 |

| Workload | cppgm seconds | GCC seconds | Clang seconds | vs GCC | vs Clang | A/A warning |
|---|---:|---:|---:|---:|---:|---|
| Base64::Decode | 0.889 | 0.710 | 0.752 | 0.797× | 0.848× | clang |
| Base64::Encode | 0.973 | 0.905 | 0.721 | 0.935× | 0.738× | clang |
| Binarytrees::Arena | 1.661 | 1.718 | 1.756 | 1.064× | 1.058× | — |
| Binarytrees::Obj | 0.716 | 0.675 | 0.782 | 0.938× | 1.086× | clang |
| Brainfuck::Array | 1.167 | 1.461 | 1.335 | 1.270× | 1.175× | clang |
| Brainfuck::Recursion | 0.915 | 0.762 | 0.906 | 0.845× | 0.977× | gcc, clang |
| CLBG::Fannkuchredux | 0.831 | 0.818 | 0.863 | 0.976× | 1.045× | clang |
| CLBG::Mandelbrot | 0.918 | 0.895 | 0.935 | 0.983× | 1.016× | clang |
| CLBG::Nbody | 0.667 | 0.662 | 0.679 | 1.005× | 1.017× | gcc |
| CLBG::Spectralnorm | 0.701 | 0.752 | 1.085 | 1.063× | 1.557× | — |
| CSV::Parse | 0.681 | 0.625 | 0.674 | 0.929× | 0.986× | — |
| Calculator::Ast | 0.634 | 0.635 | 0.625 | 1.007× | 0.988× | gcc, clang |
| Calculator::Interpreter | 0.833 | 0.809 | 0.977 | 0.955× | 1.163× | clang |
| Compress::ArithDecode | 0.714 | 0.698 | 1.292 | 0.965× | 1.832× | gcc |
| Compress::ArithEncode | 0.883 | 0.838 | 0.841 | 0.951× | 0.955× | gcc |
| Compress::BWTDecode | 0.449 | 0.435 | 0.452 | 0.988× | 0.996× | — |
| Compress::BWTEncode | 0.618 | 0.644 | 0.776 | 1.049× | 1.253× | gcc, clang |
| Compress::HuffDecode | 0.298 | 0.396 | 0.280 | 1.320× | 0.941× | gcc, clang |
| Compress::HuffEncode | 0.536 | 0.537 | 0.736 | 1.005× | 1.358× | clang |
| Compress::LZWDecode | 0.433 | 0.441 | 0.428 | 1.028× | 0.962× | clang |
| Compress::LZWEncode | 0.792 | 0.758 | 0.779 | 0.958× | 0.979× | — |
| Distance::Jaro | 0.956 | 0.950 | 0.950 | 0.998× | 0.990× | — |
| Distance::NGram | 0.960 | 0.912 | 0.931 | 0.940× | 0.938× | — |
| Etc::CacheSimulation | 0.683 | 0.646 | 0.680 | 0.933× | 1.013× | clang |
| Etc::GameOfLife | 1.159 | 0.772 | 0.907 | 0.715× | 0.687× | gcc, clang |
| Etc::LogParser | 0.269 | 0.891 | 0.301 | 3.281× | 1.199× | gcc, clang |
| Etc::NeuralNet | 0.733 | 0.659 | 0.633 | 0.919× | 0.877× | — |
| Etc::Sieve | 0.974 | 1.347 | 0.913 | 1.375× | 0.930× | gcc |
| Etc::TextRaytracer | 0.635 | 0.610 | 0.770 | 0.967× | 1.191× | — |
| Etc::Words | 0.777 | 0.733 | 0.788 | 0.962× | 1.008× | clang |
| Graph::AStar | 1.017 | 1.116 | 0.989 | 1.100× | 0.979× | clang |
| Graph::BFS | 1.232 | 1.377 | 1.242 | 1.181× | 0.990× | — |
| Graph::DFS | 1.272 | 1.160 | 1.214 | 0.915× | 0.937× | gcc, clang |
| Hash::CRC32 | 0.224 | 0.605 | 0.701 | 2.717× | 3.159× | gcc |
| Hash::SHA256 | 0.492 | 0.947 | 0.990 | 1.981× | 2.002× | — |
| Json::Generate | 0.706 | 0.715 | 0.712 | 0.994× | 1.012× | gcc, clang |
| Json::ParseDom | 0.831 | 0.789 | 0.802 | 0.935× | 0.970× | clang |
| Json::ParseMapping | 0.784 | 0.742 | 0.762 | 0.945× | 0.973× | gcc |
| Matmul::Single | 0.666 | 0.673 | 0.667 | 1.039× | 0.996× | clang |
| Matmul::T16 | 1.369 | 1.353 | 1.394 | 0.996× | 1.021× | — |
| Matmul::T4 | 0.669 | 0.659 | 0.678 | 1.005× | 1.008× | clang |
| Matmul::T8 | 0.705 | 0.692 | 0.730 | 0.991× | 1.028× | gcc |
| Maze::AStar | 1.301 | 1.119 | 1.434 | 0.955× | 1.044× | gcc, clang |
| Maze::BFS | 1.103 | 1.034 | 1.227 | 1.000× | 1.067× | gcc, clang |
| Maze::Generator | 1.313 | 1.257 | 1.373 | 0.955× | 1.054× | clang |
| Sort::Merge | 0.675 | 0.989 | 0.730 | 1.474× | 1.069× | gcc, clang |
| Sort::Quick | 1.129 | 1.082 | 1.141 | 0.974× | 0.993× | — |
| Sort::Self | 1.131 | 1.026 | 1.044 | 0.920× | 0.905× | gcc, clang |
| Template::Parse | 0.953 | 0.835 | 1.338 | 1.074× | 1.004× | gcc, clang |
| Template::Regex | 0.950 | 0.879 | 1.275 | 0.995× | 1.184× | clang |

A/A warnings flag variation above 2%; no cases are dropped. Small timing differences need confirmation.
Compile gcc A/A CPU ratio: 0.981×.
Compile clang A/A CPU ratio: 1.017×.

Hardware counters: unavailable: perf is not installed on this host.

## Toolchains

- **cppgm**: cppgm 0.13.10 (host configuration: g++)
- **gcc**: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- **clang**: Ubuntu clang version 21.1.8 (6ubuntu1)

[Results](results.json) · [Provenance and header hashes](metadata.json) · [Raw compile observations](compile-observations.jsonl) · [Raw runtime observations](runtime-observations.jsonl)

[CI run and complete artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349)
