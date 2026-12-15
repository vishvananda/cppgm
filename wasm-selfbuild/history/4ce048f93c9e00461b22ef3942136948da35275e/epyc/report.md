# WASI compiler self-build

cppgm and Clang each build `cppgm` for WASI. Both WASI compilers then rebuild `cppgm` from the same 547 sources in one pinned engine. Speedup is Clang time / cppgm time; higher is better.

| Measurement | cppgm | Clang | Speedup |
|---|---:|---:|---:|
| Build the WASI compiler, CPU | 136.8 s | 870.8 s | 6.37× |
| Build the WASI compiler, elapsed | 75.9 s | 444.2 s | 5.85× |
| Rebuild with the WASI compiler, CPU | 204.3 s | 213.8 s | 1.051× |
| Rebuild with the WASI compiler, elapsed | 110.2 s | 114.8 s | 1.045× |

The build is one observation. The rebuild is the median of 3 paired ABBA blocks.

CPU: AMD EPYC 9V45 96-Core Processor. [Raw CI observations](https://github.com/vishvananda/cppgm/actions/runs/49480305238).
