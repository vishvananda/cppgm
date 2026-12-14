# Boost compilation and test execution

Boost 1.92.0, 17 C++11 suites (1,818 declarations). Ratios are reference / cppgm, higher is better.

Compilation counts child CPU of C++ test compilations, including expected rejections. It excludes configuration probes, library dependencies, C, linking and B2. Test execution includes process startup and the GDB integration test; it is correctness-test timing, not an application benchmark. The debugger source has identical volatile breakpoint anchors for all compilers; MPL and TypeTraits test enums use fixed underlying types for their -1 probes. Original test oracles are retained. Compile timings use one clean campaign per compiler; small differences need repeats.

| Suite | Declarations | Compile CPU cppgm | GCC | Clang | Test CPU cppgm | GCC | Clang |
|---|---:|---:|---:|---:|---:|---:|---:|
| [libs/accumulators/test](suites/libs-accumulators-test.md) | 49 | 42.612s | 3.316× | 3.525× | 2.161s | 1.150× | 1.000× |
| [libs/asio/test](suites/libs-asio-test.md) | 295 | 115.511s | 6.030× | 5.504× | 0.174s | 1.113× | 1.036× |
| [libs/container/test](suites/libs-container-test.md) | 89 | 98.279s | 5.909× | 4.333× | 2.027s | 0.976× | 0.990× |
| [libs/function/test](suites/libs-function-test.md) | 49 | 6.955s | 3.054× | 3.280× | 0.050s | 1.022× | 0.996× |
| [libs/fusion/test](suites/libs-fusion-test.md) | 221 | 51.530s | 2.802× | 3.235× | 0.243s | 1.027× | 0.960× |
| [libs/json/test](suites/libs-json-test.md) | 50 | 57.446s | 7.170× | 4.919× | 1.945s | 0.928× | 1.139× |
| [libs/mp11/test](suites/libs-mp11-test.md) | 234 | 36.523s | 5.653× | 3.546× | 0.256s | 1.019× | 0.968× |
| [libs/mpl/test](suites/libs-mpl-test.md) | 99 | 12.393s | 2.521× | 2.908× | 0.011s | 1.071× | 1.054× |
| [libs/optional/test](suites/libs-optional-test.md) | 74 | 8.121s | 3.023× | 3.061× | 0.050s | 0.993× | 0.881× |
| [libs/proto/test](suites/libs-proto-test.md) | 23 | 11.714s | 3.085× | 3.110× | 0.047s | 0.987× | 0.908× |
| [libs/qvm/test](suites/libs-qvm-test.md) | 134 | 29.316s | 2.982× | 3.402× | 0.200s | 0.983× | 0.917× |
| [libs/spirit/repository/test](suites/libs-spirit-repository-test.md) | 8 | 13.375s | 3.865× | 3.771× | 0.011s | 0.977× | 0.803× |
| [libs/type_erasure/test](suites/libs-type_erasure-test.md) | 60 | 29.750s | 5.377× | 4.514× | 0.088s | 0.896× | 0.873× |
| [libs/type_traits/test](suites/libs-type_traits-test.md) | 218 | 28.898s | 3.417× | 5.897× | 0.239s | 0.967× | 0.973× |
| [libs/uuid/test](suites/libs-uuid-test.md) | 80 | 14.245s | 3.797× | 3.462× | 0.133s | 1.009× | 0.956× |
| [libs/variant2/test](suites/libs-variant2-test.md) | 84 | 32.519s | 3.203× | 4.413× | 0.069s | 1.021× | 0.966× |
| [libs/xpressive/test](suites/libs-xpressive-test.md) | 51 | 59.970s | 5.126× | 4.296× | 0.113s | 1.068× | 0.941× |

Performance uses O3 with assertions enabled; the GDB test remains Og and is correctness-only.

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.037× | 1.034×, 1.040× | 1.000× |
| clang | 1.050× | 1.052×, 1.047× | 0.996× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

Exact commands, per-test times, native outcomes and toolchain/host identities are retained with the results.

[Shared comparison](standard/summary.md) · [Version-1 records](standard/records.json) · [CI run](https://github.com/vishvananda/cppgm/actions/runs/49226094049)
