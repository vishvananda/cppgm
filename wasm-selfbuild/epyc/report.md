# WASI compiler self-build

cppgm and Clang each build `cppgm` for WASI. Both WASI compilers then rebuild `cppgm` from the same 547 sources in one pinned engine. Speedup is Clang time / cppgm time; higher is better.

| Measurement | cppgm | Clang | Speedup |
|---|---:|---:|---:|
| Build the WASI compiler, CPU | 153.1 s | 953.9 s | 6.23× |
| Build the WASI compiler, elapsed | 84.1 s | 486.1 s | 5.78× |
| Rebuild with the WASI compiler, CPU | 206.5 s | 208.9 s | 1.026× |
| Rebuild with the WASI compiler, elapsed | 111.4 s | 112.3 s | 1.024× |

The build is one observation. The rebuild is the median of 3 paired ABBA blocks.

CPU: AMD EPYC 9V45 96-Core Processor. [Raw CI observations](https://github.com/vishvananda/cppgm/actions/runs/49129567560).
