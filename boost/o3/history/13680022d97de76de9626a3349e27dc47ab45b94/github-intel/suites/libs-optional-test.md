# libs/optional/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| optional_test.test | RUN | 0.207958 | 1.312928 | 0.760694 | 0.001152 | 0.001276 | 0.001131 |
| optional_test_assign.test | RUN | 0.100346 | 0.266437 | 0.334667 | 0.001090 | 0.001269 | 0.001053 |
| optional_test_swap.test | RUN | 0.111499 | 0.339198 | 0.367271 | 0.001015 | 0.001221 | 0.000986 |
| optional_test_constexpr.test | COMPILE | 0.073151 | 0.177637 | 0.211712 | — | — | — |
| optional_test_wuninitialized.test | COMPILE | 0.105547 | 0.443704 | 0.361985 | — | — | — |
| optional_test_fwd_header.test | COMPILE | 0.072134 | 0.173310 | 0.208811 | — | — | — |
| optional_test_conversions_from_U.test | RUN | 0.120834 | 0.344815 | 0.411146 | 0.001086 | 0.001180 | 0.001033 |
| optional_test_constructors.test | RUN | 0.248020 | 1.286589 | 1.078805 | 0.001029 | 0.001232 | 0.001138 |
| optional_test_convert_from_T.test | RUN | 0.109505 | 0.279744 | 0.351050 | 0.001218 | 0.001215 | 0.000990 |
| optional_test_convert_assign.test | RUN | 0.106888 | 0.268155 | 0.344157 | 0.001076 | 0.001042 | 0.001027 |
| optional_test_empty_braces.test | RUN | 0.105706 | 0.269049 | 0.320995 | 0.001203 | 0.001140 | 0.001144 |
| optional_test_make_optional.test | RUN | 0.147027 | 0.420098 | 0.549591 | 0.001174 | 0.001160 | 0.001094 |
| optional_test_flat_map.test | RUN | 0.159900 | 0.488469 | 0.605002 | 0.001072 | 0.001052 | 0.001079 |
| optional_test_hash.test | RUN | 0.131195 | 0.391033 | 0.455263 | 0.001056 | 0.001080 | 0.000995 |
| optional_test_map.test | RUN | 0.163253 | 0.472391 | 0.627908 | 0.001038 | 0.001132 | 0.000934 |
| optional_test_tie.test | RUN | 0.109233 | 0.297858 | 0.354513 | 0.001075 | 0.001104 | 0.001036 |
| optional_test_ranges_find.test | RUN | 0.101124 | 0.262172 | 0.319668 | 0.001013 | 0.001176 | 0.001017 |
| optional_test_ref_assign_portable_minimum.test | RUN | 0.132061 | 0.792374 | 0.475355 | 0.000895 | 0.001029 | 0.001023 |
| optional_test_ref_assign_mutable_int.test | RUN | 0.105940 | 0.331783 | 0.350136 | 0.001150 | 0.001254 | 0.001042 |
| optional_test_ref_assign_const_int.test | RUN | 0.105130 | 0.338398 | 0.368855 | 0.001171 | 0.001185 | 0.000989 |
| optional_test_ref_converting_ctor.test | RUN | 0.119145 | 0.480248 | 0.405307 | 0.001095 | 0.001123 | 0.001012 |
| optional_test_ref_convert_assign_non_int.test | RUN | 0.106608 | 0.319132 | 0.343419 | 0.001104 | 0.001036 | 0.001042 |
| optional_test_ref_convert_assign_mutable_int.test | RUN | 0.100890 | 0.288600 | 0.336697 | 0.001055 | 0.001312 | 0.001015 |
| optional_test_ref_convert_assign_const_int.test | RUN | 0.101635 | 0.282345 | 0.331455 | 0.001073 | 0.001118 | 0.001011 |
| optional_test_ref_portable_minimum.test | RUN | 0.456573 | 1.581753 | 1.228338 | 0.001088 | 0.001128 | 0.001048 |
| optional_test_ref_move.test | RUN | 0.110027 | 0.293081 | 0.349066 | 0.001013 | 0.001291 | 0.001030 |
| optional_test_ref_to_val.test | RUN | 0.129662 | 0.625565 | 0.501482 | 0.001100 | 0.001155 | 0.001099 |
| optional_test_inplace_factory.test | RUN | 0.132197 | 0.566112 | 0.449983 | 0.001027 | 0.001157 | 0.001041 |
| optional_test_io.test | RUN | 0.132403 | 0.635920 | 0.469365 | 0.001099 | 0.001232 | 0.001105 |
| optional_test_move.test | RUN | 0.118719 | 0.422990 | 0.407684 | 0.001046 | 0.001173 | 0.001013 |
| optional_test_noexcept_move.test | RUN | 0.071235 | 0.176332 | 0.207179 | 0.000493 | 0.000510 | 0.000967 |
| optional_test_cmp_none.test | RUN | 0.100023 | 0.286721 | 0.338380 | 0.001062 | 0.001142 | 0.001007 |
| optional_test_value_access.test | RUN | 0.123894 | 0.503516 | 0.463342 | 0.001027 | 0.001305 | 0.001064 |
| optional_test_emplace.test | RUN | 0.127885 | 0.488768 | 0.457318 | 0.001113 | 0.001113 | 0.001053 |
| optional_test_minimum_requirements.test | RUN | 0.112473 | 0.385363 | 0.410285 | 0.001111 | 0.001080 | 0.001003 |
| optional_test_msvc_bug_workaround.test | RUN | 0.100793 | 0.265890 | 0.327087 | 0.001111 | 0.001110 | 0.000999 |
| optional_test_member_T.test | RUN | 0.098868 | 0.254709 | 0.317433 | 0.000984 | 0.001169 | 0.001002 |
| optional_test_tc_base.test | RUN | 0.101796 | 0.270793 | 0.324962 | 0.001070 | 0.001127 | 0.000965 |
| optional_test_sfinae_friendly_ctor.test | COMPILE | 0.075034 | 0.179848 | 0.217667 | — | — | — |
| optional_test_path_assignment.test | COMPILE | 0.072555 | 0.177061 | 0.207608 | — | — | — |
| optional_test_fail_const_swap.test | COMPILE_FAIL | 0.066926 | 0.159200 | 0.192254 | — | — | — |
| optional_test_ref_convert_assign_const_int_prevented.test | COMPILE_FAIL | 0.094211 | 0.222507 | 0.302032 | — | — | — |
| optional_test_fail1.test | COMPILE_FAIL | 0.064859 | 0.166484 | 0.189982 | — | — | — |
| optional_test_fail3a.test | COMPILE_FAIL | 0.065681 | 0.160558 | 0.194182 | — | — | — |
| optional_test_fail3b.test | COMPILE_FAIL | 0.065624 | 0.164686 | 0.197675 | — | — | — |
| optional_test_ref_fail1.test | COMPILE_FAIL | 0.065792 | 0.160465 | 0.195140 | — | — | — |
| optional_test_ref_fail3.test | COMPILE_FAIL | 0.064160 | 0.159521 | 0.188525 | — | — | — |
| optional_test_ref_fail4.test | COMPILE_FAIL | 0.064094 | 0.157691 | 0.192495 | — | — | — |
| optional_test_ref_fail_convert_from_temporary_optional_T.test | COMPILE_FAIL | 0.063536 | 0.153137 | 0.190380 | — | — | — |
| optional_test_inplace_fail.test | COMPILE_FAIL | 0.107088 | 0.256792 | 0.335166 | — | — | — |
| optional_test_inplace_fail2.test | COMPILE_FAIL | 0.109590 | 0.257490 | 0.334127 | — | — | — |
| optional_test_fail_implicit_bool_convert.test | COMPILE_FAIL | 0.063936 | 0.165818 | 0.189806 | — | — | — |
| optional_test_fail_copying_a_moveable_type.test | COMPILE_FAIL | 0.063700 | 0.162953 | 0.196069 | — | — | — |
| optional_test_fail_optional_rvalue_ref.test | COMPILE_FAIL | 0.064054 | 0.155452 | 0.186969 | — | — | — |
| optional_test_ref_fail_init_from_Trefref.test | COMPILE_FAIL | 0.066106 | 0.159804 | 0.196370 | — | — | — |
| optional_test_ref_fail_init_from_Urefref.test | COMPILE_FAIL | 0.064015 | 0.163973 | 0.194924 | — | — | — |
| optional_test_ref_fail_assign_from_Trefref.test | COMPILE_FAIL | 0.063872 | 0.161490 | 0.188063 | — | — | — |
| optional_test_ref_fail_assign_from_Urefref.test | COMPILE_FAIL | 0.063602 | 0.157744 | 0.189465 | — | — | — |
| optional_test_fail_convert_from_null.test | COMPILE_FAIL | 0.065396 | 0.162098 | 0.192954 | — | — | — |
| optional_test_fail_explicit_convert_in_value_or.test | COMPILE_FAIL | 0.062655 | 0.167619 | 0.191360 | — | — | — |
| optional_test_fail_explicit_convert_in_value_or_call.test | COMPILE_FAIL | 0.065095 | 0.164201 | 0.187043 | — | — | — |
| optional_test_fail_io_without_io.test | COMPILE_FAIL | 0.085273 | 0.215083 | 0.283722 | — | — | — |
| optional_test_fail_none_io_without_io.test | COMPILE_FAIL | 0.073445 | 0.182889 | 0.236559 | — | — | — |
| optional_test_fail_convert_assign_of_enums.test | COMPILE_FAIL | 0.066127 | 0.169440 | 0.194886 | — | — | — |
| optional_test_static_properties.test | RUN | 0.156439 | 0.374874 | 0.503768 | 0.001027 | 0.001097 | 0.001075 |
| optional_test_maybe_uninitialized_warning.test | COMPILE | 0.068948 | 0.179434 | 0.211125 | — | — | — |
| optional_test_deleted_default_ctor.test | COMPILE | 0.071599 | 0.182541 | 0.213815 | — | — | — |
| optional_test_constructible_from_other.test | COMPILE | 0.069293 | 0.172668 | 0.203747 | — | — | — |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_pass.test | RUN | 0.069670 | 0.224300 | 0.268383 | 0.001026 | 0.001071 | 0.000993 |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_fail.test | RUN_FAIL | 0.081023 | 0.229326 | 0.278694 | 0.001038 | 0.000898 | 0.001030 |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_pass.test | RUN | 0.080819 | 0.219095 | 0.274415 | 0.001001 | 0.001138 | 0.001037 |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_fail.test | RUN_FAIL | 0.081128 | 0.228365 | 0.271492 | 0.001029 | 0.000778 | 0.001027 |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_pass.test | RUN | 0.061595 | 0.148064 | 0.206215 | 0.000763 | 0.000739 | 0.000727 |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_fail.test | COMPILE_FAIL | 0.039870 | 0.135778 | 0.160044 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.009× | 1.005×, 1.012× | 0.988× |
| clang | 1.015× | 1.015×, 1.015× | 1.008× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| optional_test.test | 10 | 0.000850s | 0.000841s | 0.000850s | byte equality observed |
| optional_test_assign.test | 10 | 0.000805s | 0.000783s | 0.000767s | byte equality observed |
| optional_test_cmp_none.test | 10 | 0.000788s | 0.000815s | 0.000803s | byte equality observed |
| optional_test_constructors.test | 10 | 0.000810s | 0.000804s | 0.000798s | byte equality observed |
| optional_test_conversions_from_U.test | 10 | 0.000782s | 0.000789s | 0.000785s | byte equality observed |
| optional_test_convert_assign.test | 10 | 0.000786s | 0.000775s | 0.000804s | byte equality observed |
| optional_test_convert_from_T.test | 10 | 0.000772s | 0.000768s | 0.000809s | byte equality observed |
| optional_test_emplace.test | 10 | 0.000812s | 0.000803s | 0.000838s | byte equality observed |
| optional_test_empty_braces.test | 10 | 0.000810s | 0.000812s | 0.000810s | byte equality observed |
| optional_test_flat_map.test | 10 | 0.000808s | 0.000822s | 0.000798s | byte equality observed |
| optional_test_hash.test | 10 | 0.000804s | 0.000788s | 0.000823s | byte equality observed |
| optional_test_inplace_factory.test | 10 | 0.000806s | 0.000816s | 0.000807s | byte equality observed |
| optional_test_io.test | 10 | 0.000816s | 0.000834s | 0.000810s | byte equality observed |
| optional_test_make_optional.test | 10 | 0.000798s | 0.000826s | 0.000797s | byte equality observed |
| optional_test_map.test | 10 | 0.000783s | 0.000801s | 0.000792s | byte equality observed |
| optional_test_member_T.test | 10 | 0.000811s | 0.000787s | 0.000821s | byte equality observed |
| optional_test_minimum_requirements.test | 10 | 0.000823s | 0.000859s | 0.000825s | byte equality observed |
| optional_test_move.test | 10 | 0.000805s | 0.000822s | 0.000806s | byte equality observed |
| optional_test_msvc_bug_workaround.test | 10 | 0.000782s | 0.000810s | 0.000791s | byte equality observed |
| optional_test_noexcept_move.test | 10 | 0.000372s | 0.000365s | 0.000784s | byte equality observed |
| optional_test_ranges_find.test | 10 | 0.000798s | 0.000815s | 0.000779s | byte equality observed |
| optional_test_ref_assign_const_int.test | 10 | 0.000790s | 0.000794s | 0.000816s | byte equality observed |
| optional_test_ref_assign_mutable_int.test | 10 | 0.000812s | 0.000816s | 0.000801s | byte equality observed |
| optional_test_ref_assign_portable_minimum.test | 10 | 0.000807s | 0.000809s | 0.000808s | byte equality observed |
| optional_test_ref_convert_assign_const_int.test | 10 | 0.000772s | 0.000818s | 0.000814s | byte equality observed |
| optional_test_ref_convert_assign_mutable_int.test | 10 | 0.000802s | 0.000806s | 0.000791s | byte equality observed |
| optional_test_ref_convert_assign_non_int.test | 10 | 0.000791s | 0.000821s | 0.000777s | byte equality observed |
| optional_test_ref_converting_ctor.test | 10 | 0.000804s | 0.000790s | 0.000797s | byte equality observed |
| optional_test_ref_move.test | 10 | 0.000798s | 0.000788s | 0.000835s | byte equality observed |
| optional_test_ref_portable_minimum.test | 10 | 0.000832s | 0.000829s | 0.000865s | byte equality observed |
| optional_test_ref_to_val.test | 10 | 0.000813s | 0.000834s | 0.000822s | byte equality observed |
| optional_test_static_properties.test | 10 | 0.000785s | 0.000823s | 0.000825s | byte equality observed |
| optional_test_swap.test | 10 | 0.000809s | 0.000821s | 0.000800s | byte equality observed |
| optional_test_tc_base.test | 10 | 0.000806s | 0.000806s | 0.000809s | byte equality observed |
| optional_test_tie.test | 10 | 0.000802s | 0.000807s | 0.000814s | byte equality observed |
| optional_test_value_access.test | 10 | 0.000837s | 0.000837s | 0.000836s | byte equality observed |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_pass.test | 10 | 0.000791s | 0.000762s | 0.000779s | byte equality observed |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_pass.test | 10 | 0.000782s | 0.000789s | 0.000794s | byte equality observed |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_pass.test | 10 | 0.000777s | 0.000803s | 0.000807s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
