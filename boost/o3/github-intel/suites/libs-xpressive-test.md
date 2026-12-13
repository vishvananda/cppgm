# libs/xpressive/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| regress.test | RUN | 2.589423 | 17.318466 | 12.300211 | 0.009228 | 0.010513 | 0.007986 |
| regress_u.test | RUN | 2.734231 | 17.752035 | 12.271792 | 0.008703 | 0.011085 | 0.008106 |
| c_traits.test | RUN | 2.556988 | 17.080403 | 11.813908 | 0.007110 | 0.009339 | 0.006974 |
| c_traits_u.test | RUN | 2.767481 | 17.595927 | 12.258283 | 0.007878 | 0.009726 | 0.007336 |
| test1.test | RUN | 0.902494 | 4.220481 | 3.555692 | 0.002209 | 0.002331 | 0.002006 |
| test2.test | RUN | 1.221245 | 6.142927 | 5.126085 | 0.002504 | 0.002595 | 0.002269 |
| test3.test | RUN | 1.206388 | 6.189284 | 5.273615 | 0.002065 | 0.002312 | 0.002102 |
| test4.test | RUN | 1.062081 | 4.991700 | 4.294396 | 0.002098 | 0.002661 | 0.002192 |
| test5.test | RUN | 1.132299 | 5.446612 | 4.596858 | 0.002135 | 0.002520 | 0.002083 |
| test6.test | RUN | 1.001277 | 4.563425 | 3.864817 | 0.002099 | 0.002322 | 0.002083 |
| test7.test | RUN | 0.975351 | 4.702419 | 3.929230 | 0.002075 | 0.002559 | 0.001900 |
| test8.test | RUN | 0.956978 | 4.554612 | 3.820604 | 0.002093 | 0.002617 | 0.001939 |
| test9.test | RUN | 1.046519 | 4.917810 | 4.191554 | 0.002178 | 0.002268 | 0.001995 |
| test10.test | RUN | 1.017404 | 4.668854 | 3.890912 | 0.001990 | 0.002435 | 0.002067 |
| test11.test | RUN | 0.986998 | 4.509999 | 3.932852 | 0.002070 | 0.002325 | 0.001822 |
| test1u.test | RUN | 0.896868 | 4.288677 | 3.414697 | 0.002326 | 0.002435 | 0.001896 |
| test2u.test | RUN | 1.235425 | 6.322938 | 5.309925 | 0.002339 | 0.002523 | 0.001898 |
| test3u.test | RUN | 1.236677 | 6.528732 | 5.440485 | 0.002044 | 0.002516 | 0.002027 |
| test4u.test | RUN | 1.057018 | 5.065311 | 4.267418 | 0.002206 | 0.002420 | 0.001988 |
| test5u.test | RUN | 1.124682 | 5.620400 | 4.773503 | 0.002149 | 0.002587 | 0.001870 |
| test6u.test | RUN | 1.043180 | 4.649333 | 4.016093 | 0.002213 | 0.002491 | 0.001883 |
| test7u.test | RUN | 1.012588 | 4.849319 | 4.060473 | 0.002293 | 0.002506 | 0.001887 |
| test8u.test | RUN | 0.966899 | 4.533161 | 3.767782 | 0.002306 | 0.002436 | 0.001883 |
| test9u.test | RUN | 1.066620 | 4.933706 | 4.265168 | 0.002244 | 0.002575 | 0.001883 |
| test10u.test | RUN | 1.088707 | 4.619155 | 3.961650 | 0.002199 | 0.002431 | 0.001809 |
| test11u.test | RUN | 1.034594 | 4.663854 | 4.061344 | 0.002045 | 0.002613 | 0.001870 |
| misc1.test | RUN | 1.951403 | 11.949590 | 8.983883 | 0.002747 | 0.002916 | 0.002365 |
| misc2.test | RUN | 1.937602 | 11.507854 | 8.648016 | 0.002307 | 0.002710 | 0.001943 |
| test_format.test | RUN | 2.070901 | 14.084414 | 10.006493 | 0.002431 | 0.002675 | 0.001719 |
| test_cycles.test | RUN | 0.873703 | 4.112579 | 3.213961 | 0.001936 | 0.002468 | 0.001992 |
| test_non_char.test | RUN | 1.691661 | 9.796711 | 7.343585 | 0.002532 | 0.002479 | 0.001901 |
| test_static.test | RUN | 0.816483 | 3.833994 | 2.873943 | 0.002080 | 0.002313 | 0.002004 |
| test_actions.test | RUN | 2.052123 | 11.669229 | 8.963463 | 0.002730 | 0.002938 | 0.002300 |
| test_assert.test | RUN | 1.123434 | 4.844765 | 4.163692 | 0.002219 | 0.002373 | 0.002091 |
| test_assert_with_placeholder.test | RUN | 1.062605 | 4.408111 | 3.763034 | 0.002171 | 0.002352 | 0.001809 |
| test_symbols.test | RUN | 2.111021 | 11.328528 | 10.078565 | 0.002511 | 0.003064 | 0.002326 |
| test_dynamic.test | RUN | 1.339271 | 7.725075 | 5.857563 | 0.002152 | 0.002258 | 0.001862 |
| test_dynamic_grammar.test | RUN | 1.392815 | 8.189756 | 6.224805 | 0.002378 | 0.002455 | 0.002144 |
| test_skip.test | RUN | 1.603471 | 8.342475 | 7.043328 | 0.002022 | 0.002312 | 0.001872 |
| multiple_defs.test | LINK | 2.629358 | 15.318452 | 11.946334 | — | — | — |
| test_basic_regex.test | COMPILE | 0.527204 | 1.138698 | 1.471755 | — | — | — |
| test_match_results.test | COMPILE | 0.352420 | 0.776331 | 0.999719 | — | — | — |
| test_regex_algorithms.test | COMPILE | 0.349520 | 0.777538 | 1.022253 | — | — | — |
| test_regex_compiler.test | COMPILE | 0.535981 | 1.274772 | 1.499334 | — | — | — |
| test_regex_constants.test | COMPILE | 0.027634 | 0.050319 | 0.052574 | — | — | — |
| test_regex_error.test | COMPILE | 0.186646 | 0.420548 | 0.542071 | — | — | — |
| test_regex_iterator.test | COMPILE | 0.356865 | 0.784473 | 0.977158 | — | — | — |
| test_regex_primitives.test | COMPILE | 0.483910 | 1.302849 | 1.315825 | — | — | — |
| test_regex_token_iterator.test | COMPILE | 0.328106 | 0.796730 | 0.951885 | — | — | — |
| test_regex_traits.test | COMPILE | 0.197763 | 0.423604 | 0.507604 | — | — | — |
| test_sub_match.test | COMPILE | 0.164228 | 0.342358 | 0.260877 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.090× | 1.090×, 1.090× | 1.006× |
| clang | 0.967× | 0.969×, 0.965× | 0.989× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| c_traits.test | 4 | 0.004810s | 0.006542s | 0.004752s | byte equality observed |
| c_traits_u.test | 3 | 0.005186s | 0.006651s | 0.005050s | byte equality observed |
| misc1.test | 10 | 0.001508s | 0.001499s | 0.001455s | byte equality observed |
| misc2.test | 10 | 0.001386s | 0.001396s | 0.001342s | byte equality observed |
| regress.test | 3 | 0.005837s | 0.007268s | 0.005305s | byte equality observed |
| regress_u.test | 3 | 0.006042s | 0.007548s | 0.005698s | byte equality observed |
| test1.test | 10 | 0.001273s | 0.001280s | 0.001205s | byte equality observed |
| test10.test | 10 | 0.001266s | 0.001268s | 0.001218s | byte equality observed |
| test10u.test | 10 | 0.001256s | 0.001247s | 0.001208s | byte equality observed |
| test11.test | 10 | 0.001261s | 0.001248s | 0.001195s | byte equality observed |
| test11u.test | 10 | 0.001267s | 0.001253s | 0.001239s | byte equality observed |
| test1u.test | 10 | 0.001274s | 0.001275s | 0.001238s | byte equality observed |
| test2.test | 10 | 0.001300s | 0.001292s | 0.001316s | byte equality observed |
| test2u.test | 10 | 0.001301s | 0.001325s | 0.001300s | byte equality observed |
| test3.test | 10 | 0.001290s | 0.001301s | 0.001291s | byte equality observed |
| test3u.test | 10 | 0.001295s | 0.001324s | 0.001285s | byte equality observed |
| test4.test | 10 | 0.001283s | 0.001257s | 0.001254s | byte equality observed |
| test4u.test | 10 | 0.001274s | 0.001277s | 0.001254s | byte equality observed |
| test5.test | 10 | 0.001287s | 0.001284s | 0.001261s | byte equality observed |
| test5u.test | 10 | 0.001272s | 0.001286s | 0.001243s | byte equality observed |
| test6.test | 10 | 0.001264s | 0.001266s | 0.001264s | byte equality observed |
| test6u.test | 9 | 0.001285s | 0.001257s | 0.001288s | byte equality observed |
| test7.test | 10 | 0.001252s | 0.001251s | 0.001263s | byte equality observed |
| test7u.test | 10 | 0.001285s | 0.001260s | 0.001276s | byte equality observed |
| test8.test | 10 | 0.001264s | 0.001262s | 0.001248s | byte equality observed |
| test8u.test | 10 | 0.001256s | 0.001264s | 0.001236s | byte equality observed |
| test9.test | 10 | 0.001273s | 0.001292s | 0.001235s | byte equality observed |
| test9u.test | 10 | 0.001265s | 0.001270s | 0.001237s | byte equality observed |
| test_actions.test | 10 | 0.001477s | 0.001500s | 0.001446s | byte equality observed |
| test_assert.test | 10 | 0.001325s | 0.001318s | 0.001291s | byte equality observed |
| test_assert_with_placeholder.test | 10 | 0.001287s | 0.001229s | 0.001230s | byte equality observed |
| test_cycles.test | 10 | 0.001289s | 0.001268s | 0.001219s | byte equality observed |
| test_dynamic.test | 10 | 0.001258s | 0.001228s | 0.001250s | byte equality observed |
| test_dynamic_grammar.test | 10 | 0.001319s | 0.001314s | 0.001287s | byte equality observed |
| test_format.test | 10 | 0.001323s | 0.001302s | 0.001291s | byte equality observed |
| test_non_char.test | 10 | 0.001315s | 0.001288s | 0.001245s | byte equality observed |
| test_skip.test | 10 | 0.001268s | 0.001235s | 0.001217s | byte equality observed |
| test_static.test | 10 | 0.001244s | 0.001236s | 0.001189s | byte equality observed |
| test_symbols.test | 10 | 0.001419s | 0.001402s | 0.001378s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
