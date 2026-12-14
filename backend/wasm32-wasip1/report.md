# WASI backend performance

Measured `583c3b54b95852ea6de8812b1a04b965568d1548` on Intel(R) Xeon(R) 6975P-C. [CI run and raw observations](https://github.com/vishvananda/cppgm/actions/runs/49226094049)

### Portable public benchmarks on wasm32-wasip1

| Program | Runtime speedup vs Clang O3 |
| --- | ---: |
| Prolangs-C++/primes | 1.00× |
| Stanford/Bubblesort | 0.79× |
| Stanford/FloatMM | 1.75× |
| Stanford/Puzzle | 0.87× |
| Stanford/Treesort | 1.09× |

The badge gives the geometric mean of the per-program CPU speedups.
