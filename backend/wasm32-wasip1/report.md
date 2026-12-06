# WASI backend performance

Measured `2d7b89bec94f61ced324df667c57921bbc69ca57` on AMD EPYC 9V45 96-Core Processor. [CI run and raw observations](https://github.com/vishvananda/cppgm/actions/runs/47613967975)

### Portable public benchmarks on wasm32-wasip1

| Program | Runtime speedup vs Clang O3 |
| --- | ---: |
| Prolangs-C++/primes | 0.98× |
| Stanford/Bubblesort | 0.86× |
| Stanford/FloatMM | 1.97× |
| Stanford/Puzzle | 0.97× |
| Stanford/Treesort | 0.97× |

The badge gives the geometric mean of the per-program CPU speedups.
