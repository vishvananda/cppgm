# x86-64 backend performance

Measured `13680022d97de76de9626a3349e27dc47ab45b94` on AMD EPYC 7763 64-Core Processor. [CI run and raw observations](https://github.com/vishvananda/cppgm/actions/runs/49037886003)

### Portable public benchmarks on x86_64-linux-gnu

| Program | Runtime speedup vs Clang O3 |
| --- | ---: |
| Prolangs-C++/primes | 1.01× |
| Stanford/Bubblesort | 0.75× |
| Stanford/FloatMM | 0.93× |
| Stanford/Puzzle | 1.13× |
| Stanford/Treesort | 1.01× |

The badge gives the geometric mean of the per-program CPU speedups.
