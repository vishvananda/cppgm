# WASI backend performance

Measured `c72c4052d513f47a4e45dd34afdf11e177b19612` on AMD EPYC 9V74 80-Core Processor. [CI run and raw observations](https://github.com/vishvananda/cppgm/actions/runs/49020109664)

### Portable public benchmarks on wasm32-wasip1

| Program | Runtime speedup vs Clang O3 |
| --- | ---: |
| Prolangs-C++/primes | 1.00× |
| Stanford/Bubblesort | 0.87× |
| Stanford/FloatMM | 2.06× |
| Stanford/Puzzle | 1.07× |
| Stanford/Treesort | 1.08× |

The badge gives the geometric mean of the per-program CPU speedups.
