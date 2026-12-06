# libs/function/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| function_test.test | RUN | 0.232338 | 1.331874 | 1.114542 | 0.001270 | 0.001244 | 0.001277 |
| function_test_no_rtti.test | RUN | 0.233205 | 1.328704 | 1.115001 | 0.001052 | 0.001307 | 0.001018 |
| function_n_test.test | RUN | 0.219849 | 1.093922 | 0.937996 | 0.001278 | 0.001336 | 0.001290 |
| allocator_test.test | RUN | 0.172574 | 0.608774 | 0.610959 | 0.001614 | 0.001306 | 0.001211 |
| stateless_test.test | RUN | 0.123244 | 0.318363 | 0.387667 | 0.001162 | 0.001260 | 0.001076 |
| lambda_test.test | RUN | 0.270508 | 0.786595 | 0.841968 | 0.001167 | 0.001345 | 0.001279 |
| function_test_fail1.test | COMPILE_FAIL | 0.094227 | 0.212073 | 0.259035 | — | — | — |
| function_test_fail2.test | COMPILE_FAIL | 0.096450 | 0.215720 | 0.260036 | — | — | — |
| function_30.test | COMPILE | 0.097310 | 0.228570 | 0.273335 | — | — | — |
| function_30_repeat.test | COMPILE | 0.097627 | 0.226532 | 0.270811 | — | — | — |
| function_arith_cxx98.test | RUN | 0.130435 | 0.389706 | 0.415896 | 0.001346 | 0.001130 | 0.001148 |
| function_arith_portable.test | RUN | 0.132681 | 0.367569 | 0.400317 | 0.001046 | 0.001080 | 0.001092 |
| sum_avg_cxx98.test | RUN | 0.122459 | 0.314659 | 0.377519 | 0.001041 | 0.001254 | 0.001119 |
| sum_avg_portable.test | RUN | 0.127276 | 0.290135 | 0.368335 | 0.001122 | 0.001202 | 0.001163 |
| mem_fun_cxx98.test | RUN | 0.141464 | 0.465206 | 0.475783 | 0.001334 | 0.001302 | 0.001112 |
| mem_fun_portable.test | RUN | 0.141013 | 0.411922 | 0.444086 | 0.001075 | 0.001132 | 0.001172 |
| std_bind_cxx98.test | RUN | 0.134953 | 0.373171 | 0.417271 | 0.001331 | 0.001292 | 0.001174 |
| std_bind_portable.test | RUN | 0.136315 | 0.356341 | 0.378753 | 0.001114 | 0.001230 | 0.001074 |
| function_ref_cxx98.test | RUN | 0.125472 | 0.314688 | 0.375839 | 0.001126 | 0.000857 | 0.001105 |
| function_ref_portable.test | RUN | 0.122310 | 0.289481 | 0.358516 | 0.001271 | 0.001093 | 0.001023 |
| contains_test.test | RUN | 0.157295 | 0.618711 | 0.593556 | 0.001087 | 0.001250 | 0.001385 |
| contains2_test.test | RUN | 0.142701 | 0.444128 | 0.455844 | 0.001130 | 0.001318 | 0.001157 |
| nothrow_swap.test | RUN | 0.133308 | 0.412525 | 0.445026 | 0.001150 | 0.001196 | 0.001023 |
| rvalues_test.test | RUN | 0.149492 | 0.494192 | 0.520685 | 0.001125 | 0.001320 | 0.001139 |
| function_typeof_test.test | COMPILE | 0.101589 | 0.220642 | 0.272251 | — | — | — |
| result_arg_types_test.test | RUN | 0.140512 | 0.351325 | 0.460590 | 0.001108 | 0.001158 | 0.001128 |
| result_arg_n_types_test.test | RUN | 0.154058 | 0.378124 | 0.536476 | 0.001109 | 0.001161 | 0.001190 |
| test_bad_function_call_shared.test | RUN | 0.126808 | 0.318410 | 0.379411 | 0.001218 | 0.001306 | 0.001209 |
| test_bad_function_call_static.test | RUN | 0.121623 | 0.320245 | 0.383642 | 0.001209 | 0.001187 | 0.001072 |
| mixed_cxxstd_shared.test | RUN | 0.135284 | 0.378575 | 0.425030 | 0.001226 | 0.001398 | 0.001311 |
| mixed_cxxstd_static.test | RUN | 0.132440 | 0.379644 | 0.435823 | 0.000935 | 0.001161 | 0.001153 |
| mixed_cxxstd_shared_0x.test | RUN | 0.135113 | 0.383588 | 0.421021 | 0.001270 | 0.001407 | 0.001206 |
| mixed_cxxstd_static_0x.test | RUN | 0.137448 | 0.376192 | 0.432110 | 0.001269 | 0.001359 | 0.001267 |
| mixed_cxxstd_shared_14.test | RUN | 0.134233 | 0.379223 | 0.434504 | 0.001019 | 0.001174 | 0.001234 |
| mixed_cxxstd_static_14.test | RUN | 0.130132 | 0.378844 | 0.432909 | 0.001203 | 0.001227 | 0.001125 |
| return_function_shared.test | RUN | 0.131274 | 0.385323 | 0.418752 | 0.001289 | 0.001416 | 0.001269 |
| return_function_static.test | RUN | 0.130357 | 0.378175 | 0.423351 | 0.001183 | 0.001202 | 0.001004 |
| return_function_shared_0x.test | RUN | 0.135651 | 0.386920 | 0.423037 | 0.001170 | 0.001304 | 0.001187 |
| return_function_static_0x.test | RUN | 0.131965 | 0.383227 | 0.412803 | 0.001090 | 0.001380 | 0.001138 |
| return_function_shared_14.test | RUN | 0.130449 | 0.374406 | 0.423441 | 0.001314 | 0.001268 | 0.001247 |
| return_function_static_14.test | RUN | 0.130551 | 0.382726 | 0.416577 | 0.001172 | 0.001295 | 0.001100 |
| quick.test | RUN | 0.132159 | 0.381477 | 0.415820 | 0.001113 | 0.001248 | 0.001220 |
| issue_42.test | COMPILE | 0.102513 | 0.245884 | 0.288452 | — | — | — |
| fn_eq_bind_test.test | RUN | 0.175870 | 0.525708 | 0.617654 | 0.001312 | 0.001193 | 0.001078 |
| contains_test_no_rtti.test | RUN | 0.159625 | 0.605411 | 0.594691 | 0.001165 | 0.001334 | 0.001375 |
| contains2_test_no_rtti.test | RUN | 0.140252 | 0.438783 | 0.468604 | 0.001086 | 0.001376 | 0.001178 |
| contains3_test.test | RUN | 0.133876 | 0.341872 | 0.401755 | 0.001121 | 0.001153 | 0.001209 |
| contains3_test_no_rtti.test | RUN | 0.099096 | 0.289143 | 0.292039 | 0.000903 | 0.000886 | 0.000876 |
| issue_53.test | COMPILE | 0.078635 | 0.206504 | 0.208523 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.005× | 1.012×, 0.998× | 0.996× |
| clang | 0.971× | 0.975×, 0.968× | 0.992× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| allocator_test.test | 10 | 0.000767s | 0.000769s | 0.000741s | byte equality observed |
| contains2_test.test | 10 | 0.000760s | 0.000770s | 0.000733s | byte equality observed |
| contains2_test_no_rtti.test | 10 | 0.000744s | 0.000743s | 0.000741s | byte equality observed |
| contains3_test.test | 10 | 0.000740s | 0.000744s | 0.000724s | byte equality observed |
| contains3_test_no_rtti.test | 10 | 0.000739s | 0.000754s | 0.000744s | byte equality observed |
| contains_test.test | 10 | 0.000750s | 0.000751s | 0.000741s | byte equality observed |
| contains_test_no_rtti.test | 10 | 0.000739s | 0.000756s | 0.000724s | byte equality observed |
| fn_eq_bind_test.test | 10 | 0.000754s | 0.000749s | 0.000731s | byte equality observed |
| function_arith_cxx98.test | 10 | 0.000759s | 0.000761s | 0.000735s | byte equality observed |
| function_arith_portable.test | 10 | 0.000751s | 0.000752s | 0.000736s | byte equality observed |
| function_n_test.test | 10 | 0.000758s | 0.000737s | 0.000731s | byte equality observed |
| function_ref_cxx98.test | 10 | 0.000742s | 0.000724s | 0.000715s | byte equality observed |
| function_ref_portable.test | 10 | 0.000753s | 0.000725s | 0.000712s | byte equality observed |
| function_test.test | 10 | 0.000787s | 0.000794s | 0.000758s | byte equality observed |
| function_test_no_rtti.test | 10 | 0.000778s | 0.000785s | 0.000760s | byte equality observed |
| lambda_test.test | 10 | 0.000740s | 0.000740s | 0.000728s | byte equality observed |
| mem_fun_cxx98.test | 10 | 0.000740s | 0.000739s | 0.000724s | byte equality observed |
| mem_fun_portable.test | 10 | 0.000765s | 0.000759s | 0.000729s | byte equality observed |
| mixed_cxxstd_shared.test | 10 | 0.000861s | 0.000872s | 0.000782s | byte equality observed |
| mixed_cxxstd_shared_0x.test | 10 | 0.000879s | 0.000884s | 0.000773s | byte equality observed |
| mixed_cxxstd_shared_14.test | 10 | 0.000855s | 0.000854s | 0.000787s | byte equality observed |
| mixed_cxxstd_static.test | 10 | 0.000819s | 0.000828s | 0.000778s | byte equality observed |
| mixed_cxxstd_static_0x.test | 10 | 0.000832s | 0.000833s | 0.000788s | byte equality observed |
| mixed_cxxstd_static_14.test | 10 | 0.000832s | 0.000829s | 0.000770s | byte equality observed |
| nothrow_swap.test | 10 | 0.000831s | 0.000848s | 0.000829s | byte equality observed |
| quick.test | 10 | 0.000850s | 0.000803s | 0.000820s | byte equality observed |
| result_arg_n_types_test.test | 10 | 0.000843s | 0.000845s | 0.000841s | byte equality observed |
| result_arg_types_test.test | 10 | 0.000816s | 0.000843s | 0.000833s | byte equality observed |
| return_function_shared.test | 10 | 0.000864s | 0.000865s | 0.000886s | byte equality observed |
| return_function_shared_0x.test | 10 | 0.000879s | 0.000886s | 0.000883s | byte equality observed |
| return_function_shared_14.test | 10 | 0.000872s | 0.000869s | 0.000863s | byte equality observed |
| return_function_static.test | 10 | 0.000833s | 0.000809s | 0.000818s | byte equality observed |
| return_function_static_0x.test | 10 | 0.000823s | 0.000819s | 0.000837s | byte equality observed |
| return_function_static_14.test | 10 | 0.000829s | 0.000809s | 0.000829s | byte equality observed |
| rvalues_test.test | 10 | 0.000821s | 0.000803s | 0.000842s | byte equality observed |
| stateless_test.test | 10 | 0.000823s | 0.000824s | 0.000822s | byte equality observed |
| std_bind_cxx98.test | 10 | 0.000804s | 0.000802s | 0.000807s | byte equality observed |
| std_bind_portable.test | 10 | 0.000804s | 0.000789s | 0.000800s | byte equality observed |
| sum_avg_cxx98.test | 10 | 0.000803s | 0.000790s | 0.000797s | byte equality observed |
| sum_avg_portable.test | 10 | 0.000800s | 0.000803s | 0.000821s | byte equality observed |
| test_bad_function_call_shared.test | 10 | 0.000893s | 0.000891s | 0.000865s | byte equality observed |
| test_bad_function_call_static.test | 10 | 0.000868s | 0.000861s | 0.000868s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
