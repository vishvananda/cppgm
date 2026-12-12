# libs/function/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| function_test.test | RUN | 0.241760 | 1.821695 | 1.626645 | 0.001253 | 0.003232 | 0.004602 |
| function_test_no_rtti.test | RUN | 0.236046 | 1.828003 | 1.627629 | 0.001279 | 0.003109 | 0.004045 |
| function_n_test.test | RUN | 0.220743 | 1.470773 | 1.364883 | 0.001358 | 0.002828 | 0.004464 |
| allocator_test.test | RUN | 0.177276 | 0.838884 | 0.929147 | 0.001381 | 0.003019 | 0.004875 |
| stateless_test.test | RUN | 0.131230 | 0.494195 | 0.690720 | 0.001363 | 0.002434 | 0.005406 |
| lambda_test.test | RUN | 0.278419 | 1.286124 | 1.362968 | 0.001258 | 0.004404 | 0.004214 |
| function_test_fail1.test | COMPILE_FAIL | 0.096598 | 0.349278 | 0.436848 | — | — | — |
| function_test_fail2.test | COMPILE_FAIL | 0.100692 | 0.359677 | 0.442058 | — | — | — |
| function_30.test | COMPILE | 0.103386 | 0.365478 | 0.475992 | — | — | — |
| function_30_repeat.test | COMPILE | 0.104735 | 0.367484 | 0.463189 | — | — | — |
| function_arith_cxx98.test | RUN | 0.141139 | 0.578824 | 0.682208 | 0.001486 | 0.002536 | 0.003796 |
| function_arith_portable.test | RUN | 0.140772 | 0.567479 | 0.655286 | 0.001188 | 0.002607 | 0.003297 |
| sum_avg_cxx98.test | RUN | 0.128261 | 0.512998 | 0.630521 | 0.001195 | 0.003811 | 0.003054 |
| sum_avg_portable.test | RUN | 0.133638 | 0.472975 | 0.662175 | 0.001176 | 0.003829 | 0.004312 |
| mem_fun_cxx98.test | RUN | 0.157556 | 0.683235 | 0.840004 | 0.001368 | 0.002712 | 0.003492 |
| mem_fun_portable.test | RUN | 0.148307 | 0.627240 | 0.801613 | 0.001119 | 0.002581 | 0.002715 |
| std_bind_cxx98.test | RUN | 0.138057 | 0.577923 | 0.739287 | 0.001087 | 0.002512 | 0.003844 |
| std_bind_portable.test | RUN | 0.142843 | 0.552195 | 1.007777 | 0.001180 | 0.002509 | 0.004218 |
| function_ref_cxx98.test | RUN | 0.128895 | 0.468805 | 1.229384 | 0.001708 | 0.002691 | 0.004152 |
| function_ref_portable.test | RUN | 0.125420 | 0.434598 | 1.202740 | 0.000994 | 0.002743 | 0.004924 |
| contains_test.test | RUN | 0.162222 | 0.884964 | 1.455958 | 0.001316 | 0.002580 | 0.004888 |
| contains2_test.test | RUN | 0.147049 | 0.631074 | 0.795701 | 0.001148 | 0.002798 | 0.005216 |
| nothrow_swap.test | RUN | 0.141553 | 0.575501 | 0.742793 | 0.001485 | 0.002799 | 0.002866 |
| rvalues_test.test | RUN | 0.157155 | 0.697673 | 0.860253 | 0.001264 | 0.002822 | 0.005005 |
| function_typeof_test.test | COMPILE | 0.105095 | 0.344843 | 0.498408 | — | — | — |
| result_arg_types_test.test | RUN | 0.149400 | 0.534375 | 0.792223 | 0.001279 | 0.002174 | 0.004361 |
| result_arg_n_types_test.test | RUN | 0.159345 | 0.566081 | 0.876866 | 0.001138 | 0.003644 | 0.004372 |
| test_bad_function_call_shared.test | RUN | 0.132550 | 0.474918 | 0.679674 | 0.001290 | 0.003832 | 0.005892 |
| test_bad_function_call_static.test | RUN | 0.128764 | 0.457908 | 0.732320 | 0.001344 | 0.002899 | 0.006511 |
| mixed_cxxstd_shared.test | RUN | 0.142117 | 0.571145 | 0.882668 | 0.001572 | 0.002698 | 0.003040 |
| mixed_cxxstd_static.test | RUN | 0.139247 | 0.558071 | 0.874803 | 0.001357 | 0.003214 | 0.003943 |
| mixed_cxxstd_shared_0x.test | RUN | 0.137533 | 0.560519 | 0.820358 | 0.001394 | 0.003174 | 0.005567 |
| mixed_cxxstd_static_0x.test | RUN | 0.144025 | 0.544231 | 0.713601 | 0.001308 | 0.005572 | 0.004542 |
| mixed_cxxstd_shared_14.test | RUN | 0.141061 | 0.558179 | 0.750776 | 0.001419 | 0.002271 | 0.003471 |
| mixed_cxxstd_static_14.test | RUN | 0.136296 | 0.565536 | 0.730686 | 0.001335 | 0.002500 | 0.003750 |
| return_function_shared.test | RUN | 0.133489 | 0.535877 | 0.689060 | 0.001327 | 0.002907 | 0.006090 |
| return_function_static.test | RUN | 0.140911 | 0.526727 | 0.687942 | 0.001151 | 0.002854 | 0.004900 |
| return_function_shared_0x.test | RUN | 0.150110 | 0.525317 | 0.725013 | 0.001217 | 0.002522 | 0.003591 |
| return_function_static_0x.test | RUN | 0.140635 | 0.547609 | 0.703429 | 0.001192 | 0.002197 | 0.003293 |
| return_function_shared_14.test | RUN | 0.132302 | 0.547214 | 0.683567 | 0.001269 | 0.002255 | 0.003558 |
| return_function_static_14.test | RUN | 0.135855 | 0.535979 | 0.664044 | 0.001219 | 0.003186 | 0.002348 |
| quick.test | RUN | 0.139272 | 0.532521 | 0.634973 | 0.001251 | 0.002840 | 0.002436 |
| issue_42.test | COMPILE | 0.108409 | 0.353986 | 0.442677 | — | — | — |
| fn_eq_bind_test.test | RUN | 0.186283 | 0.747620 | 1.039808 | 0.001259 | 0.003060 | 0.002084 |
| contains_test_no_rtti.test | RUN | 0.166789 | 0.816868 | 0.914764 | 0.001172 | 0.003363 | 0.005811 |
| contains2_test_no_rtti.test | RUN | 0.146034 | 0.627386 | 0.790487 | 0.001378 | 0.002123 | 0.003109 |
| contains3_test.test | RUN | 0.137456 | 0.488115 | 0.712291 | 0.000896 | 0.002708 | 0.002844 |
| contains3_test_no_rtti.test | RUN | 0.112606 | 0.419910 | 0.459069 | 0.000901 | 0.002120 | 0.003319 |
| issue_53.test | COMPILE | 0.099987 | 0.308337 | 0.379486 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.024×† | 1.008×, 1.039× | 0.696× |
| clang | 0.985× | 0.971×, 0.999× | 0.957× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| allocator_test.test | 10 | 0.000836s | 0.000853s | 0.000770s | byte equality observed |
| contains2_test.test | 10 | 0.000824s | 0.000851s | 0.000759s | byte equality observed |
| contains2_test_no_rtti.test | 10 | 0.000820s | 0.000837s | 0.000766s | byte equality observed |
| contains3_test.test | 10 | 0.000805s | 0.000815s | 0.000754s | byte equality observed |
| contains3_test_no_rtti.test | 10 | 0.000808s | 0.000855s | 0.000791s | byte equality observed |
| contains_test.test | 10 | 0.000818s | 0.000911s | 0.000815s | byte equality observed |
| contains_test_no_rtti.test | 10 | 0.000818s | 0.000876s | 0.000759s | byte equality observed |
| fn_eq_bind_test.test | 10 | 0.000832s | 0.000927s | 0.000763s | byte equality observed |
| function_arith_cxx98.test | 10 | 0.000828s | 0.000962s | 0.000775s | byte equality observed |
| function_arith_portable.test | 10 | 0.000846s | 0.000953s | 0.000766s | byte equality observed |
| function_n_test.test | 10 | 0.000841s | 0.000937s | 0.000767s | byte equality observed |
| function_ref_cxx98.test | 10 | 0.000849s | 0.000881s | 0.000730s | byte equality observed |
| function_ref_portable.test | 10 | 0.000825s | 0.000852s | 0.000777s | byte equality observed |
| function_test.test | 10 | 0.000905s | 0.000949s | 0.000811s | byte equality observed |
| function_test_no_rtti.test | 10 | 0.000925s | 0.000943s | 0.000810s | byte equality observed |
| lambda_test.test | 10 | 0.000890s | 0.000927s | 0.000761s | byte equality observed |
| mem_fun_cxx98.test | 10 | 0.000868s | 0.000938s | 0.000768s | byte equality observed |
| mem_fun_portable.test | 10 | 0.000863s | 0.000946s | 0.000802s | byte equality observed |
| mixed_cxxstd_shared.test | 10 | 0.000933s | 0.000964s | 0.000856s | byte equality observed |
| mixed_cxxstd_shared_0x.test | 10 | 0.000934s | 0.000961s | 0.000878s | byte equality observed |
| mixed_cxxstd_shared_14.test | 10 | 0.000934s | 0.000913s | 0.000857s | byte equality observed |
| mixed_cxxstd_static.test | 10 | 0.000877s | 0.000893s | 0.000821s | byte equality observed |
| mixed_cxxstd_static_0x.test | 10 | 0.000877s | 0.000917s | 0.000823s | byte equality observed |
| mixed_cxxstd_static_14.test | 10 | 0.000885s | 0.000897s | 0.000849s | byte equality observed |
| nothrow_swap.test | 10 | 0.000859s | 0.000902s | 0.000855s | byte equality observed |
| quick.test | 10 | 0.000842s | 0.000901s | 0.000845s | byte equality observed |
| result_arg_n_types_test.test | 10 | 0.000851s | 0.000882s | 0.000873s | byte equality observed |
| result_arg_types_test.test | 10 | 0.000865s | 0.000898s | 0.000865s | byte equality observed |
| return_function_shared.test | 10 | 0.000918s | 0.000948s | 0.000875s | byte equality observed |
| return_function_shared_0x.test | 10 | 0.000921s | 0.000960s | 0.000919s | byte equality observed |
| return_function_shared_14.test | 10 | 0.000901s | 0.000983s | 0.000921s | byte equality observed |
| return_function_static.test | 10 | 0.000863s | 0.000902s | 0.000834s | byte equality observed |
| return_function_static_0x.test | 10 | 0.000860s | 0.000905s | 0.000845s | byte equality observed |
| return_function_static_14.test | 10 | 0.000854s | 0.000881s | 0.000841s | byte equality observed |
| rvalues_test.test | 10 | 0.000860s | 0.000931s | 0.000850s | byte equality observed |
| stateless_test.test | 10 | 0.000854s | 0.000917s | 0.000863s | byte equality observed |
| std_bind_cxx98.test | 10 | 0.000826s | 0.000887s | 0.000824s | byte equality observed |
| std_bind_portable.test | 10 | 0.000817s | 0.000868s | 0.000834s | byte equality observed |
| sum_avg_cxx98.test | 10 | 0.000824s | 0.000885s | 0.000857s | byte equality observed |
| sum_avg_portable.test | 10 | 0.000815s | 0.000890s | 0.000844s | byte equality observed |
| test_bad_function_call_shared.test | 10 | 0.000948s | 0.000994s | 0.000945s | byte equality observed |
| test_bad_function_call_static.test | 10 | 0.000895s | 0.000939s | 0.000902s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
