# libs/xpressive/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| regress.test | RUN | 3.519891 | 22.260575 | 14.438438 | 0.010072 | 0.012052 | 0.008486 |
| regress_u.test | RUN | 3.396385 | 20.785202 | 14.427357 | 0.010847 | 0.011147 | 0.008564 |
| c_traits.test | RUN | 3.152847 | 20.242727 | 13.795449 | 0.009400 | 0.009310 | 0.006897 |
| c_traits_u.test | RUN | 3.399884 | 20.844788 | 13.527024 | 0.010124 | 0.012054 | 0.008146 |
| test1.test | RUN | 1.211493 | 5.065539 | 3.744802 | 0.003515 | 0.004130 | 0.004275 |
| test2.test | RUN | 1.719161 | 7.003443 | 5.586939 | 0.004245 | 0.002762 | 0.002288 |
| test3.test | RUN | 1.777578 | 6.822852 | 5.835773 | 0.004951 | 0.002816 | 0.003929 |
| test4.test | RUN | 1.525877 | 5.624147 | 4.706284 | 0.004133 | 0.003251 | 0.002424 |
| test5.test | RUN | 1.668258 | 6.185208 | 5.065362 | 0.004510 | 0.002456 | 0.003063 |
| test6.test | RUN | 1.532120 | 5.076010 | 4.249218 | 0.005619 | 0.002667 | 0.002643 |
| test7.test | RUN | 1.493213 | 5.426402 | 4.886327 | 0.006054 | 0.004537 | 0.002248 |
| test8.test | RUN | 1.478529 | 5.559003 | 4.739081 | 0.004107 | 0.003434 | 0.002443 |
| test9.test | RUN | 1.625861 | 6.653973 | 5.181036 | 0.004150 | 0.004415 | 0.002314 |
| test10.test | RUN | 1.383480 | 6.432084 | 4.269733 | 0.002762 | 0.004203 | 0.002138 |
| test11.test | RUN | 1.324633 | 6.337308 | 4.283739 | 0.002914 | 0.005088 | 0.003022 |
| test1u.test | RUN | 1.168504 | 6.086079 | 3.660665 | 0.002766 | 0.004963 | 0.002603 |
| test2u.test | RUN | 1.552966 | 7.578251 | 5.897296 | 0.004403 | 0.002681 | 0.004226 |
| test3u.test | RUN | 1.502645 | 7.723695 | 6.048146 | 0.002211 | 0.004438 | 0.004401 |
| test4u.test | RUN | 1.279187 | 5.402607 | 4.814628 | 0.002569 | 0.002281 | 0.002665 |
| test5u.test | RUN | 1.370147 | 6.077255 | 5.448952 | 0.002569 | 0.019023 | 0.003770 |
| test6u.test | RUN | 1.174690 | 5.925524 | 4.558302 | 0.002560 | 0.002470 | 0.005130 |
| test7u.test | RUN | 1.048073 | 6.204530 | 4.676884 | 0.002336 | 0.002503 | 0.002408 |
| test8u.test | RUN | 1.009027 | 5.766536 | 4.528112 | 0.002226 | 0.003020 | 0.002993 |
| test9u.test | RUN | 1.085103 | 5.670799 | 5.082993 | 0.002323 | 0.002889 | 0.002634 |
| test10u.test | RUN | 1.074857 | 5.384641 | 4.688333 | 0.002260 | 0.002585 | 0.002949 |
| test11u.test | RUN | 1.096646 | 5.346628 | 4.679039 | 0.002342 | 0.003626 | 0.004441 |
| misc1.test | RUN | 2.102998 | 12.939181 | 10.651888 | 0.003006 | 0.003697 | 0.004427 |
| misc2.test | RUN | 2.138060 | 12.088955 | 10.301017 | 0.003273 | 0.004082 | 0.002874 |
| test_format.test | RUN | 2.272912 | 14.543995 | 11.616961 | 0.003765 | 0.002592 | 0.003163 |
| test_cycles.test | RUN | 0.914718 | 4.251470 | 3.722998 | 0.003853 | 0.003076 | 0.004497 |
| test_non_char.test | RUN | 2.022518 | 10.095013 | 8.610795 | 0.003357 | 0.002803 | 0.004207 |
| test_static.test | RUN | 1.026402 | 3.884795 | 3.264051 | 0.003250 | 0.002428 | 0.003994 |
| test_actions.test | RUN | 2.435599 | 12.513361 | 11.126959 | 0.004109 | 0.003053 | 0.004389 |
| test_assert.test | RUN | 1.300746 | 5.018385 | 5.104012 | 0.002915 | 0.002480 | 0.004256 |
| test_assert_with_placeholder.test | RUN | 1.220025 | 5.002634 | 4.526035 | 0.003107 | 0.002554 | 0.005346 |
| test_symbols.test | RUN | 2.821426 | 12.752277 | 11.989927 | 0.003693 | 0.003328 | 0.003140 |
| test_dynamic.test | RUN | 1.643774 | 8.434322 | 6.548934 | 0.003887 | 0.002922 | 0.002562 |
| test_dynamic_grammar.test | RUN | 1.776075 | 8.480020 | 6.813966 | 0.003409 | 0.002974 | 0.002342 |
| test_skip.test | RUN | 2.122324 | 8.980106 | 7.833936 | 0.002558 | 0.002461 | 0.002330 |
| multiple_defs.test | LINK | 3.474679 | 16.552014 | 12.959840 | — | — | — |
| test_basic_regex.test | COMPILE | 0.673449 | 1.171004 | 1.594371 | — | — | — |
| test_match_results.test | COMPILE | 0.445840 | 0.844821 | 1.114068 | — | — | — |
| test_regex_algorithms.test | COMPILE | 0.823671 | 0.859353 | 1.054830 | — | — | — |
| test_regex_compiler.test | COMPILE | 1.442541 | 1.535329 | 1.618350 | — | — | — |
| test_regex_constants.test | COMPILE | 0.033234 | 0.053784 | 0.057931 | — | — | — |
| test_regex_error.test | COMPILE | 0.628788 | 0.513812 | 0.577119 | — | — | — |
| test_regex_iterator.test | COMPILE | 0.526384 | 0.958152 | 1.040070 | — | — | — |
| test_regex_primitives.test | COMPILE | 0.711648 | 1.635738 | 1.401288 | — | — | — |
| test_regex_token_iterator.test | COMPILE | 0.388149 | 0.932045 | 1.024992 | — | — | — |
| test_regex_traits.test | COMPILE | 0.223142 | 0.532971 | 0.562430 | — | — | — |
| test_sub_match.test | COMPILE | 0.163927 | 0.437970 | 0.307867 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.242×† | 1.274×, 1.210× | 1.043× |
| clang | 1.016×† | 1.093×, 0.939× | 1.261× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| c_traits.test | 3 | 0.005238s | 0.008950s | 0.004929s | byte equality observed |
| c_traits_u.test | 3 | 0.005576s | 0.009534s | 0.005214s | byte equality observed |
| misc1.test | 7 | 0.001637s | 0.002293s | 0.001512s | byte equality observed |
| misc2.test | 8 | 0.001441s | 0.002048s | 0.001365s | byte equality observed |
| regress.test | 3 | 0.006304s | 0.009813s | 0.005504s | byte equality observed |
| regress_u.test | 3 | 0.006437s | 0.010245s | 0.006032s | byte equality observed |
| test1.test | 9 | 0.001443s | 0.001812s | 0.001256s | byte equality observed |
| test10.test | 10 | 0.001410s | 0.001755s | 0.001287s | byte equality observed |
| test10u.test | 9 | 0.001446s | 0.001746s | 0.001292s | byte equality observed |
| test11.test | 10 | 0.001437s | 0.001717s | 0.001254s | byte equality observed |
| test11u.test | 9 | 0.001442s | 0.001721s | 0.001294s | byte equality observed |
| test1u.test | 8 | 0.001433s | 0.001795s | 0.001326s | byte equality observed |
| test2.test | 8 | 0.001445s | 0.001928s | 0.001351s | byte equality observed |
| test2u.test | 7 | 0.001475s | 0.001895s | 0.001350s | byte equality observed |
| test3.test | 8 | 0.001448s | 0.001875s | 0.001377s | byte equality observed |
| test3u.test | 8 | 0.001457s | 0.001861s | 0.001327s | byte equality observed |
| test4.test | 9 | 0.001460s | 0.001752s | 0.001312s | byte equality observed |
| test4u.test | 8 | 0.001456s | 0.001770s | 0.001277s | byte equality observed |
| test5.test | 5 | 0.001524s | 0.001760s | 0.001265s | byte equality observed |
| test5u.test | 7 | 0.001504s | 0.001838s | 0.001423s | byte equality observed |
| test6.test | 8 | 0.001429s | 0.001783s | 0.001378s | byte equality observed |
| test6u.test | 9 | 0.001437s | 0.001749s | 0.001297s | byte equality observed |
| test7.test | 9 | 0.001400s | 0.001790s | 0.001282s | byte equality observed |
| test7u.test | 10 | 0.001430s | 0.001756s | 0.001290s | byte equality observed |
| test8.test | 9 | 0.001413s | 0.001753s | 0.001272s | byte equality observed |
| test8u.test | 9 | 0.001416s | 0.001745s | 0.001288s | byte equality observed |
| test9.test | 10 | 0.001417s | 0.001754s | 0.001324s | byte equality observed |
| test9u.test | 9 | 0.001432s | 0.001787s | 0.001328s | byte equality observed |
| test_actions.test | 7 | 0.001669s | 0.002183s | 0.001513s | byte equality observed |
| test_assert.test | 10 | 0.001493s | 0.001794s | 0.001283s | byte equality observed |
| test_assert_with_placeholder.test | 10 | 0.001416s | 0.001728s | 0.001264s | byte equality observed |
| test_cycles.test | 9 | 0.001489s | 0.001771s | 0.001262s | byte equality observed |
| test_dynamic.test | 8 | 0.001492s | 0.001819s | 0.001321s | byte equality observed |
| test_dynamic_grammar.test | 7 | 0.001605s | 0.001903s | 0.001382s | byte equality observed |
| test_format.test | 7 | 0.001593s | 0.001903s | 0.001364s | byte equality observed |
| test_non_char.test | 9 | 0.001542s | 0.001827s | 0.001311s | byte equality observed |
| test_skip.test | 9 | 0.001496s | 0.001763s | 0.001268s | byte equality observed |
| test_static.test | 9 | 0.001420s | 0.001683s | 0.001284s | byte equality observed |
| test_symbols.test | 8 | 0.001733s | 0.001893s | 0.001522s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
