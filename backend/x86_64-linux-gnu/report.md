# x86-64 backend performance

Measured `7168d7432d2f4b6a49eb97a5e5077f339001dbc9` on Intel(R) Xeon(R) 6975P-C. [CI run and raw observations](https://github.com/vishvananda/cppgm/actions/runs/47600946173)

### Portable public benchmarks on x86_64-linux-gnu

| Program | Runtime speedup vs Clang O3 |
| --- | ---: |
| Prolangs-C++/primes | 1.00× |
| Stanford/Bubblesort | 0.97× |
| Stanford/FloatMM | 0.85× |
| Stanford/Puzzle | 0.99× |
| Stanford/Treesort | 1.04× |

The badge gives the geometric mean of the per-program CPU speedups.
