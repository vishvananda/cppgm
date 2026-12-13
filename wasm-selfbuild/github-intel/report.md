# WASI compiler self-build

cppgm and Clang each build `cppgm` for WASI. Both WASI compilers then rebuild `cppgm` from the same 547 sources in one pinned engine. Speedup is Clang time / cppgm time; higher is better.

| Measurement | cppgm | Clang | Speedup |
|---|---:|---:|---:|
| Build the WASI compiler, CPU | 231.6 s | 1422.8 s | 6.14× |
| Build the WASI compiler, elapsed | 123.5 s | 721.4 s | 5.84× |
| Rebuild with the WASI compiler, CPU | 358.2 s | 371.9 s | 1.040× |
| Rebuild with the WASI compiler, elapsed | 187.6 s | 194.7 s | 1.039× |

The build is one observation. The rebuild is the median of 3 paired ABBA blocks.

CPU: Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz. [Raw CI observations](https://github.com/vishvananda/cppgm/actions/runs/49037886003).
