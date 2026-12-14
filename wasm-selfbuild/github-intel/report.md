# WASI compiler self-build

cppgm and Clang each build `cppgm` for WASI. Both WASI compilers then rebuild `cppgm` from the same 547 sources in one pinned engine. Speedup is Clang time / cppgm time; higher is better.

| Measurement | cppgm | Clang | Speedup |
|---|---:|---:|---:|
| Build the WASI compiler, CPU | 107.5 s | 578.9 s | 5.38× |
| Build the WASI compiler, elapsed | 61.2 s | 297.8 s | 4.86× |
| Rebuild with the WASI compiler, CPU | 166.0 s | 170.7 s | 1.025× |
| Rebuild with the WASI compiler, elapsed | 91.1 s | 93.4 s | 1.023× |

The build is one observation. The rebuild is the median of 3 paired ABBA blocks.

CPU: Intel(R) Xeon(R) 6975P-C. [Raw CI observations](https://github.com/vishvananda/cppgm/actions/runs/49226094049).
