# Boost compilation and test execution

Boost 1.92.0, 17 C++11 suites (1,818 declarations). Ratios are reference / cppgm, higher is better.

Compilation counts child CPU of C++ test compilations, including expected rejections. It excludes configuration probes, library dependencies, C, linking and B2. Test execution includes process startup and the GDB integration test; it is correctness-test timing, not an application benchmark. The debugger source has identical volatile breakpoint anchors for all compilers; MPL and TypeTraits test enums use fixed underlying types for their -1 probes. Original test oracles are retained. Compile timings use one clean campaign per compiler; small differences need repeats.

| Suite | Declarations | Compile CPU cppgm | GCC | Clang | Test CPU cppgm | GCC | Clang |
|---|---:|---:|---:|---:|---:|---:|---:|
| [libs/accumulators/test](suites/libs-accumulators-test.md) | 49 | 69.548s | 3.092× | 3.907× | 3.031s | 1.150× | 1.013× |
| [libs/asio/test](suites/libs-asio-test.md) | 295 | 189.639s | 5.266× | 5.935× | 0.281s | 1.043× | 1.062× |
| [libs/container/test](suites/libs-container-test.md) | 89 | 135.279s | 6.074× | 5.067× | 2.409s | 1.033× | 1.077× |
| [libs/function/test](suites/libs-function-test.md) | 49 | 11.614s | 2.870× | 3.753× | 0.078s | 1.046× | 1.052× |
| [libs/fusion/test](suites/libs-fusion-test.md) | 221 | 86.465s | 2.632× | 3.586× | 0.375s | 1.043× | 1.007× |
| [libs/json/test](suites/libs-json-test.md) | 50 | 83.878s | 6.734× | 5.717× | 3.211s | 0.838× | 1.124× |
| [libs/mp11/test](suites/libs-mp11-test.md) | 234 | 58.282s | 5.362× | 4.170× | 0.380s | 1.059× | 1.136× |
| [libs/mpl/test](suites/libs-mpl-test.md) | 99 | 21.083s | 2.389× | 3.343× | 0.017s | 1.120× | 1.207× |
| [libs/optional/test](suites/libs-optional-test.md) | 74 | 13.452s | 2.908× | 3.685× | 0.075s | 1.030× | 1.064× |
| [libs/proto/test](suites/libs-proto-test.md) | 23 | 19.270s | 2.901× | 3.528× | 0.078s | 1.012× | 1.056× |
| [libs/qvm/test](suites/libs-qvm-test.md) | 134 | 49.125s | 2.836× | 4.064× | 0.321s | 0.942× | 0.934× |
| [libs/spirit/repository/test](suites/libs-spirit-repository-test.md) | 8 | 20.175s | 3.582× | 4.234× | 0.016s | 0.996× | 0.919× |
| [libs/type_erasure/test](suites/libs-type_erasure-test.md) | 60 | 46.311s | 4.894× | 4.859× | 0.153s | 0.966× | 0.986× |
| [libs/type_traits/test](suites/libs-type_traits-test.md) | 218 | 50.201s | 3.434× | 6.969× | 0.337s | 1.065× | 1.106× |
| [libs/uuid/test](suites/libs-uuid-test.md) | 80 | 22.689s | 3.717× | 4.192× | 0.174s | 1.044× | 1.020× |
| [libs/variant2/test](suites/libs-variant2-test.md) | 84 | 52.641s | 3.040× | 5.001× | 0.104s | 1.016× | 0.997× |
| [libs/xpressive/test](suites/libs-xpressive-test.md) | 51 | 89.156s | 4.873× | 4.826× | 0.181s | 1.123× | 1.025× |

Performance uses O3 with assertions enabled; the GDB test remains Og and is correctness-only.

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.039× | 1.045×, 1.034× | 0.996× |
| clang | 1.034× | 1.036×, 1.031× | 1.000× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

Exact commands, per-test times, native outcomes and toolchain/host identities are retained with the results.

[Shared comparison](standard/summary.md) · [Version-1 records](standard/records.json) · [CI run](https://github.com/vishvananda/cppgm/actions/runs/49020109664)
