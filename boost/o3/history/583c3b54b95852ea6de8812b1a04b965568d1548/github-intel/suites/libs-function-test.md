# libs/function/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| function_test.test | RUN | 0.238267 | 1.349163 | 1.127537 | 0.001115 | 0.001223 | 0.001139 |
| function_test_no_rtti.test | RUN | 0.235927 | 1.336647 | 1.128816 | 0.001134 | 0.001231 | 0.001367 |
| function_n_test.test | RUN | 0.220717 | 1.109653 | 0.949945 | 0.001321 | 0.001259 | 0.001369 |
| allocator_test.test | RUN | 0.175387 | 0.608432 | 0.620877 | 0.001480 | 0.001229 | 0.000917 |
| stateless_test.test | RUN | 0.129565 | 0.322396 | 0.396180 | 0.001104 | 0.001254 | 0.001060 |
| lambda_test.test | RUN | 0.274748 | 0.801483 | 0.854603 | 0.001262 | 0.001162 | 0.001138 |
| function_test_fail1.test | COMPILE_FAIL | 0.098350 | 0.213471 | 0.263543 | — | — | — |
| function_test_fail2.test | COMPILE_FAIL | 0.098359 | 0.218633 | 0.265708 | — | — | — |
| function_30.test | COMPILE | 0.101764 | 0.224724 | 0.270514 | — | — | — |
| function_30_repeat.test | COMPILE | 0.097657 | 0.231266 | 0.282248 | — | — | — |
| function_arith_cxx98.test | RUN | 0.134448 | 0.399064 | 0.423775 | 0.001238 | 0.001180 | 0.001025 |
| function_arith_portable.test | RUN | 0.133240 | 0.372814 | 0.400958 | 0.001101 | 0.001256 | 0.001148 |
| sum_avg_cxx98.test | RUN | 0.129126 | 0.321032 | 0.377719 | 0.001269 | 0.001106 | 0.001327 |
| sum_avg_portable.test | RUN | 0.129455 | 0.290653 | 0.372120 | 0.001145 | 0.001266 | 0.001124 |
| mem_fun_cxx98.test | RUN | 0.146528 | 0.460818 | 0.483806 | 0.001138 | 0.001256 | 0.001202 |
| mem_fun_portable.test | RUN | 0.148435 | 0.420243 | 0.450910 | 0.001156 | 0.001145 | 0.001110 |
| std_bind_cxx98.test | RUN | 0.136184 | 0.383540 | 0.427326 | 0.000968 | 0.001458 | 0.001219 |
| std_bind_portable.test | RUN | 0.134657 | 0.358576 | 0.387010 | 0.001110 | 0.001295 | 0.001109 |
| function_ref_cxx98.test | RUN | 0.128884 | 0.320638 | 0.383703 | 0.001194 | 0.001048 | 0.001195 |
| function_ref_portable.test | RUN | 0.125561 | 0.285668 | 0.355942 | 0.001191 | 0.001048 | 0.001106 |
| contains_test.test | RUN | 0.164946 | 0.624147 | 0.591128 | 0.001169 | 0.001153 | 0.001243 |
| contains2_test.test | RUN | 0.149596 | 0.445727 | 0.463797 | 0.001139 | 0.001211 | 0.001152 |
| nothrow_swap.test | RUN | 0.138642 | 0.413066 | 0.441534 | 0.001173 | 0.001177 | 0.001125 |
| rvalues_test.test | RUN | 0.156212 | 0.502089 | 0.516228 | 0.001124 | 0.001237 | 0.001126 |
| function_typeof_test.test | COMPILE | 0.104282 | 0.223096 | 0.277798 | — | — | — |
| result_arg_types_test.test | RUN | 0.147600 | 0.355196 | 0.466719 | 0.001093 | 0.001159 | 0.001283 |
| result_arg_n_types_test.test | RUN | 0.157325 | 0.383129 | 0.551938 | 0.001225 | 0.001174 | 0.001282 |
| test_bad_function_call_shared.test | RUN | 0.129459 | 0.320274 | 0.384599 | 0.001171 | 0.001241 | 0.001340 |
| test_bad_function_call_static.test | RUN | 0.125071 | 0.320882 | 0.386868 | 0.001132 | 0.001134 | 0.001157 |
| mixed_cxxstd_shared.test | RUN | 0.143516 | 0.379179 | 0.432650 | 0.001490 | 0.001185 | 0.001302 |
| mixed_cxxstd_static.test | RUN | 0.135999 | 0.382620 | 0.442867 | 0.001211 | 0.001029 | 0.001164 |
| mixed_cxxstd_shared_0x.test | RUN | 0.135856 | 0.388411 | 0.429889 | 0.001310 | 0.001428 | 0.001344 |
| mixed_cxxstd_static_0x.test | RUN | 0.139253 | 0.377428 | 0.436201 | 0.001258 | 0.001078 | 0.001219 |
| mixed_cxxstd_shared_14.test | RUN | 0.141667 | 0.379322 | 0.435376 | 0.001372 | 0.001259 | 0.001237 |
| mixed_cxxstd_static_14.test | RUN | 0.135803 | 0.382354 | 0.439556 | 0.001197 | 0.001207 | 0.001305 |
| return_function_shared.test | RUN | 0.130672 | 0.375655 | 0.431543 | 0.001398 | 0.001352 | 0.001349 |
| return_function_static.test | RUN | 0.133233 | 0.381209 | 0.430876 | 0.001207 | 0.001174 | 0.001141 |
| return_function_shared_0x.test | RUN | 0.130939 | 0.389670 | 0.424675 | 0.001217 | 0.001412 | 0.001258 |
| return_function_static_0x.test | RUN | 0.130835 | 0.380072 | 0.438520 | 0.001107 | 0.001329 | 0.001242 |
| return_function_shared_14.test | RUN | 0.136343 | 0.387620 | 0.428084 | 0.001232 | 0.001198 | 0.001324 |
| return_function_static_14.test | RUN | 0.139840 | 0.378083 | 0.425004 | 0.001214 | 0.001320 | 0.001134 |
| quick.test | RUN | 0.139251 | 0.390672 | 0.428115 | 0.001155 | 0.001365 | 0.001106 |
| issue_42.test | COMPILE | 0.104897 | 0.248718 | 0.280316 | — | — | — |
| fn_eq_bind_test.test | RUN | 0.179804 | 0.523055 | 0.631936 | 0.001196 | 0.001233 | 0.001124 |
| contains_test_no_rtti.test | RUN | 0.161778 | 0.606618 | 0.608192 | 0.001144 | 0.001171 | 0.000852 |
| contains2_test_no_rtti.test | RUN | 0.141496 | 0.444303 | 0.467392 | 0.001067 | 0.001256 | 0.001211 |
| contains3_test.test | RUN | 0.133256 | 0.343883 | 0.415220 | 0.001111 | 0.001257 | 0.001234 |
| contains3_test_no_rtti.test | RUN | 0.090919 | 0.294254 | 0.277423 | 0.000901 | 0.000863 | 0.000909 |
| issue_53.test | COMPILE | 0.078959 | 0.192647 | 0.204140 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.004× | 1.004×, 1.005× | 1.010× |
| clang | 0.985× | 0.991×, 0.979× | 1.012× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| allocator_test.test | 10 | 0.000740s | 0.000751s | 0.000741s | byte equality observed |
| contains2_test.test | 10 | 0.000725s | 0.000736s | 0.000743s | byte equality observed |
| contains2_test_no_rtti.test | 10 | 0.000731s | 0.000744s | 0.000732s | byte equality observed |
| contains3_test.test | 10 | 0.000727s | 0.000734s | 0.000718s | byte equality observed |
| contains3_test_no_rtti.test | 10 | 0.000737s | 0.000735s | 0.000727s | byte equality observed |
| contains_test.test | 10 | 0.000745s | 0.000742s | 0.000741s | byte equality observed |
| contains_test_no_rtti.test | 10 | 0.000739s | 0.000736s | 0.000723s | byte equality observed |
| fn_eq_bind_test.test | 10 | 0.000745s | 0.000728s | 0.000736s | byte equality observed |
| function_arith_cxx98.test | 10 | 0.000737s | 0.000741s | 0.000742s | byte equality observed |
| function_arith_portable.test | 10 | 0.000753s | 0.000746s | 0.000740s | byte equality observed |
| function_n_test.test | 10 | 0.000759s | 0.000741s | 0.000743s | byte equality observed |
| function_ref_cxx98.test | 10 | 0.000711s | 0.000725s | 0.000722s | byte equality observed |
| function_ref_portable.test | 10 | 0.000714s | 0.000724s | 0.000715s | byte equality observed |
| function_test.test | 10 | 0.000780s | 0.000771s | 0.000771s | byte equality observed |
| function_test_no_rtti.test | 10 | 0.000782s | 0.000751s | 0.000757s | byte equality observed |
| lambda_test.test | 10 | 0.000742s | 0.000744s | 0.000726s | byte equality observed |
| mem_fun_cxx98.test | 10 | 0.000767s | 0.000820s | 0.000733s | byte equality observed |
| mem_fun_portable.test | 10 | 0.000772s | 0.000831s | 0.000724s | byte equality observed |
| mixed_cxxstd_shared.test | 10 | 0.000836s | 0.000878s | 0.000795s | byte equality observed |
| mixed_cxxstd_shared_0x.test | 10 | 0.000863s | 0.000900s | 0.000772s | byte equality observed |
| mixed_cxxstd_shared_14.test | 10 | 0.000877s | 0.000865s | 0.000797s | byte equality observed |
| mixed_cxxstd_static.test | 10 | 0.000834s | 0.000811s | 0.000795s | byte equality observed |
| mixed_cxxstd_static_0x.test | 10 | 0.000819s | 0.000810s | 0.000807s | byte equality observed |
| mixed_cxxstd_static_14.test | 10 | 0.000836s | 0.000857s | 0.000813s | byte equality observed |
| nothrow_swap.test | 10 | 0.000819s | 0.000817s | 0.000804s | byte equality observed |
| quick.test | 10 | 0.000823s | 0.000850s | 0.000822s | byte equality observed |
| result_arg_n_types_test.test | 10 | 0.000822s | 0.000817s | 0.000816s | byte equality observed |
| result_arg_types_test.test | 10 | 0.000791s | 0.000814s | 0.000806s | byte equality observed |
| return_function_shared.test | 10 | 0.000842s | 0.000850s | 0.000827s | byte equality observed |
| return_function_shared_0x.test | 10 | 0.000868s | 0.000835s | 0.000854s | byte equality observed |
| return_function_shared_14.test | 10 | 0.000881s | 0.000852s | 0.000848s | byte equality observed |
| return_function_static.test | 10 | 0.000797s | 0.000812s | 0.000818s | byte equality observed |
| return_function_static_0x.test | 10 | 0.000805s | 0.000837s | 0.000810s | byte equality observed |
| return_function_static_14.test | 10 | 0.000805s | 0.000808s | 0.000798s | byte equality observed |
| rvalues_test.test | 10 | 0.000819s | 0.000825s | 0.000788s | byte equality observed |
| stateless_test.test | 10 | 0.000793s | 0.000799s | 0.000796s | byte equality observed |
| std_bind_cxx98.test | 10 | 0.000780s | 0.000783s | 0.000772s | byte equality observed |
| std_bind_portable.test | 10 | 0.000807s | 0.000783s | 0.000764s | byte equality observed |
| sum_avg_cxx98.test | 10 | 0.000781s | 0.000762s | 0.000772s | byte equality observed |
| sum_avg_portable.test | 10 | 0.000770s | 0.000797s | 0.000770s | byte equality observed |
| test_bad_function_call_shared.test | 10 | 0.000862s | 0.000876s | 0.000871s | byte equality observed |
| test_bad_function_call_static.test | 10 | 0.000816s | 0.000813s | 0.000820s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
