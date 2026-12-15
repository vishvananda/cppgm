# libs/xpressive/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| regress.test | RUN | 2.738133 | 18.673109 | 11.291879 | 0.010487 | 0.012922 | 0.007652 |
| regress_u.test | RUN | 2.939924 | 19.482056 | 11.019114 | 0.009597 | 0.013152 | 0.007960 |
| c_traits.test | RUN | 2.761630 | 18.867854 | 10.691155 | 0.008451 | 0.010685 | 0.006496 |
| c_traits_u.test | RUN | 2.989774 | 19.552452 | 10.944714 | 0.009126 | 0.011962 | 0.006933 |
| test1.test | RUN | 1.018842 | 4.950624 | 3.183461 | 0.003374 | 0.003737 | 0.002871 |
| test2.test | RUN | 1.393672 | 6.816758 | 4.590458 | 0.003197 | 0.003773 | 0.002605 |
| test3.test | RUN | 1.378359 | 6.764215 | 4.632943 | 0.003386 | 0.003668 | 0.002711 |
| test4.test | RUN | 1.201491 | 5.550296 | 3.752256 | 0.003499 | 0.003690 | 0.002904 |
| test5.test | RUN | 1.280569 | 5.926892 | 4.146929 | 0.003386 | 0.003627 | 0.002826 |
| test6.test | RUN | 1.167422 | 5.081964 | 3.495619 | 0.003240 | 0.003677 | 0.002830 |
| test7.test | RUN | 1.130680 | 5.097163 | 3.563030 | 0.003302 | 0.003499 | 0.002953 |
| test8.test | RUN | 1.119998 | 4.932535 | 3.448281 | 0.003140 | 0.003541 | 0.002854 |
| test9.test | RUN | 1.209572 | 5.476231 | 3.979347 | 0.003526 | 0.003444 | 0.002488 |
| test10.test | RUN | 1.210559 | 5.165798 | 3.650142 | 0.003259 | 0.003155 | 0.002574 |
| test11.test | RUN | 1.152793 | 4.874296 | 3.660858 | 0.003477 | 0.003599 | 0.002865 |
| test1u.test | RUN | 1.075625 | 4.623398 | 3.147134 | 0.003039 | 0.003582 | 0.002891 |
| test2u.test | RUN | 1.503610 | 6.961933 | 4.975313 | 0.003705 | 0.003770 | 0.002767 |
| test3u.test | RUN | 1.451698 | 7.180254 | 5.032557 | 0.003690 | 0.003715 | 0.002773 |
| test4u.test | RUN | 1.247210 | 5.519170 | 3.894339 | 0.003438 | 0.003603 | 0.002900 |
| test5u.test | RUN | 1.297083 | 6.105001 | 4.463120 | 0.003336 | 0.003786 | 0.002827 |
| test6u.test | RUN | 1.220825 | 5.101493 | 3.676404 | 0.003439 | 0.003631 | 0.002777 |
| test7u.test | RUN | 1.165416 | 5.269582 | 3.769829 | 0.003260 | 0.003716 | 0.002704 |
| test8u.test | RUN | 1.127835 | 4.996287 | 3.490516 | 0.003104 | 0.003748 | 0.002811 |
| test9u.test | RUN | 1.226002 | 5.408960 | 3.900584 | 0.003725 | 0.003641 | 0.002841 |
| test10u.test | RUN | 1.209333 | 5.130925 | 3.554656 | 0.003462 | 0.003599 | 0.002810 |
| test11u.test | RUN | 1.159540 | 5.200127 | 3.724251 | 0.003838 | 0.003810 | 0.002471 |
| misc1.test | RUN | 2.212957 | 13.491665 | 8.098341 | 0.004653 | 0.004643 | 0.003553 |
| misc2.test | RUN | 2.161043 | 12.759304 | 7.909815 | 0.004126 | 0.004024 | 0.003151 |
| test_format.test | RUN | 2.331479 | 15.777515 | 9.033934 | 0.003700 | 0.003855 | 0.002998 |
| test_cycles.test | RUN | 1.054541 | 4.662611 | 2.848040 | 0.003508 | 0.003791 | 0.002706 |
| test_non_char.test | RUN | 1.912804 | 10.882243 | 6.910464 | 0.003756 | 0.003774 | 0.003158 |
| test_static.test | RUN | 0.961271 | 4.261664 | 2.611764 | 0.003448 | 0.003738 | 0.002562 |
| test_actions.test | RUN | 2.310865 | 13.090985 | 8.553433 | 0.004558 | 0.005017 | 0.003705 |
| test_assert.test | RUN | 1.341266 | 5.597281 | 3.921796 | 0.003673 | 0.003863 | 0.003043 |
| test_assert_with_placeholder.test | RUN | 1.268880 | 5.040568 | 3.487663 | 0.003533 | 0.003956 | 0.002874 |
| test_symbols.test | RUN | 2.437106 | 12.973106 | 9.551230 | 0.004910 | 0.004893 | 0.003901 |
| test_dynamic.test | RUN | 1.506983 | 8.647192 | 5.528280 | 0.003411 | 0.003861 | 0.002772 |
| test_dynamic_grammar.test | RUN | 1.614996 | 9.130379 | 5.650704 | 0.003480 | 0.003900 | 0.002945 |
| test_skip.test | RUN | 1.827094 | 9.520324 | 6.451826 | 0.003378 | 0.003638 | 0.002655 |
| multiple_defs.test | LINK | 3.006815 | 17.018292 | 10.541896 | — | — | — |
| test_basic_regex.test | COMPILE | 0.657074 | 1.358208 | 1.313856 | — | — | — |
| test_match_results.test | COMPILE | 0.460928 | 0.921987 | 0.915617 | — | — | — |
| test_regex_algorithms.test | COMPILE | 0.441827 | 0.874504 | 0.879556 | — | — | — |
| test_regex_compiler.test | COMPILE | 0.656185 | 1.460136 | 1.315321 | — | — | — |
| test_regex_constants.test | COMPILE | 0.039209 | 0.062857 | 0.051645 | — | — | — |
| test_regex_error.test | COMPILE | 0.256018 | 0.488489 | 0.481041 | — | — | — |
| test_regex_iterator.test | COMPILE | 0.432478 | 0.850102 | 0.819182 | — | — | — |
| test_regex_primitives.test | COMPILE | 0.660555 | 1.450502 | 1.222779 | — | — | — |
| test_regex_token_iterator.test | COMPILE | 0.404565 | 0.875671 | 0.782240 | — | — | — |
| test_regex_traits.test | COMPILE | 0.272373 | 0.483130 | 0.441451 | — | — | — |
| test_sub_match.test | COMPILE | 0.195137 | 0.401089 | 0.346117 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.093×† | 1.077×, 1.109× | 0.888× |
| clang | 0.992× | 0.991×, 0.993× | 1.014× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| c_traits.test | 3 | 0.005952s | 0.008380s | 0.005744s | byte equality observed |
| c_traits_u.test | 3 | 0.006204s | 0.008589s | 0.006190s | byte equality observed |
| misc1.test | 9 | 0.002495s | 0.002298s | 0.002278s | byte equality observed |
| misc2.test | 10 | 0.002113s | 0.002023s | 0.002033s | byte equality observed |
| regress.test | 3 | 0.007501s | 0.009544s | 0.006711s | byte equality observed |
| regress_u.test | 3 | 0.007529s | 0.009582s | 0.006977s | byte equality observed |
| test1.test | 10 | 0.001873s | 0.001852s | 0.001769s | byte equality observed |
| test10.test | 10 | 0.001836s | 0.001826s | 0.001808s | byte equality observed |
| test10u.test | 10 | 0.001840s | 0.001778s | 0.001786s | byte equality observed |
| test11.test | 10 | 0.001856s | 0.001806s | 0.001781s | byte equality observed |
| test11u.test | 6 | 0.001859s | 0.001822s | 0.001807s | byte equality observed |
| test1u.test | 6 | 0.001850s | 0.001844s | 0.001785s | byte equality observed |
| test2.test | 9 | 0.001873s | 0.001864s | 0.001819s | byte equality observed |
| test2u.test | 10 | 0.001924s | 0.001879s | 0.001837s | byte equality observed |
| test3.test | 10 | 0.001847s | 0.001860s | 0.001817s | byte equality observed |
| test3u.test | 10 | 0.001847s | 0.001872s | 0.001836s | byte equality observed |
| test4.test | 10 | 0.001826s | 0.001790s | 0.001783s | byte equality observed |
| test4u.test | 10 | 0.001859s | 0.001807s | 0.001776s | byte equality observed |
| test5.test | 10 | 0.001863s | 0.001825s | 0.001765s | byte equality observed |
| test5u.test | 9 | 0.001867s | 0.001819s | 0.001791s | byte equality observed |
| test6.test | 10 | 0.001824s | 0.001802s | 0.001745s | byte equality observed |
| test6u.test | 9 | 0.001815s | 0.001778s | 0.001779s | byte equality observed |
| test7.test | 10 | 0.001813s | 0.001761s | 0.001800s | byte equality observed |
| test7u.test | 10 | 0.001861s | 0.001795s | 0.001799s | byte equality observed |
| test8.test | 10 | 0.001820s | 0.001807s | 0.001766s | byte equality observed |
| test8u.test | 10 | 0.001835s | 0.001833s | 0.001789s | byte equality observed |
| test9.test | 10 | 0.001832s | 0.001830s | 0.001783s | byte equality observed |
| test9u.test | 9 | 0.001839s | 0.001800s | 0.001766s | byte equality observed |
| test_actions.test | 8 | 0.002335s | 0.002305s | 0.002222s | byte equality observed |
| test_assert.test | 9 | 0.001941s | 0.001862s | 0.001836s | byte equality observed |
| test_assert_with_placeholder.test | 10 | 0.001842s | 0.001769s | 0.001751s | byte equality observed |
| test_cycles.test | 8 | 0.001828s | 0.001826s | 0.001788s | byte equality observed |
| test_dynamic.test | 10 | 0.001822s | 0.001778s | 0.001785s | byte equality observed |
| test_dynamic_grammar.test | 9 | 0.002008s | 0.001933s | 0.001898s | byte equality observed |
| test_format.test | 10 | 0.001916s | 0.001903s | 0.001880s | byte equality observed |
| test_non_char.test | 7 | 0.001936s | 0.001880s | 0.001826s | byte equality observed |
| test_skip.test | 10 | 0.001816s | 0.001788s | 0.001746s | byte equality observed |
| test_static.test | 10 | 0.001722s | 0.001729s | 0.001650s | byte equality observed |
| test_symbols.test | 9 | 0.002242s | 0.002152s | 0.002197s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
