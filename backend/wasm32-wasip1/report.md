# WASI backend performance

Measured `4ce048f93c9e00461b22ef3942136948da35275e` on AMD EPYC 9V74 80-Core Processor. [CI run and raw observations](https://github.com/vishvananda/cppgm/actions/runs/49480305238)

### Portable public benchmarks on wasm32-wasip1

| Program | Runtime speedup vs Clang O3 |
| --- | ---: |
| Prolangs-C++/primes | 1.00× |
| Stanford/Bubblesort | 0.72× |
| Stanford/FloatMM | 2.15× |
| Stanford/Puzzle | 1.04× |
| Stanford/Treesort | 1.14× |

The badge gives the geometric mean of the per-program CPU speedups.
