# libs/optional/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| optional_test.test | RUN | 0.214422 | 1.922563 | 1.436812 | 0.001178 | 0.003688 | 0.001931 |
| optional_test_assign.test | RUN | 0.106471 | 0.420745 | 0.962439 | 0.001229 | 0.004144 | 0.002549 |
| optional_test_swap.test | RUN | 0.114237 | 0.515910 | 0.988227 | 0.001103 | 0.003147 | 0.002086 |
| optional_test_constexpr.test | COMPILE | 0.076474 | 0.295077 | 0.731669 | — | — | — |
| optional_test_wuninitialized.test | COMPILE | 0.114841 | 0.688295 | 0.415685 | — | — | — |
| optional_test_fwd_header.test | COMPILE | 0.077092 | 0.295463 | 0.238466 | — | — | — |
| optional_test_conversions_from_U.test | RUN | 0.123158 | 0.567683 | 0.447305 | 0.001292 | 0.003826 | 0.002284 |
| optional_test_constructors.test | RUN | 0.257396 | 1.982705 | 1.270653 | 0.001218 | 0.003462 | 0.001462 |
| optional_test_convert_from_T.test | RUN | 0.110284 | 0.464774 | 0.423414 | 0.001194 | 0.004280 | 0.002077 |
| optional_test_convert_assign.test | RUN | 0.109137 | 0.435677 | 0.414986 | 0.001154 | 0.003582 | 0.002548 |
| optional_test_empty_braces.test | RUN | 0.113763 | 0.433737 | 0.434244 | 0.001310 | 0.003492 | 0.002630 |
| optional_test_make_optional.test | RUN | 0.151643 | 0.685824 | 0.656674 | 0.001370 | 0.003112 | 0.002217 |
| optional_test_flat_map.test | RUN | 0.167002 | 0.793209 | 0.721635 | 0.001189 | 0.003072 | 0.001574 |
| optional_test_hash.test | RUN | 0.135984 | 0.608067 | 0.561063 | 0.001218 | 0.002916 | 0.001953 |
| optional_test_map.test | RUN | 0.169037 | 0.794828 | 0.768899 | 0.001311 | 0.003469 | 0.001228 |
| optional_test_tie.test | RUN | 0.118646 | 0.491259 | 0.459621 | 0.001175 | 0.004294 | 0.001637 |
| optional_test_ranges_find.test | RUN | 0.108304 | 0.412137 | 0.393515 | 0.001208 | 0.003204 | 0.001307 |
| optional_test_ref_assign_portable_minimum.test | RUN | 0.143623 | 1.180321 | 0.575246 | 0.001162 | 0.003689 | 0.001593 |
| optional_test_ref_assign_mutable_int.test | RUN | 0.113525 | 0.511820 | 0.446791 | 0.001379 | 0.004583 | 0.001736 |
| optional_test_ref_assign_const_int.test | RUN | 0.115124 | 0.507354 | 0.447200 | 0.001273 | 0.002827 | 0.002228 |
| optional_test_ref_converting_ctor.test | RUN | 0.124433 | 0.695099 | 0.482587 | 0.001176 | 0.003508 | 0.002264 |
| optional_test_ref_convert_assign_non_int.test | RUN | 0.113247 | 0.459277 | 0.443691 | 0.001097 | 0.002991 | 0.003134 |
| optional_test_ref_convert_assign_mutable_int.test | RUN | 0.109586 | 0.428582 | 0.438627 | 0.001371 | 0.003312 | 0.002255 |
| optional_test_ref_convert_assign_const_int.test | RUN | 0.110439 | 0.447754 | 0.436025 | 0.001068 | 0.002965 | 0.001758 |
| optional_test_ref_portable_minimum.test | RUN | 0.475166 | 2.290638 | 1.516337 | 0.001116 | 0.002907 | 0.002108 |
| optional_test_ref_move.test | RUN | 0.118766 | 0.464313 | 0.463331 | 0.001134 | 0.003346 | 0.002511 |
| optional_test_ref_to_val.test | RUN | 0.138697 | 0.896907 | 0.627744 | 0.001250 | 0.002786 | 0.002385 |
| optional_test_inplace_factory.test | RUN | 0.144736 | 0.806973 | 0.594517 | 0.001359 | 0.002781 | 0.002447 |
| optional_test_io.test | RUN | 0.140583 | 0.885304 | 0.602380 | 0.001186 | 0.003249 | 0.002554 |
| optional_test_move.test | RUN | 0.127722 | 0.621380 | 0.548000 | 0.001269 | 0.002060 | 0.002818 |
| optional_test_noexcept_move.test | RUN | 0.074626 | 0.281506 | 0.286926 | 0.000550 | 0.001296 | 0.002071 |
| optional_test_cmp_none.test | RUN | 0.112480 | 0.441875 | 0.452429 | 0.001145 | 0.003328 | 0.001819 |
| optional_test_value_access.test | RUN | 0.137833 | 0.718452 | 0.601494 | 0.001229 | 0.003034 | 0.002989 |
| optional_test_emplace.test | RUN | 0.134629 | 0.719005 | 0.596623 | 0.001264 | 0.003324 | 0.002386 |
| optional_test_minimum_requirements.test | RUN | 0.118263 | 0.552232 | 0.525757 | 0.001196 | 0.003159 | 0.002100 |
| optional_test_msvc_bug_workaround.test | RUN | 0.132567 | 0.441045 | 0.467808 | 0.001152 | 0.003852 | 0.002248 |
| optional_test_member_T.test | RUN | 0.136121 | 0.395301 | 0.446003 | 0.001238 | 0.002703 | 0.002084 |
| optional_test_tc_base.test | RUN | 0.108527 | 0.407765 | 0.445028 | 0.001210 | 0.002468 | 0.002010 |
| optional_test_sfinae_friendly_ctor.test | COMPILE | 0.080153 | 0.271865 | 0.294646 | — | — | — |
| optional_test_path_assignment.test | COMPILE | 0.075862 | 0.288633 | 0.304057 | — | — | — |
| optional_test_fail_const_swap.test | COMPILE_FAIL | 0.070292 | 0.288550 | 0.253295 | — | — | — |
| optional_test_ref_convert_assign_const_int_prevented.test | COMPILE_FAIL | 0.100190 | 0.382409 | 0.362738 | — | — | — |
| optional_test_fail1.test | COMPILE_FAIL | 0.069427 | 0.255446 | 0.240733 | — | — | — |
| optional_test_fail3a.test | COMPILE_FAIL | 0.071561 | 0.286272 | 0.240215 | — | — | — |
| optional_test_fail3b.test | COMPILE_FAIL | 0.072808 | 0.333641 | 0.236712 | — | — | — |
| optional_test_ref_fail1.test | COMPILE_FAIL | 0.071749 | 0.289122 | 0.234382 | — | — | — |
| optional_test_ref_fail3.test | COMPILE_FAIL | 0.071504 | 0.295772 | 0.224757 | — | — | — |
| optional_test_ref_fail4.test | COMPILE_FAIL | 0.071422 | 0.290565 | 0.229602 | — | — | — |
| optional_test_ref_fail_convert_from_temporary_optional_T.test | COMPILE_FAIL | 0.070809 | 0.279766 | 0.228044 | — | — | — |
| optional_test_inplace_fail.test | COMPILE_FAIL | 0.119756 | 0.441556 | 0.397711 | — | — | — |
| optional_test_inplace_fail2.test | COMPILE_FAIL | 0.117829 | 0.438460 | 0.396500 | — | — | — |
| optional_test_fail_implicit_bool_convert.test | COMPILE_FAIL | 0.068266 | 0.277687 | 0.230799 | — | — | — |
| optional_test_fail_copying_a_moveable_type.test | COMPILE_FAIL | 0.071993 | 0.276891 | 0.230806 | — | — | — |
| optional_test_fail_optional_rvalue_ref.test | COMPILE_FAIL | 0.069187 | 0.265249 | 0.232949 | — | — | — |
| optional_test_ref_fail_init_from_Trefref.test | COMPILE_FAIL | 0.072249 | 0.271721 | 0.236642 | — | — | — |
| optional_test_ref_fail_init_from_Urefref.test | COMPILE_FAIL | 0.070871 | 0.263561 | 0.225450 | — | — | — |
| optional_test_ref_fail_assign_from_Trefref.test | COMPILE_FAIL | 0.069963 | 0.266456 | 0.226659 | — | — | — |
| optional_test_ref_fail_assign_from_Urefref.test | COMPILE_FAIL | 0.074065 | 0.271692 | 0.226072 | — | — | — |
| optional_test_fail_convert_from_null.test | COMPILE_FAIL | 0.073885 | 0.268234 | 0.218989 | — | — | — |
| optional_test_fail_explicit_convert_in_value_or.test | COMPILE_FAIL | 0.075312 | 0.250711 | 0.212090 | — | — | — |
| optional_test_fail_explicit_convert_in_value_or_call.test | COMPILE_FAIL | 0.074173 | 0.249308 | 0.212456 | — | — | — |
| optional_test_fail_io_without_io.test | COMPILE_FAIL | 0.102311 | 0.367203 | 0.321973 | — | — | — |
| optional_test_fail_none_io_without_io.test | COMPILE_FAIL | 0.087884 | 0.304377 | 0.271968 | — | — | — |
| optional_test_fail_convert_assign_of_enums.test | COMPILE_FAIL | 0.086418 | 0.269314 | 0.226283 | — | — | — |
| optional_test_static_properties.test | RUN | 0.181584 | 0.665267 | 0.600738 | 0.001129 | 0.003916 | 0.001881 |
| optional_test_maybe_uninitialized_warning.test | COMPILE | 0.076015 | 0.304615 | 0.274286 | — | — | — |
| optional_test_deleted_default_ctor.test | COMPILE | 0.079260 | 0.307644 | 0.274589 | — | — | — |
| optional_test_constructible_from_other.test | COMPILE | 0.075480 | 0.292174 | 0.261058 | — | — | — |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_pass.test | RUN | 0.090647 | 0.366559 | 0.344134 | 0.001088 | 0.002248 | 0.002349 |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_fail.test | RUN_FAIL | 0.086847 | 0.361320 | 0.335437 | 0.001213 | 0.002276 | 0.002326 |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_pass.test | RUN | 0.089280 | 0.352442 | 0.333148 | 0.001086 | 0.002406 | 0.002016 |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_fail.test | RUN_FAIL | 0.094242 | 0.378140 | 0.371720 | 0.000879 | 0.001981 | 0.001582 |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_pass.test | RUN | 0.070827 | 0.251093 | 0.223286 | 0.000916 | 0.002477 | 0.002138 |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_fail.test | COMPILE_FAIL | 0.050387 | 0.241997 | 0.215476 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.041× | 1.065×, 1.017× | 1.043× |
| clang | 1.028×† | 1.053×, 1.002× | 1.027× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| optional_test.test | 10 | 0.000883s | 0.000994s | 0.000900s | byte equality observed |
| optional_test_assign.test | 10 | 0.000842s | 0.000925s | 0.000841s | byte equality observed |
| optional_test_cmp_none.test | 10 | 0.000828s | 0.000909s | 0.000825s | byte equality observed |
| optional_test_constructors.test | 10 | 0.000860s | 0.000929s | 0.000842s | byte equality observed |
| optional_test_conversions_from_U.test | 10 | 0.000851s | 0.000933s | 0.000795s | byte equality observed |
| optional_test_convert_assign.test | 10 | 0.000855s | 0.000914s | 0.000815s | byte equality observed |
| optional_test_convert_from_T.test | 10 | 0.000847s | 0.000926s | 0.000860s | byte equality observed |
| optional_test_emplace.test | 10 | 0.000881s | 0.000916s | 0.000862s | byte equality observed |
| optional_test_empty_braces.test | 10 | 0.000848s | 0.000934s | 0.000818s | byte equality observed |
| optional_test_flat_map.test | 10 | 0.000859s | 0.000941s | 0.000854s | byte equality observed |
| optional_test_hash.test | 10 | 0.000849s | 0.000924s | 0.000872s | byte equality observed |
| optional_test_inplace_factory.test | 10 | 0.000876s | 0.000927s | 0.000846s | byte equality observed |
| optional_test_io.test | 10 | 0.000872s | 0.000927s | 0.000871s | byte equality observed |
| optional_test_make_optional.test | 10 | 0.000838s | 0.000924s | 0.000831s | byte equality observed |
| optional_test_map.test | 10 | 0.000837s | 0.000916s | 0.000845s | byte equality observed |
| optional_test_member_T.test | 10 | 0.000831s | 0.000910s | 0.000810s | byte equality observed |
| optional_test_minimum_requirements.test | 10 | 0.000848s | 0.000914s | 0.000845s | byte equality observed |
| optional_test_move.test | 10 | 0.000828s | 0.000882s | 0.000858s | byte equality observed |
| optional_test_msvc_bug_workaround.test | 10 | 0.000845s | 0.000895s | 0.000824s | byte equality observed |
| optional_test_noexcept_move.test | 10 | 0.000398s | 0.000437s | 0.000806s | byte equality observed |
| optional_test_ranges_find.test | 10 | 0.000852s | 0.000903s | 0.000805s | byte equality observed |
| optional_test_ref_assign_const_int.test | 10 | 0.000835s | 0.000905s | 0.000812s | byte equality observed |
| optional_test_ref_assign_mutable_int.test | 10 | 0.000849s | 0.000854s | 0.000841s | byte equality observed |
| optional_test_ref_assign_portable_minimum.test | 10 | 0.000854s | 0.000892s | 0.000849s | byte equality observed |
| optional_test_ref_convert_assign_const_int.test | 10 | 0.000853s | 0.000922s | 0.000827s | byte equality observed |
| optional_test_ref_convert_assign_mutable_int.test | 10 | 0.000850s | 0.000884s | 0.000821s | byte equality observed |
| optional_test_ref_convert_assign_non_int.test | 10 | 0.000843s | 0.000914s | 0.000821s | byte equality observed |
| optional_test_ref_converting_ctor.test | 10 | 0.000845s | 0.000907s | 0.000829s | byte equality observed |
| optional_test_ref_move.test | 10 | 0.000846s | 0.000922s | 0.000842s | byte equality observed |
| optional_test_ref_portable_minimum.test | 10 | 0.000875s | 0.000952s | 0.000854s | byte equality observed |
| optional_test_ref_to_val.test | 10 | 0.000836s | 0.000886s | 0.000816s | byte equality observed |
| optional_test_static_properties.test | 10 | 0.000830s | 0.000905s | 0.000821s | byte equality observed |
| optional_test_swap.test | 10 | 0.000838s | 0.000910s | 0.000831s | byte equality observed |
| optional_test_tc_base.test | 10 | 0.000826s | 0.000929s | 0.000867s | byte equality observed |
| optional_test_tie.test | 10 | 0.000841s | 0.000915s | 0.000854s | byte equality observed |
| optional_test_value_access.test | 10 | 0.000862s | 0.000934s | 0.000881s | byte equality observed |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_pass.test | 10 | 0.000832s | 0.000909s | 0.000806s | byte equality observed |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_pass.test | 10 | 0.000789s | 0.000888s | 0.000823s | byte equality observed |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_pass.test | 10 | 0.000823s | 0.000875s | 0.000827s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
