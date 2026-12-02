# WASI backend performance

Measured `fb7c0f3c49e78888d85be07a1b7bc18f0a46dcae` on Intel(R) Xeon(R) 6975P-C. [CI run and raw observations](https://github.com/vishvananda/cppgm/actions/runs/46805935872)

### Portable public benchmarks on wasm32-wasip1

| Program | Runtime speedup vs Clang O3 |
| --- | ---: |
| Prolangs-C++/primes | 1.00× |
| Stanford/Bubblesort | 0.89× |
| Stanford/FloatMM | 1.71× |
| Stanford/Puzzle | 0.87× |
| Stanford/Treesort | 1.09× |

The badge gives the geometric mean of the per-program CPU speedups.
