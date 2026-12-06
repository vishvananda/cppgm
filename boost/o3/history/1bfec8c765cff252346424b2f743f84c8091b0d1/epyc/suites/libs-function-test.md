# libs/function/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| function_test.test | RUN | 0.232128 | 1.160467 | 0.968747 | 0.001575 | 0.001195 | 0.001613 |
| function_test_no_rtti.test | RUN | 0.228502 | 1.149418 | 0.971834 | 0.001550 | 0.001734 | 0.001394 |
| function_n_test.test | RUN | 0.218139 | 0.950577 | 0.810246 | 0.001546 | 0.001715 | 0.001638 |
| allocator_test.test | RUN | 0.176976 | 0.530988 | 0.543661 | 0.001638 | 0.001667 | 0.001595 |
| stateless_test.test | RUN | 0.135564 | 0.294616 | 0.360272 | 0.001845 | 0.001575 | 0.001576 |
| lambda_test.test | RUN | 0.284550 | 0.739639 | 0.753216 | 0.001823 | 0.001636 | 0.001475 |
| function_test_fail1.test | COMPILE_FAIL | 0.101189 | 0.195396 | 0.222980 | — | — | — |
| function_test_fail2.test | COMPILE_FAIL | 0.102745 | 0.228978 | 0.234982 | — | — | — |
| function_30.test | COMPILE | 0.105591 | 0.231929 | 0.240723 | — | — | — |
| function_30_repeat.test | COMPILE | 0.102605 | 0.234255 | 0.249319 | — | — | — |
| function_arith_cxx98.test | RUN | 0.133413 | 0.353591 | 0.379059 | 0.001839 | 0.001388 | 0.001531 |
| function_arith_portable.test | RUN | 0.131923 | 0.330354 | 0.346467 | 0.001422 | 0.001560 | 0.001595 |
| sum_avg_cxx98.test | RUN | 0.127481 | 0.293329 | 0.328805 | 0.001343 | 0.001684 | 0.001574 |
| sum_avg_portable.test | RUN | 0.128273 | 0.261448 | 0.317151 | 0.001726 | 0.001694 | 0.001560 |
| mem_fun_cxx98.test | RUN | 0.152659 | 0.409441 | 0.424213 | 0.001602 | 0.001452 | 0.001407 |
| mem_fun_portable.test | RUN | 0.141802 | 0.372984 | 0.395962 | 0.001530 | 0.001764 | 0.001397 |
| std_bind_cxx98.test | RUN | 0.133946 | 0.339175 | 0.365819 | 0.001442 | 0.001540 | 0.001586 |
| std_bind_portable.test | RUN | 0.139653 | 0.320456 | 0.340980 | 0.001810 | 0.001672 | 0.001534 |
| function_ref_cxx98.test | RUN | 0.175910 | 0.281684 | 0.332581 | 0.001643 | 0.001343 | 0.001359 |
| function_ref_portable.test | RUN | 0.175304 | 0.261750 | 0.325722 | 0.001738 | 0.001700 | 0.001455 |
| contains_test.test | RUN | 0.213089 | 0.525603 | 0.512820 | 0.001668 | 0.001541 | 0.001564 |
| contains2_test.test | RUN | 0.152242 | 0.393411 | 0.409727 | 0.002073 | 0.001619 | 0.001317 |
| nothrow_swap.test | RUN | 0.181851 | 0.375488 | 0.387402 | 0.001856 | 0.001686 | 0.001604 |
| rvalues_test.test | RUN | 0.196563 | 0.468088 | 0.458466 | 0.001614 | 0.001817 | 0.001425 |
| function_typeof_test.test | COMPILE | 0.116607 | 0.200834 | 0.226687 | — | — | — |
| result_arg_types_test.test | RUN | 0.149539 | 0.319404 | 0.395330 | 0.001554 | 0.001729 | 0.001722 |
| result_arg_n_types_test.test | RUN | 0.160022 | 0.345767 | 0.480994 | 0.001697 | 0.001748 | 0.001614 |
| test_bad_function_call_shared.test | RUN | 0.133804 | 0.288327 | 0.341077 | 0.001649 | 0.001790 | 0.001564 |
| test_bad_function_call_static.test | RUN | 0.130679 | 0.289905 | 0.366977 | 0.001584 | 0.001568 | 0.001593 |
| mixed_cxxstd_shared.test | RUN | 0.138634 | 0.340837 | 0.380963 | 0.001602 | 0.001618 | 0.001488 |
| mixed_cxxstd_static.test | RUN | 0.134649 | 0.337623 | 0.399829 | 0.001728 | 0.001544 | 0.001570 |
| mixed_cxxstd_shared_0x.test | RUN | 0.132864 | 0.348327 | 0.364181 | 0.001835 | 0.001846 | 0.001799 |
| mixed_cxxstd_static_0x.test | RUN | 0.133034 | 0.335194 | 0.384563 | 0.001761 | 0.001799 | 0.001518 |
| mixed_cxxstd_shared_14.test | RUN | 0.135919 | 0.331728 | 0.378506 | 0.001930 | 0.001736 | 0.001665 |
| mixed_cxxstd_static_14.test | RUN | 0.136266 | 0.348457 | 0.371924 | 0.001541 | 0.001717 | 0.001550 |
| return_function_shared.test | RUN | 0.131635 | 0.342650 | 0.381446 | 0.001516 | 0.001796 | 0.001580 |
| return_function_static.test | RUN | 0.135730 | 0.346895 | 0.372736 | 0.001586 | 0.001572 | 0.001467 |
| return_function_shared_0x.test | RUN | 0.131093 | 0.359748 | 0.371541 | 0.001923 | 0.001926 | 0.001688 |
| return_function_static_0x.test | RUN | 0.135388 | 0.338130 | 0.375022 | 0.001704 | 0.001745 | 0.001458 |
| return_function_shared_14.test | RUN | 0.134135 | 0.342966 | 0.369644 | 0.001872 | 0.001639 | 0.001839 |
| return_function_static_14.test | RUN | 0.135951 | 0.344819 | 0.357830 | 0.001556 | 0.001714 | 0.001466 |
| quick.test | RUN | 0.134572 | 0.360176 | 0.357981 | 0.001696 | 0.001477 | 0.001619 |
| issue_42.test | COMPILE | 0.107157 | 0.231134 | 0.250866 | — | — | — |
| fn_eq_bind_test.test | RUN | 0.174762 | 0.484695 | 0.597644 | 0.001670 | 0.001730 | 0.001590 |
| contains_test_no_rtti.test | RUN | 0.150905 | 0.549533 | 0.568971 | 0.001444 | 0.001324 | 0.001183 |
| contains2_test_no_rtti.test | RUN | 0.142381 | 0.390058 | 0.451616 | 0.001437 | 0.001626 | 0.001423 |
| contains3_test.test | RUN | 0.133412 | 0.314649 | 0.404877 | 0.001324 | 0.001610 | 0.001228 |
| contains3_test_no_rtti.test | RUN | 0.104123 | 0.234449 | 0.226769 | 0.001481 | 0.001159 | 0.001143 |
| issue_53.test | COMPILE | 0.097998 | 0.168031 | 0.176936 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.975× | 0.964×, 0.986× | 1.001× |
| clang | 0.985× | 0.990×, 0.981× | 1.032× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| allocator_test.test | 10 | 0.000968s | 0.000928s | 0.000978s | byte equality observed |
| contains2_test.test | 10 | 0.000965s | 0.000951s | 0.001003s | byte equality observed |
| contains2_test_no_rtti.test | 10 | 0.000995s | 0.000948s | 0.001020s | byte equality observed |
| contains3_test.test | 10 | 0.000977s | 0.000949s | 0.000973s | byte equality observed |
| contains3_test_no_rtti.test | 10 | 0.000985s | 0.000935s | 0.000989s | byte equality observed |
| contains_test.test | 10 | 0.001022s | 0.000936s | 0.000975s | byte equality observed |
| contains_test_no_rtti.test | 10 | 0.000998s | 0.000930s | 0.000978s | byte equality observed |
| fn_eq_bind_test.test | 10 | 0.000970s | 0.000909s | 0.000978s | byte equality observed |
| function_arith_cxx98.test | 10 | 0.000989s | 0.000969s | 0.000999s | byte equality observed |
| function_arith_portable.test | 10 | 0.001028s | 0.000955s | 0.001034s | byte equality observed |
| function_n_test.test | 10 | 0.000981s | 0.000929s | 0.001011s | byte equality observed |
| function_ref_cxx98.test | 10 | 0.000963s | 0.000911s | 0.000983s | byte equality observed |
| function_ref_portable.test | 10 | 0.000972s | 0.000894s | 0.000969s | byte equality observed |
| function_test.test | 10 | 0.001052s | 0.000954s | 0.001058s | byte equality observed |
| function_test_no_rtti.test | 10 | 0.001028s | 0.000950s | 0.001074s | byte equality observed |
| lambda_test.test | 10 | 0.000989s | 0.000944s | 0.001020s | byte equality observed |
| mem_fun_cxx98.test | 10 | 0.000989s | 0.000956s | 0.001006s | byte equality observed |
| mem_fun_portable.test | 10 | 0.000989s | 0.000940s | 0.000985s | byte equality observed |
| mixed_cxxstd_shared.test | 10 | 0.001052s | 0.001009s | 0.001096s | byte equality observed |
| mixed_cxxstd_shared_0x.test | 10 | 0.001048s | 0.000992s | 0.001092s | byte equality observed |
| mixed_cxxstd_shared_14.test | 9 | 0.001050s | 0.001001s | 0.001105s | byte equality observed |
| mixed_cxxstd_static.test | 10 | 0.000981s | 0.000916s | 0.001002s | byte equality observed |
| mixed_cxxstd_static_0x.test | 10 | 0.000988s | 0.000917s | 0.001015s | byte equality observed |
| mixed_cxxstd_static_14.test | 10 | 0.001006s | 0.000938s | 0.001027s | byte equality observed |
| nothrow_swap.test | 10 | 0.000998s | 0.000926s | 0.001012s | byte equality observed |
| quick.test | 10 | 0.000971s | 0.000935s | 0.001000s | byte equality observed |
| result_arg_n_types_test.test | 10 | 0.000989s | 0.000924s | 0.001001s | byte equality observed |
| result_arg_types_test.test | 10 | 0.000996s | 0.000919s | 0.000995s | byte equality observed |
| return_function_shared.test | 10 | 0.001078s | 0.001008s | 0.001088s | byte equality observed |
| return_function_shared_0x.test | 10 | 0.001071s | 0.001006s | 0.001067s | byte equality observed |
| return_function_shared_14.test | 10 | 0.001068s | 0.001026s | 0.001074s | byte equality observed |
| return_function_static.test | 10 | 0.001002s | 0.000932s | 0.000996s | byte equality observed |
| return_function_static_0x.test | 10 | 0.000990s | 0.000935s | 0.000985s | byte equality observed |
| return_function_static_14.test | 10 | 0.000992s | 0.000931s | 0.000995s | byte equality observed |
| rvalues_test.test | 10 | 0.000971s | 0.000958s | 0.000976s | byte equality observed |
| stateless_test.test | 10 | 0.000992s | 0.000940s | 0.000987s | byte equality observed |
| std_bind_cxx98.test | 10 | 0.000951s | 0.000903s | 0.000962s | byte equality observed |
| std_bind_portable.test | 10 | 0.000975s | 0.000910s | 0.000958s | byte equality observed |
| sum_avg_cxx98.test | 10 | 0.000967s | 0.000897s | 0.000974s | byte equality observed |
| sum_avg_portable.test | 10 | 0.000976s | 0.000908s | 0.000952s | byte equality observed |
| test_bad_function_call_shared.test | 10 | 0.001097s | 0.001025s | 0.001112s | byte equality observed |
| test_bad_function_call_static.test | 10 | 0.001034s | 0.000974s | 0.001024s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
