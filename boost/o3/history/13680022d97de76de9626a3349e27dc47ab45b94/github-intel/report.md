# Boost compilation and test execution

Boost 1.92.0, 17 C++11 suites (1,818 declarations). Ratios are reference / cppgm, higher is better.

Compilation counts child CPU of C++ test compilations, including expected rejections. It excludes configuration probes, library dependencies, C, linking and B2. Test execution includes process startup and the GDB integration test; it is correctness-test timing, not an application benchmark. The debugger source has identical volatile breakpoint anchors for all compilers; MPL and TypeTraits test enums use fixed underlying types for their -1 probes. Original test oracles are retained. Compile timings use one clean campaign per compiler; small differences need repeats.

| Suite | Declarations | Compile CPU cppgm | GCC | Clang | Test CPU cppgm | GCC | Clang |
|---|---:|---:|---:|---:|---:|---:|---:|
| [libs/accumulators/test](suites/libs-accumulators-test.md) | 49 | 40.064s | 3.401× | 3.626× | 2.169s | 1.153× | 0.980× |
| [libs/asio/test](suites/libs-asio-test.md) | 295 | 108.469s | 6.195× | 5.707× | 0.155s | 1.117× | 1.039× |
| [libs/container/test](suites/libs-container-test.md) | 89 | 96.189s | 6.007× | 4.327× | 1.898s | 1.037× | 1.041× |
| [libs/function/test](suites/libs-function-test.md) | 49 | 6.413s | 3.246× | 3.492× | 0.044s | 1.133× | 1.035× |
| [libs/fusion/test](suites/libs-fusion-test.md) | 221 | 48.880s | 2.899× | 3.366× | 0.219s | 1.114× | 1.016× |
| [libs/json/test](suites/libs-json-test.md) | 50 | 55.162s | 7.228× | 4.969× | 1.942s | 0.879× | 1.123× |
| [libs/mp11/test](suites/libs-mp11-test.md) | 234 | 33.903s | 5.952× | 3.776× | 0.218s | 1.122× | 1.089× |
| [libs/mpl/test](suites/libs-mpl-test.md) | 99 | 11.504s | 2.646× | 3.089× | 0.010s | 1.147× | 1.127× |
| [libs/optional/test](suites/libs-optional-test.md) | 74 | 7.488s | 3.171× | 3.296× | 0.043s | 1.062× | 0.977× |
| [libs/proto/test](suites/libs-proto-test.md) | 23 | 11.097s | 3.158× | 3.187× | 0.042s | 1.062× | 0.958× |
| [libs/qvm/test](suites/libs-qvm-test.md) | 134 | 27.191s | 3.134× | 3.606× | 0.177s | 1.064× | 0.968× |
| [libs/spirit/repository/test](suites/libs-spirit-repository-test.md) | 8 | 12.442s | 3.967× | 4.010× | 0.009s | 1.065× | 0.940× |
| [libs/type_erasure/test](suites/libs-type_erasure-test.md) | 60 | 27.540s | 5.562× | 4.529× | 0.075s | 1.000× | 0.929× |
| [libs/type_traits/test](suites/libs-type_traits-test.md) | 218 | 26.026s | 3.690× | 6.341× | 0.192s | 1.137× | 1.025× |
| [libs/uuid/test](suites/libs-uuid-test.md) | 80 | 12.973s | 4.056× | 3.679× | 0.116s | 1.092× | 1.013× |
| [libs/variant2/test](suites/libs-variant2-test.md) | 84 | 30.429s | 3.298× | 4.514× | 0.059s | 1.122× | 0.993× |
| [libs/xpressive/test](suites/libs-xpressive-test.md) | 51 | 56.980s | 5.194× | 4.326× | 0.101s | 1.126× | 0.977× |

Performance uses O3 with assertions enabled; the GDB test remains Og and is correctness-only.

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.038× | 1.034×, 1.042× | 0.997× |
| clang | 1.050× | 1.052×, 1.048× | 0.995× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

Exact commands, per-test times, native outcomes and toolchain/host identities are retained with the results.

[Shared comparison](standard/summary.md) · [Version-1 records](standard/records.json) · [CI run](https://github.com/vishvananda/cppgm/actions/runs/49037886003)
