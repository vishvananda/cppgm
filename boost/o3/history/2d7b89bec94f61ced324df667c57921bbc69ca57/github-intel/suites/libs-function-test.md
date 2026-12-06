# libs/function/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| function_test.test | RUN | 0.237292 | 1.368949 | 1.163860 | 0.001185 | 0.001334 | 0.001460 |
| function_test_no_rtti.test | RUN | 0.235873 | 1.367460 | 1.169054 | 0.000928 | 0.001395 | 0.001357 |
| function_n_test.test | RUN | 0.223284 | 1.113571 | 0.980276 | 0.001381 | 0.001519 | 0.001392 |
| allocator_test.test | RUN | 0.172968 | 0.631959 | 0.636565 | 0.001495 | 0.001546 | 0.001373 |
| stateless_test.test | RUN | 0.126597 | 0.325825 | 0.410995 | 0.001203 | 0.001432 | 0.001408 |
| lambda_test.test | RUN | 0.273721 | 0.801879 | 0.886754 | 0.001139 | 0.001107 | 0.001440 |
| function_test_fail1.test | COMPILE_FAIL | 0.096622 | 0.217993 | 0.277384 | — | — | — |
| function_test_fail2.test | COMPILE_FAIL | 0.098964 | 0.218380 | 0.275108 | — | — | — |
| function_30.test | COMPILE | 0.096005 | 0.229218 | 0.285618 | — | — | — |
| function_30_repeat.test | COMPILE | 0.097877 | 0.231891 | 0.291641 | — | — | — |
| function_arith_cxx98.test | RUN | 0.134927 | 0.400107 | 0.434775 | 0.001285 | 0.001192 | 0.001363 |
| function_arith_portable.test | RUN | 0.130673 | 0.372273 | 0.413980 | 0.001200 | 0.001292 | 0.001460 |
| sum_avg_cxx98.test | RUN | 0.122376 | 0.325340 | 0.388161 | 0.001254 | 0.001066 | 0.001381 |
| sum_avg_portable.test | RUN | 0.129309 | 0.295514 | 0.382963 | 0.001179 | 0.001479 | 0.001311 |
| mem_fun_cxx98.test | RUN | 0.150065 | 0.462625 | 0.491446 | 0.001602 | 0.001244 | 0.001548 |
| mem_fun_portable.test | RUN | 0.140860 | 0.423119 | 0.463395 | 0.001310 | 0.001273 | 0.001166 |
| std_bind_cxx98.test | RUN | 0.133298 | 0.387496 | 0.435997 | 0.001236 | 0.001451 | 0.001493 |
| std_bind_portable.test | RUN | 0.138080 | 0.352395 | 0.400501 | 0.001368 | 0.001434 | 0.001492 |
| function_ref_cxx98.test | RUN | 0.128290 | 0.321329 | 0.389185 | 0.001201 | 0.001179 | 0.001329 |
| function_ref_portable.test | RUN | 0.125119 | 0.295484 | 0.372128 | 0.001327 | 0.001286 | 0.001241 |
| contains_test.test | RUN | 0.160750 | 0.616107 | 0.616161 | 0.001218 | 0.001374 | 0.001351 |
| contains2_test.test | RUN | 0.144324 | 0.448636 | 0.468676 | 0.001329 | 0.001475 | 0.001300 |
| nothrow_swap.test | RUN | 0.140580 | 0.425926 | 0.456414 | 0.001237 | 0.001404 | 0.001353 |
| rvalues_test.test | RUN | 0.151399 | 0.510848 | 0.511236 | 0.001253 | 0.001385 | 0.001290 |
| function_typeof_test.test | COMPILE | 0.102340 | 0.226836 | 0.280129 | — | — | — |
| result_arg_types_test.test | RUN | 0.144248 | 0.348638 | 0.474047 | 0.001225 | 0.001253 | 0.001406 |
| result_arg_n_types_test.test | RUN | 0.158235 | 0.382854 | 0.566088 | 0.001241 | 0.001456 | 0.001406 |
| test_bad_function_call_shared.test | RUN | 0.128328 | 0.319671 | 0.406443 | 0.001463 | 0.001576 | 0.001778 |
| test_bad_function_call_static.test | RUN | 0.129960 | 0.319785 | 0.391691 | 0.001270 | 0.001236 | 0.001339 |
| mixed_cxxstd_shared.test | RUN | 0.136946 | 0.387031 | 0.452190 | 0.001365 | 0.001398 | 0.001523 |
| mixed_cxxstd_static.test | RUN | 0.134305 | 0.381312 | 0.453918 | 0.001092 | 0.001087 | 0.001407 |
| mixed_cxxstd_shared_0x.test | RUN | 0.136861 | 0.385568 | 0.437985 | 0.001301 | 0.001438 | 0.001412 |
| mixed_cxxstd_static_0x.test | RUN | 0.138415 | 0.382708 | 0.442445 | 0.001192 | 0.001641 | 0.001300 |
| mixed_cxxstd_shared_14.test | RUN | 0.137256 | 0.385104 | 0.444450 | 0.001283 | 0.001559 | 0.001289 |
| mixed_cxxstd_static_14.test | RUN | 0.137750 | 0.385886 | 0.450593 | 0.001343 | 0.001525 | 0.001350 |
| return_function_shared.test | RUN | 0.134865 | 0.389786 | 0.442890 | 0.001375 | 0.001239 | 0.001275 |
| return_function_static.test | RUN | 0.139858 | 0.389779 | 0.435125 | 0.001176 | 0.001214 | 0.001320 |
| return_function_shared_0x.test | RUN | 0.132136 | 0.390091 | 0.444727 | 0.001151 | 0.001724 | 0.001498 |
| return_function_static_0x.test | RUN | 0.136700 | 0.389701 | 0.421707 | 0.001202 | 0.001513 | 0.001498 |
| return_function_shared_14.test | RUN | 0.132347 | 0.394545 | 0.443204 | 0.001299 | 0.001580 | 0.001398 |
| return_function_static_14.test | RUN | 0.132547 | 0.386729 | 0.437227 | 0.001276 | 0.001444 | 0.001399 |
| quick.test | RUN | 0.139018 | 0.389143 | 0.418356 | 0.001212 | 0.001266 | 0.001473 |
| issue_42.test | COMPILE | 0.104790 | 0.246431 | 0.295615 | — | — | — |
| fn_eq_bind_test.test | RUN | 0.180628 | 0.540030 | 0.641592 | 0.001187 | 0.001366 | 0.001398 |
| contains_test_no_rtti.test | RUN | 0.158763 | 0.609801 | 0.614514 | 0.001258 | 0.001137 | 0.001189 |
| contains2_test_no_rtti.test | RUN | 0.140292 | 0.452938 | 0.480274 | 0.001370 | 0.001184 | 0.000875 |
| contains3_test.test | RUN | 0.134235 | 0.347230 | 0.421483 | 0.000886 | 0.001377 | 0.001527 |
| contains3_test_no_rtti.test | RUN | 0.108660 | 0.286864 | 0.290994 | 0.000948 | 0.000955 | 0.001065 |
| issue_53.test | COMPILE | 0.097966 | 0.202236 | 0.212611 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.004× | 0.993×, 1.014× | 1.014× |
| clang | 0.971× | 0.982×, 0.960× | 1.002× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| allocator_test.test | 10 | 0.000766s | 0.000770s | 0.000762s | byte equality observed |
| contains2_test.test | 10 | 0.000758s | 0.000762s | 0.000750s | byte equality observed |
| contains2_test_no_rtti.test | 10 | 0.000756s | 0.000757s | 0.000751s | byte equality observed |
| contains3_test.test | 10 | 0.000764s | 0.000757s | 0.000740s | byte equality observed |
| contains3_test_no_rtti.test | 10 | 0.000758s | 0.000752s | 0.000728s | byte equality observed |
| contains_test.test | 10 | 0.000755s | 0.000758s | 0.000749s | byte equality observed |
| contains_test_no_rtti.test | 10 | 0.000767s | 0.000750s | 0.000743s | byte equality observed |
| fn_eq_bind_test.test | 10 | 0.000748s | 0.000753s | 0.000737s | byte equality observed |
| function_arith_cxx98.test | 10 | 0.000767s | 0.000773s | 0.000738s | byte equality observed |
| function_arith_portable.test | 10 | 0.000775s | 0.000778s | 0.000738s | byte equality observed |
| function_n_test.test | 10 | 0.000771s | 0.000763s | 0.000747s | byte equality observed |
| function_ref_cxx98.test | 10 | 0.000741s | 0.000740s | 0.000713s | byte equality observed |
| function_ref_portable.test | 10 | 0.000740s | 0.000746s | 0.000713s | byte equality observed |
| function_test.test | 10 | 0.000800s | 0.000801s | 0.000773s | byte equality observed |
| function_test_no_rtti.test | 10 | 0.000830s | 0.000806s | 0.000768s | byte equality observed |
| lambda_test.test | 10 | 0.000800s | 0.000810s | 0.000736s | byte equality observed |
| mem_fun_cxx98.test | 10 | 0.000821s | 0.000800s | 0.000733s | byte equality observed |
| mem_fun_portable.test | 10 | 0.000815s | 0.000826s | 0.000727s | byte equality observed |
| mixed_cxxstd_shared.test | 10 | 0.000878s | 0.000898s | 0.000817s | byte equality observed |
| mixed_cxxstd_shared_0x.test | 10 | 0.000889s | 0.000899s | 0.000808s | byte equality observed |
| mixed_cxxstd_shared_14.test | 10 | 0.000895s | 0.000879s | 0.000836s | byte equality observed |
| mixed_cxxstd_static.test | 10 | 0.000845s | 0.000839s | 0.000816s | byte equality observed |
| mixed_cxxstd_static_0x.test | 10 | 0.000843s | 0.000841s | 0.000842s | byte equality observed |
| mixed_cxxstd_static_14.test | 10 | 0.000835s | 0.000858s | 0.000830s | byte equality observed |
| nothrow_swap.test | 10 | 0.000817s | 0.000825s | 0.000858s | byte equality observed |
| quick.test | 10 | 0.000822s | 0.000841s | 0.000837s | byte equality observed |
| result_arg_n_types_test.test | 10 | 0.000806s | 0.000849s | 0.000838s | byte equality observed |
| result_arg_types_test.test | 10 | 0.000843s | 0.000847s | 0.000850s | byte equality observed |
| return_function_shared.test | 10 | 0.000904s | 0.000871s | 0.000881s | byte equality observed |
| return_function_shared_0x.test | 10 | 0.000913s | 0.000896s | 0.000873s | byte equality observed |
| return_function_shared_14.test | 10 | 0.000868s | 0.000887s | 0.000895s | byte equality observed |
| return_function_static.test | 10 | 0.000847s | 0.000848s | 0.000798s | byte equality observed |
| return_function_static_0x.test | 10 | 0.000842s | 0.000844s | 0.000811s | byte equality observed |
| return_function_static_14.test | 10 | 0.000845s | 0.000814s | 0.000840s | byte equality observed |
| rvalues_test.test | 10 | 0.000827s | 0.000817s | 0.000842s | byte equality observed |
| stateless_test.test | 10 | 0.000828s | 0.000820s | 0.000826s | byte equality observed |
| std_bind_cxx98.test | 10 | 0.000812s | 0.000830s | 0.000816s | byte equality observed |
| std_bind_portable.test | 10 | 0.000804s | 0.000813s | 0.000796s | byte equality observed |
| sum_avg_cxx98.test | 10 | 0.000801s | 0.000821s | 0.000801s | byte equality observed |
| sum_avg_portable.test | 10 | 0.000803s | 0.000797s | 0.000821s | byte equality observed |
| test_bad_function_call_shared.test | 10 | 0.000882s | 0.000886s | 0.000877s | byte equality observed |
| test_bad_function_call_static.test | 10 | 0.000855s | 0.000839s | 0.000900s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
