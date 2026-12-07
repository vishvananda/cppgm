# index-cpp benchmarks

Compiler checkout: `ef7af0a28bbd6cef84abb11fccc9a3394e012c9a` · CPU: Intel(R) Xeon(R) 6975P-C

Unchanged upstream: `79e0b423094d420da37fb714f20c53fc35eeb2a3`. All 50 checksums pass with cppgm, GCC and Clang. Full runtime inputs, paired ABBA/BAAB blocks with A/A calibration. Speeds are reference time / cppgm time: higher is better. The aggregate gives all 50 workloads equal weight and is separate from the public suite.

| Measurement | vs GCC | vs Clang |
|---|---:|---:|
| Generated code | 1.095× | 1.084× |
| Compile CPU | 6.322× | 5.085× |

| Compiler | Executable bytes | .text bytes | Compile peak RSS (KiB) |
|---|---:|---:|---:|
| cppgm | 632,056 | 328,626 | 231,990 |
| gcc | 540,112 | 280,921 | 486,038 |
| clang | 513,720 | 264,561 | 319,078 |

| Workload | cppgm seconds | GCC seconds | Clang seconds | vs GCC | vs Clang | A/A warning |
|---|---:|---:|---:|---:|---:|---|
| Base64::Decode | 0.966 | 0.738 | 0.843 | 0.777× | 0.868× | clang |
| Base64::Encode | 0.907 | 1.008 | 0.792 | 1.111× | 0.870× | clang |
| Binarytrees::Arena | 1.978 | 2.079 | 2.101 | 1.056× | 1.113× | — |
| Binarytrees::Obj | 1.000 | 0.891 | 1.215 | 0.898× | 1.200× | — |
| Brainfuck::Array | 1.524 | 1.655 | 1.714 | 1.086× | 1.123× | — |
| Brainfuck::Recursion | 1.155 | 1.207 | 1.425 | 1.050× | 1.233× | — |
| CLBG::Fannkuchredux | 0.884 | 0.966 | 0.835 | 1.092× | 0.948× | — |
| CLBG::Mandelbrot | 0.950 | 0.980 | 0.974 | 1.033× | 1.019× | — |
| CLBG::Nbody | 0.662 | 0.625 | 0.637 | 0.945× | 0.961× | — |
| CLBG::Spectralnorm | 0.901 | 0.940 | 1.321 | 1.043× | 1.464× | — |
| CSV::Parse | 0.851 | 0.796 | 0.933 | 0.935× | 1.094× | — |
| Calculator::Ast | 0.857 | 0.833 | 0.842 | 0.971× | 0.965× | — |
| Calculator::Interpreter | 1.357 | 1.298 | 1.343 | 0.942× | 0.997× | — |
| Compress::ArithDecode | 0.898 | 1.015 | 1.497 | 1.130× | 1.669× | — |
| Compress::ArithEncode | 1.008 | 1.003 | 1.079 | 0.993× | 1.070× | — |
| Compress::BWTDecode | 1.308 | 1.306 | 1.305 | 0.999× | 0.999× | — |
| Compress::BWTEncode | 0.756 | 0.778 | 0.922 | 1.030× | 1.223× | — |
| Compress::HuffDecode | 0.425 | 0.726 | 0.391 | 1.721× | 0.912× | — |
| Compress::HuffEncode | 0.812 | 0.931 | 0.841 | 1.144× | 1.035× | — |
| Compress::LZWDecode | 0.567 | 0.573 | 0.547 | 1.011× | 0.966× | — |
| Compress::LZWEncode | 0.975 | 0.952 | 0.960 | 0.978× | 0.983× | — |
| Distance::Jaro | 1.161 | 1.194 | 1.211 | 1.030× | 1.043× | — |
| Distance::NGram | 1.183 | 1.190 | 1.128 | 1.007× | 0.955× | — |
| Etc::CacheSimulation | 0.815 | 0.790 | 0.804 | 0.968× | 0.985× | — |
| Etc::GameOfLife | 1.103 | 1.136 | 1.096 | 1.023× | 0.986× | — |
| Etc::LogParser | 0.400 | 1.191 | 0.450 | 2.979× | 1.097× | — |
| Etc::NeuralNet | 0.784 | 0.728 | 0.711 | 0.930× | 0.906× | — |
| Etc::Sieve | 2.417 | 3.119 | 2.405 | 1.292× | 0.998× | — |
| Etc::TextRaytracer | 0.650 | 0.637 | 0.830 | 0.979× | 1.277× | — |
| Etc::Words | 0.929 | 0.903 | 0.908 | 0.973× | 0.985× | — |
| Graph::AStar | 1.034 | 1.220 | 1.055 | 1.170× | 1.019× | — |
| Graph::BFS | 0.951 | 0.940 | 0.895 | 0.974× | 0.962× | — |
| Graph::DFS | 1.048 | 1.018 | 1.024 | 0.961× | 0.976× | — |
| Hash::CRC32 | 0.246 | 0.718 | 1.007 | 2.927× | 4.096× | — |
| Hash::SHA256 | 0.338 | 0.917 | 0.781 | 2.706× | 2.313× | — |
| Json::Generate | 0.855 | 0.859 | 0.854 | 1.008× | 0.995× | — |
| Json::ParseDom | 1.012 | 0.979 | 0.970 | 0.967× | 0.959× | — |
| Json::ParseMapping | 0.957 | 0.931 | 0.923 | 0.973× | 0.966× | — |
| Matmul::Single | 0.754 | 0.758 | 0.764 | 1.002× | 1.008× | — |
| Matmul::T16 | 1.627 | 1.627 | 1.622 | 1.001× | 0.998× | — |
| Matmul::T4 | 0.782 | 0.778 | 0.779 | 0.996× | 0.997× | — |
| Matmul::T8 | 0.837 | 0.831 | 0.830 | 0.996× | 0.994× | — |
| Maze::AStar | 1.526 | 1.470 | 1.429 | 0.875× | 1.007× | gcc, clang |
| Maze::BFS | 0.782 | 0.777 | 0.839 | 1.042× | 1.025× | gcc, clang |
| Maze::Generator | 1.412 | 1.852 | 1.773 | 1.281× | 1.219× | gcc |
| Sort::Merge | 0.726 | 1.059 | 0.851 | 1.458× | 1.167× | — |
| Sort::Quick | 1.117 | 1.151 | 1.127 | 1.030× | 1.007× | — |
| Sort::Self | 1.181 | 1.087 | 1.104 | 0.920× | 0.934× | — |
| Template::Parse | 1.226 | 1.192 | 1.131 | 0.973× | 0.867× | gcc, clang |
| Template::Regex | 0.946 | 0.990 | 1.113 | 1.042× | 1.190× | gcc, clang |

A/A warnings flag variation above 2%; no cases are dropped. Small timing differences need confirmation.
Compile gcc A/A CPU ratio: 1.012×.
Compile clang A/A CPU ratio: 0.997×.

Hardware counters: unavailable: perf is not installed on this host.

## Toolchains

- **cppgm**: cppgm 0.13.5 (host configuration: g++)
- **gcc**: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- **clang**: Ubuntu clang version 21.1.8 (6ubuntu1)

[Results](results.json) · [Provenance and header hashes](metadata.json) · [Raw compile observations](compile-observations.jsonl) · [Raw runtime observations](runtime-observations.jsonl)

[CI run and complete artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433)
