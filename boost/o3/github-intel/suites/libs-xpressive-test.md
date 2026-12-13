# libs/xpressive/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| regress.test | RUN | 2.439607 | 16.545758 | 11.825326 | 0.008630 | 0.010160 | 0.008072 |
| regress_u.test | RUN | 2.591981 | 16.590962 | 12.185606 | 0.008451 | 0.010348 | 0.008244 |
| c_traits.test | RUN | 2.468058 | 16.001951 | 11.679188 | 0.006764 | 0.008674 | 0.006585 |
| c_traits_u.test | RUN | 2.621467 | 16.845510 | 12.048065 | 0.007270 | 0.009693 | 0.007122 |
| test1.test | RUN | 0.857969 | 4.005601 | 3.455643 | 0.002045 | 0.002043 | 0.001875 |
| test2.test | RUN | 1.162700 | 5.808242 | 5.037039 | 0.001980 | 0.002244 | 0.002145 |
| test3.test | RUN | 1.161739 | 5.767162 | 5.010875 | 0.001840 | 0.002124 | 0.001946 |
| test4.test | RUN | 0.995288 | 4.667667 | 4.135433 | 0.001945 | 0.002042 | 0.001909 |
| test5.test | RUN | 1.058163 | 5.134355 | 4.505753 | 0.001727 | 0.002278 | 0.001625 |
| test6.test | RUN | 0.949208 | 4.285878 | 3.805331 | 0.001984 | 0.002063 | 0.001797 |
| test7.test | RUN | 0.927389 | 4.394532 | 3.837713 | 0.002001 | 0.002055 | 0.001822 |
| test8.test | RUN | 0.920884 | 4.262772 | 3.716231 | 0.001816 | 0.002013 | 0.001803 |
| test9.test | RUN | 0.995995 | 4.656214 | 4.140345 | 0.001754 | 0.002148 | 0.001893 |
| test10.test | RUN | 0.986556 | 4.379030 | 3.840136 | 0.001845 | 0.001991 | 0.001848 |
| test11.test | RUN | 0.947954 | 4.206528 | 3.820773 | 0.001901 | 0.002086 | 0.001860 |
| test1u.test | RUN | 0.853228 | 3.960972 | 3.326205 | 0.001966 | 0.002016 | 0.001899 |
| test2u.test | RUN | 1.177196 | 5.939192 | 5.165827 | 0.001990 | 0.002050 | 0.002015 |
| test3u.test | RUN | 1.184320 | 6.066287 | 5.278234 | 0.001842 | 0.002043 | 0.001966 |
| test4u.test | RUN | 1.010244 | 4.701530 | 4.082409 | 0.002161 | 0.002162 | 0.001836 |
| test5u.test | RUN | 1.091837 | 5.211858 | 4.580868 | 0.001837 | 0.002006 | 0.002017 |
| test6u.test | RUN | 0.982862 | 4.361017 | 3.871581 | 0.001844 | 0.002022 | 0.001888 |
| test7u.test | RUN | 0.957347 | 4.566401 | 4.009238 | 0.002185 | 0.002114 | 0.001847 |
| test8u.test | RUN | 0.923906 | 4.250400 | 3.646486 | 0.002029 | 0.002025 | 0.001887 |
| test9u.test | RUN | 0.992448 | 4.581389 | 4.190134 | 0.001800 | 0.002257 | 0.001946 |
| test10u.test | RUN | 0.978436 | 4.335307 | 3.869073 | 0.001929 | 0.002130 | 0.001954 |
| test11u.test | RUN | 0.993965 | 4.378348 | 4.063289 | 0.001965 | 0.002047 | 0.001860 |
| misc1.test | RUN | 1.846640 | 11.282041 | 8.706228 | 0.002429 | 0.002523 | 0.002365 |
| misc2.test | RUN | 1.823612 | 10.619386 | 8.484040 | 0.002045 | 0.002141 | 0.002117 |
| test_format.test | RUN | 1.970945 | 13.261815 | 9.964360 | 0.002013 | 0.002209 | 0.001954 |
| test_cycles.test | RUN | 0.817787 | 3.912063 | 3.149894 | 0.001815 | 0.002119 | 0.001886 |
| test_non_char.test | RUN | 1.596707 | 9.122273 | 7.399529 | 0.001906 | 0.002188 | 0.001969 |
| test_static.test | RUN | 0.765084 | 3.531259 | 2.720203 | 0.001927 | 0.001924 | 0.001974 |
| test_actions.test | RUN | 1.902761 | 10.769479 | 8.864326 | 0.002432 | 0.002406 | 0.002302 |
| test_assert.test | RUN | 1.078015 | 4.615784 | 4.116130 | 0.002031 | 0.002203 | 0.001986 |
| test_assert_with_placeholder.test | RUN | 0.996924 | 4.168394 | 3.713252 | 0.001913 | 0.001998 | 0.001889 |
| test_symbols.test | RUN | 1.976964 | 10.579837 | 9.979258 | 0.002475 | 0.002649 | 0.002304 |
| test_dynamic.test | RUN | 1.288639 | 7.247173 | 5.927821 | 0.001994 | 0.001950 | 0.001891 |
| test_dynamic_grammar.test | RUN | 1.328241 | 7.721251 | 6.126152 | 0.002191 | 0.002181 | 0.002061 |
| test_skip.test | RUN | 1.522996 | 7.669436 | 6.898295 | 0.001925 | 0.001908 | 0.001949 |
| multiple_defs.test | LINK | 2.530077 | 14.100304 | 11.799037 | — | — | — |
| test_basic_regex.test | COMPILE | 0.498802 | 1.105266 | 1.448593 | — | — | — |
| test_match_results.test | COMPILE | 0.322411 | 0.732172 | 1.006999 | — | — | — |
| test_regex_algorithms.test | COMPILE | 0.331499 | 0.747185 | 1.000768 | — | — | — |
| test_regex_compiler.test | COMPILE | 0.503025 | 1.174753 | 1.467222 | — | — | — |
| test_regex_constants.test | COMPILE | 0.027156 | 0.048478 | 0.050039 | — | — | — |
| test_regex_error.test | COMPILE | 0.182682 | 0.389501 | 0.532993 | — | — | — |
| test_regex_iterator.test | COMPILE | 0.324556 | 0.715855 | 0.948244 | — | — | — |
| test_regex_primitives.test | COMPILE | 0.462732 | 1.170527 | 1.279201 | — | — | — |
| test_regex_token_iterator.test | COMPILE | 0.316760 | 0.726667 | 0.921093 | — | — | — |
| test_regex_traits.test | COMPILE | 0.183397 | 0.390203 | 0.497181 | — | — | — |
| test_sub_match.test | COMPILE | 0.150467 | 0.263742 | 0.382856 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.092× | 1.094×, 1.090× | 1.005× |
| clang | 0.970× | 0.973×, 0.967× | 1.001× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| c_traits.test | 3 | 0.004750s | 0.006334s | 0.004757s | byte equality observed |
| c_traits_u.test | 3 | 0.005237s | 0.006770s | 0.005091s | byte equality observed |
| misc1.test | 10 | 0.001506s | 0.001476s | 0.001435s | byte equality observed |
| misc2.test | 10 | 0.001395s | 0.001365s | 0.001344s | byte equality observed |
| regress.test | 3 | 0.005802s | 0.007196s | 0.005355s | byte equality observed |
| regress_u.test | 3 | 0.006088s | 0.007498s | 0.005717s | byte equality observed |
| test1.test | 10 | 0.001267s | 0.001296s | 0.001224s | byte equality observed |
| test10.test | 10 | 0.001262s | 0.001279s | 0.001238s | byte equality observed |
| test10u.test | 10 | 0.001247s | 0.001255s | 0.001233s | byte equality observed |
| test11.test | 10 | 0.001253s | 0.001278s | 0.001240s | byte equality observed |
| test11u.test | 10 | 0.001266s | 0.001270s | 0.001271s | byte equality observed |
| test1u.test | 10 | 0.001285s | 0.001275s | 0.001235s | byte equality observed |
| test2.test | 10 | 0.001288s | 0.001302s | 0.001268s | byte equality observed |
| test2u.test | 10 | 0.001296s | 0.001331s | 0.001280s | byte equality observed |
| test3.test | 10 | 0.001298s | 0.001317s | 0.001276s | byte equality observed |
| test3u.test | 10 | 0.001317s | 0.001310s | 0.001256s | byte equality observed |
| test4.test | 10 | 0.001246s | 0.001311s | 0.001257s | byte equality observed |
| test4u.test | 9 | 0.001286s | 0.001305s | 0.001264s | byte equality observed |
| test5.test | 10 | 0.001271s | 0.001309s | 0.001270s | byte equality observed |
| test5u.test | 10 | 0.001279s | 0.001301s | 0.001258s | byte equality observed |
| test6.test | 10 | 0.001279s | 0.001254s | 0.001239s | byte equality observed |
| test6u.test | 10 | 0.001282s | 0.001260s | 0.001229s | byte equality observed |
| test7.test | 10 | 0.001249s | 0.001279s | 0.001230s | byte equality observed |
| test7u.test | 10 | 0.001274s | 0.001279s | 0.001227s | byte equality observed |
| test8.test | 10 | 0.001258s | 0.001251s | 0.001249s | byte equality observed |
| test8u.test | 10 | 0.001263s | 0.001293s | 0.001251s | byte equality observed |
| test9.test | 10 | 0.001263s | 0.001272s | 0.001241s | byte equality observed |
| test9u.test | 10 | 0.001262s | 0.001258s | 0.001249s | byte equality observed |
| test_actions.test | 10 | 0.001489s | 0.001475s | 0.001418s | byte equality observed |
| test_assert.test | 10 | 0.001333s | 0.001308s | 0.001290s | byte equality observed |
| test_assert_with_placeholder.test | 10 | 0.001261s | 0.001234s | 0.001252s | byte equality observed |
| test_cycles.test | 10 | 0.001278s | 0.001275s | 0.001231s | byte equality observed |
| test_dynamic.test | 10 | 0.001299s | 0.001238s | 0.001262s | byte equality observed |
| test_dynamic_grammar.test | 10 | 0.001317s | 0.001346s | 0.001275s | byte equality observed |
| test_format.test | 10 | 0.001320s | 0.001333s | 0.001285s | byte equality observed |
| test_non_char.test | 10 | 0.001314s | 0.001305s | 0.001280s | byte equality observed |
| test_skip.test | 10 | 0.001254s | 0.001271s | 0.001231s | byte equality observed |
| test_static.test | 10 | 0.001227s | 0.001224s | 0.001215s | byte equality observed |
| test_symbols.test | 10 | 0.001412s | 0.001413s | 0.001380s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
