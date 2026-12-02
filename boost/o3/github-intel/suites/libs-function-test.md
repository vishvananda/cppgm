# libs/function/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| function_test.test | RUN | 0.242087 | 1.347342 | 1.104525 | 0.001229 | 0.001255 | 0.001129 |
| function_test_no_rtti.test | RUN | 0.236171 | 1.320295 | 1.103060 | 0.001292 | 0.001352 | 0.001058 |
| function_n_test.test | RUN | 0.215056 | 1.095917 | 0.929993 | 0.001292 | 0.001332 | 0.001278 |
| allocator_test.test | RUN | 0.173611 | 0.610613 | 0.608010 | 0.001407 | 0.001412 | 0.001169 |
| stateless_test.test | RUN | 0.125485 | 0.324551 | 0.377858 | 0.001177 | 0.001248 | 0.001080 |
| lambda_test.test | RUN | 0.270328 | 0.800922 | 0.833794 | 0.001181 | 0.001230 | 0.001209 |
| function_test_fail1.test | COMPILE_FAIL | 0.096368 | 0.215666 | 0.259230 | — | — | — |
| function_test_fail2.test | COMPILE_FAIL | 0.097473 | 0.220319 | 0.259693 | — | — | — |
| function_30.test | COMPILE | 0.100515 | 0.227660 | 0.268147 | — | — | — |
| function_30_repeat.test | COMPILE | 0.093031 | 0.233116 | 0.275264 | — | — | — |
| function_arith_cxx98.test | RUN | 0.131931 | 0.395768 | 0.420298 | 0.001431 | 0.001163 | 0.001202 |
| function_arith_portable.test | RUN | 0.128858 | 0.368279 | 0.399312 | 0.000935 | 0.001162 | 0.001154 |
| sum_avg_cxx98.test | RUN | 0.125948 | 0.314690 | 0.376971 | 0.000777 | 0.001115 | 0.001154 |
| sum_avg_portable.test | RUN | 0.128306 | 0.294103 | 0.365482 | 0.001249 | 0.001263 | 0.001126 |
| mem_fun_cxx98.test | RUN | 0.145006 | 0.461637 | 0.473669 | 0.001353 | 0.001194 | 0.001080 |
| mem_fun_portable.test | RUN | 0.140511 | 0.419539 | 0.441014 | 0.001169 | 0.001340 | 0.001088 |
| std_bind_cxx98.test | RUN | 0.134721 | 0.377116 | 0.403354 | 0.000964 | 0.001140 | 0.001060 |
| std_bind_portable.test | RUN | 0.131479 | 0.358477 | 0.380590 | 0.001133 | 0.001278 | 0.001096 |
| function_ref_cxx98.test | RUN | 0.125589 | 0.320398 | 0.371190 | 0.001290 | 0.001182 | 0.001081 |
| function_ref_portable.test | RUN | 0.121296 | 0.288834 | 0.345113 | 0.001092 | 0.001106 | 0.001079 |
| contains_test.test | RUN | 0.159796 | 0.621222 | 0.592736 | 0.001196 | 0.001403 | 0.001165 |
| contains2_test.test | RUN | 0.141279 | 0.447359 | 0.452356 | 0.001139 | 0.001346 | 0.001087 |
| nothrow_swap.test | RUN | 0.132464 | 0.414431 | 0.434929 | 0.001269 | 0.001249 | 0.001150 |
| rvalues_test.test | RUN | 0.152830 | 0.507925 | 0.501447 | 0.001154 | 0.001235 | 0.001089 |
| function_typeof_test.test | COMPILE | 0.096597 | 0.215989 | 0.272154 | — | — | — |
| result_arg_types_test.test | RUN | 0.142474 | 0.348938 | 0.456868 | 0.001112 | 0.001190 | 0.001101 |
| result_arg_n_types_test.test | RUN | 0.156639 | 0.381795 | 0.536285 | 0.001216 | 0.001301 | 0.001296 |
| test_bad_function_call_shared.test | RUN | 0.123202 | 0.322612 | 0.376668 | 0.001400 | 0.001412 | 0.001263 |
| test_bad_function_call_static.test | RUN | 0.124779 | 0.316378 | 0.377880 | 0.001199 | 0.001443 | 0.001199 |
| mixed_cxxstd_shared.test | RUN | 0.137404 | 0.378872 | 0.420113 | 0.001422 | 0.001281 | 0.001299 |
| mixed_cxxstd_static.test | RUN | 0.134142 | 0.381865 | 0.431877 | 0.001172 | 0.001147 | 0.000820 |
| mixed_cxxstd_shared_0x.test | RUN | 0.132522 | 0.378986 | 0.417743 | 0.001216 | 0.001343 | 0.001277 |
| mixed_cxxstd_static_0x.test | RUN | 0.137055 | 0.381634 | 0.429811 | 0.001276 | 0.001234 | 0.001186 |
| mixed_cxxstd_shared_14.test | RUN | 0.134043 | 0.381362 | 0.420724 | 0.001247 | 0.001193 | 0.001207 |
| mixed_cxxstd_static_14.test | RUN | 0.132407 | 0.382315 | 0.424723 | 0.001076 | 0.001140 | 0.001055 |
| return_function_shared.test | RUN | 0.129400 | 0.383277 | 0.414131 | 0.001243 | 0.001417 | 0.001212 |
| return_function_static.test | RUN | 0.130979 | 0.382784 | 0.417265 | 0.001254 | 0.001341 | 0.001178 |
| return_function_shared_0x.test | RUN | 0.130051 | 0.386609 | 0.414943 | 0.001251 | 0.001439 | 0.001195 |
| return_function_static_0x.test | RUN | 0.128455 | 0.384793 | 0.417984 | 0.001144 | 0.001286 | 0.001220 |
| return_function_shared_14.test | RUN | 0.127569 | 0.384929 | 0.411106 | 0.001295 | 0.001387 | 0.001193 |
| return_function_static_14.test | RUN | 0.126033 | 0.384828 | 0.420707 | 0.001247 | 0.001366 | 0.001191 |
| quick.test | RUN | 0.135568 | 0.384563 | 0.401509 | 0.001101 | 0.001356 | 0.001106 |
| issue_42.test | COMPILE | 0.101233 | 0.247665 | 0.276451 | — | — | — |
| fn_eq_bind_test.test | RUN | 0.176515 | 0.521280 | 0.608026 | 0.001123 | 0.001243 | 0.001250 |
| contains_test_no_rtti.test | RUN | 0.157161 | 0.602984 | 0.585406 | 0.001393 | 0.000863 | 0.001081 |
| contains2_test_no_rtti.test | RUN | 0.140264 | 0.446320 | 0.455468 | 0.001062 | 0.001289 | 0.001142 |
| contains3_test.test | RUN | 0.130638 | 0.339235 | 0.404510 | 0.000816 | 0.001247 | 0.001026 |
| contains3_test_no_rtti.test | RUN | 0.088284 | 0.303769 | 0.271886 | 0.001068 | 0.000922 | 0.000820 |
| issue_53.test | COMPILE | 0.078256 | 0.201251 | 0.194994 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.991× | 1.001×, 0.982× | 0.986× |
| clang | 0.984× | 1.003×, 0.965× | 1.018× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| allocator_test.test | 10 | 0.000759s | 0.000765s | 0.000763s | byte equality observed |
| contains2_test.test | 10 | 0.000756s | 0.000746s | 0.000753s | byte equality observed |
| contains2_test_no_rtti.test | 10 | 0.000731s | 0.000742s | 0.000750s | byte equality observed |
| contains3_test.test | 10 | 0.000739s | 0.000739s | 0.000759s | byte equality observed |
| contains3_test_no_rtti.test | 10 | 0.000735s | 0.000739s | 0.000736s | byte equality observed |
| contains_test.test | 10 | 0.000743s | 0.000752s | 0.000765s | byte equality observed |
| contains_test_no_rtti.test | 10 | 0.000740s | 0.000745s | 0.000761s | byte equality observed |
| fn_eq_bind_test.test | 10 | 0.000745s | 0.000753s | 0.000743s | byte equality observed |
| function_arith_cxx98.test | 10 | 0.000754s | 0.000753s | 0.000767s | byte equality observed |
| function_arith_portable.test | 10 | 0.000744s | 0.000768s | 0.000749s | byte equality observed |
| function_n_test.test | 10 | 0.000760s | 0.000762s | 0.000747s | byte equality observed |
| function_ref_cxx98.test | 10 | 0.000738s | 0.000735s | 0.000735s | byte equality observed |
| function_ref_portable.test | 10 | 0.000741s | 0.000727s | 0.000747s | byte equality observed |
| function_test.test | 10 | 0.000797s | 0.000798s | 0.000786s | byte equality observed |
| function_test_no_rtti.test | 10 | 0.000804s | 0.000799s | 0.000792s | byte equality observed |
| lambda_test.test | 10 | 0.000768s | 0.000770s | 0.000759s | byte equality observed |
| mem_fun_cxx98.test | 10 | 0.000792s | 0.000833s | 0.000737s | byte equality observed |
| mem_fun_portable.test | 10 | 0.000803s | 0.000808s | 0.000732s | byte equality observed |
| mixed_cxxstd_shared.test | 10 | 0.000881s | 0.000848s | 0.000790s | byte equality observed |
| mixed_cxxstd_shared_0x.test | 10 | 0.000875s | 0.000874s | 0.000808s | byte equality observed |
| mixed_cxxstd_shared_14.test | 10 | 0.000872s | 0.000843s | 0.000877s | byte equality observed |
| mixed_cxxstd_static.test | 10 | 0.000841s | 0.000832s | 0.000876s | byte equality observed |
| mixed_cxxstd_static_0x.test | 10 | 0.000844s | 0.000831s | 0.000840s | byte equality observed |
| mixed_cxxstd_static_14.test | 10 | 0.000831s | 0.000808s | 0.000821s | byte equality observed |
| nothrow_swap.test | 10 | 0.000825s | 0.000797s | 0.000798s | byte equality observed |
| quick.test | 10 | 0.000843s | 0.000804s | 0.000821s | byte equality observed |
| result_arg_n_types_test.test | 10 | 0.000822s | 0.000819s | 0.000815s | byte equality observed |
| result_arg_types_test.test | 10 | 0.000829s | 0.000814s | 0.000819s | byte equality observed |
| return_function_shared.test | 10 | 0.000873s | 0.000864s | 0.000864s | byte equality observed |
| return_function_shared_0x.test | 10 | 0.000874s | 0.000864s | 0.000856s | byte equality observed |
| return_function_shared_14.test | 10 | 0.000870s | 0.000855s | 0.000883s | byte equality observed |
| return_function_static.test | 10 | 0.000820s | 0.000795s | 0.000834s | byte equality observed |
| return_function_static_0x.test | 10 | 0.000817s | 0.000816s | 0.000816s | byte equality observed |
| return_function_static_14.test | 10 | 0.000827s | 0.000815s | 0.000812s | byte equality observed |
| rvalues_test.test | 10 | 0.000827s | 0.000808s | 0.000811s | byte equality observed |
| stateless_test.test | 10 | 0.000810s | 0.000802s | 0.000799s | byte equality observed |
| std_bind_cxx98.test | 10 | 0.000789s | 0.000800s | 0.000784s | byte equality observed |
| std_bind_portable.test | 10 | 0.000796s | 0.000794s | 0.000796s | byte equality observed |
| sum_avg_cxx98.test | 10 | 0.000797s | 0.000780s | 0.000797s | byte equality observed |
| sum_avg_portable.test | 10 | 0.000792s | 0.000776s | 0.000815s | byte equality observed |
| test_bad_function_call_shared.test | 10 | 0.000893s | 0.000867s | 0.000880s | byte equality observed |
| test_bad_function_call_static.test | 10 | 0.000831s | 0.000843s | 0.000849s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
