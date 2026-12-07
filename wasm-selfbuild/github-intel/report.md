# WASI compiler self-build

cppgm and Clang each build `cppgm` for WASI. Both WASI compilers then rebuild `cppgm` from the same 547 sources in one pinned engine. Speedup is Clang time / cppgm time; higher is better.

| Measurement | cppgm | Clang | Speedup |
|---|---:|---:|---:|
| Build the WASI compiler, CPU | 107.2 s | 554.7 s | 5.18× |
| Build the WASI compiler, elapsed | 61.1 s | 285.8 s | 4.68× |
| Rebuild with the WASI compiler, CPU | 167.6 s | 172.1 s | 1.025× |
| Rebuild with the WASI compiler, elapsed | 92.0 s | 94.4 s | 1.024× |

The build is one observation. The rebuild is the median of 3 paired ABBA blocks.

CPU: Intel(R) Xeon(R) 6975P-C. [Raw CI observations](https://github.com/vishvananda/cppgm/actions/runs/47722202433).
