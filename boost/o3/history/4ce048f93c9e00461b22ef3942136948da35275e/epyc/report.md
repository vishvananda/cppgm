# Boost compilation and test execution

Boost 1.92.0, 17 C++11 suites (1,818 declarations). Ratios are reference / cppgm, higher is better.

Compilation counts child CPU of C++ test compilations, including expected rejections. It excludes configuration probes, library dependencies, C, linking and B2. Test execution includes process startup and the GDB integration test; it is correctness-test timing, not an application benchmark. The debugger source has identical volatile breakpoint anchors for all compilers; MPL and TypeTraits test enums use fixed underlying types for their -1 probes. Original test oracles are retained. Compile timings use one clean campaign per compiler; small differences need repeats.

| Suite | Declarations | Compile CPU cppgm | GCC | Clang | Test CPU cppgm | GCC | Clang |
|---|---:|---:|---:|---:|---:|---:|---:|
| [libs/accumulators/test](suites/libs-accumulators-test.md) | 49 | 49.319s | 3.288× | 3.434× | 2.306s | 1.112× | 0.999× |
| [libs/asio/test](suites/libs-asio-test.md) | 295 | 138.334s | 5.579× | 5.062× | 0.265s | 1.094× | 1.094× |
| [libs/container/test](suites/libs-container-test.md) | 89 | 100.503s | 6.480× | 4.634× | 2.010s | 0.931× | 0.881× |
| [libs/function/test](suites/libs-function-test.md) | 49 | 8.580s | 2.831× | 2.731× | 0.080s | 1.008× | 0.947× |
| [libs/fusion/test](suites/libs-fusion-test.md) | 221 | 63.424s | 2.554× | 2.705× | 0.389s | 1.005× | 0.899× |
| [libs/json/test](suites/libs-json-test.md) | 50 | 64.340s | 7.391× | 4.700× | 2.035s | 0.902× | 0.970× |
| [libs/mp11/test](suites/libs-mp11-test.md) | 234 | 43.961s | 5.206× | 2.830× | 0.398s | 1.039× | 0.924× |
| [libs/mpl/test](suites/libs-mpl-test.md) | 99 | 15.187s | 2.376× | 2.123× | 0.019s | 1.064× | 0.815× |
| [libs/optional/test](suites/libs-optional-test.md) | 74 | 9.974s | 2.913× | 2.240× | 0.077s | 1.037× | 0.789× |
| [libs/proto/test](suites/libs-proto-test.md) | 23 | 13.899s | 2.995× | 2.360× | 0.073s | 1.066× | 0.819× |
| [libs/qvm/test](suites/libs-qvm-test.md) | 134 | 35.390s | 2.778× | 2.398× | 0.282s | 1.004× | 0.743× |
| [libs/spirit/repository/test](suites/libs-spirit-repository-test.md) | 8 | 14.570s | 4.023× | 3.201× | 0.015s | 1.048× | 0.832× |
| [libs/type_erasure/test](suites/libs-type_erasure-test.md) | 60 | 34.374s | 5.845× | 3.456× | 0.141s | 0.959× | 0.769× |
| [libs/type_traits/test](suites/libs-type_traits-test.md) | 218 | 33.648s | 3.438× | 4.317× | 0.337s | 1.058× | 0.849× |
| [libs/uuid/test](suites/libs-uuid-test.md) | 80 | 16.632s | 3.552× | 2.604× | 0.556s | 1.008× | 0.951× |
| [libs/variant2/test](suites/libs-variant2-test.md) | 84 | 37.937s | 2.968× | 3.422× | 0.103s | 1.033× | 0.830× |
| [libs/xpressive/test](suites/libs-xpressive-test.md) | 51 | 68.802s | 5.099× | 3.333× | 0.163s | 1.117× | 0.800× |

Performance uses O3 with assertions enabled; the GDB test remains Og and is correctness-only.

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.036× | 1.028×, 1.043× | 0.995× |
| clang | 1.030× | 1.034×, 1.027× | 1.007× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

Exact commands, per-test times, native outcomes and toolchain/host identities are retained with the results.

[Shared comparison](standard/summary.md) · [Version-1 records](standard/records.json) · [CI run](https://github.com/vishvananda/cppgm/actions/runs/49480305238)
