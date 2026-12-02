# WASI compiler self-build

cppgm and Clang each build `cppgm` for WASI. Both WASI compilers then rebuild `cppgm` from the same 547 sources in one pinned engine. Speedup is Clang time / cppgm time; higher is better.

| Measurement | cppgm | Clang | Speedup |
|---|---:|---:|---:|
| Build the WASI compiler, CPU | 105.0 s | 556.4 s | 5.30× |
| Build the WASI compiler, elapsed | 59.9 s | 286.9 s | 4.79× |
| Rebuild with the WASI compiler, CPU | 164.5 s | 169.8 s | 1.031× |
| Rebuild with the WASI compiler, elapsed | 90.4 s | 93.0 s | 1.031× |

The build is one observation. The rebuild is the median of 3 paired ABBA blocks.

CPU: Intel(R) Xeon(R) 6975P-C. [Raw CI observations](https://github.com/vishvananda/cppgm/actions/runs/46805935872).
