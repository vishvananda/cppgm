# WASI compiler self-build

cppgm and Clang each build `cppgm` for WASI. Both WASI compilers then rebuild `cppgm` from the same 547 sources in one pinned engine. Speedup is Clang time / cppgm time; higher is better.

| Measurement | cppgm | Clang | Speedup |
|---|---:|---:|---:|
| Build the WASI compiler, CPU | 179.9 s | 1137.8 s | 6.33× |
| Build the WASI compiler, elapsed | 97.9 s | 578.0 s | 5.91× |
| Rebuild with the WASI compiler, CPU | 283.1 s | 294.8 s | 1.041× |
| Rebuild with the WASI compiler, elapsed | 149.9 s | 155.6 s | 1.039× |

The build is one observation. The rebuild is the median of 3 paired ABBA blocks.

CPU: AMD EPYC 9V74 80-Core Processor. [Raw CI observations](https://github.com/vishvananda/cppgm/actions/runs/47459030361).
