# Boost compilation and test execution

Boost 1.92.0, 17 C++11 suites (1,818 declarations). Ratios are reference / cppgm, higher is better.

Compilation counts child CPU of C++ test compilations, including expected rejections. It excludes configuration probes, library dependencies, C, linking and B2. Test execution includes process startup and the GDB integration test; it is correctness-test timing, not an application benchmark. The debugger source has identical volatile breakpoint anchors for all compilers; MPL and TypeTraits test enums use fixed underlying types for their -1 probes. Original test oracles are retained. Compile timings use one clean campaign per compiler; small differences need repeats.

| Suite | Declarations | Compile CPU cppgm | GCC | Clang | Test CPU cppgm | GCC | Clang |
|---|---:|---:|---:|---:|---:|---:|---:|
| [libs/accumulators/test](suites/libs-accumulators-test.md) | 49 | 69.249s | 3.092× | 4.006× | 3.021s | 1.153× | 1.013× |
| [libs/asio/test](suites/libs-asio-test.md) | 295 | 189.357s | 5.217× | 5.984× | 0.275s | 1.055× | 1.084× |
| [libs/container/test](suites/libs-container-test.md) | 89 | 134.216s | 6.093× | 5.133× | 2.414s | 1.016× | 1.067× |
| [libs/function/test](suites/libs-function-test.md) | 49 | 11.669s | 2.862× | 3.809× | 0.077s | 1.061× | 1.094× |
| [libs/fusion/test](suites/libs-fusion-test.md) | 221 | 87.412s | 2.604× | 3.631× | 0.377s | 1.049× | 1.035× |
| [libs/json/test](suites/libs-json-test.md) | 50 | 83.693s | 6.701× | 5.704× | 3.275s | 0.893× | 1.137× |
| [libs/mp11/test](suites/libs-mp11-test.md) | 234 | 58.702s | 5.248× | 4.165× | 0.376s | 1.056× | 1.163× |
| [libs/mpl/test](suites/libs-mpl-test.md) | 99 | 21.236s | 2.356× | 3.385× | 0.018s | 1.025× | 1.089× |
| [libs/optional/test](suites/libs-optional-test.md) | 74 | 13.528s | 2.875× | 3.688× | 0.074s | 1.026× | 1.096× |
| [libs/proto/test](suites/libs-proto-test.md) | 23 | 19.247s | 2.900× | 3.565× | 0.077s | 1.035× | 1.050× |
| [libs/qvm/test](suites/libs-qvm-test.md) | 134 | 49.382s | 2.839× | 4.122× | 0.315s | 0.965× | 0.957× |
| [libs/spirit/repository/test](suites/libs-spirit-repository-test.md) | 8 | 19.866s | 3.682× | 4.400× | 0.015s | 0.995× | 0.991× |
| [libs/type_erasure/test](suites/libs-type_erasure-test.md) | 60 | 45.757s | 4.986× | 4.919× | 0.155s | 0.957× | 1.004× |
| [libs/type_traits/test](suites/libs-type_traits-test.md) | 218 | 50.705s | 3.354× | 6.970× | 0.338s | 1.048× | 1.106× |
| [libs/uuid/test](suites/libs-uuid-test.md) | 80 | 23.239s | 3.601× | 4.146× | 0.180s | 1.000× | 1.023× |
| [libs/variant2/test](suites/libs-variant2-test.md) | 84 | 53.006s | 3.023× | 5.043× | 0.105s | 1.027× | 1.040× |
| [libs/xpressive/test](suites/libs-xpressive-test.md) | 51 | 90.570s | 4.822× | 4.786× | 0.182s | 1.133× | 1.038× |

Performance uses O3 with assertions enabled; the GDB test remains Og and is correctness-only.

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.041× | 1.046×, 1.036× | 1.001× |
| clang | 1.023× | 1.019×, 1.027× | 1.004× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1359 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

Exact commands, per-test times, native outcomes and toolchain/host identities are retained with the results.

[Shared comparison](standard/summary.md) · [Version-1 records](standard/records.json) · [CI run](https://github.com/vishvananda/cppgm/actions/runs/49199086349)
