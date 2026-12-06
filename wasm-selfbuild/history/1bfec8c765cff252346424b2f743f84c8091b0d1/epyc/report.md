# WASI compiler self-build

cppgm and Clang each build `cppgm` for WASI. Both WASI compilers then rebuild `cppgm` from the same 547 sources in one pinned engine. Speedup is Clang time / cppgm time; higher is better.

| Measurement | cppgm | Clang | Speedup |
|---|---:|---:|---:|
| Build the WASI compiler, CPU | 181.3 s | 1156.2 s | 6.38× |
| Build the WASI compiler, elapsed | 98.5 s | 587.5 s | 5.96× |
| Rebuild with the WASI compiler, CPU | 289.5 s | 301.4 s | 1.039× |
| Rebuild with the WASI compiler, elapsed | 152.9 s | 158.9 s | 1.036× |

The build is one observation. The rebuild is the median of 3 paired ABBA blocks.

CPU: AMD EPYC 9V74 80-Core Processor. [Raw CI observations](https://github.com/vishvananda/cppgm/actions/runs/47684285433).
