# Boost compilation and test execution

Boost 1.92.0, 17 C++11 suites (1,818 declarations). Ratios are reference / cppgm, higher is better.

Compilation counts child CPU of C++ test compilations, including expected rejections. It excludes configuration probes, library dependencies, C, linking and B2. Test execution includes process startup and the GDB integration test; it is correctness-test timing, not an application benchmark. The debugger source has identical volatile breakpoint anchors for all compilers; MPL and TypeTraits test enums use fixed underlying types for their -1 probes. Original test oracles are retained. Compile timings use one clean campaign per compiler; small differences need repeats.

| Suite | Declarations | Compile CPU cppgm | GCC | Clang | Test CPU cppgm | GCC | Clang |
|---|---:|---:|---:|---:|---:|---:|---:|
| [libs/accumulators/test](suites/libs-accumulators-test.md) | 49 | 41.978s | 3.322× | 3.722× | 2.182s | 1.160× | 0.977× |
| [libs/asio/test](suites/libs-asio-test.md) | 295 | 116.099s | 5.946× | 5.514× | 0.179s | 1.031× | 1.038× |
| [libs/container/test](suites/libs-container-test.md) | 89 | 98.319s | 5.968× | 4.332× | 1.956s | 1.027× | 1.025× |
| [libs/function/test](suites/libs-function-test.md) | 49 | 6.730s | 3.199× | 3.375× | 0.048s | 1.139× | 0.999× |
| [libs/fusion/test](suites/libs-fusion-test.md) | 221 | 50.454s | 2.913× | 3.291× | 0.232s | 1.149× | 0.984× |
| [libs/json/test](suites/libs-json-test.md) | 50 | 57.176s | 7.294× | 4.997× | 1.940s | 0.928× | 1.128× |
| [libs/mp11/test](suites/libs-mp11-test.md) | 234 | 35.788s | 5.903× | 3.679× | 0.243s | 1.181× | 1.091× |
| [libs/mpl/test](suites/libs-mpl-test.md) | 99 | 12.397s | 2.563× | 3.035× | 0.012s | 1.088× | 1.219× |
| [libs/optional/test](suites/libs-optional-test.md) | 74 | 8.148s | 3.073× | 3.187× | 0.049s | 1.081× | 1.113× |
| [libs/proto/test](suites/libs-proto-test.md) | 23 | 11.851s | 3.120× | 3.158× | 0.048s | 1.054× | 0.978× |
| [libs/qvm/test](suites/libs-qvm-test.md) | 134 | 28.970s | 3.095× | 3.533× | 0.196s | 1.082× | 1.018× |
| [libs/spirit/repository/test](suites/libs-spirit-repository-test.md) | 8 | 13.134s | 3.953× | 4.016× | 0.010s | 1.076× | 1.002× |
| [libs/type_erasure/test](suites/libs-type_erasure-test.md) | 60 | 29.016s | 5.720× | 4.436× | 0.084s | 1.009× | 0.868× |
| [libs/type_traits/test](suites/libs-type_traits-test.md) | 218 | 28.467s | 3.532× | 5.969× | 0.230s | 1.059× | 0.976× |
| [libs/uuid/test](suites/libs-uuid-test.md) | 80 | 14.052s | 3.926× | 3.484× | 0.136s | 1.035× | 0.942× |
| [libs/variant2/test](suites/libs-variant2-test.md) | 84 | 32.816s | 3.218× | 4.287× | 0.070s | 1.053× | 0.862× |
| [libs/xpressive/test](suites/libs-xpressive-test.md) | 51 | 60.087s | 5.258× | 4.180× | 0.111s | 1.157× | 0.902× |

Performance uses O3 with assertions enabled; the GDB test remains Og and is correctness-only.

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.038× | 1.035×, 1.040× | 1.000× |
| clang | 1.053× | 1.052×, 1.053× | 1.000× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

Exact commands, per-test times, native outcomes and toolchain/host identities are retained with the results.

[Shared comparison](standard/summary.md) · [Version-1 records](standard/records.json) · [CI run](https://github.com/vishvananda/cppgm/actions/runs/49129567560)
