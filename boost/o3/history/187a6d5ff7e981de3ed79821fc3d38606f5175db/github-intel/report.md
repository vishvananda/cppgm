# Boost compilation and test execution

Boost 1.92.0, 17 C++11 suites (1,818 declarations). Ratios are reference / cppgm, higher is better.

Compilation counts child CPU of C++ test compilations, including expected rejections. It excludes configuration probes, library dependencies, C, linking and B2. Test execution includes process startup and the GDB integration test; it is correctness-test timing, not an application benchmark. The debugger source has identical volatile breakpoint anchors for all compilers; MPL and TypeTraits test enums use fixed underlying types for their -1 probes. Original test oracles are retained. Compile timings use one clean campaign per compiler; small differences need repeats.

| Suite | Declarations | Compile CPU cppgm | GCC | Clang | Test CPU cppgm | GCC | Clang |
|---|---:|---:|---:|---:|---:|---:|---:|
| [libs/accumulators/test](suites/libs-accumulators-test.md) | 49 | 41.052s | 3.347× | 3.531× | 2.174s | 1.142× | 0.983× |
| [libs/asio/test](suites/libs-asio-test.md) | 295 | 112.191s | 6.001× | 5.438× | 0.171s | 1.053× | 0.927× |
| [libs/container/test](suites/libs-container-test.md) | 89 | 96.949s | 5.814× | 4.170× | 1.919s | 1.014× | 1.027× |
| [libs/function/test](suites/libs-function-test.md) | 49 | 6.681s | 3.111× | 3.285× | 0.049s | 1.017× | 0.906× |
| [libs/fusion/test](suites/libs-fusion-test.md) | 221 | 49.735s | 2.836× | 3.253× | 0.234s | 1.046× | 0.926× |
| [libs/json/test](suites/libs-json-test.md) | 50 | 55.661s | 7.060× | 4.836× | 1.934s | 0.883× | 1.138× |
| [libs/mp11/test](suites/libs-mp11-test.md) | 234 | 34.543s | 5.808× | 3.662× | 0.231s | 1.075× | 1.012× |
| [libs/mpl/test](suites/libs-mpl-test.md) | 99 | 11.733s | 2.565× | 2.981× | 0.011s | 1.054× | 1.005× |
| [libs/optional/test](suites/libs-optional-test.md) | 74 | 7.579s | 3.120× | 3.201× | 0.046s | 1.053× | 0.927× |
| [libs/proto/test](suites/libs-proto-test.md) | 23 | 11.143s | 3.142× | 3.157× | 0.043s | 1.005× | 0.922× |
| [libs/qvm/test](suites/libs-qvm-test.md) | 134 | 27.691s | 3.061× | 3.505× | 0.184s | 1.023× | 0.954× |
| [libs/spirit/repository/test](suites/libs-spirit-repository-test.md) | 8 | 12.569s | 3.883× | 3.952× | 0.009s | 1.013× | 0.924× |
| [libs/type_erasure/test](suites/libs-type_erasure-test.md) | 60 | 27.862s | 5.473× | 4.478× | 0.077s | 0.957× | 0.913× |
| [libs/type_traits/test](suites/libs-type_traits-test.md) | 218 | 27.086s | 3.523× | 6.057× | 0.210s | 1.070× | 0.954× |
| [libs/uuid/test](suites/libs-uuid-test.md) | 80 | 13.424s | 3.902× | 3.528× | 0.126s | 1.021× | 0.936× |
| [libs/variant2/test](suites/libs-variant2-test.md) | 84 | 31.012s | 3.217× | 4.399× | 0.064s | 1.059× | 0.914× |
| [libs/xpressive/test](suites/libs-xpressive-test.md) | 51 | 57.852s | 5.098× | 4.227× | 0.106s | 1.085× | 0.930× |

Performance uses O3 with assertions enabled; the GDB test remains Og and is correctness-only.

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.036× | 1.034×, 1.037× | 0.997× |
| clang | 1.047× | 1.045×, 1.049× | 1.000× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1363 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

Exact commands, per-test times, native outcomes and toolchain/host identities are retained with the results.

[Shared comparison](standard/summary.md) · [Version-1 records](standard/records.json) · [CI run](https://github.com/vishvananda/cppgm/actions/runs/47459030361)
