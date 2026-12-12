# Boost compilation and test execution

Boost 1.92.0, 17 C++11 suites (1,818 declarations). Ratios are reference / cppgm, higher is better.

Compilation counts child CPU of C++ test compilations, including expected rejections. It excludes configuration probes, library dependencies, C, linking and B2. Test execution includes process startup and the GDB integration test; it is correctness-test timing, not an application benchmark. The debugger source has identical volatile breakpoint anchors for all compilers; MPL and TypeTraits test enums use fixed underlying types for their -1 probes. Original test oracles are retained. Compile timings use one clean campaign per compiler; small differences need repeats.

| Suite | Declarations | Compile CPU cppgm | GCC | Clang | Test CPU cppgm | GCC | Clang |
|---|---:|---:|---:|---:|---:|---:|---:|
| [libs/accumulators/test](suites/libs-accumulators-test.md) | 49 | 45.065s | 3.378× | 4.405× | 2.177s | 1.164× | 0.995× |
| [libs/asio/test](suites/libs-asio-test.md) | 295 | 118.801s | 6.335× | 7.916× | 0.212s | 1.142× | 2.210× |
| [libs/container/test](suites/libs-container-test.md) | 89 | 103.414s | 7.868× | 5.049× | 1.934s | 1.231× | 1.495× |
| [libs/function/test](suites/libs-function-test.md) | 49 | 7.129s | 4.306× | 5.555× | 0.053s | 2.303× | 3.233× |
| [libs/fusion/test](suites/libs-fusion-test.md) | 221 | 55.583s | 3.843× | 5.120× | 0.260s | 2.354× | 3.023× |
| [libs/json/test](suites/libs-json-test.md) | 50 | 60.856s | 11.268× | 8.655× | 1.974s | 1.018× | 1.120× |
| [libs/mp11/test](suites/libs-mp11-test.md) | 234 | 36.478s | 7.516× | 5.420× | 0.261s | 2.308× | 2.950× |
| [libs/mpl/test](suites/libs-mpl-test.md) | 99 | 12.261s | 3.913× | 3.645× | 0.011s | 2.963× | 2.443× |
| [libs/optional/test](suites/libs-optional-test.md) | 74 | 8.153s | 4.566× | 4.013× | 0.048s | 2.675× | 1.807× |
| [libs/proto/test](suites/libs-proto-test.md) | 23 | 11.813s | 4.805× | 3.746× | 0.048s | 2.394× | 1.455× |
| [libs/qvm/test](suites/libs-qvm-test.md) | 134 | 28.959s | 4.341× | 4.272× | 0.194s | 2.193× | 1.608× |
| [libs/spirit/repository/test](suites/libs-spirit-repository-test.md) | 8 | 13.514s | 6.599× | 4.803× | 0.010s | 2.981× | 1.750× |
| [libs/type_erasure/test](suites/libs-type_erasure-test.md) | 60 | 31.060s | 8.789× | 5.528× | 0.091s | 1.864× | 1.316× |
| [libs/type_traits/test](suites/libs-type_traits-test.md) | 218 | 34.018s | 3.932× | 5.669× | 0.290s | 1.446× | 1.189× |
| [libs/uuid/test](suites/libs-uuid-test.md) | 80 | 17.469s | 4.006× | 3.127× | 0.178s | 1.296× | 0.898× |
| [libs/variant2/test](suites/libs-variant2-test.md) | 84 | 47.058s | 2.935× | 3.262× | 0.114s | 1.135× | 0.722× |
| [libs/xpressive/test](suites/libs-xpressive-test.md) | 51 | 76.904s | 4.714× | 3.748× | 0.160s | 1.082× | 0.928× |

Performance uses O3 with assertions enabled; the GDB test remains Og and is correctness-only.

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.083×† | 1.120×, 1.046× | 0.981× |
| clang | 1.004×† | 1.032×, 0.975× | 0.992× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

Exact commands, per-test times, native outcomes and toolchain/host identities are retained with the results.

[Shared comparison](standard/summary.md) · [Version-1 records](standard/records.json) · [CI run](https://github.com/vishvananda/cppgm/actions/runs/49005890949)
