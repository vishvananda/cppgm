# libs/xpressive/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| regress.test | RUN | 2.488407 | 16.516061 | 11.971970 | 0.008736 | 0.010193 | 0.007917 |
| regress_u.test | RUN | 2.672998 | 16.972651 | 12.060669 | 0.008896 | 0.010387 | 0.008417 |
| c_traits.test | RUN | 2.478447 | 16.279068 | 11.537588 | 0.006916 | 0.008880 | 0.006931 |
| c_traits_u.test | RUN | 2.677947 | 16.901050 | 12.076242 | 0.007688 | 0.009611 | 0.007206 |
| test1.test | RUN | 0.870469 | 4.015121 | 3.425626 | 0.002062 | 0.002216 | 0.002032 |
| test2.test | RUN | 1.175572 | 5.796362 | 5.060495 | 0.002022 | 0.002278 | 0.002010 |
| test3.test | RUN | 1.157594 | 5.872428 | 5.142542 | 0.001992 | 0.002176 | 0.001960 |
| test4.test | RUN | 1.025813 | 4.786113 | 4.193567 | 0.001773 | 0.002204 | 0.001948 |
| test5.test | RUN | 1.078560 | 5.163376 | 4.451610 | 0.001982 | 0.001977 | 0.001814 |
| test6.test | RUN | 0.975067 | 4.293123 | 3.764992 | 0.001867 | 0.002174 | 0.002048 |
| test7.test | RUN | 0.945748 | 4.493081 | 3.872129 | 0.001946 | 0.002179 | 0.002006 |
| test8.test | RUN | 0.929854 | 4.314369 | 3.791943 | 0.001991 | 0.002160 | 0.001992 |
| test9.test | RUN | 1.015349 | 4.726568 | 4.173188 | 0.002163 | 0.002086 | 0.001997 |
| test10.test | RUN | 1.012376 | 4.386553 | 3.830810 | 0.001971 | 0.002200 | 0.002040 |
| test11.test | RUN | 0.966486 | 4.304937 | 3.838313 | 0.002014 | 0.002206 | 0.001798 |
| test1u.test | RUN | 0.872298 | 4.017042 | 3.377659 | 0.002462 | 0.002148 | 0.002016 |
| test2u.test | RUN | 1.201324 | 6.006000 | 5.128164 | 0.002222 | 0.002272 | 0.001931 |
| test3u.test | RUN | 1.202874 | 6.210702 | 5.284267 | 0.002096 | 0.002191 | 0.001962 |
| test4u.test | RUN | 1.025135 | 4.749908 | 4.157037 | 0.002124 | 0.002281 | 0.002064 |
| test5u.test | RUN | 1.098196 | 5.232556 | 4.662471 | 0.002005 | 0.002304 | 0.001946 |
| test6u.test | RUN | 1.005860 | 4.403285 | 3.869117 | 0.002203 | 0.002309 | 0.001950 |
| test7u.test | RUN | 0.979100 | 4.601621 | 3.963625 | 0.002194 | 0.002170 | 0.002033 |
| test8u.test | RUN | 0.930303 | 4.266784 | 3.730045 | 0.002000 | 0.002042 | 0.002027 |
| test9u.test | RUN | 1.014157 | 4.605873 | 4.280440 | 0.001908 | 0.002160 | 0.001987 |
| test10u.test | RUN | 0.995708 | 4.375430 | 3.848224 | 0.002082 | 0.002203 | 0.001986 |
| test11u.test | RUN | 0.999474 | 4.411740 | 3.986564 | 0.002134 | 0.002156 | 0.002076 |
| misc1.test | RUN | 1.874166 | 11.383341 | 8.953816 | 0.002622 | 0.002628 | 0.002449 |
| misc2.test | RUN | 1.874780 | 10.642956 | 8.719613 | 0.002220 | 0.002406 | 0.002068 |
| test_format.test | RUN | 1.994994 | 13.262531 | 9.904881 | 0.002279 | 0.002196 | 0.002044 |
| test_cycles.test | RUN | 0.830973 | 3.905498 | 3.138075 | 0.001916 | 0.002143 | 0.002026 |
| test_non_char.test | RUN | 1.618895 | 9.211706 | 7.322938 | 0.002356 | 0.002270 | 0.001965 |
| test_static.test | RUN | 0.787780 | 3.574452 | 2.862095 | 0.002041 | 0.002156 | 0.001829 |
| test_actions.test | RUN | 1.973047 | 10.836278 | 9.016868 | 0.002421 | 0.002471 | 0.002299 |
| test_assert.test | RUN | 1.101745 | 4.663397 | 4.101751 | 0.002194 | 0.002377 | 0.001904 |
| test_assert_with_placeholder.test | RUN | 1.028558 | 4.242566 | 3.710488 | 0.001999 | 0.002073 | 0.001888 |
| test_symbols.test | RUN | 2.034741 | 10.604712 | 10.061945 | 0.002572 | 0.002508 | 0.002472 |
| test_dynamic.test | RUN | 1.285842 | 7.272120 | 5.880480 | 0.002596 | 0.002010 | 0.002113 |
| test_dynamic_grammar.test | RUN | 1.367213 | 7.789729 | 6.191033 | 0.002459 | 0.002240 | 0.002084 |
| test_skip.test | RUN | 1.534090 | 7.742852 | 7.001176 | 0.002192 | 0.002167 | 0.001832 |
| multiple_defs.test | LINK | 2.525955 | 14.132568 | 11.780017 | — | — | — |
| test_basic_regex.test | COMPILE | 0.505224 | 1.109959 | 1.461475 | — | — | — |
| test_match_results.test | COMPILE | 0.337976 | 0.745421 | 0.952074 | — | — | — |
| test_regex_algorithms.test | COMPILE | 0.343377 | 0.742242 | 0.974592 | — | — | — |
| test_regex_compiler.test | COMPILE | 0.510242 | 1.188191 | 1.448882 | — | — | — |
| test_regex_constants.test | COMPILE | 0.027116 | 0.047612 | 0.050677 | — | — | — |
| test_regex_error.test | COMPILE | 0.177152 | 0.396856 | 0.509156 | — | — | — |
| test_regex_iterator.test | COMPILE | 0.341457 | 0.750142 | 0.950243 | — | — | — |
| test_regex_primitives.test | COMPILE | 0.518945 | 1.186083 | 1.429691 | — | — | — |
| test_regex_token_iterator.test | COMPILE | 0.327521 | 0.753998 | 0.923740 | — | — | — |
| test_regex_traits.test | COMPILE | 0.187061 | 0.403161 | 0.501302 | — | — | — |
| test_sub_match.test | COMPILE | 0.158224 | 0.324193 | 0.377619 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.093× | 1.090×, 1.096× | 0.996× |
| clang | 0.965× | 0.971×, 0.959× | 1.007× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| c_traits.test | 4 | 0.004816s | 0.006450s | 0.004869s | byte equality observed |
| c_traits_u.test | 3 | 0.005180s | 0.006664s | 0.005060s | byte equality observed |
| misc1.test | 10 | 0.001522s | 0.001511s | 0.001481s | byte equality observed |
| misc2.test | 10 | 0.001407s | 0.001376s | 0.001346s | byte equality observed |
| regress.test | 3 | 0.005865s | 0.007258s | 0.005336s | byte equality observed |
| regress_u.test | 3 | 0.006073s | 0.007410s | 0.005682s | byte equality observed |
| test1.test | 10 | 0.001278s | 0.001303s | 0.001277s | byte equality observed |
| test10.test | 10 | 0.001308s | 0.001272s | 0.001255s | byte equality observed |
| test10u.test | 10 | 0.001285s | 0.001278s | 0.001234s | byte equality observed |
| test11.test | 10 | 0.001285s | 0.001283s | 0.001250s | byte equality observed |
| test11u.test | 10 | 0.001286s | 0.001306s | 0.001294s | byte equality observed |
| test1u.test | 10 | 0.001288s | 0.001308s | 0.001279s | byte equality observed |
| test2.test | 10 | 0.001320s | 0.001339s | 0.001292s | byte equality observed |
| test2u.test | 10 | 0.001334s | 0.001322s | 0.001291s | byte equality observed |
| test3.test | 10 | 0.001310s | 0.001348s | 0.001300s | byte equality observed |
| test3u.test | 10 | 0.001325s | 0.001330s | 0.001331s | byte equality observed |
| test4.test | 10 | 0.001298s | 0.001301s | 0.001281s | byte equality observed |
| test4u.test | 10 | 0.001297s | 0.001291s | 0.001297s | byte equality observed |
| test5.test | 10 | 0.001322s | 0.001328s | 0.001306s | byte equality observed |
| test5u.test | 10 | 0.001321s | 0.001303s | 0.001317s | byte equality observed |
| test6.test | 10 | 0.001294s | 0.001303s | 0.001296s | byte equality observed |
| test6u.test | 10 | 0.001296s | 0.001318s | 0.001290s | byte equality observed |
| test7.test | 10 | 0.001300s | 0.001307s | 0.001231s | byte equality observed |
| test7u.test | 10 | 0.001294s | 0.001290s | 0.001263s | byte equality observed |
| test8.test | 10 | 0.001292s | 0.001289s | 0.001274s | byte equality observed |
| test8u.test | 10 | 0.001306s | 0.001308s | 0.001277s | byte equality observed |
| test9.test | 10 | 0.001326s | 0.001307s | 0.001302s | byte equality observed |
| test9u.test | 10 | 0.001300s | 0.001310s | 0.001283s | byte equality observed |
| test_actions.test | 10 | 0.001512s | 0.001487s | 0.001464s | byte equality observed |
| test_assert.test | 10 | 0.001344s | 0.001342s | 0.001311s | byte equality observed |
| test_assert_with_placeholder.test | 10 | 0.001281s | 0.001304s | 0.001252s | byte equality observed |
| test_cycles.test | 10 | 0.001288s | 0.001308s | 0.001274s | byte equality observed |
| test_dynamic.test | 10 | 0.001323s | 0.001291s | 0.001282s | byte equality observed |
| test_dynamic_grammar.test | 10 | 0.001345s | 0.001342s | 0.001323s | byte equality observed |
| test_format.test | 10 | 0.001342s | 0.001358s | 0.001340s | byte equality observed |
| test_non_char.test | 10 | 0.001296s | 0.001341s | 0.001309s | byte equality observed |
| test_skip.test | 10 | 0.001307s | 0.001302s | 0.001238s | byte equality observed |
| test_static.test | 10 | 0.001274s | 0.001247s | 0.001208s | byte equality observed |
| test_symbols.test | 10 | 0.001448s | 0.001419s | 0.001420s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
