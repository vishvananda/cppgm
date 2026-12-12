# libs/xpressive/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| regress.test | RUN | 3.571783 | 23.329545 | 20.068770 | 0.014251 | 0.019069 | 0.013189 |
| regress_u.test | RUN | 3.727118 | 23.777620 | 19.850795 | 0.014014 | 0.017749 | 0.013362 |
| c_traits.test | RUN | 3.540856 | 22.704272 | 18.774625 | 0.010847 | 0.015739 | 0.010927 |
| c_traits_u.test | RUN | 3.925108 | 23.349744 | 19.540961 | 0.012391 | 0.018124 | 0.012839 |
| test1.test | RUN | 1.374224 | 6.008273 | 6.055077 | 0.003333 | 0.003657 | 0.003639 |
| test2.test | RUN | 1.830789 | 8.445773 | 8.682252 | 0.003541 | 0.003631 | 0.003687 |
| test3.test | RUN | 1.844787 | 8.363113 | 8.911759 | 0.003591 | 0.003742 | 0.003667 |
| test4.test | RUN | 1.600659 | 6.932381 | 7.374384 | 0.003383 | 0.003551 | 0.003758 |
| test5.test | RUN | 1.700112 | 7.550790 | 8.026532 | 0.003625 | 0.003932 | 0.004092 |
| test6.test | RUN | 1.535646 | 6.362823 | 6.963373 | 0.003762 | 0.003911 | 0.003923 |
| test7.test | RUN | 1.502127 | 6.593551 | 7.103934 | 0.003312 | 0.003729 | 0.003740 |
| test8.test | RUN | 1.483085 | 6.377678 | 6.786384 | 0.003644 | 0.003565 | 0.003702 |
| test9.test | RUN | 1.597283 | 6.950601 | 7.699927 | 0.003608 | 0.003285 | 0.003263 |
| test10.test | RUN | 1.596021 | 6.571579 | 7.032746 | 0.003218 | 0.003307 | 0.003237 |
| test11.test | RUN | 1.534694 | 6.359934 | 7.046289 | 0.003494 | 0.003744 | 0.003701 |
| test1u.test | RUN | 1.407876 | 5.969843 | 6.155354 | 0.003310 | 0.003822 | 0.003932 |
| test2u.test | RUN | 1.901839 | 8.794119 | 9.179700 | 0.003678 | 0.003813 | 0.003934 |
| test3u.test | RUN | 1.878241 | 8.947677 | 9.602399 | 0.003590 | 0.003765 | 0.004057 |
| test4u.test | RUN | 1.595194 | 6.990763 | 7.367907 | 0.003315 | 0.003463 | 0.003652 |
| test5u.test | RUN | 1.733441 | 7.725151 | 8.244017 | 0.003695 | 0.003895 | 0.004037 |
| test6u.test | RUN | 1.609593 | 6.567575 | 6.988369 | 0.003635 | 0.003450 | 0.003530 |
| test7u.test | RUN | 1.557077 | 6.783705 | 7.060530 | 0.003506 | 0.003709 | 0.004029 |
| test8u.test | RUN | 1.471971 | 6.250736 | 6.661104 | 0.003448 | 0.003901 | 0.003847 |
| test9u.test | RUN | 1.623523 | 6.824965 | 7.518521 | 0.003418 | 0.003549 | 0.003384 |
| test10u.test | RUN | 1.625231 | 6.618334 | 7.024202 | 0.003479 | 0.003259 | 0.003613 |
| test11u.test | RUN | 1.563950 | 6.323579 | 7.335352 | 0.003837 | 0.003245 | 0.004007 |
| misc1.test | RUN | 2.787139 | 16.180914 | 14.985804 | 0.004620 | 0.004828 | 0.004799 |
| misc2.test | RUN | 2.767345 | 15.271053 | 14.564418 | 0.004012 | 0.003905 | 0.004083 |
| test_format.test | RUN | 2.924452 | 18.627563 | 16.593884 | 0.003760 | 0.003606 | 0.004130 |
| test_cycles.test | RUN | 1.321197 | 5.865356 | 5.779344 | 0.003483 | 0.003587 | 0.003677 |
| test_non_char.test | RUN | 2.410236 | 13.056485 | 12.664476 | 0.003784 | 0.003670 | 0.004024 |
| test_static.test | RUN | 1.233171 | 5.316912 | 5.084202 | 0.003691 | 0.003742 | 0.003660 |
| test_actions.test | RUN | 2.906811 | 15.963339 | 15.402646 | 0.004782 | 0.005296 | 0.005188 |
| test_assert.test | RUN | 1.721794 | 7.005825 | 7.478884 | 0.003934 | 0.004026 | 0.003961 |
| test_assert_with_placeholder.test | RUN | 1.629089 | 6.353340 | 6.620560 | 0.003481 | 0.003492 | 0.003305 |
| test_symbols.test | RUN | 3.108627 | 15.833733 | 17.354085 | 0.005408 | 0.004870 | 0.005113 |
| test_dynamic.test | RUN | 1.977323 | 10.787886 | 10.188970 | 0.003657 | 0.003530 | 0.003122 |
| test_dynamic_grammar.test | RUN | 2.072288 | 11.006612 | 10.179123 | 0.003713 | 0.003983 | 0.003975 |
| test_skip.test | RUN | 2.343240 | 11.563070 | 11.886592 | 0.003586 | 0.003928 | 0.003489 |
| multiple_defs.test | LINK | 3.817114 | 21.267031 | 19.605775 | — | — | — |
| test_basic_regex.test | COMPILE | 0.870267 | 1.811021 | 2.783977 | — | — | — |
| test_match_results.test | COMPILE | 0.585179 | 1.218391 | 1.908102 | — | — | — |
| test_regex_algorithms.test | COMPILE | 0.584357 | 1.291494 | 1.923064 | — | — | — |
| test_regex_compiler.test | COMPILE | 0.867639 | 2.020075 | 2.865156 | — | — | — |
| test_regex_constants.test | COMPILE | 0.048703 | 0.087352 | 0.099693 | — | — | — |
| test_regex_error.test | COMPILE | 0.313384 | 0.694322 | 1.084530 | — | — | — |
| test_regex_iterator.test | COMPILE | 0.577006 | 1.268265 | 1.893579 | — | — | — |
| test_regex_primitives.test | COMPILE | 0.830875 | 1.994500 | 2.586939 | — | — | — |
| test_regex_token_iterator.test | COMPILE | 0.542257 | 1.260568 | 1.928562 | — | — | — |
| test_regex_traits.test | COMPILE | 0.335283 | 0.688170 | 1.001675 | — | — | — |
| test_sub_match.test | COMPILE | 0.248968 | 0.541914 | 0.783575 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.107× | 1.114×, 1.100× | 1.005× |
| clang | 0.936× | 0.933×, 0.939× | 0.985× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| c_traits.test | 2 | 0.010165s | 0.014311s | 0.009292s | byte equality observed |
| c_traits_u.test | 2 | 0.011676s | 0.015582s | 0.009735s | byte equality observed |
| misc1.test | 7 | 0.003187s | 0.003106s | 0.003140s | byte equality observed |
| misc2.test | 8 | 0.002826s | 0.002756s | 0.002757s | byte equality observed |
| regress.test | 2 | 0.013495s | 0.016956s | 0.011453s | byte equality observed |
| regress_u.test | 2 | 0.013591s | 0.017625s | 0.011982s | byte equality observed |
| test1.test | 6 | 0.002567s | 0.002570s | 0.002479s | byte equality observed |
| test10.test | 9 | 0.002583s | 0.002485s | 0.002442s | byte equality observed |
| test10u.test | 9 | 0.002535s | 0.002508s | 0.002508s | byte equality observed |
| test11.test | 9 | 0.002517s | 0.002563s | 0.002489s | byte equality observed |
| test11u.test | 9 | 0.002549s | 0.002523s | 0.002457s | byte equality observed |
| test1u.test | 9 | 0.002588s | 0.002536s | 0.002501s | byte equality observed |
| test2.test | 8 | 0.002592s | 0.002654s | 0.002603s | byte equality observed |
| test2u.test | 8 | 0.002643s | 0.002681s | 0.002592s | byte equality observed |
| test3.test | 8 | 0.002653s | 0.002621s | 0.002541s | byte equality observed |
| test3u.test | 9 | 0.002609s | 0.002688s | 0.002480s | byte equality observed |
| test4.test | 8 | 0.002558s | 0.002634s | 0.002477s | byte equality observed |
| test4u.test | 9 | 0.002579s | 0.002534s | 0.002495s | byte equality observed |
| test5.test | 9 | 0.002604s | 0.002603s | 0.002507s | byte equality observed |
| test5u.test | 9 | 0.002574s | 0.002636s | 0.002528s | byte equality observed |
| test6.test | 9 | 0.002551s | 0.002521s | 0.002459s | byte equality observed |
| test6u.test | 8 | 0.002612s | 0.002554s | 0.002475s | byte equality observed |
| test7.test | 8 | 0.002556s | 0.002611s | 0.002415s | byte equality observed |
| test7u.test | 9 | 0.002565s | 0.002567s | 0.002493s | byte equality observed |
| test8.test | 9 | 0.002576s | 0.002587s | 0.002453s | byte equality observed |
| test8u.test | 9 | 0.002572s | 0.002546s | 0.002466s | byte equality observed |
| test9.test | 9 | 0.002572s | 0.002540s | 0.002522s | byte equality observed |
| test9u.test | 9 | 0.002600s | 0.002570s | 0.002548s | byte equality observed |
| test_actions.test | 6 | 0.003323s | 0.003306s | 0.003140s | byte equality observed |
| test_assert.test | 8 | 0.002677s | 0.002673s | 0.002611s | byte equality observed |
| test_assert_with_placeholder.test | 8 | 0.002537s | 0.002489s | 0.002450s | byte equality observed |
| test_cycles.test | 6 | 0.002595s | 0.002566s | 0.002485s | byte equality observed |
| test_dynamic.test | 8 | 0.002574s | 0.002518s | 0.002468s | byte equality observed |
| test_dynamic_grammar.test | 8 | 0.002749s | 0.002686s | 0.002675s | byte equality observed |
| test_format.test | 8 | 0.002690s | 0.002634s | 0.002537s | byte equality observed |
| test_non_char.test | 8 | 0.002585s | 0.002672s | 0.002577s | byte equality observed |
| test_skip.test | 9 | 0.002549s | 0.002361s | 0.002481s | byte equality observed |
| test_static.test | 9 | 0.002381s | 0.002336s | 0.002292s | byte equality observed |
| test_symbols.test | 7 | 0.003081s | 0.002996s | 0.002914s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
