# libs/xpressive/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| regress.test | RUN | 2.293281 | 14.835908 | 11.893942 | 0.009132 | 0.010934 | 0.008328 |
| regress_u.test | RUN | 2.453299 | 15.172729 | 12.066662 | 0.008553 | 0.011056 | 0.008807 |
| c_traits.test | RUN | 2.302991 | 14.529523 | 11.658982 | 0.006826 | 0.009522 | 0.006721 |
| c_traits_u.test | RUN | 2.479719 | 15.152612 | 12.056871 | 0.007460 | 0.010256 | 0.007746 |
| test1.test | RUN | 0.876438 | 3.750924 | 3.562917 | 0.002800 | 0.002882 | 0.003062 |
| test2.test | RUN | 1.109677 | 5.321610 | 5.179731 | 0.002774 | 0.003082 | 0.003147 |
| test3.test | RUN | 1.104568 | 5.293710 | 5.193647 | 0.002675 | 0.003037 | 0.003164 |
| test4.test | RUN | 0.975265 | 4.295088 | 4.207414 | 0.002737 | 0.003024 | 0.003365 |
| test5.test | RUN | 1.023299 | 4.650731 | 4.544183 | 0.003027 | 0.003046 | 0.003088 |
| test6.test | RUN | 0.972634 | 4.022425 | 3.872548 | 0.002398 | 0.002785 | 0.003159 |
| test7.test | RUN | 0.929953 | 4.024694 | 3.954953 | 0.002728 | 0.002759 | 0.003294 |
| test8.test | RUN | 0.927506 | 3.848353 | 3.774687 | 0.002699 | 0.002870 | 0.003179 |
| test9.test | RUN | 0.994457 | 4.218640 | 4.322138 | 0.002980 | 0.002965 | 0.003457 |
| test10.test | RUN | 0.993324 | 3.973322 | 3.965023 | 0.002471 | 0.002845 | 0.002846 |
| test11.test | RUN | 0.961294 | 3.819931 | 4.090886 | 0.002599 | 0.002942 | 0.003285 |
| test1u.test | RUN | 0.887228 | 3.595457 | 3.558919 | 0.002990 | 0.002957 | 0.003182 |
| test2u.test | RUN | 1.218654 | 5.385829 | 5.524301 | 0.003036 | 0.003038 | 0.003182 |
| test3u.test | RUN | 1.187424 | 5.532536 | 5.689910 | 0.002844 | 0.003153 | 0.003581 |
| test4u.test | RUN | 1.007532 | 4.278596 | 4.461904 | 0.003124 | 0.002894 | 0.003355 |
| test5u.test | RUN | 1.070939 | 4.735053 | 4.978762 | 0.003079 | 0.003086 | 0.003163 |
| test6u.test | RUN | 0.998923 | 3.976316 | 4.143279 | 0.003087 | 0.002794 | 0.003298 |
| test7u.test | RUN | 0.953186 | 4.144668 | 4.125956 | 0.002826 | 0.002994 | 0.003064 |
| test8u.test | RUN | 0.917833 | 3.830579 | 3.872488 | 0.002796 | 0.002985 | 0.003104 |
| test9u.test | RUN | 0.997623 | 4.130352 | 4.408869 | 0.003063 | 0.003015 | 0.003351 |
| test10u.test | RUN | 0.984516 | 3.906973 | 3.931332 | 0.002879 | 0.003135 | 0.003202 |
| test11u.test | RUN | 0.977972 | 3.990632 | 4.163551 | 0.003302 | 0.003301 | 0.003135 |
| misc1.test | RUN | 1.772333 | 10.256519 | 9.143959 | 0.003997 | 0.003618 | 0.004119 |
| misc2.test | RUN | 1.848462 | 9.815699 | 8.908649 | 0.003445 | 0.003500 | 0.003614 |
| test_format.test | RUN | 1.939284 | 12.076100 | 10.490120 | 0.003450 | 0.003200 | 0.003375 |
| test_cycles.test | RUN | 0.860648 | 3.624276 | 3.285827 | 0.002973 | 0.003536 | 0.003134 |
| test_non_char.test | RUN | 1.558130 | 8.351525 | 7.890399 | 0.003252 | 0.003098 | 0.003452 |
| test_static.test | RUN | 0.768072 | 3.355333 | 2.800880 | 0.003086 | 0.002811 | 0.003297 |
| test_actions.test | RUN | 1.969345 | 9.782685 | 9.604372 | 0.004254 | 0.003752 | 0.004277 |
| test_assert.test | RUN | 1.086216 | 4.208901 | 4.286437 | 0.003177 | 0.003045 | 0.003493 |
| test_assert_with_placeholder.test | RUN | 1.081256 | 3.826257 | 3.898271 | 0.002922 | 0.002875 | 0.003149 |
| test_symbols.test | RUN | 2.174150 | 9.671770 | 10.777726 | 0.004230 | 0.003955 | 0.004419 |
| test_dynamic.test | RUN | 1.318054 | 6.542210 | 6.140552 | 0.003399 | 0.002879 | 0.003300 |
| test_dynamic_grammar.test | RUN | 1.385411 | 6.999168 | 6.340752 | 0.003694 | 0.003256 | 0.003488 |
| test_skip.test | RUN | 1.652990 | 7.361780 | 7.443918 | 0.003190 | 0.003039 | 0.003319 |
| multiple_defs.test | LINK | 2.612809 | 13.008358 | 12.510565 | — | — | — |
| test_basic_regex.test | COMPILE | 0.532007 | 1.062303 | 1.531517 | — | — | — |
| test_match_results.test | COMPILE | 0.369339 | 0.699453 | 1.043417 | — | — | — |
| test_regex_algorithms.test | COMPILE | 0.372351 | 0.710667 | 0.994485 | — | — | — |
| test_regex_compiler.test | COMPILE | 0.639050 | 1.167730 | 1.478018 | — | — | — |
| test_regex_constants.test | COMPILE | 0.032613 | 0.051124 | 0.060546 | — | — | — |
| test_regex_error.test | COMPILE | 0.211415 | 0.383092 | 0.550685 | — | — | — |
| test_regex_iterator.test | COMPILE | 0.394553 | 0.696078 | 0.929113 | — | — | — |
| test_regex_primitives.test | COMPILE | 0.574073 | 1.216723 | 1.418150 | — | — | — |
| test_regex_token_iterator.test | COMPILE | 0.349860 | 0.760290 | 0.899477 | — | — | — |
| test_regex_traits.test | COMPILE | 0.216662 | 0.372243 | 0.475187 | — | — | — |
| test_sub_match.test | COMPILE | 0.164214 | 0.301500 | 0.329482 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.076× | 1.085×, 1.067× | 0.983× |
| clang | 0.951×† | 0.979×, 0.924× | 0.984× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| c_traits.test | 3 | 0.006291s | 0.008030s | 0.006113s | byte equality observed |
| c_traits_u.test | 3 | 0.006918s | 0.008413s | 0.006542s | byte equality observed |
| misc1.test | 10 | 0.002534s | 0.002289s | 0.002543s | byte equality observed |
| misc2.test | 10 | 0.002267s | 0.002041s | 0.002226s | byte equality observed |
| regress.test | 3 | 0.007738s | 0.009172s | 0.007187s | byte equality observed |
| regress_u.test | 3 | 0.007922s | 0.009338s | 0.007473s | byte equality observed |
| test1.test | 10 | 0.001934s | 0.001807s | 0.001954s | byte equality observed |
| test10.test | 10 | 0.001928s | 0.001827s | 0.001988s | byte equality observed |
| test10u.test | 10 | 0.001967s | 0.001836s | 0.001927s | byte equality observed |
| test11.test | 10 | 0.001893s | 0.001834s | 0.001944s | byte equality observed |
| test11u.test | 10 | 0.001932s | 0.001833s | 0.001911s | byte equality observed |
| test1u.test | 10 | 0.001972s | 0.001850s | 0.001984s | byte equality observed |
| test2.test | 8 | 0.001974s | 0.001890s | 0.001990s | byte equality observed |
| test2u.test | 10 | 0.001970s | 0.001888s | 0.001996s | byte equality observed |
| test3.test | 10 | 0.001974s | 0.001869s | 0.001984s | byte equality observed |
| test3u.test | 10 | 0.001994s | 0.001920s | 0.001931s | byte equality observed |
| test4.test | 10 | 0.001905s | 0.001838s | 0.001937s | byte equality observed |
| test4u.test | 10 | 0.001951s | 0.001858s | 0.001969s | byte equality observed |
| test5.test | 10 | 0.001954s | 0.001897s | 0.001976s | byte equality observed |
| test5u.test | 10 | 0.001971s | 0.001856s | 0.001979s | byte equality observed |
| test6.test | 10 | 0.001906s | 0.001842s | 0.001925s | byte equality observed |
| test6u.test | 10 | 0.001945s | 0.001858s | 0.001983s | byte equality observed |
| test7.test | 10 | 0.001904s | 0.001838s | 0.001996s | byte equality observed |
| test7u.test | 10 | 0.001906s | 0.001818s | 0.001994s | byte equality observed |
| test8.test | 10 | 0.001926s | 0.001786s | 0.001947s | byte equality observed |
| test8u.test | 10 | 0.001891s | 0.001811s | 0.001976s | byte equality observed |
| test9.test | 10 | 0.001902s | 0.001837s | 0.001937s | byte equality observed |
| test9u.test | 10 | 0.001900s | 0.001829s | 0.001965s | byte equality observed |
| test_actions.test | 9 | 0.002398s | 0.002300s | 0.002444s | byte equality observed |
| test_assert.test | 10 | 0.001988s | 0.001862s | 0.002058s | byte equality observed |
| test_assert_with_placeholder.test | 10 | 0.001872s | 0.001797s | 0.001882s | byte equality observed |
| test_cycles.test | 10 | 0.001910s | 0.001808s | 0.001938s | byte equality observed |
| test_dynamic.test | 10 | 0.001932s | 0.001799s | 0.001950s | byte equality observed |
| test_dynamic_grammar.test | 10 | 0.002079s | 0.001902s | 0.002136s | byte equality observed |
| test_format.test | 8 | 0.002025s | 0.001894s | 0.002102s | byte equality observed |
| test_non_char.test | 9 | 0.002000s | 0.001870s | 0.001968s | byte equality observed |
| test_skip.test | 10 | 0.001910s | 0.001753s | 0.001893s | byte equality observed |
| test_static.test | 10 | 0.001782s | 0.001676s | 0.001803s | byte equality observed |
| test_symbols.test | 9 | 0.002252s | 0.002126s | 0.002301s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
