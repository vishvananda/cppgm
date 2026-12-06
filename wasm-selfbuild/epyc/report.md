# WASI compiler self-build

cppgm and Clang each build `cppgm` for WASI. Both WASI compilers then rebuild `cppgm` from the same 547 sources in one pinned engine. Speedup is Clang time / cppgm time; higher is better.

| Measurement | cppgm | Clang | Speedup |
|---|---:|---:|---:|
| Build the WASI compiler, CPU | 250.4 s | 1746.4 s | 6.98× |
| Build the WASI compiler, elapsed | 132.9 s | 883.6 s | 6.65× |
| Rebuild with the WASI compiler, CPU | 429.9 s | 452.6 s | 1.049× |
| Rebuild with the WASI compiler, elapsed | 223.4 s | 235.0 s | 1.048× |

The build is one observation. The rebuild is the median of 3 paired ABBA blocks.

CPU: AMD EPYC 7763 64-Core Processor. [Raw CI observations](https://github.com/vishvananda/cppgm/actions/runs/47613967975).
