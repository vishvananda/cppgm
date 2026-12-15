# libs/function/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| function_test.test | RUN | 0.275540 | 1.493231 | 1.149412 | 0.001860 | 0.002127 | 0.001429 |
| function_test_no_rtti.test | RUN | 0.271916 | 1.499861 | 1.123531 | 0.001798 | 0.001950 | 0.001775 |
| function_n_test.test | RUN | 0.253006 | 1.232087 | 0.964046 | 0.001698 | 0.002107 | 0.001940 |
| allocator_test.test | RUN | 0.209588 | 0.703448 | 0.643935 | 0.001892 | 0.002008 | 0.001766 |
| stateless_test.test | RUN | 0.160697 | 0.389544 | 0.396528 | 0.002067 | 0.002020 | 0.001980 |
| lambda_test.test | RUN | 0.345088 | 0.928026 | 0.875476 | 0.001980 | 0.001707 | 0.001992 |
| function_test_fail1.test | COMPILE_FAIL | 0.119915 | 0.255943 | 0.266335 | — | — | — |
| function_test_fail2.test | COMPILE_FAIL | 0.122982 | 0.261018 | 0.280797 | — | — | — |
| function_30.test | COMPILE | 0.129269 | 0.267774 | 0.288521 | — | — | — |
| function_30_repeat.test | COMPILE | 0.125579 | 0.266811 | 0.291613 | — | — | — |
| function_arith_cxx98.test | RUN | 0.169387 | 0.466480 | 0.458237 | 0.002024 | 0.001960 | 0.001916 |
| function_arith_portable.test | RUN | 0.167008 | 0.441854 | 0.424424 | 0.002015 | 0.001707 | 0.001876 |
| sum_avg_cxx98.test | RUN | 0.160652 | 0.375465 | 0.399090 | 0.002049 | 0.001926 | 0.001814 |
| sum_avg_portable.test | RUN | 0.162959 | 0.337721 | 0.392432 | 0.002004 | 0.002114 | 0.001824 |
| mem_fun_cxx98.test | RUN | 0.183894 | 0.535468 | 0.486790 | 0.002068 | 0.001758 | 0.001966 |
| mem_fun_portable.test | RUN | 0.181172 | 0.489551 | 0.466181 | 0.001876 | 0.001726 | 0.001554 |
| std_bind_cxx98.test | RUN | 0.171184 | 0.461306 | 0.438591 | 0.001804 | 0.001748 | 0.001797 |
| std_bind_portable.test | RUN | 0.172500 | 0.414897 | 0.390177 | 0.001958 | 0.001969 | 0.001754 |
| function_ref_cxx98.test | RUN | 0.162921 | 0.359407 | 0.394401 | 0.001927 | 0.001526 | 0.001608 |
| function_ref_portable.test | RUN | 0.163129 | 0.328254 | 0.367550 | 0.001760 | 0.001980 | 0.001448 |
| contains_test.test | RUN | 0.195766 | 0.674465 | 0.623134 | 0.001440 | 0.001905 | 0.001746 |
| contains2_test.test | RUN | 0.179116 | 0.486516 | 0.501733 | 0.002096 | 0.001888 | 0.001915 |
| nothrow_swap.test | RUN | 0.169423 | 0.481060 | 0.440372 | 0.002124 | 0.002020 | 0.001803 |
| rvalues_test.test | RUN | 0.190885 | 0.560853 | 0.525995 | 0.002018 | 0.002005 | 0.001626 |
| function_typeof_test.test | COMPILE | 0.129277 | 0.257930 | 0.278080 | — | — | — |
| result_arg_types_test.test | RUN | 0.183594 | 0.401568 | 0.470665 | 0.001822 | 0.002011 | 0.001668 |
| result_arg_n_types_test.test | RUN | 0.190677 | 0.437772 | 0.553282 | 0.001948 | 0.001847 | 0.001700 |
| test_bad_function_call_shared.test | RUN | 0.156871 | 0.376780 | 0.375410 | 0.001781 | 0.002040 | 0.001979 |
| test_bad_function_call_static.test | RUN | 0.156081 | 0.367415 | 0.397830 | 0.001806 | 0.001910 | 0.001800 |
| mixed_cxxstd_shared.test | RUN | 0.165101 | 0.412392 | 0.433928 | 0.001939 | 0.001876 | 0.002157 |
| mixed_cxxstd_static.test | RUN | 0.170111 | 0.410692 | 0.455412 | 0.001817 | 0.001402 | 0.001934 |
| mixed_cxxstd_shared_0x.test | RUN | 0.166740 | 0.419395 | 0.425057 | 0.002108 | 0.002342 | 0.002048 |
| mixed_cxxstd_static_0x.test | RUN | 0.170294 | 0.421380 | 0.431290 | 0.001748 | 0.002099 | 0.001885 |
| mixed_cxxstd_shared_14.test | RUN | 0.167998 | 0.416959 | 0.458933 | 0.002066 | 0.002231 | 0.002014 |
| mixed_cxxstd_static_14.test | RUN | 0.165296 | 0.428712 | 0.445335 | 0.002028 | 0.002174 | 0.001909 |
| return_function_shared.test | RUN | 0.164345 | 0.455119 | 0.456599 | 0.001806 | 0.001930 | 0.002038 |
| return_function_static.test | RUN | 0.168742 | 0.462186 | 0.469676 | 0.001891 | 0.001808 | 0.001777 |
| return_function_shared_0x.test | RUN | 0.165085 | 0.447711 | 0.423187 | 0.001870 | 0.002221 | 0.002058 |
| return_function_static_0x.test | RUN | 0.165857 | 0.442446 | 0.447566 | 0.002043 | 0.002160 | 0.001837 |
| return_function_shared_14.test | RUN | 0.170207 | 0.452309 | 0.444568 | 0.001857 | 0.001891 | 0.001824 |
| return_function_static_14.test | RUN | 0.170045 | 0.436448 | 0.434662 | 0.002004 | 0.002133 | 0.001838 |
| quick.test | RUN | 0.174571 | 0.445552 | 0.452197 | 0.002242 | 0.001833 | 0.001646 |
| issue_42.test | COMPILE | 0.136175 | 0.277750 | 0.303026 | — | — | — |
| fn_eq_bind_test.test | RUN | 0.218572 | 0.598666 | 0.619094 | 0.001848 | 0.001946 | 0.002028 |
| contains_test_no_rtti.test | RUN | 0.197272 | 0.683130 | 0.626640 | 0.001598 | 0.001750 | 0.001766 |
| contains2_test_no_rtti.test | RUN | 0.180751 | 0.521078 | 0.469573 | 0.001660 | 0.001614 | 0.001494 |
| contains3_test.test | RUN | 0.167444 | 0.396603 | 0.433708 | 0.002115 | 0.001732 | 0.001508 |
| contains3_test_no_rtti.test | RUN | 0.119044 | 0.346290 | 0.315831 | 0.001554 | 0.001580 | 0.001366 |
| issue_53.test | COMPILE | 0.116461 | 0.262077 | 0.217644 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.004× | 0.990×, 1.017× | 1.009× |
| clang | 1.008×† | 1.034×, 0.981× | 0.974× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| allocator_test.test | 10 | 0.000900s | 0.000912s | 0.000880s | byte equality observed |
| contains2_test.test | 10 | 0.000871s | 0.000923s | 0.000893s | byte equality observed |
| contains2_test_no_rtti.test | 10 | 0.000897s | 0.000919s | 0.000879s | byte equality observed |
| contains3_test.test | 10 | 0.000909s | 0.000894s | 0.000880s | byte equality observed |
| contains3_test_no_rtti.test | 10 | 0.000887s | 0.000908s | 0.000893s | byte equality observed |
| contains_test.test | 10 | 0.000899s | 0.000922s | 0.000910s | byte equality observed |
| contains_test_no_rtti.test | 10 | 0.000891s | 0.000917s | 0.000920s | byte equality observed |
| fn_eq_bind_test.test | 10 | 0.000911s | 0.000915s | 0.000887s | byte equality observed |
| function_arith_cxx98.test | 10 | 0.000914s | 0.000924s | 0.000905s | byte equality observed |
| function_arith_portable.test | 10 | 0.000910s | 0.000913s | 0.000898s | byte equality observed |
| function_n_test.test | 10 | 0.000902s | 0.000921s | 0.000905s | byte equality observed |
| function_ref_cxx98.test | 10 | 0.000866s | 0.000864s | 0.000891s | byte equality observed |
| function_ref_portable.test | 10 | 0.000884s | 0.000867s | 0.000877s | byte equality observed |
| function_test.test | 10 | 0.000935s | 0.000944s | 0.000931s | byte equality observed |
| function_test_no_rtti.test | 10 | 0.000935s | 0.000942s | 0.000933s | byte equality observed |
| lambda_test.test | 10 | 0.000903s | 0.000902s | 0.000895s | byte equality observed |
| mem_fun_cxx98.test | 10 | 0.000894s | 0.000915s | 0.000902s | byte equality observed |
| mem_fun_portable.test | 10 | 0.000904s | 0.000890s | 0.000915s | byte equality observed |
| mixed_cxxstd_shared.test | 10 | 0.000988s | 0.000980s | 0.001005s | byte equality observed |
| mixed_cxxstd_shared_0x.test | 10 | 0.000980s | 0.000985s | 0.000974s | byte equality observed |
| mixed_cxxstd_shared_14.test | 10 | 0.000986s | 0.000992s | 0.000988s | byte equality observed |
| mixed_cxxstd_static.test | 10 | 0.000903s | 0.000893s | 0.000913s | byte equality observed |
| mixed_cxxstd_static_0x.test | 10 | 0.000910s | 0.000897s | 0.000882s | byte equality observed |
| mixed_cxxstd_static_14.test | 10 | 0.000905s | 0.000918s | 0.000884s | byte equality observed |
| nothrow_swap.test | 10 | 0.000893s | 0.000916s | 0.000897s | byte equality observed |
| quick.test | 10 | 0.000902s | 0.000926s | 0.000888s | byte equality observed |
| result_arg_n_types_test.test | 10 | 0.000916s | 0.000920s | 0.000907s | byte equality observed |
| result_arg_types_test.test | 10 | 0.000880s | 0.000905s | 0.000891s | byte equality observed |
| return_function_shared.test | 10 | 0.000976s | 0.000994s | 0.000979s | byte equality observed |
| return_function_shared_0x.test | 10 | 0.000970s | 0.000981s | 0.000993s | byte equality observed |
| return_function_shared_14.test | 10 | 0.000967s | 0.000992s | 0.000982s | byte equality observed |
| return_function_static.test | 10 | 0.000893s | 0.000913s | 0.000888s | byte equality observed |
| return_function_static_0x.test | 10 | 0.000896s | 0.000907s | 0.000887s | byte equality observed |
| return_function_static_14.test | 10 | 0.000875s | 0.000925s | 0.000894s | byte equality observed |
| rvalues_test.test | 10 | 0.000883s | 0.000912s | 0.000901s | byte equality observed |
| stateless_test.test | 10 | 0.000904s | 0.000896s | 0.000890s | byte equality observed |
| std_bind_cxx98.test | 10 | 0.000876s | 0.000859s | 0.000883s | byte equality observed |
| std_bind_portable.test | 10 | 0.000875s | 0.000878s | 0.000884s | byte equality observed |
| sum_avg_cxx98.test | 10 | 0.000866s | 0.000880s | 0.000884s | byte equality observed |
| sum_avg_portable.test | 10 | 0.000869s | 0.000860s | 0.000863s | byte equality observed |
| test_bad_function_call_shared.test | 10 | 0.000988s | 0.001020s | 0.000998s | byte equality observed |
| test_bad_function_call_static.test | 10 | 0.000913s | 0.000918s | 0.000937s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
