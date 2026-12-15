# libs/optional/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| optional_test.test | RUN | 0.238963 | 1.488324 | 0.676189 | 0.001927 | 0.002308 | 0.001744 |
| optional_test_assign.test | RUN | 0.136353 | 0.322564 | 0.301678 | 0.001620 | 0.002026 | 0.001448 |
| optional_test_swap.test | RUN | 0.144689 | 0.406195 | 0.324562 | 0.001999 | 0.001765 | 0.001433 |
| optional_test_constexpr.test | COMPILE | 0.098803 | 0.219349 | 0.191475 | — | — | — |
| optional_test_wuninitialized.test | COMPILE | 0.147087 | 0.535960 | 0.315851 | — | — | — |
| optional_test_fwd_header.test | COMPILE | 0.097060 | 0.214866 | 0.193729 | — | — | — |
| optional_test_conversions_from_U.test | RUN | 0.152506 | 0.411173 | 0.388160 | 0.002127 | 0.002094 | 0.001652 |
| optional_test_constructors.test | RUN | 0.296261 | 1.503573 | 0.960128 | 0.002014 | 0.001908 | 0.001687 |
| optional_test_convert_from_T.test | RUN | 0.142620 | 0.346741 | 0.327786 | 0.002120 | 0.002209 | 0.001402 |
| optional_test_convert_assign.test | RUN | 0.142433 | 0.355562 | 0.313821 | 0.001916 | 0.001850 | 0.001467 |
| optional_test_empty_braces.test | RUN | 0.143437 | 0.329139 | 0.326277 | 0.002035 | 0.002058 | 0.001624 |
| optional_test_make_optional.test | RUN | 0.191598 | 0.527623 | 0.483102 | 0.001933 | 0.001972 | 0.001647 |
| optional_test_flat_map.test | RUN | 0.201511 | 0.605333 | 0.565247 | 0.001750 | 0.001953 | 0.001580 |
| optional_test_hash.test | RUN | 0.174305 | 0.501092 | 0.421482 | 0.001855 | 0.001731 | 0.001631 |
| optional_test_map.test | RUN | 0.207020 | 0.571850 | 0.585143 | 0.002076 | 0.001795 | 0.001657 |
| optional_test_tie.test | RUN | 0.154985 | 0.374574 | 0.351759 | 0.001958 | 0.002125 | 0.001622 |
| optional_test_ranges_find.test | RUN | 0.136977 | 0.318672 | 0.291172 | 0.001797 | 0.001820 | 0.001581 |
| optional_test_ref_assign_portable_minimum.test | RUN | 0.173750 | 0.931819 | 0.422814 | 0.001822 | 0.002200 | 0.001608 |
| optional_test_ref_assign_mutable_int.test | RUN | 0.145807 | 0.422363 | 0.336601 | 0.001881 | 0.002082 | 0.001691 |
| optional_test_ref_assign_const_int.test | RUN | 0.148202 | 0.431068 | 0.335176 | 0.001797 | 0.002131 | 0.001514 |
| optional_test_ref_converting_ctor.test | RUN | 0.160392 | 0.603302 | 0.352500 | 0.001693 | 0.002219 | 0.001555 |
| optional_test_ref_convert_assign_non_int.test | RUN | 0.143009 | 0.392739 | 0.330122 | 0.001768 | 0.002052 | 0.001518 |
| optional_test_ref_convert_assign_mutable_int.test | RUN | 0.143543 | 0.366721 | 0.337068 | 0.001806 | 0.001833 | 0.001461 |
| optional_test_ref_convert_assign_const_int.test | RUN | 0.137056 | 0.340283 | 0.326576 | 0.002078 | 0.001915 | 0.001351 |
| optional_test_ref_portable_minimum.test | RUN | 0.480029 | 1.848831 | 1.052090 | 0.001787 | 0.001912 | 0.001307 |
| optional_test_ref_move.test | RUN | 0.145101 | 0.376873 | 0.311993 | 0.001762 | 0.002066 | 0.001457 |
| optional_test_ref_to_val.test | RUN | 0.175781 | 0.734429 | 0.427988 | 0.001960 | 0.002068 | 0.001407 |
| optional_test_inplace_factory.test | RUN | 0.174779 | 0.685989 | 0.400799 | 0.001714 | 0.001870 | 0.001185 |
| optional_test_io.test | RUN | 0.169511 | 0.750895 | 0.407007 | 0.001910 | 0.002039 | 0.001295 |
| optional_test_move.test | RUN | 0.156912 | 0.497565 | 0.354250 | 0.001979 | 0.001652 | 0.001526 |
| optional_test_noexcept_move.test | RUN | 0.101592 | 0.216489 | 0.192868 | 0.000878 | 0.000975 | 0.001156 |
| optional_test_cmp_none.test | RUN | 0.139282 | 0.360888 | 0.300113 | 0.002006 | 0.002297 | 0.001647 |
| optional_test_value_access.test | RUN | 0.171382 | 0.600138 | 0.398810 | 0.001903 | 0.001941 | 0.001650 |
| optional_test_emplace.test | RUN | 0.168444 | 0.587065 | 0.414702 | 0.001862 | 0.001711 | 0.001495 |
| optional_test_minimum_requirements.test | RUN | 0.150328 | 0.467424 | 0.383087 | 0.001715 | 0.001699 | 0.001258 |
| optional_test_msvc_bug_workaround.test | RUN | 0.139920 | 0.335573 | 0.298570 | 0.002000 | 0.002157 | 0.001440 |
| optional_test_member_T.test | RUN | 0.135431 | 0.313630 | 0.300753 | 0.002178 | 0.001834 | 0.001445 |
| optional_test_tc_base.test | RUN | 0.136717 | 0.322245 | 0.294080 | 0.001921 | 0.002250 | 0.001322 |
| optional_test_sfinae_friendly_ctor.test | COMPILE | 0.103777 | 0.227169 | 0.187536 | — | — | — |
| optional_test_path_assignment.test | COMPILE | 0.103661 | 0.222468 | 0.181923 | — | — | — |
| optional_test_fail_const_swap.test | COMPILE_FAIL | 0.093048 | 0.210120 | 0.162636 | — | — | — |
| optional_test_ref_convert_assign_const_int_prevented.test | COMPILE_FAIL | 0.123273 | 0.293057 | 0.257284 | — | — | — |
| optional_test_fail1.test | COMPILE_FAIL | 0.092908 | 0.213025 | 0.174173 | — | — | — |
| optional_test_fail3a.test | COMPILE_FAIL | 0.091808 | 0.208197 | 0.167585 | — | — | — |
| optional_test_fail3b.test | COMPILE_FAIL | 0.094272 | 0.213467 | 0.179699 | — | — | — |
| optional_test_ref_fail1.test | COMPILE_FAIL | 0.091838 | 0.203295 | 0.182568 | — | — | — |
| optional_test_ref_fail3.test | COMPILE_FAIL | 0.091665 | 0.207973 | 0.178173 | — | — | — |
| optional_test_ref_fail4.test | COMPILE_FAIL | 0.091575 | 0.201761 | 0.176642 | — | — | — |
| optional_test_ref_fail_convert_from_temporary_optional_T.test | COMPILE_FAIL | 0.090020 | 0.209118 | 0.175346 | — | — | — |
| optional_test_inplace_fail.test | COMPILE_FAIL | 0.147506 | 0.321766 | 0.292754 | — | — | — |
| optional_test_inplace_fail2.test | COMPILE_FAIL | 0.148474 | 0.326641 | 0.289569 | — | — | — |
| optional_test_fail_implicit_bool_convert.test | COMPILE_FAIL | 0.090076 | 0.209224 | 0.167249 | — | — | — |
| optional_test_fail_copying_a_moveable_type.test | COMPILE_FAIL | 0.094931 | 0.219104 | 0.180765 | — | — | — |
| optional_test_fail_optional_rvalue_ref.test | COMPILE_FAIL | 0.089923 | 0.207058 | 0.172271 | — | — | — |
| optional_test_ref_fail_init_from_Trefref.test | COMPILE_FAIL | 0.094086 | 0.208420 | 0.177613 | — | — | — |
| optional_test_ref_fail_init_from_Urefref.test | COMPILE_FAIL | 0.090145 | 0.204850 | 0.174604 | — | — | — |
| optional_test_ref_fail_assign_from_Trefref.test | COMPILE_FAIL | 0.090333 | 0.206717 | 0.173923 | — | — | — |
| optional_test_ref_fail_assign_from_Urefref.test | COMPILE_FAIL | 0.092786 | 0.203870 | 0.170791 | — | — | — |
| optional_test_fail_convert_from_null.test | COMPILE_FAIL | 0.089797 | 0.201565 | 0.167439 | — | — | — |
| optional_test_fail_explicit_convert_in_value_or.test | COMPILE_FAIL | 0.088983 | 0.206008 | 0.159700 | — | — | — |
| optional_test_fail_explicit_convert_in_value_or_call.test | COMPILE_FAIL | 0.088253 | 0.201922 | 0.168647 | — | — | — |
| optional_test_fail_io_without_io.test | COMPILE_FAIL | 0.122078 | 0.265458 | 0.245698 | — | — | — |
| optional_test_fail_none_io_without_io.test | COMPILE_FAIL | 0.097766 | 0.227282 | 0.206878 | — | — | — |
| optional_test_fail_convert_assign_of_enums.test | COMPILE_FAIL | 0.090611 | 0.201886 | 0.168664 | — | — | — |
| optional_test_static_properties.test | RUN | 0.211370 | 0.467220 | 0.437100 | 0.002130 | 0.001996 | 0.001471 |
| optional_test_maybe_uninitialized_warning.test | COMPILE | 0.094603 | 0.222346 | 0.190724 | — | — | — |
| optional_test_deleted_default_ctor.test | COMPILE | 0.099193 | 0.225609 | 0.195542 | — | — | — |
| optional_test_constructible_from_other.test | COMPILE | 0.093223 | 0.223678 | 0.181748 | — | — | — |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_pass.test | RUN | 0.111465 | 0.270911 | 0.255894 | 0.001841 | 0.001960 | 0.001656 |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_fail.test | RUN_FAIL | 0.109250 | 0.277772 | 0.254006 | 0.001818 | 0.001684 | 0.001293 |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_pass.test | RUN | 0.111751 | 0.273453 | 0.250213 | 0.001696 | 0.001784 | 0.001384 |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_fail.test | RUN_FAIL | 0.114117 | 0.289578 | 0.262220 | 0.002227 | 0.002172 | 0.001317 |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_pass.test | RUN | 0.089692 | 0.189988 | 0.193627 | 0.001584 | 0.001595 | 0.001073 |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_fail.test | COMPILE_FAIL | 0.051960 | 0.177367 | 0.181244 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.007× | 1.013×, 1.000× | 0.986× |
| clang | 1.004× | 0.992×, 1.015× | 1.040× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| optional_test.test | 10 | 0.000953s | 0.000973s | 0.000957s | byte equality observed |
| optional_test_assign.test | 10 | 0.000859s | 0.000910s | 0.000906s | byte equality observed |
| optional_test_cmp_none.test | 10 | 0.000886s | 0.000883s | 0.000898s | byte equality observed |
| optional_test_constructors.test | 10 | 0.000913s | 0.000893s | 0.000898s | byte equality observed |
| optional_test_conversions_from_U.test | 10 | 0.000895s | 0.000898s | 0.000897s | byte equality observed |
| optional_test_convert_assign.test | 10 | 0.000895s | 0.000920s | 0.000893s | byte equality observed |
| optional_test_convert_from_T.test | 10 | 0.000885s | 0.000886s | 0.000895s | byte equality observed |
| optional_test_emplace.test | 10 | 0.000905s | 0.000931s | 0.000892s | byte equality observed |
| optional_test_empty_braces.test | 10 | 0.000877s | 0.000900s | 0.000881s | byte equality observed |
| optional_test_flat_map.test | 10 | 0.000896s | 0.000902s | 0.000896s | byte equality observed |
| optional_test_hash.test | 10 | 0.000913s | 0.000902s | 0.000897s | byte equality observed |
| optional_test_inplace_factory.test | 10 | 0.000880s | 0.000913s | 0.000887s | byte equality observed |
| optional_test_io.test | 10 | 0.000905s | 0.000939s | 0.000904s | byte equality observed |
| optional_test_make_optional.test | 10 | 0.000896s | 0.000906s | 0.000909s | byte equality observed |
| optional_test_map.test | 10 | 0.000885s | 0.000893s | 0.000882s | byte equality observed |
| optional_test_member_T.test | 10 | 0.000900s | 0.000910s | 0.000895s | byte equality observed |
| optional_test_minimum_requirements.test | 10 | 0.000946s | 0.000954s | 0.000910s | byte equality observed |
| optional_test_move.test | 10 | 0.000893s | 0.000903s | 0.000915s | byte equality observed |
| optional_test_msvc_bug_workaround.test | 10 | 0.000895s | 0.000924s | 0.000887s | byte equality observed |
| optional_test_noexcept_move.test | 10 | 0.000421s | 0.000428s | 0.000871s | byte equality observed |
| optional_test_ranges_find.test | 10 | 0.000902s | 0.000906s | 0.000898s | byte equality observed |
| optional_test_ref_assign_const_int.test | 10 | 0.000891s | 0.000912s | 0.000889s | byte equality observed |
| optional_test_ref_assign_mutable_int.test | 10 | 0.000886s | 0.000879s | 0.000887s | byte equality observed |
| optional_test_ref_assign_portable_minimum.test | 10 | 0.000906s | 0.000888s | 0.000904s | byte equality observed |
| optional_test_ref_convert_assign_const_int.test | 10 | 0.000897s | 0.000888s | 0.000882s | byte equality observed |
| optional_test_ref_convert_assign_mutable_int.test | 10 | 0.000889s | 0.000908s | 0.000882s | byte equality observed |
| optional_test_ref_convert_assign_non_int.test | 10 | 0.000879s | 0.000904s | 0.000904s | byte equality observed |
| optional_test_ref_converting_ctor.test | 10 | 0.000905s | 0.000899s | 0.000897s | byte equality observed |
| optional_test_ref_move.test | 10 | 0.000898s | 0.000895s | 0.000883s | byte equality observed |
| optional_test_ref_portable_minimum.test | 10 | 0.000955s | 0.000947s | 0.000924s | byte equality observed |
| optional_test_ref_to_val.test | 10 | 0.000894s | 0.000893s | 0.000919s | byte equality observed |
| optional_test_static_properties.test | 10 | 0.000904s | 0.000889s | 0.000878s | byte equality observed |
| optional_test_swap.test | 10 | 0.000901s | 0.000889s | 0.000880s | byte equality observed |
| optional_test_tc_base.test | 10 | 0.000894s | 0.000887s | 0.000884s | byte equality observed |
| optional_test_tie.test | 10 | 0.000902s | 0.000920s | 0.000881s | byte equality observed |
| optional_test_value_access.test | 10 | 0.000927s | 0.000918s | 0.000906s | byte equality observed |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_pass.test | 10 | 0.000864s | 0.000884s | 0.000863s | byte equality observed |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_pass.test | 10 | 0.000882s | 0.000887s | 0.000888s | byte equality observed |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_pass.test | 10 | 0.000874s | 0.000877s | 0.000889s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
