# libs/xpressive/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| regress.test | RUN | 2.473429 | 16.192916 | 12.021463 | 0.008837 | 0.010057 | 0.007944 |
| regress_u.test | RUN | 2.650845 | 16.760697 | 11.888703 | 0.008825 | 0.010469 | 0.008004 |
| c_traits.test | RUN | 2.501266 | 16.279421 | 11.733791 | 0.006686 | 0.008886 | 0.006791 |
| c_traits_u.test | RUN | 2.714577 | 16.697406 | 11.766620 | 0.007509 | 0.009528 | 0.007174 |
| test1.test | RUN | 0.867518 | 3.954194 | 3.485180 | 0.002047 | 0.002126 | 0.001958 |
| test2.test | RUN | 1.185789 | 5.643589 | 5.035343 | 0.002216 | 0.002101 | 0.002015 |
| test3.test | RUN | 1.182868 | 5.866825 | 5.098772 | 0.002002 | 0.002282 | 0.001959 |
| test4.test | RUN | 1.012012 | 4.690856 | 4.196094 | 0.001993 | 0.002079 | 0.001890 |
| test5.test | RUN | 1.083692 | 5.053443 | 4.359927 | 0.001993 | 0.002088 | 0.001963 |
| test6.test | RUN | 0.969142 | 4.260344 | 3.649068 | 0.002140 | 0.002078 | 0.001825 |
| test7.test | RUN | 0.944824 | 4.358978 | 3.845456 | 0.002082 | 0.002158 | 0.001901 |
| test8.test | RUN | 0.937364 | 4.251869 | 3.664613 | 0.001845 | 0.002223 | 0.001840 |
| test9.test | RUN | 1.027175 | 4.640808 | 4.242103 | 0.002062 | 0.002073 | 0.001863 |
| test10.test | RUN | 0.992538 | 4.336127 | 3.843876 | 0.001826 | 0.002119 | 0.001783 |
| test11.test | RUN | 0.951257 | 4.194134 | 3.863276 | 0.002081 | 0.002152 | 0.001889 |
| test1u.test | RUN | 0.865492 | 4.004032 | 3.366996 | 0.001834 | 0.002092 | 0.001866 |
| test2u.test | RUN | 1.195087 | 5.888609 | 5.023640 | 0.002192 | 0.002187 | 0.002035 |
| test3u.test | RUN | 1.209125 | 6.159797 | 5.187334 | 0.002043 | 0.002180 | 0.001995 |
| test4u.test | RUN | 1.013691 | 4.639882 | 4.121195 | 0.002130 | 0.002121 | 0.001950 |
| test5u.test | RUN | 1.090773 | 5.250843 | 4.591035 | 0.002079 | 0.002076 | 0.001901 |
| test6u.test | RUN | 1.002957 | 4.362120 | 3.784925 | 0.002056 | 0.002213 | 0.001857 |
| test7u.test | RUN | 0.965502 | 4.494572 | 3.910880 | 0.002117 | 0.002034 | 0.001895 |
| test8u.test | RUN | 0.926908 | 4.196103 | 3.691068 | 0.001956 | 0.002271 | 0.002001 |
| test9u.test | RUN | 1.010933 | 4.563144 | 4.213813 | 0.001942 | 0.002157 | 0.002014 |
| test10u.test | RUN | 0.993802 | 4.372409 | 3.767678 | 0.002148 | 0.001996 | 0.001816 |
| test11u.test | RUN | 1.009630 | 4.252303 | 3.918423 | 0.002230 | 0.002174 | 0.001811 |
| misc1.test | RUN | 1.864669 | 11.247533 | 8.842937 | 0.002455 | 0.002519 | 0.002325 |
| misc2.test | RUN | 1.862700 | 10.604586 | 8.545579 | 0.002239 | 0.002245 | 0.002008 |
| test_format.test | RUN | 1.984375 | 13.243718 | 9.756068 | 0.002278 | 0.002182 | 0.001901 |
| test_cycles.test | RUN | 0.834114 | 3.813210 | 3.061111 | 0.002012 | 0.002147 | 0.001838 |
| test_non_char.test | RUN | 1.628550 | 8.961107 | 7.204058 | 0.002483 | 0.002030 | 0.001902 |
| test_static.test | RUN | 0.763069 | 3.536848 | 2.794746 | 0.002084 | 0.001953 | 0.002093 |
| test_actions.test | RUN | 1.929553 | 10.683542 | 8.821398 | 0.002473 | 0.002537 | 0.002319 |
| test_assert.test | RUN | 1.092131 | 4.590794 | 4.081399 | 0.002178 | 0.002331 | 0.001912 |
| test_assert_with_placeholder.test | RUN | 1.004865 | 4.181438 | 3.631123 | 0.001914 | 0.002219 | 0.001957 |
| test_symbols.test | RUN | 2.006855 | 10.362538 | 9.949587 | 0.002595 | 0.002476 | 0.002306 |
| test_dynamic.test | RUN | 1.299763 | 7.204967 | 5.696448 | 0.002008 | 0.002008 | 0.001996 |
| test_dynamic_grammar.test | RUN | 1.341097 | 7.695973 | 6.052787 | 0.002092 | 0.002352 | 0.001974 |
| test_skip.test | RUN | 1.538501 | 7.564105 | 6.923450 | 0.002159 | 0.001957 | 0.001939 |
| multiple_defs.test | LINK | 2.540622 | 14.274440 | 11.600700 | — | — | — |
| test_basic_regex.test | COMPILE | 0.509656 | 1.107867 | 1.436650 | — | — | — |
| test_match_results.test | COMPILE | 0.337606 | 0.738941 | 0.994426 | — | — | — |
| test_regex_algorithms.test | COMPILE | 0.337408 | 0.744065 | 0.970793 | — | — | — |
| test_regex_compiler.test | COMPILE | 0.518106 | 1.166881 | 1.458895 | — | — | — |
| test_regex_constants.test | COMPILE | 0.026691 | 0.047350 | 0.051146 | — | — | — |
| test_regex_error.test | COMPILE | 0.180944 | 0.393935 | 0.508874 | — | — | — |
| test_regex_iterator.test | COMPILE | 0.343908 | 0.736762 | 0.949585 | — | — | — |
| test_regex_primitives.test | COMPILE | 0.469583 | 1.181730 | 1.245519 | — | — | — |
| test_regex_token_iterator.test | COMPILE | 0.312617 | 0.751680 | 0.922896 | — | — | — |
| test_regex_traits.test | COMPILE | 0.188711 | 0.394431 | 0.481783 | — | — | — |
| test_sub_match.test | COMPILE | 0.157214 | 0.321872 | 0.289489 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.086× | 1.088×, 1.084× | 1.003× |
| clang | 0.966× | 0.966×, 0.967× | 0.993× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1363 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| c_traits.test | 4 | 0.004838s | 0.006477s | 0.004738s | byte equality observed |
| c_traits_u.test | 3 | 0.005185s | 0.006594s | 0.005055s | byte equality observed |
| misc1.test | 10 | 0.001502s | 0.001511s | 0.001443s | byte equality observed |
| misc2.test | 10 | 0.001346s | 0.001391s | 0.001306s | byte equality observed |
| regress.test | 3 | 0.006009s | 0.007199s | 0.005509s | byte equality observed |
| regress_u.test | 3 | 0.005955s | 0.007383s | 0.005692s | byte equality observed |
| test1.test | 10 | 0.001267s | 0.001304s | 0.001246s | byte equality observed |
| test10.test | 10 | 0.001248s | 0.001277s | 0.001243s | byte equality observed |
| test10u.test | 10 | 0.001282s | 0.001288s | 0.001260s | byte equality observed |
| test11.test | 10 | 0.001275s | 0.001279s | 0.001244s | byte equality observed |
| test11u.test | 10 | 0.001270s | 0.001252s | 0.001227s | byte equality observed |
| test1u.test | 10 | 0.001278s | 0.001279s | 0.001259s | byte equality observed |
| test2.test | 10 | 0.001328s | 0.001322s | 0.001282s | byte equality observed |
| test2u.test | 10 | 0.001326s | 0.001362s | 0.001282s | byte equality observed |
| test3.test | 10 | 0.001309s | 0.001336s | 0.001279s | byte equality observed |
| test3u.test | 10 | 0.001319s | 0.001331s | 0.001299s | byte equality observed |
| test4.test | 9 | 0.001296s | 0.001286s | 0.001243s | byte equality observed |
| test4u.test | 10 | 0.001285s | 0.001286s | 0.001255s | byte equality observed |
| test5.test | 8 | 0.001314s | 0.001325s | 0.001300s | byte equality observed |
| test5u.test | 10 | 0.001291s | 0.001305s | 0.001262s | byte equality observed |
| test6.test | 10 | 0.001292s | 0.001303s | 0.001249s | byte equality observed |
| test6u.test | 10 | 0.001276s | 0.001265s | 0.001240s | byte equality observed |
| test7.test | 9 | 0.001280s | 0.001275s | 0.001254s | byte equality observed |
| test7u.test | 10 | 0.001302s | 0.001274s | 0.001285s | byte equality observed |
| test8.test | 10 | 0.001272s | 0.001277s | 0.001250s | byte equality observed |
| test8u.test | 10 | 0.001289s | 0.001339s | 0.001270s | byte equality observed |
| test9.test | 10 | 0.001272s | 0.001270s | 0.001233s | byte equality observed |
| test9u.test | 10 | 0.001291s | 0.001323s | 0.001281s | byte equality observed |
| test_actions.test | 10 | 0.001480s | 0.001466s | 0.001440s | byte equality observed |
| test_assert.test | 10 | 0.001327s | 0.001344s | 0.001289s | byte equality observed |
| test_assert_with_placeholder.test | 10 | 0.001278s | 0.001272s | 0.001219s | byte equality observed |
| test_cycles.test | 10 | 0.001289s | 0.001305s | 0.001239s | byte equality observed |
| test_dynamic.test | 10 | 0.001295s | 0.001264s | 0.001247s | byte equality observed |
| test_dynamic_grammar.test | 10 | 0.001341s | 0.001397s | 0.001304s | byte equality observed |
| test_format.test | 10 | 0.001352s | 0.001294s | 0.001309s | byte equality observed |
| test_non_char.test | 10 | 0.001310s | 0.001281s | 0.001250s | byte equality observed |
| test_skip.test | 10 | 0.001287s | 0.001251s | 0.001257s | byte equality observed |
| test_static.test | 10 | 0.001280s | 0.001247s | 0.001257s | byte equality observed |
| test_symbols.test | 10 | 0.001475s | 0.001462s | 0.001436s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
