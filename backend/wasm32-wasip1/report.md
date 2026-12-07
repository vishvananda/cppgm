# WASI backend performance

Measured `ef7af0a28bbd6cef84abb11fccc9a3394e012c9a` on Intel(R) Xeon(R) 6975P-C. [CI run and raw observations](https://github.com/vishvananda/cppgm/actions/runs/47722202433)

### Portable public benchmarks on wasm32-wasip1

| Program | Runtime speedup vs Clang O3 |
| --- | ---: |
| Prolangs-C++/primes | 1.00× |
| Stanford/Bubblesort | 0.79× |
| Stanford/FloatMM | 1.65× |
| Stanford/Puzzle | 0.88× |
| Stanford/Treesort | 1.04× |

The badge gives the geometric mean of the per-program CPU speedups.
