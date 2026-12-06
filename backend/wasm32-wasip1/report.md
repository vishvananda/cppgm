# WASI backend performance

Measured `7168d7432d2f4b6a49eb97a5e5077f339001dbc9` on AMD EPYC 7763 64-Core Processor. [CI run and raw observations](https://github.com/vishvananda/cppgm/actions/runs/47600946173)

### Portable public benchmarks on wasm32-wasip1

| Program | Runtime speedup vs Clang O3 |
| --- | ---: |
| Prolangs-C++/primes | 1.00× |
| Stanford/Bubblesort | 0.75× |
| Stanford/FloatMM | 2.24× |
| Stanford/Puzzle | 1.02× |
| Stanford/Treesort | 0.94× |

The badge gives the geometric mean of the per-program CPU speedups.
