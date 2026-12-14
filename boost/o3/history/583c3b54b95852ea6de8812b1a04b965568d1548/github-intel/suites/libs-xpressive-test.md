# libs/xpressive/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| regress.test | RUN | 2.557115 | 16.832078 | 12.724914 | 0.009034 | 0.010435 | 0.008155 |
| regress_u.test | RUN | 2.723438 | 17.559075 | 13.101089 | 0.008852 | 0.010766 | 0.009059 |
| c_traits.test | RUN | 2.566436 | 16.796274 | 12.278814 | 0.007189 | 0.008628 | 0.007177 |
| c_traits_u.test | RUN | 2.771088 | 17.376934 | 12.712382 | 0.007804 | 0.009780 | 0.007521 |
| test1.test | RUN | 0.899416 | 4.141075 | 3.715449 | 0.002148 | 0.002212 | 0.002022 |
| test2.test | RUN | 1.232576 | 6.028062 | 5.314261 | 0.002236 | 0.002457 | 0.001960 |
| test3.test | RUN | 1.209494 | 6.070618 | 5.342936 | 0.002313 | 0.002463 | 0.001987 |
| test4.test | RUN | 1.059796 | 4.949827 | 4.392207 | 0.002032 | 0.002188 | 0.002145 |
| test5.test | RUN | 1.131607 | 5.381812 | 4.619736 | 0.002142 | 0.002200 | 0.002013 |
| test6.test | RUN | 1.019978 | 4.458302 | 3.875655 | 0.002162 | 0.002258 | 0.002042 |
| test7.test | RUN | 0.983743 | 4.637607 | 3.985824 | 0.002274 | 0.002246 | 0.002117 |
| test8.test | RUN | 0.966257 | 4.496392 | 3.836744 | 0.002488 | 0.002263 | 0.001966 |
| test9.test | RUN | 1.043151 | 4.870653 | 4.331500 | 0.002426 | 0.002443 | 0.002033 |
| test10.test | RUN | 1.042593 | 4.579892 | 4.020182 | 0.001935 | 0.002098 | 0.001913 |
| test11.test | RUN | 1.007256 | 4.462536 | 3.965974 | 0.002114 | 0.002193 | 0.002132 |
| test1u.test | RUN | 0.902361 | 4.212748 | 3.482945 | 0.002251 | 0.002222 | 0.002114 |
| test2u.test | RUN | 1.253822 | 6.190578 | 5.449355 | 0.002187 | 0.002638 | 0.002199 |
| test3u.test | RUN | 1.247898 | 6.410688 | 5.628521 | 0.002138 | 0.002261 | 0.002192 |
| test4u.test | RUN | 1.061654 | 4.886121 | 4.426027 | 0.002780 | 0.002268 | 0.002275 |
| test5u.test | RUN | 1.139163 | 5.424812 | 4.875216 | 0.002286 | 0.002393 | 0.002177 |
| test6u.test | RUN | 1.039845 | 4.530751 | 4.136192 | 0.002212 | 0.002258 | 0.002175 |
| test7u.test | RUN | 1.027934 | 4.804277 | 4.223774 | 0.002139 | 0.002473 | 0.002186 |
| test8u.test | RUN | 0.971720 | 4.437813 | 3.919795 | 0.001988 | 0.002304 | 0.002054 |
| test9u.test | RUN | 1.065744 | 4.780834 | 4.380698 | 0.002159 | 0.002228 | 0.002025 |
| test10u.test | RUN | 1.027474 | 4.511545 | 4.038613 | 0.002216 | 0.002130 | 0.002223 |
| test11u.test | RUN | 1.029758 | 4.533872 | 4.167750 | 0.002316 | 0.002186 | 0.002128 |
| misc1.test | RUN | 1.934467 | 11.785230 | 9.351813 | 0.002866 | 0.002561 | 0.002339 |
| misc2.test | RUN | 1.923119 | 11.047161 | 8.849940 | 0.002301 | 0.002153 | 0.002222 |
| test_format.test | RUN | 2.053543 | 13.744569 | 10.370646 | 0.002328 | 0.002416 | 0.002146 |
| test_cycles.test | RUN | 0.861957 | 3.977419 | 3.186283 | 0.002149 | 0.002130 | 0.002182 |
| test_non_char.test | RUN | 1.686589 | 9.472842 | 7.519083 | 0.002229 | 0.002310 | 0.002019 |
| test_static.test | RUN | 0.800143 | 3.656235 | 2.889360 | 0.002243 | 0.002087 | 0.001894 |
| test_actions.test | RUN | 2.040737 | 11.161643 | 9.303653 | 0.002818 | 0.002495 | 0.002257 |
| test_assert.test | RUN | 1.114409 | 4.745649 | 4.204543 | 0.002242 | 0.002399 | 0.002274 |
| test_assert_with_placeholder.test | RUN | 1.054369 | 4.308758 | 3.802095 | 0.002125 | 0.002303 | 0.001984 |
| test_symbols.test | RUN | 2.103539 | 10.886578 | 10.408192 | 0.002675 | 0.002616 | 0.002619 |
| test_dynamic.test | RUN | 1.334235 | 7.417195 | 5.997574 | 0.002137 | 0.002077 | 0.002083 |
| test_dynamic_grammar.test | RUN | 1.377378 | 7.966312 | 6.189995 | 0.002532 | 0.002485 | 0.002092 |
| test_skip.test | RUN | 1.610689 | 7.956745 | 7.080835 | 0.002136 | 0.002237 | 0.001904 |
| multiple_defs.test | LINK | 2.630122 | 14.274949 | 11.889560 | — | — | — |
| test_basic_regex.test | COMPILE | 0.515340 | 1.094982 | 1.502935 | — | — | — |
| test_match_results.test | COMPILE | 0.335192 | 0.745412 | 0.955108 | — | — | — |
| test_regex_algorithms.test | COMPILE | 0.343221 | 0.726618 | 0.967684 | — | — | — |
| test_regex_compiler.test | COMPILE | 0.525497 | 1.210134 | 1.479674 | — | — | — |
| test_regex_constants.test | COMPILE | 0.027746 | 0.047021 | 0.052444 | — | — | — |
| test_regex_error.test | COMPILE | 0.190527 | 0.399331 | 0.513504 | — | — | — |
| test_regex_iterator.test | COMPILE | 0.343814 | 0.725440 | 0.960529 | — | — | — |
| test_regex_primitives.test | COMPILE | 0.507053 | 1.216165 | 1.359107 | — | — | — |
| test_regex_token_iterator.test | COMPILE | 0.312190 | 0.743665 | 0.933706 | — | — | — |
| test_regex_traits.test | COMPILE | 0.200627 | 0.395106 | 0.498228 | — | — | — |
| test_sub_match.test | COMPILE | 0.162411 | 0.327721 | 0.390248 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.086× | 1.081×, 1.091× | 0.997× |
| clang | 0.965× | 0.969×, 0.962× | 1.001× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| c_traits.test | 3 | 0.004816s | 0.006443s | 0.004790s | byte equality observed |
| c_traits_u.test | 3 | 0.005335s | 0.006772s | 0.005078s | byte equality observed |
| misc1.test | 10 | 0.001486s | 0.001507s | 0.001447s | byte equality observed |
| misc2.test | 10 | 0.001416s | 0.001387s | 0.001307s | byte equality observed |
| regress.test | 3 | 0.005851s | 0.007242s | 0.005402s | byte equality observed |
| regress_u.test | 3 | 0.006089s | 0.007483s | 0.005804s | byte equality observed |
| test1.test | 10 | 0.001253s | 0.001294s | 0.001210s | byte equality observed |
| test10.test | 10 | 0.001268s | 0.001298s | 0.001227s | byte equality observed |
| test10u.test | 10 | 0.001286s | 0.001255s | 0.001231s | byte equality observed |
| test11.test | 10 | 0.001280s | 0.001298s | 0.001246s | byte equality observed |
| test11u.test | 10 | 0.001281s | 0.001281s | 0.001219s | byte equality observed |
| test1u.test | 10 | 0.001287s | 0.001294s | 0.001256s | byte equality observed |
| test2.test | 10 | 0.001326s | 0.001318s | 0.001253s | byte equality observed |
| test2u.test | 10 | 0.001318s | 0.001341s | 0.001283s | byte equality observed |
| test3.test | 10 | 0.001283s | 0.001351s | 0.001251s | byte equality observed |
| test3u.test | 10 | 0.001308s | 0.001328s | 0.001272s | byte equality observed |
| test4.test | 10 | 0.001280s | 0.001316s | 0.001243s | byte equality observed |
| test4u.test | 10 | 0.001282s | 0.001297s | 0.001246s | byte equality observed |
| test5.test | 10 | 0.001304s | 0.001299s | 0.001272s | byte equality observed |
| test5u.test | 10 | 0.001307s | 0.001326s | 0.001259s | byte equality observed |
| test6.test | 10 | 0.001292s | 0.001271s | 0.001234s | byte equality observed |
| test6u.test | 10 | 0.001262s | 0.001294s | 0.001231s | byte equality observed |
| test7.test | 10 | 0.001255s | 0.001302s | 0.001216s | byte equality observed |
| test7u.test | 10 | 0.001269s | 0.001311s | 0.001242s | byte equality observed |
| test8.test | 10 | 0.001285s | 0.001315s | 0.001228s | byte equality observed |
| test8u.test | 10 | 0.001278s | 0.001283s | 0.001226s | byte equality observed |
| test9.test | 10 | 0.001283s | 0.001286s | 0.001238s | byte equality observed |
| test9u.test | 10 | 0.001293s | 0.001255s | 0.001271s | byte equality observed |
| test_actions.test | 10 | 0.001493s | 0.001496s | 0.001411s | byte equality observed |
| test_assert.test | 10 | 0.001332s | 0.001310s | 0.001297s | byte equality observed |
| test_assert_with_placeholder.test | 10 | 0.001262s | 0.001259s | 0.001232s | byte equality observed |
| test_cycles.test | 10 | 0.001294s | 0.001282s | 0.001228s | byte equality observed |
| test_dynamic.test | 10 | 0.001309s | 0.001277s | 0.001262s | byte equality observed |
| test_dynamic_grammar.test | 10 | 0.001340s | 0.001311s | 0.001290s | byte equality observed |
| test_format.test | 10 | 0.001336s | 0.001331s | 0.001280s | byte equality observed |
| test_non_char.test | 10 | 0.001296s | 0.001288s | 0.001248s | byte equality observed |
| test_skip.test | 10 | 0.001270s | 0.001249s | 0.001228s | byte equality observed |
| test_static.test | 10 | 0.001239s | 0.001228s | 0.001226s | byte equality observed |
| test_symbols.test | 10 | 0.001441s | 0.001421s | 0.001388s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
