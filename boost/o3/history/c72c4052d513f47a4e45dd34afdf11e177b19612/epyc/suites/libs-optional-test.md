# libs/optional/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| optional_test.test | RUN | 0.324662 | 2.061403 | 1.402170 | 0.002058 | 0.002342 | 0.002366 |
| optional_test_assign.test | RUN | 0.177600 | 0.445636 | 0.690676 | 0.001896 | 0.002056 | 0.002122 |
| optional_test_swap.test | RUN | 0.192099 | 0.538597 | 0.760284 | 0.001812 | 0.002007 | 0.001921 |
| optional_test_constexpr.test | COMPILE | 0.129743 | 0.300460 | 0.447752 | — | — | — |
| optional_test_wuninitialized.test | COMPILE | 0.186668 | 0.723875 | 0.682426 | — | — | — |
| optional_test_fwd_header.test | COMPILE | 0.129484 | 0.305772 | 0.412612 | — | — | — |
| optional_test_conversions_from_U.test | RUN | 0.213029 | 0.569823 | 0.783878 | 0.001876 | 0.002032 | 0.002111 |
| optional_test_constructors.test | RUN | 0.419317 | 2.103303 | 2.040557 | 0.001868 | 0.001675 | 0.001692 |
| optional_test_convert_from_T.test | RUN | 0.188472 | 0.464382 | 0.738904 | 0.001778 | 0.002163 | 0.002162 |
| optional_test_convert_assign.test | RUN | 0.196761 | 0.453103 | 0.648412 | 0.002050 | 0.001914 | 0.002109 |
| optional_test_empty_braces.test | RUN | 0.181647 | 0.450106 | 0.674936 | 0.001862 | 0.002103 | 0.002134 |
| optional_test_make_optional.test | RUN | 0.249696 | 0.689835 | 0.988864 | 0.001814 | 0.001996 | 0.002049 |
| optional_test_flat_map.test | RUN | 0.271509 | 0.774426 | 1.206914 | 0.001706 | 0.001841 | 0.001970 |
| optional_test_hash.test | RUN | 0.226870 | 0.647586 | 0.875660 | 0.001690 | 0.001959 | 0.002162 |
| optional_test_map.test | RUN | 0.273856 | 0.778147 | 1.216806 | 0.001884 | 0.001886 | 0.001978 |
| optional_test_tie.test | RUN | 0.202070 | 0.508684 | 0.717240 | 0.001597 | 0.001944 | 0.002054 |
| optional_test_ranges_find.test | RUN | 0.178770 | 0.437562 | 0.681244 | 0.001818 | 0.001755 | 0.001573 |
| optional_test_ref_assign_portable_minimum.test | RUN | 0.225881 | 1.258245 | 0.912996 | 0.002010 | 0.001922 | 0.002094 |
| optional_test_ref_assign_mutable_int.test | RUN | 0.192505 | 0.532874 | 0.709280 | 0.001794 | 0.001713 | 0.002122 |
| optional_test_ref_assign_const_int.test | RUN | 0.192074 | 0.562070 | 0.754912 | 0.001890 | 0.001776 | 0.001786 |
| optional_test_ref_converting_ctor.test | RUN | 0.207773 | 0.773674 | 0.811775 | 0.001840 | 0.001998 | 0.001626 |
| optional_test_ref_convert_assign_non_int.test | RUN | 0.196674 | 0.502927 | 0.715101 | 0.001908 | 0.001886 | 0.002046 |
| optional_test_ref_convert_assign_mutable_int.test | RUN | 0.183885 | 0.475389 | 0.682906 | 0.001846 | 0.002119 | 0.002096 |
| optional_test_ref_convert_assign_const_int.test | RUN | 0.186688 | 0.478012 | 0.643999 | 0.001564 | 0.001712 | 0.002024 |
| optional_test_ref_portable_minimum.test | RUN | 0.755167 | 2.503731 | 2.412635 | 0.002076 | 0.001887 | 0.002062 |
| optional_test_ref_move.test | RUN | 0.192234 | 0.496105 | 0.754602 | 0.001996 | 0.002001 | 0.001962 |
| optional_test_ref_to_val.test | RUN | 0.229472 | 0.991585 | 0.976027 | 0.001864 | 0.001758 | 0.001950 |
| optional_test_inplace_factory.test | RUN | 0.232548 | 0.907569 | 0.906384 | 0.001792 | 0.002082 | 0.002031 |
| optional_test_io.test | RUN | 0.221861 | 0.994786 | 0.870986 | 0.001715 | 0.001880 | 0.001874 |
| optional_test_move.test | RUN | 0.209197 | 0.680304 | 0.810861 | 0.001863 | 0.001716 | 0.001808 |
| optional_test_noexcept_move.test | RUN | 0.131441 | 0.295712 | 0.465787 | 0.000834 | 0.000845 | 0.001620 |
| optional_test_cmp_none.test | RUN | 0.187143 | 0.484354 | 0.679260 | 0.001909 | 0.002067 | 0.001942 |
| optional_test_value_access.test | RUN | 0.214404 | 0.800583 | 0.864418 | 0.001862 | 0.001684 | 0.002084 |
| optional_test_emplace.test | RUN | 0.219043 | 0.788012 | 0.922596 | 0.002088 | 0.001860 | 0.001610 |
| optional_test_minimum_requirements.test | RUN | 0.196673 | 0.626707 | 0.822686 | 0.001960 | 0.001662 | 0.001688 |
| optional_test_msvc_bug_workaround.test | RUN | 0.181617 | 0.446628 | 0.646031 | 0.001890 | 0.001671 | 0.002023 |
| optional_test_member_T.test | RUN | 0.180326 | 0.428170 | 0.633465 | 0.001670 | 0.001900 | 0.002046 |
| optional_test_tc_base.test | RUN | 0.177340 | 0.443890 | 0.680732 | 0.001962 | 0.001854 | 0.002030 |
| optional_test_sfinae_friendly_ctor.test | COMPILE | 0.135538 | 0.316793 | 0.479528 | — | — | — |
| optional_test_path_assignment.test | COMPILE | 0.132736 | 0.303846 | 0.384384 | — | — | — |
| optional_test_fail_const_swap.test | COMPILE_FAIL | 0.118245 | 0.280607 | 0.369344 | — | — | — |
| optional_test_ref_convert_assign_const_int_prevented.test | COMPILE_FAIL | 0.167635 | 0.387969 | 0.617383 | — | — | — |
| optional_test_fail1.test | COMPILE_FAIL | 0.120422 | 0.273774 | 0.407888 | — | — | — |
| optional_test_fail3a.test | COMPILE_FAIL | 0.123659 | 0.288507 | 0.403901 | — | — | — |
| optional_test_fail3b.test | COMPILE_FAIL | 0.123221 | 0.278360 | 0.426366 | — | — | — |
| optional_test_ref_fail1.test | COMPILE_FAIL | 0.124266 | 0.272658 | 0.403028 | — | — | — |
| optional_test_ref_fail3.test | COMPILE_FAIL | 0.121073 | 0.284236 | 0.392647 | — | — | — |
| optional_test_ref_fail4.test | COMPILE_FAIL | 0.122969 | 0.275594 | 0.407756 | — | — | — |
| optional_test_ref_fail_convert_from_temporary_optional_T.test | COMPILE_FAIL | 0.123423 | 0.270963 | 0.402624 | — | — | — |
| optional_test_inplace_fail.test | COMPILE_FAIL | 0.204918 | 0.445949 | 0.687782 | — | — | — |
| optional_test_inplace_fail2.test | COMPILE_FAIL | 0.204222 | 0.438988 | 0.663504 | — | — | — |
| optional_test_fail_implicit_bool_convert.test | COMPILE_FAIL | 0.119286 | 0.286637 | 0.412950 | — | — | — |
| optional_test_fail_copying_a_moveable_type.test | COMPILE_FAIL | 0.126874 | 0.289021 | 0.423160 | — | — | — |
| optional_test_fail_optional_rvalue_ref.test | COMPILE_FAIL | 0.123222 | 0.270115 | 0.392883 | — | — | — |
| optional_test_ref_fail_init_from_Trefref.test | COMPILE_FAIL | 0.124988 | 0.272499 | 0.398881 | — | — | — |
| optional_test_ref_fail_init_from_Urefref.test | COMPILE_FAIL | 0.125359 | 0.272458 | 0.413192 | — | — | — |
| optional_test_ref_fail_assign_from_Trefref.test | COMPILE_FAIL | 0.124810 | 0.285848 | 0.402006 | — | — | — |
| optional_test_ref_fail_assign_from_Urefref.test | COMPILE_FAIL | 0.125009 | 0.275150 | 0.409517 | — | — | — |
| optional_test_fail_convert_from_null.test | COMPILE_FAIL | 0.122043 | 0.270917 | 0.397265 | — | — | — |
| optional_test_fail_explicit_convert_in_value_or.test | COMPILE_FAIL | 0.119479 | 0.275105 | 0.408539 | — | — | — |
| optional_test_fail_explicit_convert_in_value_or_call.test | COMPILE_FAIL | 0.122836 | 0.284873 | 0.391474 | — | — | — |
| optional_test_fail_io_without_io.test | COMPILE_FAIL | 0.168249 | 0.368886 | 0.591255 | — | — | — |
| optional_test_fail_none_io_without_io.test | COMPILE_FAIL | 0.132040 | 0.312042 | 0.500058 | — | — | — |
| optional_test_fail_convert_assign_of_enums.test | COMPILE_FAIL | 0.123266 | 0.274677 | 0.421109 | — | — | — |
| optional_test_static_properties.test | RUN | 0.292277 | 0.632373 | 1.084542 | 0.002002 | 0.002134 | 0.002036 |
| optional_test_maybe_uninitialized_warning.test | COMPILE | 0.130050 | 0.312777 | 0.429800 | — | — | — |
| optional_test_deleted_default_ctor.test | COMPILE | 0.132564 | 0.306595 | 0.457678 | — | — | — |
| optional_test_constructible_from_other.test | COMPILE | 0.129826 | 0.297255 | 0.433381 | — | — | — |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_pass.test | RUN | 0.151373 | 0.372998 | 0.574850 | 0.001990 | 0.001903 | 0.001604 |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_fail.test | RUN_FAIL | 0.151621 | 0.369729 | 0.578881 | 0.001835 | 0.001766 | 0.001634 |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_pass.test | RUN | 0.146929 | 0.377913 | 0.527253 | 0.001774 | 0.001705 | 0.001730 |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_fail.test | RUN_FAIL | 0.146982 | 0.385252 | 0.513985 | 0.001567 | 0.002080 | 0.002060 |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_pass.test | RUN | 0.131391 | 0.231010 | 0.377815 | 0.001388 | 0.001571 | 0.001380 |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_fail.test | COMPILE_FAIL | 0.102734 | 0.254310 | 0.333993 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.990× | 0.993×, 0.986× | 1.000× |
| clang | 1.023× | 1.023×, 1.023× | 0.990× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| optional_test.test | 10 | 0.001247s | 0.001259s | 0.001260s | byte equality observed |
| optional_test_assign.test | 10 | 0.001178s | 0.001204s | 0.001166s | byte equality observed |
| optional_test_cmp_none.test | 10 | 0.001197s | 0.001203s | 0.001170s | byte equality observed |
| optional_test_constructors.test | 10 | 0.001249s | 0.001197s | 0.001217s | byte equality observed |
| optional_test_conversions_from_U.test | 10 | 0.001208s | 0.001192s | 0.001159s | byte equality observed |
| optional_test_convert_assign.test | 10 | 0.001184s | 0.001156s | 0.001185s | byte equality observed |
| optional_test_convert_from_T.test | 10 | 0.001182s | 0.001229s | 0.001183s | byte equality observed |
| optional_test_emplace.test | 10 | 0.001211s | 0.001249s | 0.001197s | byte equality observed |
| optional_test_empty_braces.test | 10 | 0.001203s | 0.001264s | 0.001156s | byte equality observed |
| optional_test_flat_map.test | 10 | 0.001232s | 0.001227s | 0.001157s | byte equality observed |
| optional_test_hash.test | 10 | 0.001219s | 0.001262s | 0.001181s | byte equality observed |
| optional_test_inplace_factory.test | 10 | 0.001225s | 0.001234s | 0.001192s | byte equality observed |
| optional_test_io.test | 10 | 0.001193s | 0.001234s | 0.001206s | byte equality observed |
| optional_test_make_optional.test | 10 | 0.001202s | 0.001233s | 0.001217s | byte equality observed |
| optional_test_map.test | 10 | 0.001256s | 0.001178s | 0.001211s | byte equality observed |
| optional_test_member_T.test | 10 | 0.001182s | 0.001176s | 0.001200s | byte equality observed |
| optional_test_minimum_requirements.test | 10 | 0.001228s | 0.001220s | 0.001255s | byte equality observed |
| optional_test_move.test | 10 | 0.001253s | 0.001195s | 0.001236s | byte equality observed |
| optional_test_msvc_bug_workaround.test | 10 | 0.001212s | 0.001195s | 0.001181s | byte equality observed |
| optional_test_noexcept_move.test | 10 | 0.000558s | 0.000562s | 0.001177s | byte equality observed |
| optional_test_ranges_find.test | 10 | 0.001170s | 0.001225s | 0.001187s | byte equality observed |
| optional_test_ref_assign_const_int.test | 9 | 0.001193s | 0.001195s | 0.001233s | byte equality observed |
| optional_test_ref_assign_mutable_int.test | 10 | 0.001197s | 0.001252s | 0.001246s | byte equality observed |
| optional_test_ref_assign_portable_minimum.test | 10 | 0.001199s | 0.001222s | 0.001190s | byte equality observed |
| optional_test_ref_convert_assign_const_int.test | 10 | 0.001194s | 0.001204s | 0.001200s | byte equality observed |
| optional_test_ref_convert_assign_mutable_int.test | 10 | 0.001230s | 0.001183s | 0.001283s | byte equality observed |
| optional_test_ref_convert_assign_non_int.test | 10 | 0.001183s | 0.001207s | 0.001182s | byte equality observed |
| optional_test_ref_converting_ctor.test | 10 | 0.001249s | 0.001157s | 0.001218s | byte equality observed |
| optional_test_ref_move.test | 10 | 0.001225s | 0.001186s | 0.001228s | byte equality observed |
| optional_test_ref_portable_minimum.test | 10 | 0.001249s | 0.001249s | 0.001231s | byte equality observed |
| optional_test_ref_to_val.test | 10 | 0.001204s | 0.001259s | 0.001218s | byte equality observed |
| optional_test_static_properties.test | 10 | 0.001175s | 0.001179s | 0.001209s | byte equality observed |
| optional_test_swap.test | 10 | 0.001206s | 0.001167s | 0.001259s | byte equality observed |
| optional_test_tc_base.test | 10 | 0.001171s | 0.001224s | 0.001222s | byte equality observed |
| optional_test_tie.test | 10 | 0.001248s | 0.001218s | 0.001212s | byte equality observed |
| optional_test_value_access.test | 10 | 0.001231s | 0.001241s | 0.001265s | byte equality observed |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_pass.test | 10 | 0.001239s | 0.001150s | 0.001208s | byte equality observed |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_pass.test | 10 | 0.001181s | 0.001181s | 0.001199s | byte equality observed |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_pass.test | 10 | 0.001189s | 0.001181s | 0.001187s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
