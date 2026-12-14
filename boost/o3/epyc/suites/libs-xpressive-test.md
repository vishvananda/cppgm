# libs/xpressive/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| regress.test | RUN | 3.609267 | 23.433280 | 20.211543 | 0.014290 | 0.019413 | 0.013455 |
| regress_u.test | RUN | 3.785006 | 24.132855 | 20.059652 | 0.014551 | 0.019152 | 0.012403 |
| c_traits.test | RUN | 3.582570 | 22.708551 | 19.149859 | 0.010982 | 0.015566 | 0.010829 |
| c_traits_u.test | RUN | 3.924616 | 23.681917 | 20.253292 | 0.012186 | 0.017281 | 0.012288 |
| test1.test | RUN | 1.395986 | 6.061929 | 6.259472 | 0.003529 | 0.003781 | 0.003674 |
| test2.test | RUN | 1.852501 | 8.509475 | 8.958802 | 0.003042 | 0.003676 | 0.004064 |
| test3.test | RUN | 1.851109 | 8.692114 | 9.073737 | 0.003740 | 0.004044 | 0.003837 |
| test4.test | RUN | 1.610906 | 7.112459 | 7.549621 | 0.003699 | 0.003549 | 0.003712 |
| test5.test | RUN | 1.694943 | 7.619157 | 7.997744 | 0.003412 | 0.003425 | 0.003765 |
| test6.test | RUN | 1.543785 | 6.455753 | 6.971810 | 0.003453 | 0.003500 | 0.003842 |
| test7.test | RUN | 1.512217 | 6.591410 | 6.932089 | 0.003591 | 0.003924 | 0.003932 |
| test8.test | RUN | 1.493503 | 6.444760 | 6.747572 | 0.003341 | 0.003686 | 0.003744 |
| test9.test | RUN | 1.611548 | 6.787400 | 7.524073 | 0.003514 | 0.003514 | 0.003983 |
| test10.test | RUN | 1.591789 | 6.515100 | 6.975750 | 0.003399 | 0.003666 | 0.003847 |
| test11.test | RUN | 1.532256 | 6.356783 | 7.030522 | 0.003620 | 0.003564 | 0.003842 |
| test1u.test | RUN | 1.401851 | 5.980793 | 6.121395 | 0.003550 | 0.003756 | 0.003705 |
| test2u.test | RUN | 1.913729 | 8.964693 | 9.150450 | 0.003669 | 0.002933 | 0.003943 |
| test3u.test | RUN | 1.875562 | 9.132398 | 9.329049 | 0.003686 | 0.004046 | 0.004211 |
| test4u.test | RUN | 1.628409 | 6.966716 | 7.480924 | 0.003627 | 0.003594 | 0.003838 |
| test5u.test | RUN | 1.766414 | 7.736827 | 8.356120 | 0.003352 | 0.003743 | 0.003886 |
| test6u.test | RUN | 1.650239 | 6.422764 | 7.140335 | 0.003654 | 0.003861 | 0.003925 |
| test7u.test | RUN | 1.560447 | 6.875627 | 7.182683 | 0.003448 | 0.003938 | 0.003869 |
| test8u.test | RUN | 1.508442 | 6.375758 | 6.816235 | 0.003393 | 0.003894 | 0.003824 |
| test9u.test | RUN | 1.652688 | 6.870533 | 7.530674 | 0.003491 | 0.003898 | 0.003954 |
| test10u.test | RUN | 1.658065 | 6.556682 | 7.011635 | 0.003616 | 0.003549 | 0.003934 |
| test11u.test | RUN | 1.638303 | 6.526151 | 7.310851 | 0.004029 | 0.003953 | 0.003861 |
| misc1.test | RUN | 2.820407 | 16.184313 | 15.191204 | 0.004613 | 0.004737 | 0.005063 |
| misc2.test | RUN | 2.816023 | 15.267339 | 14.681092 | 0.003986 | 0.004037 | 0.004543 |
| test_format.test | RUN | 2.944995 | 19.053838 | 16.698724 | 0.003525 | 0.003779 | 0.004042 |
| test_cycles.test | RUN | 1.380664 | 5.936711 | 5.755815 | 0.003389 | 0.003813 | 0.003486 |
| test_non_char.test | RUN | 2.438167 | 13.232197 | 12.549349 | 0.004001 | 0.004231 | 0.003736 |
| test_static.test | RUN | 1.294958 | 5.473149 | 5.140940 | 0.003763 | 0.003262 | 0.003867 |
| test_actions.test | RUN | 2.953349 | 16.202224 | 15.205757 | 0.005120 | 0.005461 | 0.004912 |
| test_assert.test | RUN | 1.780678 | 7.121477 | 7.482675 | 0.003753 | 0.004142 | 0.004125 |
| test_assert_with_placeholder.test | RUN | 1.709534 | 6.361599 | 6.771966 | 0.003297 | 0.003394 | 0.003666 |
| test_symbols.test | RUN | 3.159390 | 15.823362 | 17.368915 | 0.005642 | 0.005111 | 0.005333 |
| test_dynamic.test | RUN | 2.034637 | 10.575015 | 10.155594 | 0.003757 | 0.003471 | 0.003971 |
| test_dynamic_grammar.test | RUN | 2.078963 | 11.215726 | 10.344321 | 0.003814 | 0.004059 | 0.004354 |
| test_skip.test | RUN | 2.372758 | 11.573290 | 11.779011 | 0.003599 | 0.003914 | 0.003723 |
| multiple_defs.test | LINK | 3.908964 | 20.757010 | 20.376950 | — | — | — |
| test_basic_regex.test | COMPILE | 0.888876 | 1.839019 | 2.713495 | — | — | — |
| test_match_results.test | COMPILE | 0.598839 | 1.226330 | 1.950616 | — | — | — |
| test_regex_algorithms.test | COMPILE | 0.584746 | 1.228348 | 1.963963 | — | — | — |
| test_regex_compiler.test | COMPILE | 0.894844 | 1.917532 | 2.892368 | — | — | — |
| test_regex_constants.test | COMPILE | 0.050622 | 0.079271 | 0.094515 | — | — | — |
| test_regex_error.test | COMPILE | 0.334744 | 0.624498 | 1.094450 | — | — | — |
| test_regex_iterator.test | COMPILE | 0.597488 | 1.237200 | 1.878823 | — | — | — |
| test_regex_primitives.test | COMPILE | 0.908543 | 1.926697 | 2.469551 | — | — | — |
| test_regex_token_iterator.test | COMPILE | 0.593437 | 1.235843 | 1.821784 | — | — | — |
| test_regex_traits.test | COMPILE | 0.342454 | 0.640740 | 1.079869 | — | — | — |
| test_sub_match.test | COMPILE | 0.235403 | 0.466926 | 0.862043 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.113× | 1.113×, 1.113× | 0.994× |
| clang | 0.943× | 0.944×, 0.943× | 1.005× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1359 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| c_traits.test | 2 | 0.010124s | 0.014455s | 0.009170s | byte equality observed |
| c_traits_u.test | 2 | 0.011381s | 0.015408s | 0.009605s | byte equality observed |
| misc1.test | 7 | 0.003287s | 0.003210s | 0.003117s | byte equality observed |
| misc2.test | 8 | 0.002966s | 0.002841s | 0.002858s | byte equality observed |
| regress.test | 2 | 0.012984s | 0.016897s | 0.011217s | byte equality observed |
| regress_u.test | 2 | 0.013465s | 0.017001s | 0.012023s | byte equality observed |
| test1.test | 8 | 0.002623s | 0.002584s | 0.002489s | byte equality observed |
| test10.test | 9 | 0.002562s | 0.002520s | 0.002471s | byte equality observed |
| test10u.test | 8 | 0.002609s | 0.002592s | 0.002562s | byte equality observed |
| test11.test | 8 | 0.002554s | 0.002531s | 0.002489s | byte equality observed |
| test11u.test | 8 | 0.002600s | 0.002554s | 0.002551s | byte equality observed |
| test1u.test | 8 | 0.002631s | 0.002618s | 0.002467s | byte equality observed |
| test2.test | 8 | 0.002609s | 0.002708s | 0.002566s | byte equality observed |
| test2u.test | 8 | 0.002625s | 0.002695s | 0.002657s | byte equality observed |
| test3.test | 8 | 0.002628s | 0.002680s | 0.002561s | byte equality observed |
| test3u.test | 8 | 0.002636s | 0.002704s | 0.002629s | byte equality observed |
| test4.test | 9 | 0.002508s | 0.002578s | 0.002571s | byte equality observed |
| test4u.test | 8 | 0.002569s | 0.002551s | 0.002598s | byte equality observed |
| test5.test | 8 | 0.002639s | 0.002639s | 0.002516s | byte equality observed |
| test5u.test | 8 | 0.002639s | 0.002591s | 0.002583s | byte equality observed |
| test6.test | 9 | 0.002593s | 0.002603s | 0.002550s | byte equality observed |
| test6u.test | 9 | 0.002600s | 0.002603s | 0.002520s | byte equality observed |
| test7.test | 8 | 0.002602s | 0.002542s | 0.002471s | byte equality observed |
| test7u.test | 8 | 0.002585s | 0.002595s | 0.002570s | byte equality observed |
| test8.test | 5 | 0.002534s | 0.002597s | 0.002536s | byte equality observed |
| test8u.test | 5 | 0.002656s | 0.002664s | 0.002593s | byte equality observed |
| test9.test | 9 | 0.002580s | 0.002541s | 0.002489s | byte equality observed |
| test9u.test | 8 | 0.002591s | 0.002548s | 0.002527s | byte equality observed |
| test_actions.test | 7 | 0.003312s | 0.003291s | 0.003211s | byte equality observed |
| test_assert.test | 9 | 0.002724s | 0.002733s | 0.002632s | byte equality observed |
| test_assert_with_placeholder.test | 9 | 0.002575s | 0.002568s | 0.002498s | byte equality observed |
| test_cycles.test | 9 | 0.002583s | 0.002534s | 0.002483s | byte equality observed |
| test_dynamic.test | 8 | 0.002601s | 0.002609s | 0.002554s | byte equality observed |
| test_dynamic_grammar.test | 8 | 0.002746s | 0.002645s | 0.002757s | byte equality observed |
| test_format.test | 7 | 0.002730s | 0.002704s | 0.002616s | byte equality observed |
| test_non_char.test | 9 | 0.002640s | 0.002621s | 0.002563s | byte equality observed |
| test_skip.test | 7 | 0.002632s | 0.002566s | 0.002484s | byte equality observed |
| test_static.test | 9 | 0.002426s | 0.002318s | 0.002373s | byte equality observed |
| test_symbols.test | 8 | 0.002769s | 0.002910s | 0.002948s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
