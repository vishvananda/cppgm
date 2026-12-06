# WASI compiler self-build

cppgm and Clang each build `cppgm` for WASI. Both WASI compilers then rebuild `cppgm` from the same 547 sources in one pinned engine. Speedup is Clang time / cppgm time; higher is better.

| Measurement | cppgm | Clang | Speedup |
|---|---:|---:|---:|
| Build the WASI compiler, CPU | 190.5 s | 1160.0 s | 6.09× |
| Build the WASI compiler, elapsed | 103.1 s | 589.3 s | 5.72× |
| Rebuild with the WASI compiler, CPU | 287.5 s | 303.3 s | 1.055× |
| Rebuild with the WASI compiler, elapsed | 152.0 s | 159.9 s | 1.052× |

The build is one observation. The rebuild is the median of 3 paired ABBA blocks.

CPU: AMD EPYC 9V74 80-Core Processor. [Raw CI observations](https://github.com/vishvananda/cppgm/actions/runs/47600946173).
