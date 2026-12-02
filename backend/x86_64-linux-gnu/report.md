# x86-64 backend performance

Measured `fb7c0f3c49e78888d85be07a1b7bc18f0a46dcae` on AMD EPYC 9V74 80-Core Processor. [CI run and raw observations](https://github.com/vishvananda/cppgm/actions/runs/46805935872)

### Portable public benchmarks on x86_64-linux-gnu

| Program | Runtime speedup vs Clang O3 |
| --- | ---: |
| Prolangs-C++/primes | 1.02× |
| Stanford/Bubblesort | 0.89× |
| Stanford/FloatMM | 0.91× |
| Stanford/Puzzle | 0.92× |
| Stanford/Treesort | 0.98× |

The badge gives the geometric mean of the per-program CPU speedups.
