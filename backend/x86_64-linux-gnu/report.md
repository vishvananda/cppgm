# x86-64 backend performance

Measured `245df713a29076ad7ba397ffae6caf81dfccc1e5` on Intel(R) Xeon(R) 6973P-C. [CI run and raw observations](https://github.com/vishvananda/cppgm/actions/runs/49129567560)

### Portable public benchmarks on x86_64-linux-gnu

| Program | Runtime speedup vs Clang O3 |
| --- | ---: |
| Prolangs-C++/primes | 1.00× |
| Stanford/Bubblesort | 0.98× |
| Stanford/FloatMM | 0.78× |
| Stanford/Puzzle | 0.99× |
| Stanford/Treesort | 1.05× |

The badge gives the geometric mean of the per-program CPU speedups.
