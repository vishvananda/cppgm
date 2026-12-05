# libs/function/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| function_test.test | RUN | 0.235930 | 1.311700 | 1.121400 | 0.001249 | 0.001318 | 0.001176 |
| function_test_no_rtti.test | RUN | 0.231498 | 1.309199 | 1.103208 | 0.001143 | 0.001415 | 0.001121 |
| function_n_test.test | RUN | 0.213655 | 1.094110 | 0.917075 | 0.001225 | 0.001297 | 0.001051 |
| allocator_test.test | RUN | 0.172735 | 0.611233 | 0.606952 | 0.001417 | 0.001229 | 0.001135 |
| stateless_test.test | RUN | 0.122487 | 0.313547 | 0.378845 | 0.001123 | 0.001110 | 0.001035 |
| lambda_test.test | RUN | 0.267294 | 0.781459 | 0.803328 | 0.001081 | 0.001203 | 0.001118 |
| function_test_fail1.test | COMPILE_FAIL | 0.091179 | 0.208989 | 0.255333 | — | — | — |
| function_test_fail2.test | COMPILE_FAIL | 0.097399 | 0.201099 | 0.258337 | — | — | — |
| function_30.test | COMPILE | 0.101347 | 0.229036 | 0.264063 | — | — | — |
| function_30_repeat.test | COMPILE | 0.095016 | 0.227352 | 0.267526 | — | — | — |
| function_arith_cxx98.test | RUN | 0.128513 | 0.384657 | 0.416650 | 0.001129 | 0.001120 | 0.001080 |
| function_arith_portable.test | RUN | 0.125741 | 0.365664 | 0.382551 | 0.001158 | 0.001088 | 0.001043 |
| sum_avg_cxx98.test | RUN | 0.118545 | 0.310290 | 0.370809 | 0.001162 | 0.001069 | 0.000977 |
| sum_avg_portable.test | RUN | 0.122882 | 0.284157 | 0.348364 | 0.001142 | 0.001284 | 0.001070 |
| mem_fun_cxx98.test | RUN | 0.143617 | 0.451042 | 0.460693 | 0.001223 | 0.001151 | 0.001033 |
| mem_fun_portable.test | RUN | 0.135329 | 0.414827 | 0.434516 | 0.001041 | 0.001100 | 0.001006 |
| std_bind_cxx98.test | RUN | 0.126731 | 0.368696 | 0.402251 | 0.001149 | 0.001140 | 0.001003 |
| std_bind_portable.test | RUN | 0.131321 | 0.347277 | 0.374024 | 0.001099 | 0.001110 | 0.001079 |
| function_ref_cxx98.test | RUN | 0.117244 | 0.316263 | 0.362839 | 0.001100 | 0.001128 | 0.001014 |
| function_ref_portable.test | RUN | 0.119075 | 0.280384 | 0.328771 | 0.001244 | 0.001140 | 0.001010 |
| contains_test.test | RUN | 0.154400 | 0.605248 | 0.585115 | 0.001135 | 0.001222 | 0.001038 |
| contains2_test.test | RUN | 0.141995 | 0.426121 | 0.437987 | 0.001130 | 0.001164 | 0.000976 |
| nothrow_swap.test | RUN | 0.131783 | 0.409304 | 0.423074 | 0.001198 | 0.001160 | 0.000995 |
| rvalues_test.test | RUN | 0.151438 | 0.505242 | 0.504175 | 0.001115 | 0.001137 | 0.000950 |
| function_typeof_test.test | COMPILE | 0.100665 | 0.214491 | 0.244724 | — | — | — |
| result_arg_types_test.test | RUN | 0.140808 | 0.341165 | 0.454312 | 0.001149 | 0.001150 | 0.001079 |
| result_arg_n_types_test.test | RUN | 0.151459 | 0.376596 | 0.533817 | 0.001091 | 0.001153 | 0.001101 |
| test_bad_function_call_shared.test | RUN | 0.127550 | 0.306818 | 0.373019 | 0.001233 | 0.001311 | 0.001255 |
| test_bad_function_call_static.test | RUN | 0.126902 | 0.309639 | 0.365479 | 0.001178 | 0.001107 | 0.001087 |
| mixed_cxxstd_shared.test | RUN | 0.130288 | 0.370201 | 0.422732 | 0.001357 | 0.001289 | 0.001102 |
| mixed_cxxstd_static.test | RUN | 0.130166 | 0.374205 | 0.424640 | 0.001069 | 0.001105 | 0.001015 |
| mixed_cxxstd_shared_0x.test | RUN | 0.131357 | 0.381791 | 0.421402 | 0.001159 | 0.001321 | 0.001144 |
| mixed_cxxstd_static_0x.test | RUN | 0.131184 | 0.370585 | 0.424333 | 0.001243 | 0.001288 | 0.001060 |
| mixed_cxxstd_shared_14.test | RUN | 0.131397 | 0.378406 | 0.410676 | 0.001132 | 0.001148 | 0.001184 |
| mixed_cxxstd_static_14.test | RUN | 0.131089 | 0.370735 | 0.413895 | 0.001066 | 0.001169 | 0.001001 |
| return_function_shared.test | RUN | 0.128944 | 0.372444 | 0.404078 | 0.001246 | 0.001387 | 0.001118 |
| return_function_static.test | RUN | 0.124905 | 0.380156 | 0.410910 | 0.001165 | 0.001157 | 0.001065 |
| return_function_shared_0x.test | RUN | 0.128202 | 0.367724 | 0.409232 | 0.001353 | 0.001316 | 0.001117 |
| return_function_static_0x.test | RUN | 0.133475 | 0.379036 | 0.414707 | 0.001190 | 0.001234 | 0.001050 |
| return_function_shared_14.test | RUN | 0.126245 | 0.379825 | 0.404508 | 0.001338 | 0.001322 | 0.001114 |
| return_function_static_14.test | RUN | 0.126646 | 0.375731 | 0.412665 | 0.001179 | 0.001098 | 0.001037 |
| quick.test | RUN | 0.131869 | 0.382343 | 0.408246 | 0.001080 | 0.001217 | 0.001054 |
| issue_42.test | COMPILE | 0.101561 | 0.237502 | 0.277371 | — | — | — |
| fn_eq_bind_test.test | RUN | 0.171406 | 0.513134 | 0.607157 | 0.001273 | 0.001284 | 0.001047 |
| contains_test_no_rtti.test | RUN | 0.160055 | 0.597791 | 0.585158 | 0.001069 | 0.000860 | 0.001053 |
| contains2_test_no_rtti.test | RUN | 0.137404 | 0.441126 | 0.456182 | 0.001135 | 0.001248 | 0.000942 |
| contains3_test.test | RUN | 0.131133 | 0.332436 | 0.394153 | 0.001081 | 0.001117 | 0.001019 |
| contains3_test_no_rtti.test | RUN | 0.087990 | 0.281798 | 0.274071 | 0.000843 | 0.000840 | 0.000738 |
| issue_53.test | COMPILE | 0.081157 | 0.191561 | 0.190292 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.999× | 1.009×, 0.988× | 1.007× |
| clang | 0.980× | 0.995×, 0.965× | 0.985× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1363 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| allocator_test.test | 10 | 0.000762s | 0.000755s | 0.000739s | byte equality observed |
| contains2_test.test | 10 | 0.000756s | 0.000745s | 0.000738s | byte equality observed |
| contains2_test_no_rtti.test | 10 | 0.000751s | 0.000742s | 0.000742s | byte equality observed |
| contains3_test.test | 10 | 0.000747s | 0.000738s | 0.000731s | byte equality observed |
| contains3_test_no_rtti.test | 10 | 0.000752s | 0.000744s | 0.000722s | byte equality observed |
| contains_test.test | 10 | 0.000757s | 0.000745s | 0.000724s | byte equality observed |
| contains_test_no_rtti.test | 10 | 0.000760s | 0.000747s | 0.000736s | byte equality observed |
| fn_eq_bind_test.test | 10 | 0.000752s | 0.000738s | 0.000728s | byte equality observed |
| function_arith_cxx98.test | 10 | 0.000764s | 0.000753s | 0.000745s | byte equality observed |
| function_arith_portable.test | 10 | 0.000762s | 0.000771s | 0.000760s | byte equality observed |
| function_n_test.test | 10 | 0.000764s | 0.000756s | 0.000737s | byte equality observed |
| function_ref_cxx98.test | 10 | 0.000719s | 0.000723s | 0.000725s | byte equality observed |
| function_ref_portable.test | 10 | 0.000728s | 0.000720s | 0.000721s | byte equality observed |
| function_test.test | 10 | 0.000800s | 0.000788s | 0.000774s | byte equality observed |
| function_test_no_rtti.test | 10 | 0.000785s | 0.000782s | 0.000769s | byte equality observed |
| lambda_test.test | 10 | 0.000759s | 0.000753s | 0.000743s | byte equality observed |
| mem_fun_cxx98.test | 10 | 0.000752s | 0.000749s | 0.000742s | byte equality observed |
| mem_fun_portable.test | 10 | 0.000824s | 0.000776s | 0.000737s | byte equality observed |
| mixed_cxxstd_shared.test | 10 | 0.000844s | 0.000872s | 0.000803s | byte equality observed |
| mixed_cxxstd_shared_0x.test | 10 | 0.000897s | 0.000852s | 0.000792s | byte equality observed |
| mixed_cxxstd_shared_14.test | 10 | 0.000857s | 0.000873s | 0.000812s | byte equality observed |
| mixed_cxxstd_static.test | 10 | 0.000834s | 0.000793s | 0.000783s | byte equality observed |
| mixed_cxxstd_static_0x.test | 10 | 0.000815s | 0.000806s | 0.000780s | byte equality observed |
| mixed_cxxstd_static_14.test | 10 | 0.000838s | 0.000856s | 0.000831s | byte equality observed |
| nothrow_swap.test | 10 | 0.000827s | 0.000833s | 0.000798s | byte equality observed |
| quick.test | 10 | 0.000818s | 0.000839s | 0.000845s | byte equality observed |
| result_arg_n_types_test.test | 10 | 0.000804s | 0.000821s | 0.000795s | byte equality observed |
| result_arg_types_test.test | 10 | 0.000803s | 0.000822s | 0.000819s | byte equality observed |
| return_function_shared.test | 10 | 0.000849s | 0.000882s | 0.000897s | byte equality observed |
| return_function_shared_0x.test | 10 | 0.000855s | 0.000894s | 0.000857s | byte equality observed |
| return_function_shared_14.test | 10 | 0.000877s | 0.000880s | 0.000865s | byte equality observed |
| return_function_static.test | 10 | 0.000825s | 0.000838s | 0.000800s | byte equality observed |
| return_function_static_0x.test | 10 | 0.000806s | 0.000829s | 0.000856s | byte equality observed |
| return_function_static_14.test | 10 | 0.000826s | 0.000848s | 0.000819s | byte equality observed |
| rvalues_test.test | 10 | 0.000832s | 0.000804s | 0.000811s | byte equality observed |
| stateless_test.test | 10 | 0.000821s | 0.000827s | 0.000798s | byte equality observed |
| std_bind_cxx98.test | 10 | 0.000809s | 0.000819s | 0.000765s | byte equality observed |
| std_bind_portable.test | 10 | 0.000791s | 0.000810s | 0.000807s | byte equality observed |
| sum_avg_cxx98.test | 10 | 0.000772s | 0.000820s | 0.000807s | byte equality observed |
| sum_avg_portable.test | 10 | 0.000809s | 0.000797s | 0.000791s | byte equality observed |
| test_bad_function_call_shared.test | 10 | 0.000866s | 0.000874s | 0.000856s | byte equality observed |
| test_bad_function_call_static.test | 10 | 0.000856s | 0.000832s | 0.000875s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
