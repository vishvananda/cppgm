# WASI compiler self-build

cppgm and Clang each build `cppgm` for WASI. Both WASI compilers then rebuild `cppgm` from the same 547 sources in one pinned engine. Speedup is Clang time / cppgm time; higher is better.

| Measurement | cppgm | Clang | Speedup |
|---|---:|---:|---:|
| Build the WASI compiler, CPU | 179.5 s | 1180.9 s | 6.58× |
| Build the WASI compiler, elapsed | 97.2 s | 599.5 s | 6.17× |
| Rebuild with the WASI compiler, CPU | 285.0 s | 299.7 s | 1.049× |
| Rebuild with the WASI compiler, elapsed | 151.0 s | 157.9 s | 1.045× |

The build is one observation. The rebuild is the median of 3 paired ABBA blocks.

CPU: AMD EPYC 9V74 80-Core Processor. [Raw CI observations](https://github.com/vishvananda/cppgm/actions/runs/49005890949).
