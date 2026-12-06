# Boost compilation and test execution

Boost 1.92.0, 17 C++11 suites (1,818 declarations). Ratios are reference / cppgm, higher is better.

Compilation counts child CPU of C++ test compilations, including expected rejections. It excludes configuration probes, library dependencies, C, linking and B2. Test execution includes process startup and the GDB integration test; it is correctness-test timing, not an application benchmark. The debugger source has identical volatile breakpoint anchors for all compilers; MPL and TypeTraits test enums use fixed underlying types for their -1 probes. Original test oracles are retained. Compile timings use one clean campaign per compiler; small differences need repeats.

| Suite | Declarations | Compile CPU cppgm | GCC | Clang | Test CPU cppgm | GCC | Clang |
|---|---:|---:|---:|---:|---:|---:|---:|
| [libs/accumulators/test](suites/libs-accumulators-test.md) | 49 | 41.585s | 3.464× | 3.708× | 2.187s | 1.163× | 0.989× |
| [libs/asio/test](suites/libs-asio-test.md) | 295 | 114.516s | 6.160× | 5.788× | 0.177s | 1.183× | 1.192× |
| [libs/container/test](suites/libs-container-test.md) | 89 | 98.761s | 5.971× | 4.489× | 2.022s | 0.996× | 1.005× |
| [libs/function/test](suites/libs-function-test.md) | 49 | 6.947s | 3.090× | 3.369× | 0.052s | 1.088× | 1.099× |
| [libs/fusion/test](suites/libs-fusion-test.md) | 221 | 51.422s | 2.840× | 3.318× | 0.254s | 1.103× | 1.074× |
| [libs/json/test](suites/libs-json-test.md) | 50 | 56.763s | 7.445× | 5.166× | 1.960s | 0.918× | 1.051× |
| [libs/mp11/test](suites/libs-mp11-test.md) | 234 | 35.405s | 5.785× | 3.746× | 0.256s | 1.048× | 1.174× |
| [libs/mpl/test](suites/libs-mpl-test.md) | 99 | 12.215s | 2.535× | 2.989× | 0.012s | 1.036× | 1.124× |
| [libs/optional/test](suites/libs-optional-test.md) | 74 | 8.023s | 3.051× | 3.144× | 0.051s | 1.028× | 1.040× |
| [libs/proto/test](suites/libs-proto-test.md) | 23 | 11.512s | 3.146× | 3.167× | 0.047s | 1.058× | 0.954× |
| [libs/qvm/test](suites/libs-qvm-test.md) | 134 | 28.715s | 3.029× | 3.497× | 0.202s | 0.982× | 0.972× |
| [libs/spirit/repository/test](suites/libs-spirit-repository-test.md) | 8 | 13.194s | 3.789× | 3.980× | 0.011s | 0.884× | 0.875× |
| [libs/type_erasure/test](suites/libs-type_erasure-test.md) | 60 | 29.196s | 5.666× | 4.549× | 0.088s | 0.944× | 0.871× |
| [libs/type_traits/test](suites/libs-type_traits-test.md) | 218 | 28.439s | 3.595× | 5.971× | 0.242s | 1.104× | 0.996× |
| [libs/uuid/test](suites/libs-uuid-test.md) | 80 | 13.896s | 3.946× | 3.556× | 0.137s | 1.066× | 0.977× |
| [libs/variant2/test](suites/libs-variant2-test.md) | 84 | 32.235s | 3.305× | 4.463× | 0.073s | 1.072× | 0.961× |
| [libs/xpressive/test](suites/libs-xpressive-test.md) | 51 | 60.158s | 5.193× | 4.284× | 0.115s | 1.125× | 0.974× |

Performance uses O3 with assertions enabled; the GDB test remains Og and is correctness-only.

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.039× | 1.037×, 1.040× | 0.998× |
| clang | 1.045× | 1.047×, 1.044× | 1.000× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

Exact commands, per-test times, native outcomes and toolchain/host identities are retained with the results.

[Shared comparison](standard/summary.md) · [Version-1 records](standard/records.json) · [CI run](https://github.com/vishvananda/cppgm/actions/runs/47613967975)
