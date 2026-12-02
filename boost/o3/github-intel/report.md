# Boost compilation and test execution

Boost 1.92.0, 17 C++11 suites (1,818 declarations). Ratios are reference / cppgm, higher is better.

Compilation counts child CPU of C++ test compilations, including expected rejections. It excludes configuration probes, library dependencies, C, linking and B2. Test execution includes process startup and the GDB integration test; it is correctness-test timing, not an application benchmark. The debugger source has identical volatile breakpoint anchors for all compilers; MPL and TypeTraits test enums use fixed underlying types for their -1 probes. Original test oracles are retained. Compile timings use one clean campaign per compiler; small differences need repeats.

| Suite | Declarations | Compile CPU cppgm | GCC | Clang | Test CPU cppgm | GCC | Clang |
|---|---:|---:|---:|---:|---:|---:|---:|
| [libs/accumulators/test](suites/libs-accumulators-test.md) | 49 | 40.886s | 3.477× | 3.632× | 2.175s | 1.164× | 0.982× |
| [libs/asio/test](suites/libs-asio-test.md) | 295 | 116.126s | 6.014× | 5.366× | 0.182s | 1.116× | 0.962× |
| [libs/container/test](suites/libs-container-test.md) | 89 | 98.814s | 5.929× | 4.176× | 2.004s | 1.002× | 0.992× |
| [libs/function/test](suites/libs-function-test.md) | 49 | 6.782s | 3.128× | 3.279× | 0.050s | 1.056× | 0.956× |
| [libs/fusion/test](suites/libs-fusion-test.md) | 221 | 50.865s | 2.833× | 3.221× | 0.248s | 1.061× | 0.961× |
| [libs/json/test](suites/libs-json-test.md) | 50 | 57.015s | 7.192× | 4.776× | 1.940s | 0.929× | 1.135× |
| [libs/mp11/test](suites/libs-mp11-test.md) | 234 | 35.814s | 5.686× | 3.587× | 0.257s | 1.025× | 1.010× |
| [libs/mpl/test](suites/libs-mpl-test.md) | 99 | 12.314s | 2.466× | 2.879× | 0.012s | 0.988× | 1.025× |
| [libs/optional/test](suites/libs-optional-test.md) | 74 | 7.797s | 3.075× | 3.139× | 0.050s | 0.979× | 0.890× |
| [libs/proto/test](suites/libs-proto-test.md) | 23 | 11.583s | 3.039× | 3.123× | 0.047s | 0.980× | 0.974× |
| [libs/qvm/test](suites/libs-qvm-test.md) | 134 | 28.557s | 3.011× | 3.513× | 0.197s | 0.983× | 1.002× |
| [libs/spirit/repository/test](suites/libs-spirit-repository-test.md) | 8 | 12.790s | 3.893× | 4.040× | 0.010s | 1.041× | 1.054× |
| [libs/type_erasure/test](suites/libs-type_erasure-test.md) | 60 | 28.487s | 5.518× | 4.706× | 0.083s | 0.960× | 0.961× |
| [libs/type_traits/test](suites/libs-type_traits-test.md) | 218 | 27.964s | 3.524× | 6.032× | 0.226s | 1.072× | 1.060× |
| [libs/uuid/test](suites/libs-uuid-test.md) | 80 | 13.691s | 3.895× | 3.536× | 0.132s | 1.028× | 0.997× |
| [libs/variant2/test](suites/libs-variant2-test.md) | 84 | 31.876s | 3.187× | 4.422× | 0.069s | 0.998× | 0.960× |
| [libs/xpressive/test](suites/libs-xpressive-test.md) | 51 | 59.364s | 5.127× | 4.258× | 0.112s | 1.090× | 0.941× |

Performance uses O3 with assertions enabled; the GDB test remains Og and is correctness-only.

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.037× | 1.039×, 1.036× | 1.003× |
| clang | 1.047× | 1.049×, 1.046× | 1.005× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

Exact commands, per-test times, native outcomes and toolchain/host identities are retained with the results.

[Shared comparison](standard/summary.md) · [Version-1 records](standard/records.json) · [CI run](https://github.com/vishvananda/cppgm/actions/runs/46805935872)
