# libs/optional/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| optional_test.test | RUN | 0.337310 | 2.003586 | 1.423984 | 0.001902 | 0.002125 | 0.002217 |
| optional_test_assign.test | RUN | 0.180562 | 0.437700 | 0.668745 | 0.001790 | 0.001860 | 0.002129 |
| optional_test_swap.test | RUN | 0.190318 | 0.535586 | 0.765651 | 0.001634 | 0.001808 | 0.001958 |
| optional_test_constexpr.test | COMPILE | 0.130865 | 0.295329 | 0.446132 | — | — | — |
| optional_test_wuninitialized.test | COMPILE | 0.196804 | 0.730404 | 0.677628 | — | — | — |
| optional_test_fwd_header.test | COMPILE | 0.128307 | 0.294884 | 0.425073 | — | — | — |
| optional_test_conversions_from_U.test | RUN | 0.207532 | 0.571872 | 0.821604 | 0.001996 | 0.002049 | 0.002156 |
| optional_test_constructors.test | RUN | 0.414459 | 2.060790 | 2.104525 | 0.001750 | 0.001766 | 0.001984 |
| optional_test_convert_from_T.test | RUN | 0.189515 | 0.450942 | 0.721624 | 0.001868 | 0.002016 | 0.001848 |
| optional_test_convert_assign.test | RUN | 0.188832 | 0.468854 | 0.685801 | 0.001836 | 0.001776 | 0.002084 |
| optional_test_empty_braces.test | RUN | 0.189631 | 0.429067 | 0.669018 | 0.001926 | 0.001970 | 0.002064 |
| optional_test_make_optional.test | RUN | 0.257345 | 0.687359 | 1.033966 | 0.001788 | 0.001892 | 0.001946 |
| optional_test_flat_map.test | RUN | 0.273852 | 0.801322 | 1.123479 | 0.001954 | 0.001768 | 0.002148 |
| optional_test_hash.test | RUN | 0.227949 | 0.619610 | 0.875837 | 0.001697 | 0.001988 | 0.002113 |
| optional_test_map.test | RUN | 0.285285 | 0.740823 | 1.166598 | 0.001797 | 0.001661 | 0.002040 |
| optional_test_tie.test | RUN | 0.198505 | 0.491779 | 0.739383 | 0.001827 | 0.001797 | 0.001736 |
| optional_test_ranges_find.test | RUN | 0.181515 | 0.450975 | 0.656677 | 0.001895 | 0.001739 | 0.002094 |
| optional_test_ref_assign_portable_minimum.test | RUN | 0.228741 | 1.259610 | 0.927294 | 0.001931 | 0.001615 | 0.002097 |
| optional_test_ref_assign_mutable_int.test | RUN | 0.196329 | 0.531033 | 0.729236 | 0.001846 | 0.002054 | 0.002019 |
| optional_test_ref_assign_const_int.test | RUN | 0.190700 | 0.543554 | 0.736278 | 0.001706 | 0.001774 | 0.001977 |
| optional_test_ref_converting_ctor.test | RUN | 0.211456 | 0.756624 | 0.759253 | 0.001932 | 0.002053 | 0.001796 |
| optional_test_ref_convert_assign_non_int.test | RUN | 0.197546 | 0.506704 | 0.716302 | 0.001925 | 0.001840 | 0.002095 |
| optional_test_ref_convert_assign_mutable_int.test | RUN | 0.188722 | 0.481252 | 0.675292 | 0.001436 | 0.001848 | 0.002076 |
| optional_test_ref_convert_assign_const_int.test | RUN | 0.185136 | 0.472297 | 0.682746 | 0.001779 | 0.001666 | 0.002107 |
| optional_test_ref_portable_minimum.test | RUN | 0.752253 | 2.468136 | 2.311476 | 0.001929 | 0.001849 | 0.001666 |
| optional_test_ref_move.test | RUN | 0.199987 | 0.479759 | 0.737515 | 0.002024 | 0.002126 | 0.002008 |
| optional_test_ref_to_val.test | RUN | 0.241607 | 0.988986 | 1.030707 | 0.001950 | 0.001810 | 0.002026 |
| optional_test_inplace_factory.test | RUN | 0.246721 | 0.906350 | 0.924686 | 0.001822 | 0.001921 | 0.001880 |
| optional_test_io.test | RUN | 0.228741 | 0.990199 | 0.888636 | 0.001725 | 0.001718 | 0.001716 |
| optional_test_move.test | RUN | 0.213119 | 0.681476 | 0.831328 | 0.001865 | 0.001932 | 0.002037 |
| optional_test_noexcept_move.test | RUN | 0.135939 | 0.297210 | 0.449675 | 0.000714 | 0.000837 | 0.001980 |
| optional_test_cmp_none.test | RUN | 0.187182 | 0.476735 | 0.719169 | 0.001970 | 0.002066 | 0.002086 |
| optional_test_value_access.test | RUN | 0.218828 | 0.785375 | 0.887592 | 0.001808 | 0.001816 | 0.002110 |
| optional_test_emplace.test | RUN | 0.217427 | 0.781577 | 0.885373 | 0.001680 | 0.001812 | 0.001894 |
| optional_test_minimum_requirements.test | RUN | 0.198393 | 0.629184 | 0.789528 | 0.001955 | 0.001787 | 0.002154 |
| optional_test_msvc_bug_workaround.test | RUN | 0.183582 | 0.445211 | 0.664013 | 0.001955 | 0.001892 | 0.001669 |
| optional_test_member_T.test | RUN | 0.180701 | 0.432019 | 0.659951 | 0.001790 | 0.001933 | 0.002102 |
| optional_test_tc_base.test | RUN | 0.182470 | 0.437929 | 0.684255 | 0.001786 | 0.001702 | 0.002038 |
| optional_test_sfinae_friendly_ctor.test | COMPILE | 0.139510 | 0.316828 | 0.482059 | — | — | — |
| optional_test_path_assignment.test | COMPILE | 0.126353 | 0.311101 | 0.425742 | — | — | — |
| optional_test_fail_const_swap.test | COMPILE_FAIL | 0.122267 | 0.274060 | 0.402915 | — | — | — |
| optional_test_ref_convert_assign_const_int_prevented.test | COMPILE_FAIL | 0.170255 | 0.385381 | 0.590986 | — | — | — |
| optional_test_fail1.test | COMPILE_FAIL | 0.122844 | 0.285843 | 0.398110 | — | — | — |
| optional_test_fail3a.test | COMPILE_FAIL | 0.122880 | 0.294208 | 0.411138 | — | — | — |
| optional_test_fail3b.test | COMPILE_FAIL | 0.123933 | 0.278412 | 0.428736 | — | — | — |
| optional_test_ref_fail1.test | COMPILE_FAIL | 0.122782 | 0.276679 | 0.413213 | — | — | — |
| optional_test_ref_fail3.test | COMPILE_FAIL | 0.121472 | 0.280507 | 0.411785 | — | — | — |
| optional_test_ref_fail4.test | COMPILE_FAIL | 0.120139 | 0.275524 | 0.420838 | — | — | — |
| optional_test_ref_fail_convert_from_temporary_optional_T.test | COMPILE_FAIL | 0.124676 | 0.277432 | 0.407530 | — | — | — |
| optional_test_inplace_fail.test | COMPILE_FAIL | 0.202344 | 0.440829 | 0.693531 | — | — | — |
| optional_test_inplace_fail2.test | COMPILE_FAIL | 0.200577 | 0.444298 | 0.683437 | — | — | — |
| optional_test_fail_implicit_bool_convert.test | COMPILE_FAIL | 0.123119 | 0.278594 | 0.416948 | — | — | — |
| optional_test_fail_copying_a_moveable_type.test | COMPILE_FAIL | 0.122413 | 0.294245 | 0.419830 | — | — | — |
| optional_test_fail_optional_rvalue_ref.test | COMPILE_FAIL | 0.122766 | 0.272684 | 0.389496 | — | — | — |
| optional_test_ref_fail_init_from_Trefref.test | COMPILE_FAIL | 0.123620 | 0.286237 | 0.423994 | — | — | — |
| optional_test_ref_fail_init_from_Urefref.test | COMPILE_FAIL | 0.124167 | 0.269936 | 0.425441 | — | — | — |
| optional_test_ref_fail_assign_from_Trefref.test | COMPILE_FAIL | 0.124440 | 0.284906 | 0.406158 | — | — | — |
| optional_test_ref_fail_assign_from_Urefref.test | COMPILE_FAIL | 0.124115 | 0.276206 | 0.403984 | — | — | — |
| optional_test_fail_convert_from_null.test | COMPILE_FAIL | 0.122364 | 0.273197 | 0.408335 | — | — | — |
| optional_test_fail_explicit_convert_in_value_or.test | COMPILE_FAIL | 0.121335 | 0.290167 | 0.414886 | — | — | — |
| optional_test_fail_explicit_convert_in_value_or_call.test | COMPILE_FAIL | 0.121624 | 0.286283 | 0.425197 | — | — | — |
| optional_test_fail_io_without_io.test | COMPILE_FAIL | 0.167230 | 0.367823 | 0.606208 | — | — | — |
| optional_test_fail_none_io_without_io.test | COMPILE_FAIL | 0.132481 | 0.300118 | 0.485838 | — | — | — |
| optional_test_fail_convert_assign_of_enums.test | COMPILE_FAIL | 0.127156 | 0.292927 | 0.433395 | — | — | — |
| optional_test_static_properties.test | RUN | 0.296812 | 0.639798 | 1.095866 | 0.001973 | 0.002142 | 0.002112 |
| optional_test_maybe_uninitialized_warning.test | COMPILE | 0.127192 | 0.302046 | 0.442933 | — | — | — |
| optional_test_deleted_default_ctor.test | COMPILE | 0.130186 | 0.319992 | 0.450294 | — | — | — |
| optional_test_constructible_from_other.test | COMPILE | 0.132750 | 0.296751 | 0.447175 | — | — | — |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_pass.test | RUN | 0.150389 | 0.377854 | 0.574489 | 0.002041 | 0.001877 | 0.001803 |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_fail.test | RUN_FAIL | 0.151059 | 0.371200 | 0.535236 | 0.001796 | 0.001742 | 0.001618 |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_pass.test | RUN | 0.152066 | 0.382356 | 0.563849 | 0.001685 | 0.001822 | 0.001614 |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_fail.test | RUN_FAIL | 0.152471 | 0.377704 | 0.527288 | 0.001383 | 0.002149 | 0.002066 |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_pass.test | RUN | 0.124628 | 0.255414 | 0.377906 | 0.001510 | 0.001458 | 0.001372 |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_fail.test | COMPILE_FAIL | 0.069253 | 0.235796 | 0.346912 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.001× | 0.998×, 1.003× | 0.988× |
| clang | 1.000× | 1.002×, 0.999× | 0.999× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1359 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| optional_test.test | 10 | 0.001297s | 0.001273s | 0.001272s | byte equality observed |
| optional_test_assign.test | 10 | 0.001189s | 0.001231s | 0.001239s | byte equality observed |
| optional_test_cmp_none.test | 10 | 0.001206s | 0.001250s | 0.001223s | byte equality observed |
| optional_test_constructors.test | 10 | 0.001248s | 0.001222s | 0.001221s | byte equality observed |
| optional_test_conversions_from_U.test | 10 | 0.001259s | 0.001224s | 0.001211s | byte equality observed |
| optional_test_convert_assign.test | 10 | 0.001229s | 0.001188s | 0.001188s | byte equality observed |
| optional_test_convert_from_T.test | 10 | 0.001238s | 0.001197s | 0.001218s | byte equality observed |
| optional_test_emplace.test | 10 | 0.001254s | 0.001279s | 0.001214s | byte equality observed |
| optional_test_empty_braces.test | 10 | 0.001250s | 0.001196s | 0.001178s | byte equality observed |
| optional_test_flat_map.test | 10 | 0.001236s | 0.001206s | 0.001230s | byte equality observed |
| optional_test_hash.test | 10 | 0.001209s | 0.001259s | 0.001253s | byte equality observed |
| optional_test_inplace_factory.test | 10 | 0.001212s | 0.001227s | 0.001206s | byte equality observed |
| optional_test_io.test | 10 | 0.001280s | 0.001236s | 0.001249s | byte equality observed |
| optional_test_make_optional.test | 10 | 0.001226s | 0.001215s | 0.001261s | byte equality observed |
| optional_test_map.test | 10 | 0.001208s | 0.001260s | 0.001206s | byte equality observed |
| optional_test_member_T.test | 10 | 0.001212s | 0.001258s | 0.001235s | byte equality observed |
| optional_test_minimum_requirements.test | 10 | 0.001252s | 0.001257s | 0.001235s | byte equality observed |
| optional_test_move.test | 10 | 0.001219s | 0.001287s | 0.001186s | byte equality observed |
| optional_test_msvc_bug_workaround.test | 10 | 0.001216s | 0.001215s | 0.001161s | byte equality observed |
| optional_test_noexcept_move.test | 10 | 0.000583s | 0.000589s | 0.001164s | byte equality observed |
| optional_test_ranges_find.test | 10 | 0.001233s | 0.001193s | 0.001169s | byte equality observed |
| optional_test_ref_assign_const_int.test | 10 | 0.001265s | 0.001187s | 0.001200s | byte equality observed |
| optional_test_ref_assign_mutable_int.test | 10 | 0.001218s | 0.001196s | 0.001273s | byte equality observed |
| optional_test_ref_assign_portable_minimum.test | 10 | 0.001216s | 0.001220s | 0.001198s | byte equality observed |
| optional_test_ref_convert_assign_const_int.test | 10 | 0.001200s | 0.001226s | 0.001181s | byte equality observed |
| optional_test_ref_convert_assign_mutable_int.test | 10 | 0.001250s | 0.001239s | 0.001189s | byte equality observed |
| optional_test_ref_convert_assign_non_int.test | 10 | 0.001252s | 0.001212s | 0.001250s | byte equality observed |
| optional_test_ref_converting_ctor.test | 10 | 0.001216s | 0.001218s | 0.001237s | byte equality observed |
| optional_test_ref_move.test | 10 | 0.001221s | 0.001246s | 0.001246s | byte equality observed |
| optional_test_ref_portable_minimum.test | 10 | 0.001266s | 0.001278s | 0.001260s | byte equality observed |
| optional_test_ref_to_val.test | 10 | 0.001282s | 0.001277s | 0.001195s | byte equality observed |
| optional_test_static_properties.test | 10 | 0.001206s | 0.001217s | 0.001170s | byte equality observed |
| optional_test_swap.test | 10 | 0.001230s | 0.001258s | 0.001190s | byte equality observed |
| optional_test_tc_base.test | 10 | 0.001222s | 0.001246s | 0.001191s | byte equality observed |
| optional_test_tie.test | 10 | 0.001191s | 0.001212s | 0.001226s | byte equality observed |
| optional_test_value_access.test | 10 | 0.001224s | 0.001283s | 0.001284s | byte equality observed |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_pass.test | 10 | 0.001228s | 0.001182s | 0.001193s | byte equality observed |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_pass.test | 9 | 0.001205s | 0.001193s | 0.001190s | byte equality observed |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_pass.test | 10 | 0.001198s | 0.001174s | 0.001215s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
