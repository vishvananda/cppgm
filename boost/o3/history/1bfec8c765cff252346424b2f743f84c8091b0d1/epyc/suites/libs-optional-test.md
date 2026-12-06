# libs/optional/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| optional_test.test | RUN | 0.202925 | 1.182357 | 0.645599 | 0.001568 | 0.001654 | 0.001690 |
| optional_test_assign.test | RUN | 0.114138 | 0.247633 | 0.290678 | 0.001577 | 0.001744 | 0.001695 |
| optional_test_swap.test | RUN | 0.115893 | 0.312474 | 0.331980 | 0.001788 | 0.001689 | 0.001382 |
| optional_test_constexpr.test | COMPILE | 0.078818 | 0.168573 | 0.183287 | — | — | — |
| optional_test_wuninitialized.test | COMPILE | 0.119267 | 0.425083 | 0.301388 | — | — | — |
| optional_test_fwd_header.test | COMPILE | 0.074643 | 0.167241 | 0.182093 | — | — | — |
| optional_test_conversions_from_U.test | RUN | 0.113288 | 0.321186 | 0.347834 | 0.001746 | 0.001598 | 0.001595 |
| optional_test_constructors.test | RUN | 0.233920 | 1.152155 | 0.925431 | 0.001648 | 0.001568 | 0.001532 |
| optional_test_convert_from_T.test | RUN | 0.113368 | 0.266093 | 0.323476 | 0.001462 | 0.001750 | 0.001527 |
| optional_test_convert_assign.test | RUN | 0.113923 | 0.251055 | 0.294945 | 0.001542 | 0.001726 | 0.001414 |
| optional_test_empty_braces.test | RUN | 0.109691 | 0.258349 | 0.282950 | 0.001802 | 0.001752 | 0.001576 |
| optional_test_make_optional.test | RUN | 0.151386 | 0.400140 | 0.478043 | 0.001724 | 0.001698 | 0.001562 |
| optional_test_flat_map.test | RUN | 0.169452 | 0.474237 | 0.525383 | 0.001464 | 0.001759 | 0.001434 |
| optional_test_hash.test | RUN | 0.136785 | 0.369729 | 0.358987 | 0.001451 | 0.001567 | 0.001306 |
| optional_test_map.test | RUN | 0.165042 | 0.439065 | 0.564156 | 0.001709 | 0.001471 | 0.001334 |
| optional_test_tie.test | RUN | 0.117815 | 0.278773 | 0.338148 | 0.001567 | 0.001639 | 0.001428 |
| optional_test_ranges_find.test | RUN | 0.108866 | 0.248603 | 0.286272 | 0.001510 | 0.001725 | 0.001403 |
| optional_test_ref_assign_portable_minimum.test | RUN | 0.135191 | 0.695919 | 0.410874 | 0.001880 | 0.001422 | 0.001588 |
| optional_test_ref_assign_mutable_int.test | RUN | 0.115647 | 0.305514 | 0.315740 | 0.003840 | 0.001451 | 0.001464 |
| optional_test_ref_assign_const_int.test | RUN | 0.120506 | 0.299490 | 0.326689 | 0.001640 | 0.001343 | 0.001281 |
| optional_test_ref_converting_ctor.test | RUN | 0.131829 | 0.405854 | 0.347717 | 0.001612 | 0.001631 | 0.001397 |
| optional_test_ref_convert_assign_non_int.test | RUN | 0.136090 | 0.286599 | 0.315166 | 0.001920 | 0.001559 | 0.001493 |
| optional_test_ref_convert_assign_mutable_int.test | RUN | 0.119676 | 0.268269 | 0.291770 | 0.001822 | 0.001380 | 0.001652 |
| optional_test_ref_convert_assign_const_int.test | RUN | 0.115201 | 0.256745 | 0.291963 | 0.001652 | 0.001492 | 0.001382 |
| optional_test_ref_portable_minimum.test | RUN | 0.402597 | 1.368066 | 1.020329 | 0.001638 | 0.001408 | 0.001274 |
| optional_test_ref_move.test | RUN | 0.121011 | 0.273522 | 0.287374 | 0.001842 | 0.001718 | 0.001630 |
| optional_test_ref_to_val.test | RUN | 0.143852 | 0.558364 | 0.415075 | 0.001733 | 0.001560 | 0.001523 |
| optional_test_inplace_factory.test | RUN | 0.145593 | 0.498073 | 0.383453 | 0.001524 | 0.001791 | 0.001157 |
| optional_test_io.test | RUN | 0.141374 | 0.568042 | 0.405858 | 0.001826 | 0.001526 | 0.001250 |
| optional_test_move.test | RUN | 0.152184 | 0.381782 | 0.366479 | 0.001592 | 0.001589 | 0.001556 |
| optional_test_noexcept_move.test | RUN | 0.081261 | 0.163766 | 0.192427 | 0.000701 | 0.000623 | 0.001607 |
| optional_test_cmp_none.test | RUN | 0.139322 | 0.266087 | 0.300907 | 0.001743 | 0.001873 | 0.001610 |
| optional_test_value_access.test | RUN | 0.137468 | 0.451690 | 0.361820 | 0.001709 | 0.001410 | 0.001458 |
| optional_test_emplace.test | RUN | 0.140681 | 0.446926 | 0.383139 | 0.001940 | 0.001514 | 0.001626 |
| optional_test_minimum_requirements.test | RUN | 0.132933 | 0.345696 | 0.342711 | 0.001537 | 0.001532 | 0.001609 |
| optional_test_msvc_bug_workaround.test | RUN | 0.117748 | 0.242896 | 0.285396 | 0.001738 | 0.001713 | 0.001421 |
| optional_test_member_T.test | RUN | 0.114174 | 0.242381 | 0.281602 | 0.001724 | 0.001551 | 0.001239 |
| optional_test_tc_base.test | RUN | 0.115631 | 0.248260 | 0.286081 | 0.001496 | 0.001324 | 0.001444 |
| optional_test_sfinae_friendly_ctor.test | COMPILE | 0.085073 | 0.174993 | 0.190588 | — | — | — |
| optional_test_path_assignment.test | COMPILE | 0.083058 | 0.171124 | 0.182371 | — | — | — |
| optional_test_fail_const_swap.test | COMPILE_FAIL | 0.073265 | 0.155570 | 0.168614 | — | — | — |
| optional_test_ref_convert_assign_const_int_prevented.test | COMPILE_FAIL | 0.099575 | 0.213071 | 0.259727 | — | — | — |
| optional_test_fail1.test | COMPILE_FAIL | 0.072103 | 0.155347 | 0.172723 | — | — | — |
| optional_test_fail3a.test | COMPILE_FAIL | 0.070414 | 0.153478 | 0.171621 | — | — | — |
| optional_test_fail3b.test | COMPILE_FAIL | 0.072235 | 0.156975 | 0.173109 | — | — | — |
| optional_test_ref_fail1.test | COMPILE_FAIL | 0.070816 | 0.171207 | 0.169934 | — | — | — |
| optional_test_ref_fail3.test | COMPILE_FAIL | 0.070224 | 0.182375 | 0.170348 | — | — | — |
| optional_test_ref_fail4.test | COMPILE_FAIL | 0.071363 | 0.197781 | 0.161754 | — | — | — |
| optional_test_ref_fail_convert_from_temporary_optional_T.test | COMPILE_FAIL | 0.070038 | 0.202163 | 0.160342 | — | — | — |
| optional_test_inplace_fail.test | COMPILE_FAIL | 0.116519 | 0.233036 | 0.284827 | — | — | — |
| optional_test_inplace_fail2.test | COMPILE_FAIL | 0.117112 | 0.237549 | 0.284069 | — | — | — |
| optional_test_fail_implicit_bool_convert.test | COMPILE_FAIL | 0.070151 | 0.151211 | 0.163128 | — | — | — |
| optional_test_fail_copying_a_moveable_type.test | COMPILE_FAIL | 0.074035 | 0.154740 | 0.165349 | — | — | — |
| optional_test_fail_optional_rvalue_ref.test | COMPILE_FAIL | 0.071126 | 0.148206 | 0.154489 | — | — | — |
| optional_test_ref_fail_init_from_Trefref.test | COMPILE_FAIL | 0.072307 | 0.148837 | 0.155599 | — | — | — |
| optional_test_ref_fail_init_from_Urefref.test | COMPILE_FAIL | 0.072461 | 0.152553 | 0.183065 | — | — | — |
| optional_test_ref_fail_assign_from_Trefref.test | COMPILE_FAIL | 0.073190 | 0.151807 | 0.176254 | — | — | — |
| optional_test_ref_fail_assign_from_Urefref.test | COMPILE_FAIL | 0.073200 | 0.149124 | 0.195069 | — | — | — |
| optional_test_fail_convert_from_null.test | COMPILE_FAIL | 0.071705 | 0.148727 | 0.190527 | — | — | — |
| optional_test_fail_explicit_convert_in_value_or.test | COMPILE_FAIL | 0.070108 | 0.151202 | 0.163706 | — | — | — |
| optional_test_fail_explicit_convert_in_value_or_call.test | COMPILE_FAIL | 0.071018 | 0.153685 | 0.164006 | — | — | — |
| optional_test_fail_io_without_io.test | COMPILE_FAIL | 0.097658 | 0.197833 | 0.247274 | — | — | — |
| optional_test_fail_none_io_without_io.test | COMPILE_FAIL | 0.075594 | 0.165288 | 0.198160 | — | — | — |
| optional_test_fail_convert_assign_of_enums.test | COMPILE_FAIL | 0.071859 | 0.153452 | 0.164495 | — | — | — |
| optional_test_static_properties.test | RUN | 0.169739 | 0.347454 | 0.430960 | 0.001731 | 0.001550 | 0.001542 |
| optional_test_maybe_uninitialized_warning.test | COMPILE | 0.075516 | 0.168227 | 0.183081 | — | — | — |
| optional_test_deleted_default_ctor.test | COMPILE | 0.077308 | 0.169102 | 0.194528 | — | — | — |
| optional_test_constructible_from_other.test | COMPILE | 0.073401 | 0.162840 | 0.174990 | — | — | — |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_pass.test | RUN | 0.087162 | 0.207901 | 0.246449 | 0.001351 | 0.001531 | 0.001501 |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_fail.test | RUN_FAIL | 0.085737 | 0.207822 | 0.241339 | 0.001374 | 0.001331 | 0.001472 |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_pass.test | RUN | 0.086109 | 0.204910 | 0.234255 | 0.001300 | 0.001201 | 0.001212 |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_fail.test | RUN_FAIL | 0.091468 | 0.221581 | 0.244578 | 0.001496 | 0.001727 | 0.001172 |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_pass.test | RUN | 0.066488 | 0.146583 | 0.191668 | 0.001305 | 0.001251 | 0.001110 |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_fail.test | COMPILE_FAIL | 0.040959 | 0.132387 | 0.175081 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.985× | 0.999×, 0.972× | 0.979× |
| clang | 0.996× | 0.989×, 1.003× | 0.996× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| optional_test.test | 9 | 0.001028s | 0.000993s | 0.001042s | byte equality observed |
| optional_test_assign.test | 10 | 0.000970s | 0.000926s | 0.000990s | byte equality observed |
| optional_test_cmp_none.test | 10 | 0.000964s | 0.000908s | 0.000993s | byte equality observed |
| optional_test_constructors.test | 10 | 0.000985s | 0.000914s | 0.000994s | byte equality observed |
| optional_test_conversions_from_U.test | 10 | 0.000969s | 0.000920s | 0.000978s | byte equality observed |
| optional_test_convert_assign.test | 10 | 0.000971s | 0.000928s | 0.000982s | byte equality observed |
| optional_test_convert_from_T.test | 10 | 0.000957s | 0.000922s | 0.000976s | byte equality observed |
| optional_test_emplace.test | 10 | 0.000992s | 0.000932s | 0.000991s | byte equality observed |
| optional_test_empty_braces.test | 10 | 0.000995s | 0.000922s | 0.000983s | byte equality observed |
| optional_test_flat_map.test | 10 | 0.000982s | 0.000912s | 0.000980s | byte equality observed |
| optional_test_hash.test | 10 | 0.001019s | 0.000938s | 0.000985s | byte equality observed |
| optional_test_inplace_factory.test | 10 | 0.001004s | 0.000928s | 0.000997s | byte equality observed |
| optional_test_io.test | 10 | 0.001022s | 0.000954s | 0.000989s | byte equality observed |
| optional_test_make_optional.test | 10 | 0.001005s | 0.000912s | 0.000981s | byte equality observed |
| optional_test_map.test | 10 | 0.000961s | 0.000939s | 0.000978s | byte equality observed |
| optional_test_member_T.test | 10 | 0.000965s | 0.000915s | 0.000978s | byte equality observed |
| optional_test_minimum_requirements.test | 10 | 0.001037s | 0.000951s | 0.001012s | byte equality observed |
| optional_test_move.test | 10 | 0.000996s | 0.000942s | 0.001003s | byte equality observed |
| optional_test_msvc_bug_workaround.test | 10 | 0.000983s | 0.000927s | 0.001000s | byte equality observed |
| optional_test_noexcept_move.test | 10 | 0.000456s | 0.000433s | 0.000967s | byte equality observed |
| optional_test_ranges_find.test | 10 | 0.000970s | 0.000919s | 0.000990s | byte equality observed |
| optional_test_ref_assign_const_int.test | 10 | 0.000963s | 0.000939s | 0.000987s | byte equality observed |
| optional_test_ref_assign_mutable_int.test | 10 | 0.000960s | 0.000930s | 0.000968s | byte equality observed |
| optional_test_ref_assign_portable_minimum.test | 10 | 0.000986s | 0.000914s | 0.001021s | byte equality observed |
| optional_test_ref_convert_assign_const_int.test | 10 | 0.000976s | 0.000908s | 0.000996s | byte equality observed |
| optional_test_ref_convert_assign_mutable_int.test | 10 | 0.000962s | 0.000908s | 0.000984s | byte equality observed |
| optional_test_ref_convert_assign_non_int.test | 10 | 0.000968s | 0.000902s | 0.000997s | byte equality observed |
| optional_test_ref_converting_ctor.test | 10 | 0.000976s | 0.000924s | 0.001018s | byte equality observed |
| optional_test_ref_move.test | 10 | 0.000983s | 0.000903s | 0.000996s | byte equality observed |
| optional_test_ref_portable_minimum.test | 10 | 0.001039s | 0.000959s | 0.001032s | byte equality observed |
| optional_test_ref_to_val.test | 10 | 0.001004s | 0.000935s | 0.000976s | byte equality observed |
| optional_test_static_properties.test | 10 | 0.000966s | 0.000929s | 0.000971s | byte equality observed |
| optional_test_swap.test | 10 | 0.000986s | 0.000899s | 0.000972s | byte equality observed |
| optional_test_tc_base.test | 10 | 0.000975s | 0.000935s | 0.000974s | byte equality observed |
| optional_test_tie.test | 10 | 0.000979s | 0.000973s | 0.000969s | byte equality observed |
| optional_test_value_access.test | 10 | 0.001022s | 0.000956s | 0.001011s | byte equality observed |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_pass.test | 10 | 0.000958s | 0.000905s | 0.000948s | byte equality observed |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_pass.test | 10 | 0.000965s | 0.000926s | 0.000989s | byte equality observed |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_pass.test | 10 | 0.000966s | 0.000925s | 0.000984s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
