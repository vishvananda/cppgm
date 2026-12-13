# libs/function/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| function_test.test | RUN | 0.239174 | 1.376171 | 1.120814 | 0.001263 | 0.001159 | 0.001233 |
| function_test_no_rtti.test | RUN | 0.231408 | 1.375803 | 1.118708 | 0.001184 | 0.001094 | 0.001125 |
| function_n_test.test | RUN | 0.216607 | 1.121546 | 0.939920 | 0.001191 | 0.001477 | 0.001235 |
| allocator_test.test | RUN | 0.170895 | 0.628568 | 0.613692 | 0.001360 | 0.001399 | 0.001228 |
| stateless_test.test | RUN | 0.122794 | 0.332663 | 0.391379 | 0.001019 | 0.001174 | 0.001100 |
| lambda_test.test | RUN | 0.267918 | 0.818478 | 0.833661 | 0.001155 | 0.001229 | 0.001181 |
| function_test_fail1.test | COMPILE_FAIL | 0.094643 | 0.222745 | 0.257497 | — | — | — |
| function_test_fail2.test | COMPILE_FAIL | 0.094788 | 0.219812 | 0.262557 | — | — | — |
| function_30.test | COMPILE | 0.097927 | 0.232983 | 0.274343 | — | — | — |
| function_30_repeat.test | COMPILE | 0.099744 | 0.230999 | 0.282869 | — | — | — |
| function_arith_cxx98.test | RUN | 0.133338 | 0.403532 | 0.426768 | 0.001160 | 0.001165 | 0.001131 |
| function_arith_portable.test | RUN | 0.132111 | 0.374010 | 0.400444 | 0.001277 | 0.001213 | 0.001087 |
| sum_avg_cxx98.test | RUN | 0.130034 | 0.326922 | 0.386055 | 0.001191 | 0.001061 | 0.001169 |
| sum_avg_portable.test | RUN | 0.127724 | 0.296209 | 0.367304 | 0.001242 | 0.001343 | 0.001047 |
| mem_fun_cxx98.test | RUN | 0.153298 | 0.463551 | 0.485242 | 0.001179 | 0.001235 | 0.001187 |
| mem_fun_portable.test | RUN | 0.140721 | 0.416022 | 0.453690 | 0.001069 | 0.001271 | 0.001094 |
| std_bind_cxx98.test | RUN | 0.132567 | 0.386473 | 0.416219 | 0.001072 | 0.001334 | 0.001030 |
| std_bind_portable.test | RUN | 0.129751 | 0.357879 | 0.391274 | 0.001015 | 0.001376 | 0.001037 |
| function_ref_cxx98.test | RUN | 0.120810 | 0.322661 | 0.381295 | 0.000995 | 0.001269 | 0.001107 |
| function_ref_portable.test | RUN | 0.111280 | 0.291722 | 0.362769 | 0.001116 | 0.001373 | 0.001069 |
| contains_test.test | RUN | 0.156945 | 0.629778 | 0.596760 | 0.001145 | 0.001114 | 0.001033 |
| contains2_test.test | RUN | 0.143657 | 0.451761 | 0.463795 | 0.001059 | 0.001335 | 0.001056 |
| nothrow_swap.test | RUN | 0.129990 | 0.420923 | 0.447964 | 0.001129 | 0.001248 | 0.001168 |
| rvalues_test.test | RUN | 0.150110 | 0.513611 | 0.518114 | 0.001097 | 0.001287 | 0.001125 |
| function_typeof_test.test | COMPILE | 0.097809 | 0.223419 | 0.273773 | — | — | — |
| result_arg_types_test.test | RUN | 0.139951 | 0.345355 | 0.465605 | 0.001047 | 0.001316 | 0.001072 |
| result_arg_n_types_test.test | RUN | 0.150142 | 0.391532 | 0.544203 | 0.001083 | 0.001440 | 0.001098 |
| test_bad_function_call_shared.test | RUN | 0.121411 | 0.327664 | 0.381175 | 0.001195 | 0.001327 | 0.001230 |
| test_bad_function_call_static.test | RUN | 0.119383 | 0.327149 | 0.384848 | 0.001100 | 0.001366 | 0.001130 |
| mixed_cxxstd_shared.test | RUN | 0.134900 | 0.387941 | 0.434300 | 0.001192 | 0.001464 | 0.001272 |
| mixed_cxxstd_static.test | RUN | 0.134130 | 0.383785 | 0.444044 | 0.001295 | 0.001267 | 0.001081 |
| mixed_cxxstd_shared_0x.test | RUN | 0.133759 | 0.382466 | 0.425939 | 0.001191 | 0.001527 | 0.001216 |
| mixed_cxxstd_static_0x.test | RUN | 0.133681 | 0.379935 | 0.434653 | 0.001153 | 0.001354 | 0.001080 |
| mixed_cxxstd_shared_14.test | RUN | 0.136755 | 0.386586 | 0.433831 | 0.001172 | 0.001231 | 0.001190 |
| mixed_cxxstd_static_14.test | RUN | 0.132678 | 0.386041 | 0.435122 | 0.001150 | 0.001375 | 0.001077 |
| return_function_shared.test | RUN | 0.132487 | 0.387935 | 0.432857 | 0.001407 | 0.001496 | 0.001236 |
| return_function_static.test | RUN | 0.133647 | 0.391795 | 0.428693 | 0.001069 | 0.001380 | 0.001051 |
| return_function_shared_0x.test | RUN | 0.128243 | 0.387525 | 0.423943 | 0.001126 | 0.001526 | 0.001163 |
| return_function_static_0x.test | RUN | 0.128005 | 0.386695 | 0.425508 | 0.001168 | 0.001301 | 0.001120 |
| return_function_shared_14.test | RUN | 0.129046 | 0.389956 | 0.417089 | 0.001145 | 0.001272 | 0.001308 |
| return_function_static_14.test | RUN | 0.134031 | 0.386977 | 0.426898 | 0.001013 | 0.001266 | 0.001206 |
| quick.test | RUN | 0.126773 | 0.388345 | 0.411976 | 0.001066 | 0.001179 | 0.001234 |
| issue_42.test | COMPILE | 0.098341 | 0.247260 | 0.290410 | — | — | — |
| fn_eq_bind_test.test | RUN | 0.170943 | 0.539746 | 0.619156 | 0.001184 | 0.001356 | 0.001292 |
| contains_test_no_rtti.test | RUN | 0.155269 | 0.613823 | 0.603645 | 0.001363 | 0.001153 | 0.001203 |
| contains2_test_no_rtti.test | RUN | 0.139665 | 0.447020 | 0.473016 | 0.000836 | 0.001298 | 0.000762 |
| contains3_test.test | RUN | 0.126533 | 0.341909 | 0.412104 | 0.000794 | 0.001086 | 0.001227 |
| contains3_test_no_rtti.test | RUN | 0.086657 | 0.285167 | 0.294209 | 0.000860 | 0.000995 | 0.000805 |
| issue_53.test | COMPILE | 0.077187 | 0.195291 | 0.199536 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.999× | 0.996×, 1.003× | 1.007× |
| clang | 0.988× | 1.001×, 0.974× | 1.010× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| allocator_test.test | 10 | 0.000737s | 0.000740s | 0.000730s | byte equality observed |
| contains2_test.test | 10 | 0.000731s | 0.000723s | 0.000730s | byte equality observed |
| contains2_test_no_rtti.test | 10 | 0.000735s | 0.000729s | 0.000731s | byte equality observed |
| contains3_test.test | 10 | 0.000737s | 0.000742s | 0.000731s | byte equality observed |
| contains3_test_no_rtti.test | 10 | 0.000729s | 0.000737s | 0.000724s | byte equality observed |
| contains_test.test | 10 | 0.000734s | 0.000745s | 0.000725s | byte equality observed |
| contains_test_no_rtti.test | 10 | 0.000722s | 0.000737s | 0.000746s | byte equality observed |
| fn_eq_bind_test.test | 10 | 0.000721s | 0.000733s | 0.000730s | byte equality observed |
| function_arith_cxx98.test | 10 | 0.000743s | 0.000751s | 0.000735s | byte equality observed |
| function_arith_portable.test | 10 | 0.000732s | 0.000740s | 0.000743s | byte equality observed |
| function_n_test.test | 10 | 0.000748s | 0.000738s | 0.000748s | byte equality observed |
| function_ref_cxx98.test | 10 | 0.000703s | 0.000714s | 0.000715s | byte equality observed |
| function_ref_portable.test | 10 | 0.000709s | 0.000706s | 0.000708s | byte equality observed |
| function_test.test | 10 | 0.000769s | 0.000769s | 0.000771s | byte equality observed |
| function_test_no_rtti.test | 10 | 0.000763s | 0.000756s | 0.000766s | byte equality observed |
| lambda_test.test | 10 | 0.000737s | 0.000724s | 0.000722s | byte equality observed |
| mem_fun_cxx98.test | 10 | 0.000743s | 0.000773s | 0.000719s | byte equality observed |
| mem_fun_portable.test | 10 | 0.000763s | 0.000804s | 0.000713s | byte equality observed |
| mixed_cxxstd_shared.test | 10 | 0.000822s | 0.000834s | 0.000773s | byte equality observed |
| mixed_cxxstd_shared_0x.test | 10 | 0.000852s | 0.000863s | 0.000786s | byte equality observed |
| mixed_cxxstd_shared_14.test | 10 | 0.000862s | 0.000877s | 0.000765s | byte equality observed |
| mixed_cxxstd_static.test | 10 | 0.000812s | 0.000802s | 0.000750s | byte equality observed |
| mixed_cxxstd_static_0x.test | 10 | 0.000810s | 0.000806s | 0.000794s | byte equality observed |
| mixed_cxxstd_static_14.test | 10 | 0.000804s | 0.000791s | 0.000818s | byte equality observed |
| nothrow_swap.test | 10 | 0.000814s | 0.000816s | 0.000818s | byte equality observed |
| quick.test | 10 | 0.000822s | 0.000790s | 0.000804s | byte equality observed |
| result_arg_n_types_test.test | 10 | 0.000813s | 0.000797s | 0.000786s | byte equality observed |
| result_arg_types_test.test | 10 | 0.000781s | 0.000791s | 0.000811s | byte equality observed |
| return_function_shared.test | 10 | 0.000845s | 0.000842s | 0.000859s | byte equality observed |
| return_function_shared_0x.test | 10 | 0.000828s | 0.000853s | 0.000824s | byte equality observed |
| return_function_shared_14.test | 10 | 0.000832s | 0.000855s | 0.000852s | byte equality observed |
| return_function_static.test | 10 | 0.000808s | 0.000827s | 0.000797s | byte equality observed |
| return_function_static_0x.test | 10 | 0.000830s | 0.000821s | 0.000797s | byte equality observed |
| return_function_static_14.test | 10 | 0.000811s | 0.000831s | 0.000826s | byte equality observed |
| rvalues_test.test | 10 | 0.000818s | 0.000814s | 0.000807s | byte equality observed |
| stateless_test.test | 10 | 0.000820s | 0.000804s | 0.000789s | byte equality observed |
| std_bind_cxx98.test | 10 | 0.000799s | 0.000775s | 0.000779s | byte equality observed |
| std_bind_portable.test | 10 | 0.000791s | 0.000757s | 0.000770s | byte equality observed |
| sum_avg_cxx98.test | 10 | 0.000787s | 0.000788s | 0.000752s | byte equality observed |
| sum_avg_portable.test | 10 | 0.000785s | 0.000758s | 0.000786s | byte equality observed |
| test_bad_function_call_shared.test | 10 | 0.000848s | 0.000865s | 0.000879s | byte equality observed |
| test_bad_function_call_static.test | 10 | 0.000816s | 0.000818s | 0.000854s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
