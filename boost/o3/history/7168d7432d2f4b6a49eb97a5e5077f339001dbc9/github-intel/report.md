# Boost compilation and test execution

Boost 1.92.0, 17 C++11 suites (1,818 declarations). Ratios are reference / cppgm, higher is better.

Compilation counts child CPU of C++ test compilations, including expected rejections. It excludes configuration probes, library dependencies, C, linking and B2. Test execution includes process startup and the GDB integration test; it is correctness-test timing, not an application benchmark. The debugger source has identical volatile breakpoint anchors for all compilers; MPL and TypeTraits test enums use fixed underlying types for their -1 probes. Original test oracles are retained. Compile timings use one clean campaign per compiler; small differences need repeats.

| Suite | Declarations | Compile CPU cppgm | GCC | Clang | Test CPU cppgm | GCC | Clang |
|---|---:|---:|---:|---:|---:|---:|---:|
| [libs/accumulators/test](suites/libs-accumulators-test.md) | 49 | 40.810s | 3.395× | 3.608× | 2.159s | 1.170× | 0.999× |
| [libs/asio/test](suites/libs-asio-test.md) | 295 | 112.354s | 6.053× | 5.533× | 0.172s | 1.081× | 0.989× |
| [libs/container/test](suites/libs-container-test.md) | 89 | 98.284s | 5.865× | 4.228× | 1.914s | 1.029× | 1.039× |
| [libs/function/test](suites/libs-function-test.md) | 49 | 6.796s | 3.102× | 3.313× | 0.049s | 1.055× | 0.990× |
| [libs/fusion/test](suites/libs-fusion-test.md) | 221 | 51.025s | 2.814× | 3.241× | 0.248s | 1.042× | 0.958× |
| [libs/json/test](suites/libs-json-test.md) | 50 | 56.467s | 7.134× | 4.953× | 1.927s | 0.884× | 1.140× |
| [libs/mp11/test](suites/libs-mp11-test.md) | 234 | 35.109s | 5.793× | 3.671× | 0.240s | 1.080× | 1.047× |
| [libs/mpl/test](suites/libs-mpl-test.md) | 99 | 11.860s | 2.591× | 3.019× | 0.011s | 1.132× | 1.113× |
| [libs/optional/test](suites/libs-optional-test.md) | 74 | 7.625s | 3.165× | 3.263× | 0.047s | 1.063× | 0.993× |
| [libs/proto/test](suites/libs-proto-test.md) | 23 | 11.304s | 3.136× | 3.173× | 0.045s | 1.040× | 0.946× |
| [libs/qvm/test](suites/libs-qvm-test.md) | 134 | 28.046s | 3.056× | 3.517× | 0.190s | 1.010× | 0.962× |
| [libs/spirit/repository/test](suites/libs-spirit-repository-test.md) | 8 | 12.713s | 3.898× | 3.893× | 0.010s | 0.998× | 0.906× |
| [libs/type_erasure/test](suites/libs-type_erasure-test.md) | 60 | 28.125s | 5.491× | 4.530× | 0.081s | 0.959× | 0.896× |
| [libs/type_traits/test](suites/libs-type_traits-test.md) | 218 | 27.346s | 3.542× | 6.105× | 0.216s | 1.069× | 0.973× |
| [libs/uuid/test](suites/libs-uuid-test.md) | 80 | 13.536s | 3.920× | 3.547× | 0.129s | 1.036× | 0.941× |
| [libs/variant2/test](suites/libs-variant2-test.md) | 84 | 31.289s | 3.248× | 4.447× | 0.064s | 1.071× | 0.956× |
| [libs/xpressive/test](suites/libs-xpressive-test.md) | 51 | 58.062s | 5.143× | 4.266× | 0.107s | 1.088× | 0.942× |

Performance uses O3 with assertions enabled; the GDB test remains Og and is correctness-only.

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.038× | 1.039×, 1.037× | 0.998× |
| clang | 1.051× | 1.053×, 1.050× | 1.003× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

Exact commands, per-test times, native outcomes and toolchain/host identities are retained with the results.

[Shared comparison](standard/summary.md) · [Version-1 records](standard/records.json) · [CI run](https://github.com/vishvananda/cppgm/actions/runs/47600946173)
