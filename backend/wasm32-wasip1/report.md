# WASI backend performance

Measured `4c83c8436fad08d87e00bebb36a32d46545c559e` on AMD EPYC 7763 64-Core Processor. [CI run and raw observations](https://github.com/vishvananda/cppgm/actions/runs/49199086349)

### Portable public benchmarks on wasm32-wasip1

| Program | Runtime speedup vs Clang O3 |
| --- | ---: |
| Prolangs-C++/primes | 1.00× |
| Stanford/Bubblesort | 0.93× |
| Stanford/FloatMM | 2.32× |
| Stanford/Puzzle | 0.99× |
| Stanford/Treesort | 0.99× |

The badge gives the geometric mean of the per-program CPU speedups.
