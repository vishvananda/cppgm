# WASI backend performance

Measured `245df713a29076ad7ba397ffae6caf81dfccc1e5` on AMD EPYC 9V45 96-Core Processor. [CI run and raw observations](https://github.com/vishvananda/cppgm/actions/runs/49129567560)

### Portable public benchmarks on wasm32-wasip1

| Program | Runtime speedup vs Clang O3 |
| --- | ---: |
| Prolangs-C++/primes | 1.01× |
| Stanford/Bubblesort | 0.78× |
| Stanford/FloatMM | 1.94× |
| Stanford/Puzzle | 1.08× |
| Stanford/Treesort | 0.97× |

The badge gives the geometric mean of the per-program CPU speedups.
