# x86-64 backend performance

Measured `583c3b54b95852ea6de8812b1a04b965568d1548` on AMD EPYC 9V74 80-Core Processor. [CI run and raw observations](https://github.com/vishvananda/cppgm/actions/runs/49226094049)

### Portable public benchmarks on x86_64-linux-gnu

| Program | Runtime speedup vs Clang O3 |
| --- | ---: |
| Prolangs-C++/primes | 1.03× |
| Stanford/Bubblesort | 0.88× |
| Stanford/FloatMM | 0.88× |
| Stanford/Puzzle | 0.90× |
| Stanford/Treesort | 0.96× |

The badge gives the geometric mean of the per-program CPU speedups.
