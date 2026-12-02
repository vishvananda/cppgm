# Compiler build and codegen benchmarks: Intel (GitHub)

Measured compiler: [`fb7c0f3c4`](https://github.com/vishvananda/cppgm/commit/fb7c0f3c49e78888d85be07a1b7bc18f0a46dcae) · [CI run](https://github.com/vishvananda/cppgm/actions/runs/46805935872) · [Raw rebuild results](selfhost.json)

Speed is reference CPU time divided by cppgm CPU time; higher is better.

CPU: Intel(R) Xeon(R) 6975P-C.

Measured compiler: fb7c0f3c49e78888d85be07a1b7bc18f0a46dcae.

GCC: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0.

Clang: Ubuntu clang version 21.1.8 (6ubuntu1).

Build jobs: 4.

| Measure | vs GCC ↑ | vs Clang ↑ |
| --- | ---: | ---: |
| Building cppgm | 4.23× | 3.85× |
| Self-built compiler speed | 0.99× | 1.01× |

Building cppgm compares toolchains compiling the same sources. Self-built compiler speed compares fixed native-built and self-built cppgm binaries rebuilding identical inputs in paired ABBA/BAAB blocks. Every rebuild must produce identical objects and compiler binaries.

### Building the compiler

| Compiler doing the rebuild | CPU seconds |
| --- | ---: |
| GCC | 681.110 |
| Clang | 619.900 |
| GCC-built cppgm | 160.830 |
| Self-built cppgm | 163.520 |

These are the initial bootstrap builds. GCC and Clang are each measured once.

#### Paired self-built compiler measurements

| Block | GCC-built cppgm (s) | Self-built cppgm (s) | Self-built speed ↑ |
| ---: | ---: | ---: | ---: |
| 1 | 161.252 | 162.031 | 1.00× |
| 2 | 159.658 | 161.711 | 0.99× |

Each block averages its two observations per compiler. The badge uses the median block ratio; calibration and every observation are retained in the raw results.

GCC-built A/A CPU ratio: 1.008. A/A variation limits conclusions about small differences.

#### Paired codegen measurements vs Clang-built compiler

| Block | Clang-built cppgm (s) | Self-built cppgm (s) | Self-built speed ↑ |
| ---: | ---: | ---: | ---: |
| 1 | 163.844 | 163.058 | 1.00× |
| 2 | 162.921 | 161.610 | 1.01× |

Each block averages its two observations per compiler. The badge uses the median block ratio; calibration and every observation are retained in the raw results.

Clang-built A/A CPU ratio: 0.986. A/A variation limits conclusions about small differences.

[Public program results](report.md) have their own measured revision.
