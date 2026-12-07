# Compiler build and codegen benchmarks: AMD EPYC

Measured compiler: [`ef7af0a28`](https://github.com/vishvananda/cppgm/commit/ef7af0a28bbd6cef84abb11fccc9a3394e012c9a) · [CI run](https://github.com/vishvananda/cppgm/actions/runs/47722202433) · [Raw rebuild results](selfhost.json)

Speed is reference CPU time divided by cppgm CPU time; higher is better.

CPU: AMD EPYC 9V74 80-Core Processor.

Measured compiler: ef7af0a28bbd6cef84abb11fccc9a3394e012c9a.

GCC: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0.

Clang: Ubuntu clang version 21.1.8 (6ubuntu1).

Build jobs: 4.

| Measure | vs GCC ↑ | vs Clang ↑ |
| --- | ---: | ---: |
| Building cppgm | 3.85× | 3.99× |
| Self-built compiler speed | 1.00× | 1.01× |

Building cppgm compares toolchains compiling the same sources. Self-built compiler speed compares fixed native-built and self-built cppgm binaries rebuilding identical inputs in paired ABBA/BAAB blocks. Every rebuild must produce identical objects and compiler binaries.

### Building the compiler

| Compiler doing the rebuild | CPU seconds |
| --- | ---: |
| GCC | 767.940 |
| Clang | 795.170 |
| GCC-built cppgm | 199.470 |
| Self-built cppgm | 201.030 |

These are the initial bootstrap builds. GCC and Clang are each measured once.

#### Paired self-built compiler measurements

| Block | GCC-built cppgm (s) | Self-built cppgm (s) | Self-built speed ↑ |
| ---: | ---: | ---: | ---: |
| 1 | 199.062 | 197.854 | 1.01× |
| 2 | 199.182 | 198.519 | 1.00× |

Each block averages its two observations per compiler. The badge uses the median block ratio; calibration and every observation are retained in the raw results.

GCC-built A/A CPU ratio: 1.005. A/A variation limits conclusions about small differences.

#### Paired codegen measurements vs Clang-built compiler

| Block | Clang-built cppgm (s) | Self-built cppgm (s) | Self-built speed ↑ |
| ---: | ---: | ---: | ---: |
| 1 | 199.470 | 196.485 | 1.02× |
| 2 | 201.437 | 199.345 | 1.01× |

Each block averages its two observations per compiler. The badge uses the median block ratio; calibration and every observation are retained in the raw results.

Clang-built A/A CPU ratio: 0.992. A/A variation limits conclusions about small differences.

[Public program results](report.md) have their own measured revision.
