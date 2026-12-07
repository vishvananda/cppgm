# Boost compilation and test execution

Boost 1.92.0, 17 C++11 suites (1,818 declarations). Ratios are reference / cppgm, higher is better.

Compilation counts child CPU of C++ test compilations, including expected rejections. It excludes configuration probes, library dependencies, C, linking and B2. Test execution includes process startup and the GDB integration test; it is correctness-test timing, not an application benchmark. The debugger source has identical volatile breakpoint anchors for all compilers; MPL and TypeTraits test enums use fixed underlying types for their -1 probes. Original test oracles are retained. Compile timings use one clean campaign per compiler; small differences need repeats.

| Suite | Declarations | Compile CPU cppgm | GCC | Clang | Test CPU cppgm | GCC | Clang |
|---|---:|---:|---:|---:|---:|---:|---:|
| [libs/accumulators/test](suites/libs-accumulators-test.md) | 49 | 42.368s | 3.381× | 3.597× | 2.175s | 1.163× | 0.986× |
| [libs/asio/test](suites/libs-asio-test.md) | 295 | 116.082s | 6.048× | 5.492× | 0.182s | 1.120× | 1.040× |
| [libs/container/test](suites/libs-container-test.md) | 89 | 99.740s | 5.964× | 4.291× | 1.935s | 1.039× | 1.044× |
| [libs/function/test](suites/libs-function-test.md) | 49 | 7.001s | 3.065× | 3.257× | 0.053s | 1.078× | 0.960× |
| [libs/fusion/test](suites/libs-fusion-test.md) | 221 | 52.081s | 2.811× | 3.233× | 0.263s | 1.056× | 0.969× |
| [libs/json/test](suites/libs-json-test.md) | 50 | 57.510s | 7.134× | 5.048× | 1.934s | 0.909× | 1.109× |
| [libs/mp11/test](suites/libs-mp11-test.md) | 234 | 36.185s | 5.744× | 3.641× | 0.264s | 1.050× | 1.104× |
| [libs/mpl/test](suites/libs-mpl-test.md) | 99 | 12.428s | 2.498× | 2.979× | 0.012s | 1.060× | 1.213× |
| [libs/optional/test](suites/libs-optional-test.md) | 74 | 8.053s | 3.043× | 3.155× | 0.050s | 1.061× | 1.086× |
| [libs/proto/test](suites/libs-proto-test.md) | 23 | 11.661s | 3.109× | 3.184× | 0.047s | 1.041× | 1.030× |
| [libs/qvm/test](suites/libs-qvm-test.md) | 134 | 29.032s | 3.023× | 3.498× | 0.206s | 1.000× | 1.013× |
| [libs/spirit/repository/test](suites/libs-spirit-repository-test.md) | 8 | 13.307s | 3.878× | 3.955× | 0.011s | 1.016× | 0.892× |
| [libs/type_erasure/test](suites/libs-type_erasure-test.md) | 60 | 29.282s | 5.618× | 4.643× | 0.088s | 0.989× | 0.946× |
| [libs/type_traits/test](suites/libs-type_traits-test.md) | 218 | 28.285s | 3.524× | 6.012× | 0.237s | 1.038× | 1.039× |
| [libs/uuid/test](suites/libs-uuid-test.md) | 80 | 14.010s | 3.879× | 3.532× | 0.135s | 1.057× | 1.008× |
| [libs/variant2/test](suites/libs-variant2-test.md) | 84 | 32.549s | 3.213× | 4.448× | 0.071s | 1.089× | 1.030× |
| [libs/xpressive/test](suites/libs-xpressive-test.md) | 51 | 60.007s | 5.162× | 4.328× | 0.113s | 1.119× | 0.981× |

Performance uses O3 with assertions enabled; the GDB test remains Og and is correctness-only.

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.037× | 1.041×, 1.034× | 1.003× |
| clang | 1.050× | 1.052×, 1.047× | 1.003× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

Exact commands, per-test times, native outcomes and toolchain/host identities are retained with the results.

[Shared comparison](standard/summary.md) · [Version-1 records](standard/records.json) · [CI run](https://github.com/vishvananda/cppgm/actions/runs/47722202433)
