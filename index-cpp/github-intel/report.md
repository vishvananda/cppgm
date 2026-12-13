# index-cpp benchmarks

Compiler checkout: `13680022d97de76de9626a3349e27dc47ab45b94` · CPU: Intel(R) Xeon(R) 6975P-C

Unchanged upstream: `79e0b423094d420da37fb714f20c53fc35eeb2a3`. All 50 checksums pass with cppgm, GCC and Clang. Full runtime inputs, paired ABBA/BAAB blocks with A/A calibration. Speeds are reference time / cppgm time: higher is better. The aggregate gives all 50 workloads equal weight and is separate from the public suite.

| Measurement | vs GCC | vs Clang |
|---|---:|---:|
| Generated code | 1.094× | 1.082× |
| Compile CPU | 6.237× | 5.092× |

| Compiler | Executable bytes | .text bytes | Compile peak RSS (KiB) |
|---|---:|---:|---:|
| cppgm | 632,056 | 328,626 | 232,112 |
| gcc | 540,112 | 280,921 | 486,104 |
| clang | 513,720 | 264,561 | 319,328 |

| Workload | cppgm seconds | GCC seconds | Clang seconds | vs GCC | vs Clang | A/A warning |
|---|---:|---:|---:|---:|---:|---|
| Base64::Decode | 0.996 | 0.734 | 0.839 | 0.732× | 0.835× | — |
| Base64::Encode | 0.907 | 1.010 | 0.790 | 1.111× | 0.871× | — |
| Binarytrees::Arena | 1.768 | 1.908 | 1.911 | 1.046× | 1.131× | clang |
| Binarytrees::Obj | 0.893 | 0.839 | 1.058 | 0.930× | 1.207× | gcc, clang |
| Brainfuck::Array | 1.519 | 1.654 | 1.707 | 1.086× | 1.123× | — |
| Brainfuck::Recursion | 1.152 | 1.212 | 1.423 | 1.051× | 1.241× | — |
| CLBG::Fannkuchredux | 0.884 | 0.965 | 0.835 | 1.094× | 0.943× | — |
| CLBG::Mandelbrot | 0.952 | 0.981 | 0.974 | 1.029× | 1.023× | — |
| CLBG::Nbody | 0.662 | 0.624 | 0.636 | 0.943× | 0.961× | — |
| CLBG::Spectralnorm | 0.900 | 0.940 | 1.320 | 1.044× | 1.467× | — |
| CSV::Parse | 0.842 | 0.781 | 0.925 | 0.929× | 1.100× | — |
| Calculator::Ast | 0.783 | 0.763 | 0.752 | 0.978× | 0.977× | gcc, clang |
| Calculator::Interpreter | 1.155 | 1.125 | 1.136 | 0.958× | 1.003× | clang |
| Compress::ArithDecode | 0.896 | 1.016 | 1.494 | 1.133× | 1.667× | — |
| Compress::ArithEncode | 1.005 | 1.000 | 1.077 | 0.995× | 1.072× | — |
| Compress::BWTDecode | 1.308 | 1.310 | 1.310 | 1.002× | 1.002× | — |
| Compress::BWTEncode | 0.755 | 0.780 | 0.925 | 1.034× | 1.223× | — |
| Compress::HuffDecode | 0.422 | 0.730 | 0.396 | 1.735× | 0.920× | clang |
| Compress::HuffEncode | 0.810 | 0.929 | 0.831 | 1.142× | 1.027× | — |
| Compress::LZWDecode | 0.568 | 0.574 | 0.548 | 1.007× | 0.970× | — |
| Compress::LZWEncode | 0.972 | 0.950 | 0.958 | 0.975× | 0.985× | — |
| Distance::Jaro | 1.160 | 1.195 | 1.206 | 1.030× | 1.040× | — |
| Distance::NGram | 1.175 | 1.192 | 1.130 | 1.010× | 0.962× | — |
| Etc::CacheSimulation | 0.825 | 0.802 | 0.816 | 0.973× | 0.987× | — |
| Etc::GameOfLife | 1.110 | 1.133 | 1.098 | 1.012× | 0.992× | — |
| Etc::LogParser | 0.398 | 1.188 | 0.441 | 3.004× | 1.111× | gcc |
| Etc::NeuralNet | 0.783 | 0.730 | 0.711 | 0.930× | 0.908× | — |
| Etc::Sieve | 2.424 | 3.133 | 2.415 | 1.291× | 0.994× | — |
| Etc::TextRaytracer | 0.650 | 0.635 | 0.829 | 0.978× | 1.275× | — |
| Etc::Words | 0.929 | 0.895 | 0.906 | 0.961× | 0.978× | — |
| Graph::AStar | 0.939 | 1.131 | 0.804 | 1.177× | 0.969× | gcc |
| Graph::BFS | 0.688 | 0.691 | 0.627 | 0.976× | 0.962× | gcc, clang |
| Graph::DFS | 0.966 | 0.950 | 0.817 | 0.971× | 0.954× | gcc, clang |
| Hash::CRC32 | 0.245 | 0.718 | 1.006 | 2.931× | 4.106× | — |
| Hash::SHA256 | 0.337 | 0.917 | 0.780 | 2.729× | 2.316× | — |
| Json::Generate | 0.867 | 0.867 | 0.861 | 1.002× | 0.993× | — |
| Json::ParseDom | 1.018 | 0.978 | 0.971 | 0.963× | 0.954× | — |
| Json::ParseMapping | 0.965 | 0.931 | 0.926 | 0.964× | 0.960× | — |
| Matmul::Single | 0.758 | 0.759 | 0.762 | 1.004× | 1.007× | — |
| Matmul::T16 | 1.619 | 1.622 | 1.609 | 0.998× | 0.995× | — |
| Matmul::T4 | 0.779 | 0.780 | 0.776 | 1.000× | 0.995× | — |
| Matmul::T8 | 0.830 | 0.825 | 0.829 | 0.990× | 0.998× | — |
| Maze::AStar | 0.881 | 0.882 | 0.827 | 0.987× | 0.956× | clang |
| Maze::BFS | 0.715 | 0.723 | 0.744 | 0.998× | 1.037× | — |
| Maze::Generator | 0.991 | 1.239 | 1.010 | 1.195× | 1.057× | clang |
| Sort::Merge | 0.726 | 1.061 | 0.851 | 1.458× | 1.172× | — |
| Sort::Quick | 1.115 | 1.148 | 1.125 | 1.029× | 1.009× | — |
| Sort::Self | 1.179 | 1.087 | 1.103 | 0.921× | 0.937× | — |
| Template::Parse | 1.106 | 1.040 | 1.085 | 0.937× | 0.989× | — |
| Template::Regex | 0.915 | 0.955 | 1.096 | 1.044× | 1.195× | — |

A/A warnings flag variation above 2%; no cases are dropped. Small timing differences need confirmation.
Compile gcc A/A CPU ratio: 1.013×.
Compile clang A/A CPU ratio: 1.002×.

Hardware counters: unavailable: perf is not installed on this host.

## Toolchains

- **cppgm**: cppgm 0.13.8 (host configuration: g++)
- **gcc**: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- **clang**: Ubuntu clang version 21.1.8 (6ubuntu1)

[Results](results.json) · [Provenance and header hashes](metadata.json) · [Raw compile observations](compile-observations.jsonl) · [Raw runtime observations](runtime-observations.jsonl)

[CI run and complete artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003)
