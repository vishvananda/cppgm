# WASI compiler self-build

cppgm and Clang each build `cppgm` for WASI. Both WASI compilers then rebuild `cppgm` from the same 547 sources in one pinned engine. Speedup is Clang time / cppgm time; higher is better.

| Measurement | cppgm | Clang | Speedup |
|---|---:|---:|---:|
| Build the WASI compiler, CPU | 243.4 s | 1692.3 s | 6.95× |
| Build the WASI compiler, elapsed | 129.7 s | 856.7 s | 6.61× |
| Rebuild with the WASI compiler, CPU | 420.1 s | 440.4 s | 1.047× |
| Rebuild with the WASI compiler, elapsed | 218.7 s | 228.7 s | 1.045× |

The build is one observation. The rebuild is the median of 3 paired ABBA blocks.

CPU: AMD EPYC 7763 64-Core Processor. [Raw CI observations](https://github.com/vishvananda/cppgm/actions/runs/49020109664).
