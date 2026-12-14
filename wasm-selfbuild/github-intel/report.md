# WASI compiler self-build

cppgm and Clang each build `cppgm` for WASI. Both WASI compilers then rebuild `cppgm` from the same 547 sources in one pinned engine. Speedup is Clang time / cppgm time; higher is better.

| Measurement | cppgm | Clang | Speedup |
|---|---:|---:|---:|
| Build the WASI compiler, CPU | 109.7 s | 563.0 s | 5.13× |
| Build the WASI compiler, elapsed | 62.0 s | 290.1 s | 4.68× |
| Rebuild with the WASI compiler, CPU | 164.8 s | 170.4 s | 1.034× |
| Rebuild with the WASI compiler, elapsed | 90.5 s | 93.3 s | 1.032× |

The build is one observation. The rebuild is the median of 3 paired ABBA blocks.

CPU: Intel(R) Xeon(R) 6975P-C. [Raw CI observations](https://github.com/vishvananda/cppgm/actions/runs/49199086349).
