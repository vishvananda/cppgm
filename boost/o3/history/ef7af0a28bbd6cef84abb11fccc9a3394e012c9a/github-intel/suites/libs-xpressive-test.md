# libs/xpressive/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| regress.test | RUN | 2.570955 | 17.205721 | 12.557976 | 0.008969 | 0.010736 | 0.008161 |
| regress_u.test | RUN | 2.741860 | 17.665409 | 12.814059 | 0.009390 | 0.010818 | 0.008862 |
| c_traits.test | RUN | 2.581931 | 16.937758 | 12.315703 | 0.007126 | 0.009253 | 0.007116 |
| c_traits_u.test | RUN | 2.773629 | 17.468944 | 12.676484 | 0.007744 | 0.009782 | 0.007599 |
| test1.test | RUN | 0.902946 | 4.212777 | 3.654893 | 0.002272 | 0.002384 | 0.002399 |
| test2.test | RUN | 1.217472 | 6.061380 | 5.309847 | 0.002494 | 0.002446 | 0.002280 |
| test3.test | RUN | 1.219241 | 6.111417 | 5.418548 | 0.002152 | 0.002255 | 0.002120 |
| test4.test | RUN | 1.062633 | 4.949060 | 4.390153 | 0.002006 | 0.002182 | 0.002197 |
| test5.test | RUN | 1.108841 | 5.351016 | 4.740181 | 0.002084 | 0.002382 | 0.002254 |
| test6.test | RUN | 1.016974 | 4.498833 | 4.023296 | 0.002567 | 0.002777 | 0.002195 |
| test7.test | RUN | 0.987461 | 4.625159 | 4.053608 | 0.002158 | 0.002323 | 0.002306 |
| test8.test | RUN | 0.964182 | 4.426769 | 3.889381 | 0.002218 | 0.002455 | 0.002331 |
| test9.test | RUN | 1.051405 | 4.830184 | 4.471685 | 0.002276 | 0.002335 | 0.002234 |
| test10.test | RUN | 1.028001 | 4.568479 | 4.098892 | 0.002038 | 0.002299 | 0.001924 |
| test11.test | RUN | 0.985199 | 4.424082 | 4.092471 | 0.002075 | 0.002374 | 0.002251 |
| test1u.test | RUN | 0.897556 | 4.139612 | 3.519127 | 0.002575 | 0.002474 | 0.002228 |
| test2u.test | RUN | 1.245496 | 6.197596 | 5.545029 | 0.002449 | 0.002620 | 0.002273 |
| test3u.test | RUN | 1.256082 | 6.398275 | 5.653102 | 0.002081 | 0.002590 | 0.002217 |
| test4u.test | RUN | 1.070383 | 4.932088 | 4.433473 | 0.002637 | 0.002431 | 0.002287 |
| test5u.test | RUN | 1.134804 | 5.534972 | 4.976924 | 0.002139 | 0.002549 | 0.002437 |
| test6u.test | RUN | 1.036196 | 4.626260 | 4.128001 | 0.002217 | 0.002513 | 0.002431 |
| test7u.test | RUN | 1.003334 | 4.806946 | 4.208034 | 0.002326 | 0.002394 | 0.002245 |
| test8u.test | RUN | 0.957513 | 4.495443 | 3.927466 | 0.002179 | 0.002482 | 0.002303 |
| test9u.test | RUN | 1.054538 | 4.826903 | 4.467260 | 0.002126 | 0.002552 | 0.002443 |
| test10u.test | RUN | 1.038203 | 4.533195 | 4.117992 | 0.002189 | 0.002548 | 0.002092 |
| test11u.test | RUN | 1.030177 | 4.580933 | 4.203689 | 0.002431 | 0.002537 | 0.002082 |
| misc1.test | RUN | 1.948633 | 11.686307 | 9.407841 | 0.002808 | 0.002739 | 0.002638 |
| misc2.test | RUN | 1.937619 | 11.140760 | 8.981644 | 0.002402 | 0.002608 | 0.002433 |
| test_format.test | RUN | 2.050510 | 13.682956 | 10.344363 | 0.002339 | 0.002620 | 0.002177 |
| test_cycles.test | RUN | 0.857202 | 4.048478 | 3.222970 | 0.002069 | 0.002444 | 0.002099 |
| test_non_char.test | RUN | 1.661624 | 9.538979 | 7.578847 | 0.002261 | 0.002419 | 0.002185 |
| test_static.test | RUN | 0.808554 | 3.670240 | 2.937832 | 0.002191 | 0.002151 | 0.002028 |
| test_actions.test | RUN | 2.021813 | 11.258184 | 9.295578 | 0.002708 | 0.002943 | 0.002627 |
| test_assert.test | RUN | 1.130794 | 4.748700 | 4.243246 | 0.002238 | 0.002373 | 0.002315 |
| test_assert_with_placeholder.test | RUN | 1.059558 | 4.350532 | 3.803799 | 0.002161 | 0.002144 | 0.002058 |
| test_symbols.test | RUN | 2.114096 | 11.130468 | 10.417441 | 0.002465 | 0.002605 | 0.002715 |
| test_dynamic.test | RUN | 1.327172 | 7.515021 | 5.944770 | 0.002131 | 0.002288 | 0.002097 |
| test_dynamic_grammar.test | RUN | 1.399036 | 8.003811 | 6.343004 | 0.002380 | 0.002456 | 0.002374 |
| test_skip.test | RUN | 1.600376 | 8.077391 | 7.291545 | 0.002238 | 0.002504 | 0.002146 |
| multiple_defs.test | LINK | 2.648667 | 14.664749 | 12.260276 | — | — | — |
| test_basic_regex.test | COMPILE | 0.520073 | 1.116727 | 1.512651 | — | — | — |
| test_match_results.test | COMPILE | 0.342495 | 0.754827 | 1.038556 | — | — | — |
| test_regex_algorithms.test | COMPILE | 0.350980 | 0.745502 | 1.049775 | — | — | — |
| test_regex_compiler.test | COMPILE | 0.529844 | 1.229504 | 1.542155 | — | — | — |
| test_regex_constants.test | COMPILE | 0.028056 | 0.050305 | 0.054349 | — | — | — |
| test_regex_error.test | COMPILE | 0.193996 | 0.413069 | 0.544502 | — | — | — |
| test_regex_iterator.test | COMPILE | 0.345621 | 0.763399 | 0.991132 | — | — | — |
| test_regex_primitives.test | COMPILE | 0.510586 | 1.243958 | 1.333554 | — | — | — |
| test_regex_token_iterator.test | COMPILE | 0.323960 | 0.778830 | 0.968221 | — | — | — |
| test_regex_traits.test | COMPILE | 0.194458 | 0.409266 | 0.519308 | — | — | — |
| test_sub_match.test | COMPILE | 0.163939 | 0.335769 | 0.390366 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.086× | 1.081×, 1.090× | 1.002× |
| clang | 0.971× | 0.973×, 0.968× | 0.993× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| c_traits.test | 3 | 0.004945s | 0.006524s | 0.004835s | byte equality observed |
| c_traits_u.test | 3 | 0.005297s | 0.006784s | 0.005102s | byte equality observed |
| misc1.test | 10 | 0.001535s | 0.001520s | 0.001465s | byte equality observed |
| misc2.test | 10 | 0.001410s | 0.001397s | 0.001357s | byte equality observed |
| regress.test | 3 | 0.005874s | 0.007220s | 0.005474s | byte equality observed |
| regress_u.test | 3 | 0.006144s | 0.007567s | 0.005809s | byte equality observed |
| test1.test | 10 | 0.001280s | 0.001288s | 0.001245s | byte equality observed |
| test10.test | 10 | 0.001301s | 0.001297s | 0.001272s | byte equality observed |
| test10u.test | 10 | 0.001265s | 0.001283s | 0.001254s | byte equality observed |
| test11.test | 10 | 0.001266s | 0.001280s | 0.001228s | byte equality observed |
| test11u.test | 10 | 0.001292s | 0.001277s | 0.001261s | byte equality observed |
| test1u.test | 10 | 0.001298s | 0.001310s | 0.001280s | byte equality observed |
| test2.test | 10 | 0.001320s | 0.001331s | 0.001292s | byte equality observed |
| test2u.test | 10 | 0.001322s | 0.001325s | 0.001288s | byte equality observed |
| test3.test | 10 | 0.001299s | 0.001355s | 0.001286s | byte equality observed |
| test3u.test | 10 | 0.001307s | 0.001343s | 0.001289s | byte equality observed |
| test4.test | 10 | 0.001282s | 0.001309s | 0.001248s | byte equality observed |
| test4u.test | 10 | 0.001292s | 0.001301s | 0.001254s | byte equality observed |
| test5.test | 10 | 0.001312s | 0.001328s | 0.001262s | byte equality observed |
| test5u.test | 10 | 0.001310s | 0.001326s | 0.001273s | byte equality observed |
| test6.test | 10 | 0.001275s | 0.001266s | 0.001263s | byte equality observed |
| test6u.test | 9 | 0.001289s | 0.001295s | 0.001267s | byte equality observed |
| test7.test | 10 | 0.001291s | 0.001290s | 0.001266s | byte equality observed |
| test7u.test | 10 | 0.001290s | 0.001276s | 0.001285s | byte equality observed |
| test8.test | 10 | 0.001264s | 0.001283s | 0.001266s | byte equality observed |
| test8u.test | 10 | 0.001285s | 0.001308s | 0.001259s | byte equality observed |
| test9.test | 10 | 0.001288s | 0.001308s | 0.001268s | byte equality observed |
| test9u.test | 10 | 0.001313s | 0.001304s | 0.001264s | byte equality observed |
| test_actions.test | 10 | 0.001502s | 0.001491s | 0.001448s | byte equality observed |
| test_assert.test | 10 | 0.001335s | 0.001337s | 0.001292s | byte equality observed |
| test_assert_with_placeholder.test | 10 | 0.001272s | 0.001271s | 0.001251s | byte equality observed |
| test_cycles.test | 10 | 0.001296s | 0.001285s | 0.001290s | byte equality observed |
| test_dynamic.test | 10 | 0.001284s | 0.001274s | 0.001248s | byte equality observed |
| test_dynamic_grammar.test | 10 | 0.001326s | 0.001331s | 0.001311s | byte equality observed |
| test_format.test | 10 | 0.001333s | 0.001342s | 0.001290s | byte equality observed |
| test_non_char.test | 10 | 0.001294s | 0.001293s | 0.001294s | byte equality observed |
| test_skip.test | 10 | 0.001287s | 0.001280s | 0.001258s | byte equality observed |
| test_static.test | 10 | 0.001253s | 0.001245s | 0.001264s | byte equality observed |
| test_symbols.test | 10 | 0.001440s | 0.001429s | 0.001411s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
