# libs/function/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| function_test.test | RUN | 0.234731 | 1.335964 | 1.121576 | 0.001048 | 0.001278 | 0.001072 |
| function_test_no_rtti.test | RUN | 0.234596 | 1.324510 | 1.127750 | 0.001046 | 0.001274 | 0.001000 |
| function_n_test.test | RUN | 0.208792 | 1.086105 | 0.927581 | 0.001148 | 0.001319 | 0.001084 |
| allocator_test.test | RUN | 0.166316 | 0.602022 | 0.608989 | 0.001228 | 0.001135 | 0.001039 |
| stateless_test.test | RUN | 0.117587 | 0.313212 | 0.375265 | 0.001043 | 0.001093 | 0.000964 |
| lambda_test.test | RUN | 0.262065 | 0.774511 | 0.830259 | 0.001055 | 0.001220 | 0.001113 |
| function_test_fail1.test | COMPILE_FAIL | 0.085962 | 0.211656 | 0.259707 | — | — | — |
| function_test_fail2.test | COMPILE_FAIL | 0.094798 | 0.212696 | 0.262531 | — | — | — |
| function_30.test | COMPILE | 0.098793 | 0.230005 | 0.264660 | — | — | — |
| function_30_repeat.test | COMPILE | 0.095264 | 0.224134 | 0.275262 | — | — | — |
| function_arith_cxx98.test | RUN | 0.105432 | 0.390665 | 0.423736 | 0.001071 | 0.001104 | 0.001084 |
| function_arith_portable.test | RUN | 0.121763 | 0.360042 | 0.391057 | 0.001077 | 0.001074 | 0.001029 |
| sum_avg_cxx98.test | RUN | 0.114394 | 0.312403 | 0.376545 | 0.000990 | 0.001295 | 0.001035 |
| sum_avg_portable.test | RUN | 0.116950 | 0.279812 | 0.356111 | 0.000945 | 0.001235 | 0.000994 |
| mem_fun_cxx98.test | RUN | 0.137702 | 0.450650 | 0.463879 | 0.001041 | 0.001151 | 0.001027 |
| mem_fun_portable.test | RUN | 0.131699 | 0.414397 | 0.443740 | 0.001059 | 0.001149 | 0.001002 |
| std_bind_cxx98.test | RUN | 0.123758 | 0.376636 | 0.406048 | 0.001022 | 0.001195 | 0.001132 |
| std_bind_portable.test | RUN | 0.129218 | 0.344605 | 0.379676 | 0.000999 | 0.001238 | 0.001084 |
| function_ref_cxx98.test | RUN | 0.116967 | 0.310353 | 0.367172 | 0.001036 | 0.001187 | 0.001283 |
| function_ref_portable.test | RUN | 0.116090 | 0.282233 | 0.357697 | 0.000970 | 0.001056 | 0.001161 |
| contains_test.test | RUN | 0.151414 | 0.604226 | 0.587856 | 0.001079 | 0.001261 | 0.001068 |
| contains2_test.test | RUN | 0.133408 | 0.435917 | 0.456270 | 0.001021 | 0.001153 | 0.001166 |
| nothrow_swap.test | RUN | 0.125141 | 0.406897 | 0.451879 | 0.001068 | 0.001210 | 0.001029 |
| rvalues_test.test | RUN | 0.144659 | 0.501451 | 0.523983 | 0.001059 | 0.001227 | 0.000979 |
| function_typeof_test.test | COMPILE | 0.089859 | 0.217737 | 0.270344 | — | — | — |
| result_arg_types_test.test | RUN | 0.129731 | 0.342530 | 0.460949 | 0.000993 | 0.001240 | 0.001067 |
| result_arg_n_types_test.test | RUN | 0.145221 | 0.364398 | 0.519561 | 0.001026 | 0.001191 | 0.001031 |
| test_bad_function_call_shared.test | RUN | 0.117861 | 0.313816 | 0.382795 | 0.001114 | 0.001303 | 0.001145 |
| test_bad_function_call_static.test | RUN | 0.117706 | 0.310199 | 0.366693 | 0.001051 | 0.001209 | 0.001047 |
| mixed_cxxstd_shared.test | RUN | 0.122914 | 0.368086 | 0.418947 | 0.001122 | 0.001334 | 0.001314 |
| mixed_cxxstd_static.test | RUN | 0.124840 | 0.372762 | 0.436847 | 0.000934 | 0.001211 | 0.001005 |
| mixed_cxxstd_shared_0x.test | RUN | 0.124434 | 0.377634 | 0.427355 | 0.001098 | 0.001232 | 0.001332 |
| mixed_cxxstd_static_0x.test | RUN | 0.125878 | 0.377417 | 0.430820 | 0.001108 | 0.001179 | 0.001036 |
| mixed_cxxstd_shared_14.test | RUN | 0.125551 | 0.372532 | 0.431829 | 0.001129 | 0.001186 | 0.001118 |
| mixed_cxxstd_static_14.test | RUN | 0.127906 | 0.379455 | 0.426988 | 0.001048 | 0.001161 | 0.001053 |
| return_function_shared.test | RUN | 0.124241 | 0.384611 | 0.415293 | 0.001162 | 0.001226 | 0.001046 |
| return_function_static.test | RUN | 0.120058 | 0.377905 | 0.418686 | 0.001020 | 0.001148 | 0.000978 |
| return_function_shared_0x.test | RUN | 0.126829 | 0.375218 | 0.417173 | 0.001116 | 0.001347 | 0.001165 |
| return_function_static_0x.test | RUN | 0.119688 | 0.375281 | 0.415704 | 0.000971 | 0.001207 | 0.001093 |
| return_function_shared_14.test | RUN | 0.120314 | 0.372697 | 0.410342 | 0.001120 | 0.001207 | 0.001288 |
| return_function_static_14.test | RUN | 0.126368 | 0.375657 | 0.429495 | 0.001049 | 0.001082 | 0.001136 |
| quick.test | RUN | 0.122497 | 0.379264 | 0.414202 | 0.001033 | 0.001198 | 0.001186 |
| issue_42.test | COMPILE | 0.097289 | 0.235674 | 0.286884 | — | — | — |
| fn_eq_bind_test.test | RUN | 0.164464 | 0.520312 | 0.626324 | 0.001105 | 0.001103 | 0.001190 |
| contains_test_no_rtti.test | RUN | 0.148158 | 0.599995 | 0.600828 | 0.001070 | 0.001176 | 0.001153 |
| contains2_test_no_rtti.test | RUN | 0.133662 | 0.436144 | 0.474367 | 0.001093 | 0.001173 | 0.001092 |
| contains3_test.test | RUN | 0.125798 | 0.334476 | 0.406326 | 0.001036 | 0.001242 | 0.001215 |
| contains3_test_no_rtti.test | RUN | 0.084841 | 0.280027 | 0.266329 | 0.000869 | 0.000961 | 0.000792 |
| issue_53.test | COMPILE | 0.079098 | 0.186853 | 0.199190 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.997× | 1.015×, 0.978× | 1.003× |
| clang | 0.975×† | 0.950×, 0.999× | 1.015× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| allocator_test.test | 10 | 0.000730s | 0.000725s | 0.000715s | byte equality observed |
| contains2_test.test | 10 | 0.000727s | 0.000718s | 0.000709s | byte equality observed |
| contains2_test_no_rtti.test | 10 | 0.000720s | 0.000735s | 0.000706s | byte equality observed |
| contains3_test.test | 10 | 0.000726s | 0.000731s | 0.000702s | byte equality observed |
| contains3_test_no_rtti.test | 10 | 0.000731s | 0.000723s | 0.000700s | byte equality observed |
| contains_test.test | 10 | 0.000734s | 0.000722s | 0.000713s | byte equality observed |
| contains_test_no_rtti.test | 10 | 0.000730s | 0.000737s | 0.000715s | byte equality observed |
| fn_eq_bind_test.test | 10 | 0.000738s | 0.000722s | 0.000715s | byte equality observed |
| function_arith_cxx98.test | 10 | 0.000737s | 0.000739s | 0.000725s | byte equality observed |
| function_arith_portable.test | 10 | 0.000734s | 0.000735s | 0.000724s | byte equality observed |
| function_n_test.test | 10 | 0.000736s | 0.000738s | 0.000720s | byte equality observed |
| function_ref_cxx98.test | 10 | 0.000705s | 0.000700s | 0.000704s | byte equality observed |
| function_ref_portable.test | 10 | 0.000703s | 0.000704s | 0.000695s | byte equality observed |
| function_test.test | 10 | 0.000775s | 0.000765s | 0.000752s | byte equality observed |
| function_test_no_rtti.test | 10 | 0.000765s | 0.000756s | 0.000753s | byte equality observed |
| lambda_test.test | 10 | 0.000738s | 0.000734s | 0.000715s | byte equality observed |
| mem_fun_cxx98.test | 10 | 0.000742s | 0.000732s | 0.000717s | byte equality observed |
| mem_fun_portable.test | 10 | 0.000730s | 0.000792s | 0.000734s | byte equality observed |
| mixed_cxxstd_shared.test | 10 | 0.000776s | 0.000839s | 0.000764s | byte equality observed |
| mixed_cxxstd_shared_0x.test | 10 | 0.000793s | 0.000841s | 0.000769s | byte equality observed |
| mixed_cxxstd_shared_14.test | 10 | 0.000849s | 0.000837s | 0.000783s | byte equality observed |
| mixed_cxxstd_static.test | 10 | 0.000824s | 0.000829s | 0.000743s | byte equality observed |
| mixed_cxxstd_static_0x.test | 10 | 0.000793s | 0.000812s | 0.000741s | byte equality observed |
| mixed_cxxstd_static_14.test | 10 | 0.000809s | 0.000807s | 0.000747s | byte equality observed |
| nothrow_swap.test | 10 | 0.000802s | 0.000787s | 0.000750s | byte equality observed |
| quick.test | 10 | 0.000802s | 0.000805s | 0.000796s | byte equality observed |
| result_arg_n_types_test.test | 10 | 0.000827s | 0.000800s | 0.000782s | byte equality observed |
| result_arg_types_test.test | 10 | 0.000827s | 0.000791s | 0.000829s | byte equality observed |
| return_function_shared.test | 10 | 0.000849s | 0.000828s | 0.000894s | byte equality observed |
| return_function_shared_0x.test | 10 | 0.000856s | 0.000857s | 0.000870s | byte equality observed |
| return_function_shared_14.test | 10 | 0.000856s | 0.000837s | 0.000856s | byte equality observed |
| return_function_static.test | 10 | 0.000845s | 0.000827s | 0.000794s | byte equality observed |
| return_function_static_0x.test | 10 | 0.000835s | 0.000816s | 0.000791s | byte equality observed |
| return_function_static_14.test | 10 | 0.000791s | 0.000820s | 0.000797s | byte equality observed |
| rvalues_test.test | 10 | 0.000831s | 0.000800s | 0.000805s | byte equality observed |
| stateless_test.test | 10 | 0.000802s | 0.000786s | 0.000802s | byte equality observed |
| std_bind_cxx98.test | 10 | 0.000801s | 0.000785s | 0.000793s | byte equality observed |
| std_bind_portable.test | 10 | 0.000762s | 0.000766s | 0.000765s | byte equality observed |
| sum_avg_cxx98.test | 10 | 0.000777s | 0.000770s | 0.000745s | byte equality observed |
| sum_avg_portable.test | 10 | 0.000768s | 0.000773s | 0.000769s | byte equality observed |
| test_bad_function_call_shared.test | 10 | 0.000848s | 0.000842s | 0.000898s | byte equality observed |
| test_bad_function_call_static.test | 10 | 0.000816s | 0.000808s | 0.000791s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
