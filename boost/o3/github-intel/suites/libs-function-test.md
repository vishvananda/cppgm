# libs/function/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| function_test.test | RUN | 0.240191 | 1.354997 | 1.140041 | 0.001110 | 0.001286 | 0.001055 |
| function_test_no_rtti.test | RUN | 0.237763 | 1.346277 | 1.133898 | 0.001369 | 0.001542 | 0.001153 |
| function_n_test.test | RUN | 0.221836 | 1.115942 | 0.947886 | 0.001398 | 0.001362 | 0.001338 |
| allocator_test.test | RUN | 0.176777 | 0.615274 | 0.617862 | 0.001286 | 0.001495 | 0.001219 |
| stateless_test.test | RUN | 0.129327 | 0.326367 | 0.398364 | 0.001249 | 0.001246 | 0.001209 |
| lambda_test.test | RUN | 0.272880 | 0.793068 | 0.849202 | 0.001379 | 0.001228 | 0.001174 |
| function_test_fail1.test | COMPILE_FAIL | 0.095983 | 0.215643 | 0.265018 | — | — | — |
| function_test_fail2.test | COMPILE_FAIL | 0.100067 | 0.220636 | 0.267038 | — | — | — |
| function_30.test | COMPILE | 0.099927 | 0.233427 | 0.279062 | — | — | — |
| function_30_repeat.test | COMPILE | 0.100514 | 0.229170 | 0.277420 | — | — | — |
| function_arith_cxx98.test | RUN | 0.135193 | 0.398013 | 0.425934 | 0.001477 | 0.001288 | 0.001188 |
| function_arith_portable.test | RUN | 0.130864 | 0.373892 | 0.407015 | 0.001169 | 0.001319 | 0.001220 |
| sum_avg_cxx98.test | RUN | 0.125056 | 0.323475 | 0.383143 | 0.001151 | 0.001256 | 0.001245 |
| sum_avg_portable.test | RUN | 0.128077 | 0.298040 | 0.376815 | 0.001264 | 0.001498 | 0.001384 |
| mem_fun_cxx98.test | RUN | 0.149086 | 0.467317 | 0.489358 | 0.001482 | 0.001423 | 0.001180 |
| mem_fun_portable.test | RUN | 0.141022 | 0.422711 | 0.457192 | 0.001149 | 0.001232 | 0.001205 |
| std_bind_cxx98.test | RUN | 0.133923 | 0.388411 | 0.424619 | 0.001185 | 0.001397 | 0.001208 |
| std_bind_portable.test | RUN | 0.138082 | 0.359099 | 0.390052 | 0.001266 | 0.001342 | 0.001195 |
| function_ref_cxx98.test | RUN | 0.128788 | 0.317079 | 0.378974 | 0.001297 | 0.001291 | 0.001174 |
| function_ref_portable.test | RUN | 0.126256 | 0.290839 | 0.358720 | 0.001261 | 0.001245 | 0.001163 |
| contains_test.test | RUN | 0.160309 | 0.632987 | 0.595709 | 0.001278 | 0.001312 | 0.001257 |
| contains2_test.test | RUN | 0.147041 | 0.448465 | 0.459049 | 0.001345 | 0.001408 | 0.001087 |
| nothrow_swap.test | RUN | 0.141863 | 0.429504 | 0.444145 | 0.001348 | 0.001395 | 0.001104 |
| rvalues_test.test | RUN | 0.155825 | 0.504175 | 0.509316 | 0.001390 | 0.001158 | 0.001236 |
| function_typeof_test.test | COMPILE | 0.099391 | 0.225413 | 0.262761 | — | — | — |
| result_arg_types_test.test | RUN | 0.147839 | 0.358781 | 0.448537 | 0.001196 | 0.001250 | 0.001136 |
| result_arg_n_types_test.test | RUN | 0.161920 | 0.390887 | 0.542791 | 0.001299 | 0.001616 | 0.001293 |
| test_bad_function_call_shared.test | RUN | 0.133806 | 0.317673 | 0.392603 | 0.001407 | 0.001542 | 0.001301 |
| test_bad_function_call_static.test | RUN | 0.127966 | 0.320287 | 0.389898 | 0.001225 | 0.001462 | 0.001194 |
| mixed_cxxstd_shared.test | RUN | 0.137403 | 0.392222 | 0.432331 | 0.001069 | 0.001541 | 0.001356 |
| mixed_cxxstd_static.test | RUN | 0.138182 | 0.384117 | 0.434236 | 0.001189 | 0.001267 | 0.001155 |
| mixed_cxxstd_shared_0x.test | RUN | 0.136279 | 0.387622 | 0.433820 | 0.001366 | 0.001599 | 0.001359 |
| mixed_cxxstd_static_0x.test | RUN | 0.139819 | 0.384101 | 0.438699 | 0.001449 | 0.001405 | 0.001108 |
| mixed_cxxstd_shared_14.test | RUN | 0.137689 | 0.385893 | 0.436340 | 0.001218 | 0.001502 | 0.001237 |
| mixed_cxxstd_static_14.test | RUN | 0.135778 | 0.387909 | 0.436850 | 0.001280 | 0.001454 | 0.001262 |
| return_function_shared.test | RUN | 0.134818 | 0.391211 | 0.423566 | 0.001369 | 0.001273 | 0.001304 |
| return_function_static.test | RUN | 0.134355 | 0.390928 | 0.422301 | 0.001212 | 0.001299 | 0.001157 |
| return_function_shared_0x.test | RUN | 0.143008 | 0.387328 | 0.424770 | 0.001280 | 0.001645 | 0.001334 |
| return_function_static_0x.test | RUN | 0.132965 | 0.388438 | 0.419338 | 0.001275 | 0.001369 | 0.001320 |
| return_function_shared_14.test | RUN | 0.135237 | 0.390431 | 0.432808 | 0.001287 | 0.001271 | 0.001283 |
| return_function_static_14.test | RUN | 0.130673 | 0.389860 | 0.429467 | 0.001157 | 0.001329 | 0.001308 |
| quick.test | RUN | 0.144134 | 0.390932 | 0.424299 | 0.001194 | 0.001507 | 0.001175 |
| issue_42.test | COMPILE | 0.106494 | 0.252774 | 0.285725 | — | — | — |
| fn_eq_bind_test.test | RUN | 0.180679 | 0.535981 | 0.622538 | 0.001179 | 0.001389 | 0.001333 |
| contains_test_no_rtti.test | RUN | 0.164960 | 0.620767 | 0.605987 | 0.001351 | 0.001292 | 0.001126 |
| contains2_test_no_rtti.test | RUN | 0.143699 | 0.444825 | 0.476465 | 0.001242 | 0.001211 | 0.001061 |
| contains3_test.test | RUN | 0.133998 | 0.345121 | 0.412095 | 0.000963 | 0.001272 | 0.001218 |
| contains3_test_no_rtti.test | RUN | 0.106832 | 0.294428 | 0.295716 | 0.000981 | 0.000966 | 0.000919 |
| issue_53.test | COMPILE | 0.096362 | 0.195215 | 0.202845 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.994× | 0.997×, 0.991× | 1.011× |
| clang | 0.982× | 0.978×, 0.985× | 0.990× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| allocator_test.test | 10 | 0.000768s | 0.000761s | 0.000740s | byte equality observed |
| contains2_test.test | 10 | 0.000753s | 0.000757s | 0.000746s | byte equality observed |
| contains2_test_no_rtti.test | 10 | 0.000736s | 0.000751s | 0.000736s | byte equality observed |
| contains3_test.test | 10 | 0.000736s | 0.000752s | 0.000740s | byte equality observed |
| contains3_test_no_rtti.test | 10 | 0.000735s | 0.000751s | 0.000733s | byte equality observed |
| contains_test.test | 10 | 0.000743s | 0.000735s | 0.000734s | byte equality observed |
| contains_test_no_rtti.test | 10 | 0.000734s | 0.000748s | 0.000740s | byte equality observed |
| fn_eq_bind_test.test | 10 | 0.000750s | 0.000763s | 0.000737s | byte equality observed |
| function_arith_cxx98.test | 10 | 0.000768s | 0.000758s | 0.000759s | byte equality observed |
| function_arith_portable.test | 10 | 0.000746s | 0.000762s | 0.000761s | byte equality observed |
| function_n_test.test | 10 | 0.000750s | 0.000760s | 0.000758s | byte equality observed |
| function_ref_cxx98.test | 10 | 0.000726s | 0.000728s | 0.000727s | byte equality observed |
| function_ref_portable.test | 10 | 0.000734s | 0.000737s | 0.000736s | byte equality observed |
| function_test.test | 10 | 0.000793s | 0.000789s | 0.000787s | byte equality observed |
| function_test_no_rtti.test | 10 | 0.000791s | 0.000773s | 0.000784s | byte equality observed |
| lambda_test.test | 10 | 0.000774s | 0.000747s | 0.000753s | byte equality observed |
| mem_fun_cxx98.test | 10 | 0.000800s | 0.000752s | 0.000757s | byte equality observed |
| mem_fun_portable.test | 10 | 0.000835s | 0.000778s | 0.000735s | byte equality observed |
| mixed_cxxstd_shared.test | 10 | 0.000879s | 0.000820s | 0.000803s | byte equality observed |
| mixed_cxxstd_shared_0x.test | 10 | 0.000886s | 0.000876s | 0.000801s | byte equality observed |
| mixed_cxxstd_shared_14.test | 10 | 0.000873s | 0.000888s | 0.000859s | byte equality observed |
| mixed_cxxstd_static.test | 10 | 0.000837s | 0.000827s | 0.000840s | byte equality observed |
| mixed_cxxstd_static_0x.test | 10 | 0.000838s | 0.000800s | 0.000826s | byte equality observed |
| mixed_cxxstd_static_14.test | 10 | 0.000826s | 0.000832s | 0.000830s | byte equality observed |
| nothrow_swap.test | 10 | 0.000831s | 0.000835s | 0.000856s | byte equality observed |
| quick.test | 10 | 0.000840s | 0.000821s | 0.000803s | byte equality observed |
| result_arg_n_types_test.test | 10 | 0.000829s | 0.000802s | 0.000840s | byte equality observed |
| result_arg_types_test.test | 10 | 0.000806s | 0.000811s | 0.000811s | byte equality observed |
| return_function_shared.test | 10 | 0.000882s | 0.000846s | 0.000878s | byte equality observed |
| return_function_shared_0x.test | 10 | 0.000877s | 0.000849s | 0.000883s | byte equality observed |
| return_function_shared_14.test | 10 | 0.000877s | 0.000844s | 0.000869s | byte equality observed |
| return_function_static.test | 10 | 0.000832s | 0.000822s | 0.000832s | byte equality observed |
| return_function_static_0x.test | 10 | 0.000815s | 0.000825s | 0.000822s | byte equality observed |
| return_function_static_14.test | 10 | 0.000840s | 0.000807s | 0.000830s | byte equality observed |
| rvalues_test.test | 10 | 0.000824s | 0.000810s | 0.000831s | byte equality observed |
| stateless_test.test | 10 | 0.000807s | 0.000808s | 0.000804s | byte equality observed |
| std_bind_cxx98.test | 10 | 0.000822s | 0.000792s | 0.000783s | byte equality observed |
| std_bind_portable.test | 10 | 0.000800s | 0.000782s | 0.000796s | byte equality observed |
| sum_avg_cxx98.test | 10 | 0.000813s | 0.000810s | 0.000801s | byte equality observed |
| sum_avg_portable.test | 10 | 0.000786s | 0.000790s | 0.000785s | byte equality observed |
| test_bad_function_call_shared.test | 10 | 0.000901s | 0.000861s | 0.000874s | byte equality observed |
| test_bad_function_call_static.test | 10 | 0.000816s | 0.000843s | 0.000858s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
