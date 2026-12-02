# libs/xpressive/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| regress.test | RUN | 2.506046 | 16.768141 | 12.378103 | 0.008911 | 0.010365 | 0.007577 |
| regress_u.test | RUN | 2.700157 | 17.202348 | 12.622112 | 0.009137 | 0.010822 | 0.008340 |
| c_traits.test | RUN | 2.543426 | 16.341955 | 11.949982 | 0.007293 | 0.008964 | 0.006890 |
| c_traits_u.test | RUN | 2.714841 | 16.987498 | 12.317884 | 0.007440 | 0.009666 | 0.007091 |
| test1.test | RUN | 0.888676 | 4.113453 | 3.600909 | 0.002302 | 0.002272 | 0.001998 |
| test2.test | RUN | 1.202158 | 5.970872 | 5.150520 | 0.002665 | 0.002258 | 0.002100 |
| test3.test | RUN | 1.196285 | 6.035103 | 5.270415 | 0.002308 | 0.002535 | 0.002315 |
| test4.test | RUN | 1.039925 | 4.861964 | 4.292540 | 0.001806 | 0.002182 | 0.002048 |
| test5.test | RUN | 1.103205 | 5.316641 | 4.668019 | 0.002214 | 0.002455 | 0.002066 |
| test6.test | RUN | 0.991737 | 4.419542 | 3.937543 | 0.002163 | 0.002156 | 0.002037 |
| test7.test | RUN | 0.968816 | 4.562599 | 3.977431 | 0.002260 | 0.002242 | 0.002197 |
| test8.test | RUN | 0.953051 | 4.403137 | 3.795434 | 0.002151 | 0.002289 | 0.002109 |
| test9.test | RUN | 1.040547 | 4.789450 | 4.323934 | 0.002266 | 0.002321 | 0.002185 |
| test10.test | RUN | 1.039078 | 4.516219 | 4.010295 | 0.001972 | 0.002345 | 0.002209 |
| test11.test | RUN | 0.988928 | 4.381787 | 3.936341 | 0.002018 | 0.002130 | 0.002105 |
| test1u.test | RUN | 0.898389 | 4.131148 | 3.423677 | 0.002198 | 0.002369 | 0.002124 |
| test2u.test | RUN | 1.253971 | 6.150917 | 5.341788 | 0.002249 | 0.002430 | 0.002104 |
| test3u.test | RUN | 1.236631 | 6.270286 | 5.461849 | 0.002297 | 0.002447 | 0.002184 |
| test4u.test | RUN | 1.055763 | 4.819443 | 4.221711 | 0.002278 | 0.002336 | 0.002075 |
| test5u.test | RUN | 1.137347 | 5.391301 | 4.773461 | 0.002310 | 0.002496 | 0.002191 |
| test6u.test | RUN | 1.053849 | 4.457463 | 3.929906 | 0.002225 | 0.002531 | 0.002094 |
| test7u.test | RUN | 1.012508 | 4.725072 | 3.992736 | 0.002163 | 0.002306 | 0.002107 |
| test8u.test | RUN | 0.965159 | 4.396004 | 3.751382 | 0.002200 | 0.002219 | 0.002128 |
| test9u.test | RUN | 1.046734 | 4.786200 | 4.319563 | 0.002074 | 0.002386 | 0.002145 |
| test10u.test | RUN | 1.029412 | 4.450223 | 3.852999 | 0.002214 | 0.002412 | 0.002076 |
| test11u.test | RUN | 1.026427 | 4.514569 | 3.978177 | 0.002287 | 0.002291 | 0.002063 |
| misc1.test | RUN | 1.907847 | 11.667806 | 8.950008 | 0.002676 | 0.002762 | 0.002472 |
| misc2.test | RUN | 1.913750 | 10.980360 | 8.769112 | 0.002484 | 0.002471 | 0.002281 |
| test_format.test | RUN | 2.049448 | 13.544236 | 10.057877 | 0.002265 | 0.002464 | 0.002274 |
| test_cycles.test | RUN | 0.846726 | 4.021006 | 3.142978 | 0.002042 | 0.002126 | 0.001962 |
| test_non_char.test | RUN | 1.651647 | 9.417356 | 7.458737 | 0.002320 | 0.002360 | 0.002136 |
| test_static.test | RUN | 0.792636 | 3.631964 | 2.790739 | 0.002294 | 0.002148 | 0.002102 |
| test_actions.test | RUN | 2.006103 | 11.177132 | 9.155899 | 0.002692 | 0.002738 | 0.002638 |
| test_assert.test | RUN | 1.105370 | 4.794707 | 4.117802 | 0.002352 | 0.002369 | 0.002267 |
| test_assert_with_placeholder.test | RUN | 1.053110 | 4.273039 | 3.784941 | 0.002080 | 0.002368 | 0.001953 |
| test_symbols.test | RUN | 2.068738 | 10.868430 | 10.278445 | 0.002942 | 0.002506 | 0.002680 |
| test_dynamic.test | RUN | 1.320394 | 7.342846 | 6.074524 | 0.002273 | 0.002225 | 0.002094 |
| test_dynamic_grammar.test | RUN | 1.362308 | 7.808107 | 6.063380 | 0.002312 | 0.002523 | 0.002308 |
| test_skip.test | RUN | 1.582847 | 7.949199 | 7.159621 | 0.002191 | 0.002169 | 0.001987 |
| multiple_defs.test | LINK | 2.613254 | 14.408898 | 12.009755 | — | — | — |
| test_basic_regex.test | COMPILE | 0.513043 | 1.089772 | 1.479936 | — | — | — |
| test_match_results.test | COMPILE | 0.342415 | 0.748068 | 0.998427 | — | — | — |
| test_regex_algorithms.test | COMPILE | 0.346904 | 0.745272 | 0.993524 | — | — | — |
| test_regex_compiler.test | COMPILE | 0.514015 | 1.219300 | 1.479574 | — | — | — |
| test_regex_constants.test | COMPILE | 0.027888 | 0.049102 | 0.052533 | — | — | — |
| test_regex_error.test | COMPILE | 0.191462 | 0.405090 | 0.512069 | — | — | — |
| test_regex_iterator.test | COMPILE | 0.344019 | 0.743962 | 0.966639 | — | — | — |
| test_regex_primitives.test | COMPILE | 0.516073 | 1.220405 | 1.356105 | — | — | — |
| test_regex_token_iterator.test | COMPILE | 0.342419 | 0.753904 | 0.951557 | — | — | — |
| test_regex_traits.test | COMPILE | 0.193707 | 0.396029 | 0.515555 | — | — | — |
| test_sub_match.test | COMPILE | 0.165311 | 0.316363 | 0.367309 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.088× | 1.090×, 1.087× | 0.995× |
| clang | 0.977× | 0.982×, 0.972× | 0.994× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| c_traits.test | 3 | 0.004875s | 0.006433s | 0.004894s | byte equality observed |
| c_traits_u.test | 3 | 0.005305s | 0.006759s | 0.005146s | byte equality observed |
| misc1.test | 9 | 0.001528s | 0.001525s | 0.001465s | byte equality observed |
| misc2.test | 10 | 0.001392s | 0.001386s | 0.001313s | byte equality observed |
| regress.test | 3 | 0.005981s | 0.007163s | 0.005560s | byte equality observed |
| regress_u.test | 3 | 0.006155s | 0.007492s | 0.005916s | byte equality observed |
| test1.test | 10 | 0.001262s | 0.001282s | 0.001260s | byte equality observed |
| test10.test | 10 | 0.001281s | 0.001278s | 0.001295s | byte equality observed |
| test10u.test | 10 | 0.001268s | 0.001268s | 0.001262s | byte equality observed |
| test11.test | 10 | 0.001276s | 0.001265s | 0.001266s | byte equality observed |
| test11u.test | 10 | 0.001280s | 0.001293s | 0.001268s | byte equality observed |
| test1u.test | 10 | 0.001271s | 0.001265s | 0.001253s | byte equality observed |
| test2.test | 10 | 0.001310s | 0.001329s | 0.001286s | byte equality observed |
| test2u.test | 10 | 0.001315s | 0.001331s | 0.001285s | byte equality observed |
| test3.test | 10 | 0.001314s | 0.001326s | 0.001289s | byte equality observed |
| test3u.test | 10 | 0.001314s | 0.001340s | 0.001315s | byte equality observed |
| test4.test | 10 | 0.001276s | 0.001313s | 0.001301s | byte equality observed |
| test4u.test | 10 | 0.001291s | 0.001294s | 0.001268s | byte equality observed |
| test5.test | 10 | 0.001311s | 0.001309s | 0.001295s | byte equality observed |
| test5u.test | 10 | 0.001311s | 0.001310s | 0.001268s | byte equality observed |
| test6.test | 10 | 0.001279s | 0.001310s | 0.001259s | byte equality observed |
| test6u.test | 10 | 0.001304s | 0.001314s | 0.001246s | byte equality observed |
| test7.test | 10 | 0.001274s | 0.001320s | 0.001283s | byte equality observed |
| test7u.test | 10 | 0.001283s | 0.001282s | 0.001305s | byte equality observed |
| test8.test | 10 | 0.001264s | 0.001267s | 0.001273s | byte equality observed |
| test8u.test | 10 | 0.001275s | 0.001270s | 0.001251s | byte equality observed |
| test9.test | 10 | 0.001267s | 0.001277s | 0.001275s | byte equality observed |
| test9u.test | 10 | 0.001321s | 0.001288s | 0.001295s | byte equality observed |
| test_actions.test | 10 | 0.001496s | 0.001488s | 0.001460s | byte equality observed |
| test_assert.test | 10 | 0.001330s | 0.001333s | 0.001334s | byte equality observed |
| test_assert_with_placeholder.test | 10 | 0.001248s | 0.001270s | 0.001231s | byte equality observed |
| test_cycles.test | 10 | 0.001285s | 0.001285s | 0.001311s | byte equality observed |
| test_dynamic.test | 10 | 0.001278s | 0.001283s | 0.001246s | byte equality observed |
| test_dynamic_grammar.test | 7 | 0.001369s | 0.001366s | 0.001322s | byte equality observed |
| test_format.test | 8 | 0.001364s | 0.001345s | 0.001293s | byte equality observed |
| test_non_char.test | 10 | 0.001324s | 0.001300s | 0.001270s | byte equality observed |
| test_skip.test | 10 | 0.001262s | 0.001285s | 0.001266s | byte equality observed |
| test_static.test | 10 | 0.001233s | 0.001253s | 0.001251s | byte equality observed |
| test_symbols.test | 10 | 0.001449s | 0.001441s | 0.001449s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
