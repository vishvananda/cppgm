# libs/optional/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| optional_test.test | RUN | 0.213953 | 1.347192 | 0.767064 | 0.001227 | 0.001580 | 0.001197 |
| optional_test_assign.test | RUN | 0.105246 | 0.275109 | 0.334749 | 0.001280 | 0.001222 | 0.001282 |
| optional_test_swap.test | RUN | 0.114897 | 0.348819 | 0.370571 | 0.001137 | 0.001252 | 0.001000 |
| optional_test_constexpr.test | COMPILE | 0.075485 | 0.184391 | 0.212595 | — | — | — |
| optional_test_wuninitialized.test | COMPILE | 0.117429 | 0.454118 | 0.367657 | — | — | — |
| optional_test_fwd_header.test | COMPILE | 0.075647 | 0.183686 | 0.208093 | — | — | — |
| optional_test_conversions_from_U.test | RUN | 0.125649 | 0.360481 | 0.417061 | 0.001291 | 0.001422 | 0.001128 |
| optional_test_constructors.test | RUN | 0.260129 | 1.337113 | 1.057031 | 0.001228 | 0.001291 | 0.001085 |
| optional_test_convert_from_T.test | RUN | 0.114840 | 0.292059 | 0.360221 | 0.001367 | 0.001506 | 0.001051 |
| optional_test_convert_assign.test | RUN | 0.115650 | 0.279190 | 0.338276 | 0.001184 | 0.001231 | 0.001048 |
| optional_test_empty_braces.test | RUN | 0.111155 | 0.281972 | 0.341667 | 0.001405 | 0.001430 | 0.001103 |
| optional_test_make_optional.test | RUN | 0.154567 | 0.441666 | 0.531098 | 0.001508 | 0.001189 | 0.001043 |
| optional_test_flat_map.test | RUN | 0.166926 | 0.515512 | 0.616531 | 0.001208 | 0.001103 | 0.001048 |
| optional_test_hash.test | RUN | 0.139229 | 0.413701 | 0.458576 | 0.001302 | 0.001255 | 0.001044 |
| optional_test_map.test | RUN | 0.170945 | 0.491367 | 0.631034 | 0.001139 | 0.001222 | 0.001077 |
| optional_test_tie.test | RUN | 0.119005 | 0.311370 | 0.365468 | 0.001179 | 0.001242 | 0.001114 |
| optional_test_ranges_find.test | RUN | 0.106550 | 0.268358 | 0.325226 | 0.001158 | 0.001111 | 0.001095 |
| optional_test_ref_assign_portable_minimum.test | RUN | 0.142747 | 0.815414 | 0.481113 | 0.001129 | 0.001136 | 0.001138 |
| optional_test_ref_assign_mutable_int.test | RUN | 0.116841 | 0.338580 | 0.361968 | 0.001381 | 0.001363 | 0.001103 |
| optional_test_ref_assign_const_int.test | RUN | 0.119193 | 0.353631 | 0.369721 | 0.001212 | 0.001261 | 0.001128 |
| optional_test_ref_converting_ctor.test | RUN | 0.125654 | 0.495929 | 0.402273 | 0.001302 | 0.001305 | 0.001095 |
| optional_test_ref_convert_assign_non_int.test | RUN | 0.112415 | 0.325740 | 0.347323 | 0.001280 | 0.001212 | 0.001075 |
| optional_test_ref_convert_assign_mutable_int.test | RUN | 0.114716 | 0.298561 | 0.340388 | 0.001271 | 0.001367 | 0.001037 |
| optional_test_ref_convert_assign_const_int.test | RUN | 0.109444 | 0.295146 | 0.329470 | 0.001180 | 0.001123 | 0.001192 |
| optional_test_ref_portable_minimum.test | RUN | 0.474131 | 1.635345 | 1.235390 | 0.001268 | 0.001266 | 0.001088 |
| optional_test_ref_move.test | RUN | 0.118266 | 0.308493 | 0.359491 | 0.001359 | 0.001367 | 0.001080 |
| optional_test_ref_to_val.test | RUN | 0.149731 | 0.641643 | 0.498631 | 0.001263 | 0.001272 | 0.001113 |
| optional_test_inplace_factory.test | RUN | 0.143336 | 0.579478 | 0.450767 | 0.001486 | 0.001290 | 0.001070 |
| optional_test_io.test | RUN | 0.147050 | 0.655010 | 0.478074 | 0.001366 | 0.001202 | 0.001075 |
| optional_test_move.test | RUN | 0.129743 | 0.430697 | 0.414137 | 0.001301 | 0.001168 | 0.001023 |
| optional_test_noexcept_move.test | RUN | 0.077385 | 0.184131 | 0.208983 | 0.000480 | 0.000470 | 0.000989 |
| optional_test_cmp_none.test | RUN | 0.115359 | 0.296701 | 0.342820 | 0.001251 | 0.001174 | 0.001113 |
| optional_test_value_access.test | RUN | 0.136933 | 0.509655 | 0.459068 | 0.001312 | 0.001246 | 0.001052 |
| optional_test_emplace.test | RUN | 0.136923 | 0.503973 | 0.461845 | 0.001130 | 0.001303 | 0.001114 |
| optional_test_minimum_requirements.test | RUN | 0.123964 | 0.397519 | 0.399992 | 0.001408 | 0.001231 | 0.001077 |
| optional_test_msvc_bug_workaround.test | RUN | 0.113645 | 0.267724 | 0.330549 | 0.001207 | 0.000993 | 0.001102 |
| optional_test_member_T.test | RUN | 0.107691 | 0.272282 | 0.330700 | 0.001206 | 0.001192 | 0.001049 |
| optional_test_tc_base.test | RUN | 0.110005 | 0.268235 | 0.333765 | 0.001256 | 0.001189 | 0.001004 |
| optional_test_sfinae_friendly_ctor.test | COMPILE | 0.083258 | 0.182381 | 0.214091 | — | — | — |
| optional_test_path_assignment.test | COMPILE | 0.077222 | 0.182718 | 0.197025 | — | — | — |
| optional_test_fail_const_swap.test | COMPILE_FAIL | 0.070297 | 0.167315 | 0.185938 | — | — | — |
| optional_test_ref_convert_assign_const_int_prevented.test | COMPILE_FAIL | 0.100826 | 0.235653 | 0.296879 | — | — | — |
| optional_test_fail1.test | COMPILE_FAIL | 0.071510 | 0.166413 | 0.192852 | — | — | — |
| optional_test_fail3a.test | COMPILE_FAIL | 0.071867 | 0.171018 | 0.197656 | — | — | — |
| optional_test_fail3b.test | COMPILE_FAIL | 0.072823 | 0.168995 | 0.199502 | — | — | — |
| optional_test_ref_fail1.test | COMPILE_FAIL | 0.071792 | 0.166427 | 0.197337 | — | — | — |
| optional_test_ref_fail3.test | COMPILE_FAIL | 0.072771 | 0.158513 | 0.200464 | — | — | — |
| optional_test_ref_fail4.test | COMPILE_FAIL | 0.072695 | 0.169818 | 0.192290 | — | — | — |
| optional_test_ref_fail_convert_from_temporary_optional_T.test | COMPILE_FAIL | 0.073094 | 0.166840 | 0.198744 | — | — | — |
| optional_test_inplace_fail.test | COMPILE_FAIL | 0.116974 | 0.262627 | 0.340466 | — | — | — |
| optional_test_inplace_fail2.test | COMPILE_FAIL | 0.115725 | 0.265889 | 0.341923 | — | — | — |
| optional_test_fail_implicit_bool_convert.test | COMPILE_FAIL | 0.070328 | 0.168498 | 0.193500 | — | — | — |
| optional_test_fail_copying_a_moveable_type.test | COMPILE_FAIL | 0.072498 | 0.172844 | 0.195581 | — | — | — |
| optional_test_fail_optional_rvalue_ref.test | COMPILE_FAIL | 0.071341 | 0.168388 | 0.190134 | — | — | — |
| optional_test_ref_fail_init_from_Trefref.test | COMPILE_FAIL | 0.072545 | 0.167686 | 0.194394 | — | — | — |
| optional_test_ref_fail_init_from_Urefref.test | COMPILE_FAIL | 0.072034 | 0.168185 | 0.195081 | — | — | — |
| optional_test_ref_fail_assign_from_Trefref.test | COMPILE_FAIL | 0.071647 | 0.168531 | 0.184165 | — | — | — |
| optional_test_ref_fail_assign_from_Urefref.test | COMPILE_FAIL | 0.072849 | 0.169906 | 0.195699 | — | — | — |
| optional_test_fail_convert_from_null.test | COMPILE_FAIL | 0.071530 | 0.167308 | 0.190848 | — | — | — |
| optional_test_fail_explicit_convert_in_value_or.test | COMPILE_FAIL | 0.071294 | 0.168138 | 0.190888 | — | — | — |
| optional_test_fail_explicit_convert_in_value_or_call.test | COMPILE_FAIL | 0.072032 | 0.171082 | 0.189036 | — | — | — |
| optional_test_fail_io_without_io.test | COMPILE_FAIL | 0.098960 | 0.225741 | 0.285907 | — | — | — |
| optional_test_fail_none_io_without_io.test | COMPILE_FAIL | 0.078095 | 0.189796 | 0.236255 | — | — | — |
| optional_test_fail_convert_assign_of_enums.test | COMPILE_FAIL | 0.072734 | 0.167317 | 0.194963 | — | — | — |
| optional_test_static_properties.test | RUN | 0.165767 | 0.384881 | 0.501869 | 0.001269 | 0.001133 | 0.001118 |
| optional_test_maybe_uninitialized_warning.test | COMPILE | 0.076106 | 0.184082 | 0.210806 | — | — | — |
| optional_test_deleted_default_ctor.test | COMPILE | 0.077451 | 0.187374 | 0.221837 | — | — | — |
| optional_test_constructible_from_other.test | COMPILE | 0.074391 | 0.177020 | 0.200790 | — | — | — |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_pass.test | RUN | 0.087759 | 0.229953 | 0.284791 | 0.001243 | 0.001221 | 0.001243 |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_fail.test | RUN_FAIL | 0.087975 | 0.234819 | 0.278050 | 0.001193 | 0.001243 | 0.001093 |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_pass.test | RUN | 0.089103 | 0.228397 | 0.273288 | 0.001235 | 0.001079 | 0.001066 |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_fail.test | RUN_FAIL | 0.094029 | 0.236370 | 0.273028 | 0.000849 | 0.001360 | 0.001128 |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_pass.test | RUN | 0.064661 | 0.143384 | 0.201590 | 0.000952 | 0.000829 | 0.000749 |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_fail.test | COMPILE_FAIL | 0.052464 | 0.144592 | 0.178925 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.995× | 0.996×, 0.994× | 1.010× |
| clang | 1.008× | 1.019×, 0.997× | 0.990× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| optional_test.test | 10 | 0.000880s | 0.000899s | 0.000866s | byte equality observed |
| optional_test_assign.test | 10 | 0.000814s | 0.000800s | 0.000790s | byte equality observed |
| optional_test_cmp_none.test | 10 | 0.000795s | 0.000833s | 0.000814s | byte equality observed |
| optional_test_constructors.test | 10 | 0.000822s | 0.000829s | 0.000825s | byte equality observed |
| optional_test_conversions_from_U.test | 10 | 0.000822s | 0.000803s | 0.000826s | byte equality observed |
| optional_test_convert_assign.test | 10 | 0.000825s | 0.000778s | 0.000823s | byte equality observed |
| optional_test_convert_from_T.test | 10 | 0.000823s | 0.000792s | 0.000831s | byte equality observed |
| optional_test_emplace.test | 10 | 0.000807s | 0.000794s | 0.000807s | byte equality observed |
| optional_test_empty_braces.test | 10 | 0.000821s | 0.000789s | 0.000796s | byte equality observed |
| optional_test_flat_map.test | 10 | 0.000800s | 0.000780s | 0.000823s | byte equality observed |
| optional_test_hash.test | 10 | 0.000804s | 0.000805s | 0.000813s | byte equality observed |
| optional_test_inplace_factory.test | 10 | 0.000836s | 0.000821s | 0.000821s | byte equality observed |
| optional_test_io.test | 10 | 0.000824s | 0.000840s | 0.000825s | byte equality observed |
| optional_test_make_optional.test | 10 | 0.000810s | 0.000794s | 0.000815s | byte equality observed |
| optional_test_map.test | 10 | 0.000808s | 0.000811s | 0.000786s | byte equality observed |
| optional_test_member_T.test | 10 | 0.000808s | 0.000797s | 0.000800s | byte equality observed |
| optional_test_minimum_requirements.test | 10 | 0.000828s | 0.000817s | 0.000817s | byte equality observed |
| optional_test_move.test | 10 | 0.000815s | 0.000791s | 0.000797s | byte equality observed |
| optional_test_msvc_bug_workaround.test | 10 | 0.000796s | 0.000802s | 0.000804s | byte equality observed |
| optional_test_noexcept_move.test | 10 | 0.000374s | 0.000375s | 0.000779s | byte equality observed |
| optional_test_ranges_find.test | 10 | 0.000825s | 0.000806s | 0.000789s | byte equality observed |
| optional_test_ref_assign_const_int.test | 10 | 0.000786s | 0.000803s | 0.000797s | byte equality observed |
| optional_test_ref_assign_mutable_int.test | 10 | 0.000802s | 0.000810s | 0.000828s | byte equality observed |
| optional_test_ref_assign_portable_minimum.test | 10 | 0.000827s | 0.000838s | 0.000829s | byte equality observed |
| optional_test_ref_convert_assign_const_int.test | 10 | 0.000802s | 0.000812s | 0.000808s | byte equality observed |
| optional_test_ref_convert_assign_mutable_int.test | 10 | 0.000800s | 0.000814s | 0.000814s | byte equality observed |
| optional_test_ref_convert_assign_non_int.test | 10 | 0.000814s | 0.000819s | 0.000823s | byte equality observed |
| optional_test_ref_converting_ctor.test | 10 | 0.000822s | 0.000805s | 0.000810s | byte equality observed |
| optional_test_ref_move.test | 10 | 0.000816s | 0.000794s | 0.000821s | byte equality observed |
| optional_test_ref_portable_minimum.test | 10 | 0.000850s | 0.000833s | 0.000849s | byte equality observed |
| optional_test_ref_to_val.test | 10 | 0.000841s | 0.000805s | 0.000813s | byte equality observed |
| optional_test_static_properties.test | 10 | 0.000822s | 0.000818s | 0.000808s | byte equality observed |
| optional_test_swap.test | 10 | 0.000803s | 0.000834s | 0.000818s | byte equality observed |
| optional_test_tc_base.test | 10 | 0.000822s | 0.000786s | 0.000842s | byte equality observed |
| optional_test_tie.test | 10 | 0.000819s | 0.000821s | 0.000816s | byte equality observed |
| optional_test_value_access.test | 10 | 0.000846s | 0.000837s | 0.000831s | byte equality observed |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_pass.test | 10 | 0.000810s | 0.000783s | 0.000795s | byte equality observed |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_pass.test | 10 | 0.000804s | 0.000790s | 0.000793s | byte equality observed |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_pass.test | 10 | 0.000806s | 0.000797s | 0.000826s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
