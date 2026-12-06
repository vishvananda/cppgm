# Boost compilation and test execution

Boost 1.92.0, 17 C++11 suites (1,818 declarations). Ratios are reference / cppgm, higher is better.

Compilation counts child CPU of C++ test compilations, including expected rejections. It excludes configuration probes, library dependencies, C, linking and B2. Test execution includes process startup and the GDB integration test; it is correctness-test timing, not an application benchmark. The debugger source has identical volatile breakpoint anchors for all compilers; MPL and TypeTraits test enums use fixed underlying types for their -1 probes. Original test oracles are retained. Compile timings use one clean campaign per compiler; small differences need repeats.

| Suite | Declarations | Compile CPU cppgm | GCC | Clang | Test CPU cppgm | GCC | Clang |
|---|---:|---:|---:|---:|---:|---:|---:|
| [libs/accumulators/test](suites/libs-accumulators-test.md) | 49 | 40.038s | 3.389× | 3.252× | 1.925s | 1.193× | 1.020× |
| [libs/asio/test](suites/libs-asio-test.md) | 295 | 112.021s | 5.952× | 4.820× | 0.235s | 1.137× | 0.968× |
| [libs/container/test](suites/libs-container-test.md) | 89 | 88.649s | 5.869× | 4.160× | 1.548s | 1.015× | 0.976× |
| [libs/function/test](suites/libs-function-test.md) | 49 | 7.223s | 2.630× | 2.774× | 0.069s | 0.986× | 0.922× |
| [libs/fusion/test](suites/libs-fusion-test.md) | 221 | 51.499s | 2.513× | 2.851× | 0.334s | 1.026× | 0.951× |
| [libs/json/test](suites/libs-json-test.md) | 50 | 51.930s | 7.082× | 4.723× | 1.678s | 0.886× | 1.095× |
| [libs/mp11/test](suites/libs-mp11-test.md) | 234 | 35.097s | 5.129× | 3.171× | 0.338s | 1.004× | 0.984× |
| [libs/mpl/test](suites/libs-mpl-test.md) | 99 | 12.709s | 2.230× | 2.478× | 0.016s | 1.019× | 1.119× |
| [libs/optional/test](suites/libs-optional-test.md) | 74 | 8.089s | 2.712× | 2.653× | 0.068s | 0.928× | 0.873× |
| [libs/proto/test](suites/libs-proto-test.md) | 23 | 11.474s | 2.764× | 2.690× | 0.063s | 0.983× | 0.941× |
| [libs/qvm/test](suites/libs-qvm-test.md) | 134 | 30.153s | 2.608× | 2.812× | 0.254s | 0.953× | 0.862× |
| [libs/spirit/repository/test](suites/libs-spirit-repository-test.md) | 8 | 12.248s | 3.750× | 3.584× | 0.014s | 0.999× | 0.892× |
| [libs/type_erasure/test](suites/libs-type_erasure-test.md) | 60 | 27.782s | 5.364× | 4.169× | 0.116s | 1.036× | 0.951× |
| [libs/type_traits/test](suites/libs-type_traits-test.md) | 218 | 27.351s | 3.390× | 5.809× | 0.291s | 1.076× | 1.199× |
| [libs/uuid/test](suites/libs-uuid-test.md) | 80 | 13.209s | 3.671× | 3.523× | 0.529s | 1.018× | 1.041× |
| [libs/variant2/test](suites/libs-variant2-test.md) | 84 | 31.399s | 2.999× | 4.224× | 0.085s | 1.119× | 1.092× |
| [libs/xpressive/test](suites/libs-xpressive-test.md) | 51 | 57.483s | 4.710× | 4.461× | 0.140s | 1.071× | 1.062× |

Performance uses O3 with assertions enabled; the GDB test remains Og and is correctness-only.

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.010× | 1.005×, 1.016× | 0.979× |
| clang | 1.007× | 1.010×, 1.004× | 1.020× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

Exact commands, per-test times, native outcomes and toolchain/host identities are retained with the results.

[Shared comparison](standard/summary.md) · [Version-1 records](standard/records.json) · [CI run](https://github.com/vishvananda/cppgm/actions/runs/47684285433)
