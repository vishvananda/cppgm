# libs/optional/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| optional_test.test | RUN | 0.204755 | 1.329536 | 0.729704 | 0.001156 | 0.001360 | 0.001183 |
| optional_test_assign.test | RUN | 0.102795 | 0.273039 | 0.338987 | 0.001179 | 0.001395 | 0.001210 |
| optional_test_swap.test | RUN | 0.112491 | 0.340335 | 0.371596 | 0.001120 | 0.001251 | 0.001063 |
| optional_test_constexpr.test | COMPILE | 0.074092 | 0.182109 | 0.214793 | — | — | — |
| optional_test_wuninitialized.test | COMPILE | 0.110151 | 0.448060 | 0.345796 | — | — | — |
| optional_test_fwd_header.test | COMPILE | 0.072857 | 0.179131 | 0.210253 | — | — | — |
| optional_test_conversions_from_U.test | RUN | 0.113290 | 0.350088 | 0.419908 | 0.001302 | 0.001403 | 0.001107 |
| optional_test_constructors.test | RUN | 0.250085 | 1.307526 | 1.071555 | 0.001126 | 0.001188 | 0.001161 |
| optional_test_convert_from_T.test | RUN | 0.104090 | 0.289048 | 0.353940 | 0.001214 | 0.001501 | 0.001137 |
| optional_test_convert_assign.test | RUN | 0.104651 | 0.278623 | 0.342767 | 0.000873 | 0.001194 | 0.001124 |
| optional_test_empty_braces.test | RUN | 0.105077 | 0.275319 | 0.335886 | 0.001224 | 0.001232 | 0.001185 |
| optional_test_make_optional.test | RUN | 0.149697 | 0.420471 | 0.535008 | 0.001218 | 0.001200 | 0.001135 |
| optional_test_flat_map.test | RUN | 0.156382 | 0.493790 | 0.612063 | 0.001139 | 0.001189 | 0.001193 |
| optional_test_hash.test | RUN | 0.128408 | 0.401536 | 0.451761 | 0.001124 | 0.001091 | 0.001185 |
| optional_test_map.test | RUN | 0.164948 | 0.477536 | 0.636963 | 0.001227 | 0.001257 | 0.001128 |
| optional_test_tie.test | RUN | 0.107640 | 0.310436 | 0.360269 | 0.001335 | 0.001221 | 0.001218 |
| optional_test_ranges_find.test | RUN | 0.099633 | 0.264589 | 0.316443 | 0.001103 | 0.001191 | 0.001159 |
| optional_test_ref_assign_portable_minimum.test | RUN | 0.137503 | 0.801646 | 0.485185 | 0.001096 | 0.001158 | 0.001132 |
| optional_test_ref_assign_mutable_int.test | RUN | 0.110021 | 0.335752 | 0.358831 | 0.001127 | 0.001348 | 0.001093 |
| optional_test_ref_assign_const_int.test | RUN | 0.104648 | 0.346906 | 0.368140 | 0.001215 | 0.001446 | 0.001099 |
| optional_test_ref_converting_ctor.test | RUN | 0.122991 | 0.484668 | 0.396231 | 0.001043 | 0.001361 | 0.001110 |
| optional_test_ref_convert_assign_non_int.test | RUN | 0.111195 | 0.322217 | 0.354273 | 0.001164 | 0.001276 | 0.001208 |
| optional_test_ref_convert_assign_mutable_int.test | RUN | 0.108467 | 0.290261 | 0.330378 | 0.001235 | 0.001242 | 0.001217 |
| optional_test_ref_convert_assign_const_int.test | RUN | 0.097105 | 0.289666 | 0.341933 | 0.001322 | 0.001164 | 0.001133 |
| optional_test_ref_portable_minimum.test | RUN | 0.468515 | 1.602529 | 1.238991 | 0.001210 | 0.001285 | 0.001218 |
| optional_test_ref_move.test | RUN | 0.114157 | 0.309327 | 0.362929 | 0.001205 | 0.001209 | 0.001166 |
| optional_test_ref_to_val.test | RUN | 0.133366 | 0.630703 | 0.501409 | 0.001170 | 0.001177 | 0.001207 |
| optional_test_inplace_factory.test | RUN | 0.136706 | 0.577787 | 0.456508 | 0.001161 | 0.001186 | 0.001128 |
| optional_test_io.test | RUN | 0.135475 | 0.636118 | 0.475423 | 0.001111 | 0.001258 | 0.001043 |
| optional_test_move.test | RUN | 0.124241 | 0.418965 | 0.404632 | 0.001183 | 0.001050 | 0.001006 |
| optional_test_noexcept_move.test | RUN | 0.068487 | 0.175367 | 0.217842 | 0.000470 | 0.000515 | 0.001021 |
| optional_test_cmp_none.test | RUN | 0.107056 | 0.295173 | 0.340747 | 0.001146 | 0.001374 | 0.001205 |
| optional_test_value_access.test | RUN | 0.126690 | 0.509701 | 0.457612 | 0.001177 | 0.001514 | 0.001229 |
| optional_test_emplace.test | RUN | 0.126590 | 0.496956 | 0.465143 | 0.001313 | 0.001218 | 0.001230 |
| optional_test_minimum_requirements.test | RUN | 0.114013 | 0.392957 | 0.413570 | 0.001285 | 0.001202 | 0.001040 |
| optional_test_msvc_bug_workaround.test | RUN | 0.105171 | 0.265035 | 0.334619 | 0.001131 | 0.000889 | 0.001152 |
| optional_test_member_T.test | RUN | 0.096231 | 0.265233 | 0.324025 | 0.000943 | 0.001207 | 0.001140 |
| optional_test_tc_base.test | RUN | 0.102221 | 0.267130 | 0.333761 | 0.001058 | 0.001226 | 0.001112 |
| optional_test_sfinae_friendly_ctor.test | COMPILE | 0.076714 | 0.186258 | 0.220818 | — | — | — |
| optional_test_path_assignment.test | COMPILE | 0.072451 | 0.180141 | 0.201082 | — | — | — |
| optional_test_fail_const_swap.test | COMPILE_FAIL | 0.068124 | 0.166053 | 0.187587 | — | — | — |
| optional_test_ref_convert_assign_const_int_prevented.test | COMPILE_FAIL | 0.089801 | 0.231359 | 0.303728 | — | — | — |
| optional_test_fail1.test | COMPILE_FAIL | 0.066074 | 0.168523 | 0.191708 | — | — | — |
| optional_test_fail3a.test | COMPILE_FAIL | 0.067577 | 0.165545 | 0.192858 | — | — | — |
| optional_test_fail3b.test | COMPILE_FAIL | 0.069154 | 0.170006 | 0.201108 | — | — | — |
| optional_test_ref_fail1.test | COMPILE_FAIL | 0.063466 | 0.161930 | 0.193519 | — | — | — |
| optional_test_ref_fail3.test | COMPILE_FAIL | 0.066878 | 0.168615 | 0.189843 | — | — | — |
| optional_test_ref_fail4.test | COMPILE_FAIL | 0.065341 | 0.162105 | 0.190862 | — | — | — |
| optional_test_ref_fail_convert_from_temporary_optional_T.test | COMPILE_FAIL | 0.068859 | 0.168156 | 0.192604 | — | — | — |
| optional_test_inplace_fail.test | COMPILE_FAIL | 0.111070 | 0.260995 | 0.329074 | — | — | — |
| optional_test_inplace_fail2.test | COMPILE_FAIL | 0.107510 | 0.258269 | 0.334005 | — | — | — |
| optional_test_fail_implicit_bool_convert.test | COMPILE_FAIL | 0.067135 | 0.168585 | 0.189428 | — | — | — |
| optional_test_fail_copying_a_moveable_type.test | COMPILE_FAIL | 0.069753 | 0.170040 | 0.197468 | — | — | — |
| optional_test_fail_optional_rvalue_ref.test | COMPILE_FAIL | 0.061970 | 0.161639 | 0.191237 | — | — | — |
| optional_test_ref_fail_init_from_Trefref.test | COMPILE_FAIL | 0.068146 | 0.163823 | 0.193877 | — | — | — |
| optional_test_ref_fail_init_from_Urefref.test | COMPILE_FAIL | 0.067336 | 0.163987 | 0.190081 | — | — | — |
| optional_test_ref_fail_assign_from_Trefref.test | COMPILE_FAIL | 0.067008 | 0.166197 | 0.194778 | — | — | — |
| optional_test_ref_fail_assign_from_Urefref.test | COMPILE_FAIL | 0.065475 | 0.162783 | 0.194604 | — | — | — |
| optional_test_fail_convert_from_null.test | COMPILE_FAIL | 0.064421 | 0.163083 | 0.192615 | — | — | — |
| optional_test_fail_explicit_convert_in_value_or.test | COMPILE_FAIL | 0.062578 | 0.165681 | 0.191269 | — | — | — |
| optional_test_fail_explicit_convert_in_value_or_call.test | COMPILE_FAIL | 0.065518 | 0.164924 | 0.190603 | — | — | — |
| optional_test_fail_io_without_io.test | COMPILE_FAIL | 0.091936 | 0.220513 | 0.288488 | — | — | — |
| optional_test_fail_none_io_without_io.test | COMPILE_FAIL | 0.073920 | 0.183518 | 0.235804 | — | — | — |
| optional_test_fail_convert_assign_of_enums.test | COMPILE_FAIL | 0.068174 | 0.169509 | 0.199403 | — | — | — |
| optional_test_static_properties.test | RUN | 0.160192 | 0.380248 | 0.504483 | 0.001130 | 0.001150 | 0.001155 |
| optional_test_maybe_uninitialized_warning.test | COMPILE | 0.072195 | 0.182172 | 0.212262 | — | — | — |
| optional_test_deleted_default_ctor.test | COMPILE | 0.074554 | 0.184135 | 0.220790 | — | — | — |
| optional_test_constructible_from_other.test | COMPILE | 0.070194 | 0.173052 | 0.201466 | — | — | — |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_pass.test | RUN | 0.086382 | 0.223612 | 0.281659 | 0.001288 | 0.001263 | 0.001184 |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_fail.test | RUN_FAIL | 0.084812 | 0.229836 | 0.277088 | 0.000963 | 0.001140 | 0.001104 |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_pass.test | RUN | 0.085991 | 0.225614 | 0.277061 | 0.001057 | 0.001144 | 0.001002 |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_fail.test | RUN_FAIL | 0.088904 | 0.233470 | 0.276262 | 0.001155 | 0.000866 | 0.000852 |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_pass.test | RUN | 0.066734 | 0.153006 | 0.222012 | 0.000817 | 0.000883 | 0.000798 |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_fail.test | COMPILE_FAIL | 0.036473 | 0.139692 | 0.214704 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.992× | 0.992×, 0.993× | 0.995× |
| clang | 1.018× | 1.021×, 1.015× | 0.997× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| optional_test.test | 10 | 0.000880s | 0.000915s | 0.000881s | byte equality observed |
| optional_test_assign.test | 10 | 0.000814s | 0.000844s | 0.000850s | byte equality observed |
| optional_test_cmp_none.test | 10 | 0.000814s | 0.000805s | 0.000826s | byte equality observed |
| optional_test_constructors.test | 10 | 0.000830s | 0.000803s | 0.000846s | byte equality observed |
| optional_test_conversions_from_U.test | 10 | 0.000806s | 0.000811s | 0.000834s | byte equality observed |
| optional_test_convert_assign.test | 10 | 0.000812s | 0.000818s | 0.000851s | byte equality observed |
| optional_test_convert_from_T.test | 10 | 0.000850s | 0.000812s | 0.000827s | byte equality observed |
| optional_test_emplace.test | 10 | 0.000872s | 0.000840s | 0.000864s | byte equality observed |
| optional_test_empty_braces.test | 10 | 0.000851s | 0.000816s | 0.000844s | byte equality observed |
| optional_test_flat_map.test | 10 | 0.000854s | 0.000822s | 0.000842s | byte equality observed |
| optional_test_hash.test | 10 | 0.000838s | 0.000849s | 0.000849s | byte equality observed |
| optional_test_inplace_factory.test | 10 | 0.000847s | 0.000847s | 0.000841s | byte equality observed |
| optional_test_io.test | 10 | 0.000848s | 0.000850s | 0.000862s | byte equality observed |
| optional_test_make_optional.test | 10 | 0.000813s | 0.000786s | 0.000818s | byte equality observed |
| optional_test_map.test | 10 | 0.000816s | 0.000806s | 0.000821s | byte equality observed |
| optional_test_member_T.test | 10 | 0.000815s | 0.000805s | 0.000820s | byte equality observed |
| optional_test_minimum_requirements.test | 10 | 0.000845s | 0.000828s | 0.000858s | byte equality observed |
| optional_test_move.test | 10 | 0.000854s | 0.000833s | 0.000845s | byte equality observed |
| optional_test_msvc_bug_workaround.test | 10 | 0.000813s | 0.000812s | 0.000848s | byte equality observed |
| optional_test_noexcept_move.test | 10 | 0.000377s | 0.000371s | 0.000831s | byte equality observed |
| optional_test_ranges_find.test | 10 | 0.000842s | 0.000823s | 0.000830s | byte equality observed |
| optional_test_ref_assign_const_int.test | 10 | 0.000839s | 0.000837s | 0.000848s | byte equality observed |
| optional_test_ref_assign_mutable_int.test | 10 | 0.000823s | 0.000856s | 0.000814s | byte equality observed |
| optional_test_ref_assign_portable_minimum.test | 10 | 0.000822s | 0.000822s | 0.000843s | byte equality observed |
| optional_test_ref_convert_assign_const_int.test | 10 | 0.000808s | 0.000834s | 0.000852s | byte equality observed |
| optional_test_ref_convert_assign_mutable_int.test | 10 | 0.000818s | 0.000800s | 0.000834s | byte equality observed |
| optional_test_ref_convert_assign_non_int.test | 10 | 0.000822s | 0.000834s | 0.000837s | byte equality observed |
| optional_test_ref_converting_ctor.test | 10 | 0.000830s | 0.000838s | 0.000819s | byte equality observed |
| optional_test_ref_move.test | 10 | 0.000826s | 0.000829s | 0.000814s | byte equality observed |
| optional_test_ref_portable_minimum.test | 10 | 0.000859s | 0.000824s | 0.000842s | byte equality observed |
| optional_test_ref_to_val.test | 10 | 0.000838s | 0.000824s | 0.000816s | byte equality observed |
| optional_test_static_properties.test | 10 | 0.000840s | 0.000838s | 0.000837s | byte equality observed |
| optional_test_swap.test | 10 | 0.000850s | 0.000826s | 0.000828s | byte equality observed |
| optional_test_tc_base.test | 10 | 0.000834s | 0.000820s | 0.000838s | byte equality observed |
| optional_test_tie.test | 10 | 0.000830s | 0.000824s | 0.000822s | byte equality observed |
| optional_test_value_access.test | 10 | 0.000878s | 0.000850s | 0.000852s | byte equality observed |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_pass.test | 10 | 0.000817s | 0.000819s | 0.000821s | byte equality observed |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_pass.test | 10 | 0.000820s | 0.000801s | 0.000837s | byte equality observed |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_pass.test | 10 | 0.000803s | 0.000809s | 0.000853s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
