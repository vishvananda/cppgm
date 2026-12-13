# index-cpp benchmarks

Compiler checkout: `245df713a29076ad7ba397ffae6caf81dfccc1e5` · CPU: AMD EPYC 9V45 96-Core Processor

Unchanged upstream: `79e0b423094d420da37fb714f20c53fc35eeb2a3`. All 50 checksums pass with cppgm, GCC and Clang. Full runtime inputs, paired ABBA/BAAB blocks with A/A calibration. Speeds are reference time / cppgm time: higher is better. The aggregate gives all 50 workloads equal weight and is separate from the public suite.

| Measurement | vs GCC | vs Clang |
|---|---:|---:|
| Generated code | 1.066× | 1.052× |
| Compile CPU | 6.575× | 5.069× |

| Compiler | Executable bytes | .text bytes | Compile peak RSS (KiB) |
|---|---:|---:|---:|
| cppgm | 632,056 | 328,626 | 232,022 |
| gcc | 540,112 | 280,921 | 486,070 |
| clang | 513,720 | 264,561 | 319,520 |

| Workload | cppgm seconds | GCC seconds | Clang seconds | vs GCC | vs Clang | A/A warning |
|---|---:|---:|---:|---:|---:|---|
| Base64::Decode | 0.845 | 0.689 | 0.710 | 0.814× | 0.848× | — |
| Base64::Encode | 0.921 | 0.884 | 0.679 | 0.942× | 0.743× | — |
| Binarytrees::Arena | 1.569 | 1.665 | 1.627 | 1.047× | 1.040× | — |
| Binarytrees::Obj | 0.700 | 0.661 | 0.744 | 0.941× | 1.053× | gcc |
| Brainfuck::Array | 1.120 | 1.418 | 1.252 | 1.272× | 1.121× | — |
| Brainfuck::Recursion | 0.875 | 0.761 | 0.855 | 0.859× | 0.985× | — |
| CLBG::Fannkuchredux | 0.789 | 0.793 | 0.808 | 0.997× | 1.033× | gcc |
| CLBG::Mandelbrot | 0.879 | 0.863 | 0.880 | 0.984× | 1.002× | — |
| CLBG::Nbody | 0.637 | 0.639 | 0.638 | 0.996× | 0.986× | gcc |
| CLBG::Spectralnorm | 0.667 | 0.742 | 1.028 | 1.102× | 1.535× | — |
| CSV::Parse | 0.654 | 0.607 | 0.641 | 0.918× | 0.993× | — |
| Calculator::Ast | 0.600 | 0.615 | 0.590 | 1.024× | 0.982× | — |
| Calculator::Interpreter | 0.781 | 0.767 | 0.818 | 0.968× | 1.032× | gcc, clang |
| Compress::ArithDecode | 0.689 | 0.694 | 1.228 | 0.992× | 1.799× | — |
| Compress::ArithEncode | 0.851 | 0.788 | 0.790 | 0.927× | 0.934× | gcc, clang |
| Compress::BWTDecode | 0.426 | 0.422 | 0.414 | 0.999× | 0.959× | — |
| Compress::BWTEncode | 0.584 | 0.621 | 0.736 | 1.032× | 1.278× | gcc, clang |
| Compress::HuffDecode | 0.282 | 0.389 | 0.263 | 1.365× | 0.945× | — |
| Compress::HuffEncode | 0.512 | 0.520 | 0.694 | 1.005× | 1.352× | — |
| Compress::LZWDecode | 0.412 | 0.427 | 0.402 | 1.013× | 0.979× | gcc |
| Compress::LZWEncode | 0.754 | 0.748 | 0.740 | 0.978× | 0.986× | clang |
| Distance::Jaro | 0.909 | 0.918 | 0.903 | 0.996× | 0.996× | — |
| Distance::NGram | 0.911 | 0.893 | 0.871 | 0.969× | 0.961× | — |
| Etc::CacheSimulation | 0.651 | 0.627 | 0.643 | 0.943× | 1.003× | clang |
| Etc::GameOfLife | 0.910 | 0.676 | 0.700 | 0.730× | 0.690× | gcc, clang |
| Etc::LogParser | 0.252 | 0.888 | 0.282 | 3.477× | 1.129× | gcc, clang |
| Etc::NeuralNet | 0.698 | 0.617 | 0.635 | 0.883× | 0.876× | gcc |
| Etc::Sieve | 0.921 | 1.292 | 0.853 | 1.375× | 0.927× | — |
| Etc::TextRaytracer | 0.603 | 0.595 | 0.730 | 0.974× | 1.220× | — |
| Etc::Words | 0.742 | 0.719 | 0.746 | 0.949× | 1.028× | gcc |
| Graph::AStar | 0.972 | 1.095 | 0.940 | 1.119× | 0.979× | gcc |
| Graph::BFS | 1.069 | 1.359 | 1.068 | 1.181× | 0.990× | gcc, clang |
| Graph::DFS | 1.175 | 1.135 | 1.143 | 0.924× | 0.932× | gcc, clang |
| Hash::CRC32 | 0.213 | 0.587 | 0.662 | 2.717× | 3.137× | clang |
| Hash::SHA256 | 0.475 | 0.913 | 0.938 | 1.911× | 2.001× | — |
| Json::Generate | 0.665 | 0.674 | 0.678 | 1.007× | 1.016× | — |
| Json::ParseDom | 0.788 | 0.752 | 0.753 | 0.949× | 0.960× | — |
| Json::ParseMapping | 0.750 | 0.729 | 0.726 | 0.965× | 0.971× | — |
| Matmul::Single | 0.639 | 0.642 | 0.631 | 1.009× | 0.985× | — |
| Matmul::T16 | 1.292 | 1.304 | 1.337 | 0.978× | 1.045× | — |
| Matmul::T4 | 0.639 | 0.641 | 0.635 | 0.991× | 1.001× | — |
| Matmul::T8 | 0.669 | 0.679 | 0.696 | 0.999× | 1.043× | — |
| Maze::AStar | 1.156 | 1.117 | 1.160 | 0.944× | 0.987× | clang |
| Maze::BFS | 0.941 | 0.960 | 0.948 | 1.167× | 0.983× | gcc, clang |
| Maze::Generator | 1.204 | 1.207 | 1.212 | 1.013× | 0.988× | clang |
| Sort::Merge | 0.642 | 0.957 | 0.692 | 1.469× | 1.081× | gcc |
| Sort::Quick | 1.107 | 1.064 | 1.082 | 0.969× | 0.982× | clang |
| Sort::Self | 1.087 | 1.060 | 1.020 | 0.965× | 0.943× | gcc, clang |
| Template::Parse | 0.689 | 0.704 | 0.673 | 0.992× | 0.975× | gcc, clang |
| Template::Regex | 0.792 | 0.858 | 0.829 | 1.062× | 1.014× | clang |

A/A warnings flag variation above 2%; no cases are dropped. Small timing differences need confirmation.
Compile gcc A/A CPU ratio: 0.995×.
Compile clang A/A CPU ratio: 1.017×.

Hardware counters: unavailable: perf is not installed on this host.

## Toolchains

- **cppgm**: cppgm 0.13.9 (host configuration: g++)
- **gcc**: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- **clang**: Ubuntu clang version 21.1.8 (6ubuntu1)

[Results](results.json) · [Provenance and header hashes](metadata.json) · [Raw compile observations](compile-observations.jsonl) · [Raw runtime observations](runtime-observations.jsonl)

[CI run and complete artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560)
