# libs/optional/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| optional_test.test | RUN | 0.216200 | 1.374127 | 0.783533 | 0.001182 | 0.001637 | 0.001457 |
| optional_test_assign.test | RUN | 0.107053 | 0.282750 | 0.347522 | 0.001228 | 0.001323 | 0.001423 |
| optional_test_swap.test | RUN | 0.117213 | 0.355645 | 0.391997 | 0.001293 | 0.001308 | 0.001223 |
| optional_test_constexpr.test | COMPILE | 0.077370 | 0.190627 | 0.224442 | — | — | — |
| optional_test_wuninitialized.test | COMPILE | 0.117130 | 0.464088 | 0.362261 | — | — | — |
| optional_test_fwd_header.test | COMPILE | 0.074948 | 0.189515 | 0.218809 | — | — | — |
| optional_test_conversions_from_U.test | RUN | 0.126304 | 0.368935 | 0.429103 | 0.001137 | 0.001588 | 0.001338 |
| optional_test_constructors.test | RUN | 0.258764 | 1.375510 | 1.116607 | 0.001288 | 0.001513 | 0.001349 |
| optional_test_convert_from_T.test | RUN | 0.115390 | 0.300392 | 0.374101 | 0.001311 | 0.001521 | 0.001225 |
| optional_test_convert_assign.test | RUN | 0.110749 | 0.286789 | 0.352578 | 0.001085 | 0.001318 | 0.001443 |
| optional_test_empty_braces.test | RUN | 0.112244 | 0.289091 | 0.366796 | 0.001402 | 0.001395 | 0.001420 |
| optional_test_make_optional.test | RUN | 0.154559 | 0.449085 | 0.566377 | 0.001376 | 0.001313 | 0.001428 |
| optional_test_flat_map.test | RUN | 0.170936 | 0.531328 | 0.647064 | 0.001244 | 0.001292 | 0.001182 |
| optional_test_hash.test | RUN | 0.137301 | 0.418023 | 0.455685 | 0.001172 | 0.001226 | 0.001267 |
| optional_test_map.test | RUN | 0.175157 | 0.506740 | 0.663209 | 0.001220 | 0.001278 | 0.001570 |
| optional_test_tie.test | RUN | 0.118285 | 0.325384 | 0.372070 | 0.001269 | 0.001249 | 0.001324 |
| optional_test_ranges_find.test | RUN | 0.111402 | 0.280569 | 0.345736 | 0.001197 | 0.001314 | 0.001206 |
| optional_test_ref_assign_portable_minimum.test | RUN | 0.138474 | 0.837787 | 0.499164 | 0.001250 | 0.001273 | 0.001342 |
| optional_test_ref_assign_mutable_int.test | RUN | 0.117006 | 0.341066 | 0.376943 | 0.001335 | 0.001400 | 0.001424 |
| optional_test_ref_assign_const_int.test | RUN | 0.116505 | 0.352817 | 0.388408 | 0.001178 | 0.001230 | 0.001459 |
| optional_test_ref_converting_ctor.test | RUN | 0.125908 | 0.501584 | 0.425390 | 0.001195 | 0.001443 | 0.001299 |
| optional_test_ref_convert_assign_non_int.test | RUN | 0.116049 | 0.329696 | 0.379153 | 0.001231 | 0.001486 | 0.001551 |
| optional_test_ref_convert_assign_mutable_int.test | RUN | 0.111883 | 0.301047 | 0.354061 | 0.001280 | 0.001285 | 0.001377 |
| optional_test_ref_convert_assign_const_int.test | RUN | 0.108265 | 0.303142 | 0.351845 | 0.001487 | 0.001269 | 0.001302 |
| optional_test_ref_portable_minimum.test | RUN | 0.472001 | 1.678459 | 1.287321 | 0.001139 | 0.001326 | 0.001245 |
| optional_test_ref_move.test | RUN | 0.118140 | 0.310191 | 0.369059 | 0.001274 | 0.001351 | 0.001356 |
| optional_test_ref_to_val.test | RUN | 0.139237 | 0.638353 | 0.520510 | 0.001279 | 0.001242 | 0.001407 |
| optional_test_inplace_factory.test | RUN | 0.145785 | 0.591725 | 0.480426 | 0.001315 | 0.001182 | 0.001484 |
| optional_test_io.test | RUN | 0.139054 | 0.662431 | 0.501433 | 0.001211 | 0.001355 | 0.001186 |
| optional_test_move.test | RUN | 0.129899 | 0.437289 | 0.427783 | 0.001041 | 0.001407 | 0.001302 |
| optional_test_noexcept_move.test | RUN | 0.079048 | 0.188255 | 0.221952 | 0.000525 | 0.000575 | 0.001239 |
| optional_test_cmp_none.test | RUN | 0.113863 | 0.302969 | 0.360325 | 0.001211 | 0.001280 | 0.001366 |
| optional_test_value_access.test | RUN | 0.135771 | 0.521638 | 0.478196 | 0.001347 | 0.001524 | 0.001234 |
| optional_test_emplace.test | RUN | 0.137918 | 0.509896 | 0.481045 | 0.001331 | 0.001294 | 0.001413 |
| optional_test_minimum_requirements.test | RUN | 0.127847 | 0.403356 | 0.428116 | 0.001196 | 0.001177 | 0.001262 |
| optional_test_msvc_bug_workaround.test | RUN | 0.113359 | 0.277541 | 0.347626 | 0.001138 | 0.001118 | 0.001313 |
| optional_test_member_T.test | RUN | 0.111859 | 0.272328 | 0.341725 | 0.001238 | 0.001193 | 0.001194 |
| optional_test_tc_base.test | RUN | 0.110806 | 0.275428 | 0.344139 | 0.001283 | 0.001230 | 0.001505 |
| optional_test_sfinae_friendly_ctor.test | COMPILE | 0.083782 | 0.194871 | 0.227151 | — | — | — |
| optional_test_path_assignment.test | COMPILE | 0.078637 | 0.187488 | 0.211249 | — | — | — |
| optional_test_fail_const_swap.test | COMPILE_FAIL | 0.075158 | 0.169928 | 0.190142 | — | — | — |
| optional_test_ref_convert_assign_const_int_prevented.test | COMPILE_FAIL | 0.098917 | 0.235399 | 0.315649 | — | — | — |
| optional_test_fail1.test | COMPILE_FAIL | 0.071332 | 0.171000 | 0.204341 | — | — | — |
| optional_test_fail3a.test | COMPILE_FAIL | 0.071350 | 0.174334 | 0.205473 | — | — | — |
| optional_test_fail3b.test | COMPILE_FAIL | 0.073915 | 0.172390 | 0.202495 | — | — | — |
| optional_test_ref_fail1.test | COMPILE_FAIL | 0.072295 | 0.166266 | 0.207385 | — | — | — |
| optional_test_ref_fail3.test | COMPILE_FAIL | 0.071167 | 0.167901 | 0.203272 | — | — | — |
| optional_test_ref_fail4.test | COMPILE_FAIL | 0.071605 | 0.168710 | 0.207536 | — | — | — |
| optional_test_ref_fail_convert_from_temporary_optional_T.test | COMPILE_FAIL | 0.072183 | 0.168231 | 0.202767 | — | — | — |
| optional_test_inplace_fail.test | COMPILE_FAIL | 0.119594 | 0.270742 | 0.353712 | — | — | — |
| optional_test_inplace_fail2.test | COMPILE_FAIL | 0.117478 | 0.268237 | 0.353116 | — | — | — |
| optional_test_fail_implicit_bool_convert.test | COMPILE_FAIL | 0.071697 | 0.173121 | 0.202588 | — | — | — |
| optional_test_fail_copying_a_moveable_type.test | COMPILE_FAIL | 0.075040 | 0.173189 | 0.205086 | — | — | — |
| optional_test_fail_optional_rvalue_ref.test | COMPILE_FAIL | 0.071801 | 0.168348 | 0.197111 | — | — | — |
| optional_test_ref_fail_init_from_Trefref.test | COMPILE_FAIL | 0.072106 | 0.168749 | 0.200299 | — | — | — |
| optional_test_ref_fail_init_from_Urefref.test | COMPILE_FAIL | 0.072322 | 0.169823 | 0.198791 | — | — | — |
| optional_test_ref_fail_assign_from_Trefref.test | COMPILE_FAIL | 0.072881 | 0.171139 | 0.195749 | — | — | — |
| optional_test_ref_fail_assign_from_Urefref.test | COMPILE_FAIL | 0.073165 | 0.169977 | 0.203586 | — | — | — |
| optional_test_fail_convert_from_null.test | COMPILE_FAIL | 0.071568 | 0.169527 | 0.199187 | — | — | — |
| optional_test_fail_explicit_convert_in_value_or.test | COMPILE_FAIL | 0.071973 | 0.171852 | 0.200995 | — | — | — |
| optional_test_fail_explicit_convert_in_value_or_call.test | COMPILE_FAIL | 0.072230 | 0.172970 | 0.200911 | — | — | — |
| optional_test_fail_io_without_io.test | COMPILE_FAIL | 0.098576 | 0.227827 | 0.299506 | — | — | — |
| optional_test_fail_none_io_without_io.test | COMPILE_FAIL | 0.078182 | 0.192129 | 0.242404 | — | — | — |
| optional_test_fail_convert_assign_of_enums.test | COMPILE_FAIL | 0.073011 | 0.168877 | 0.206446 | — | — | — |
| optional_test_static_properties.test | RUN | 0.170006 | 0.392514 | 0.521734 | 0.001278 | 0.001205 | 0.001445 |
| optional_test_maybe_uninitialized_warning.test | COMPILE | 0.076450 | 0.186456 | 0.222116 | — | — | — |
| optional_test_deleted_default_ctor.test | COMPILE | 0.077121 | 0.190579 | 0.230638 | — | — | — |
| optional_test_constructible_from_other.test | COMPILE | 0.073313 | 0.179741 | 0.215926 | — | — | — |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_pass.test | RUN | 0.087607 | 0.235290 | 0.291724 | 0.000925 | 0.001268 | 0.001439 |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_fail.test | RUN_FAIL | 0.086331 | 0.237470 | 0.291427 | 0.001178 | 0.001238 | 0.001277 |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_pass.test | RUN | 0.091368 | 0.233736 | 0.286201 | 0.001161 | 0.001219 | 0.001254 |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_fail.test | RUN_FAIL | 0.092023 | 0.241263 | 0.285986 | 0.000990 | 0.001531 | 0.001429 |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_pass.test | RUN | 0.076538 | 0.161580 | 0.227564 | 0.000929 | 0.000960 | 0.000990 |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_fail.test | COMPILE_FAIL | 0.055426 | 0.138380 | 0.171955 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.002× | 0.993×, 1.010× | 1.009× |
| clang | 1.009× | 1.017×, 1.001× | 1.011× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| optional_test.test | 10 | 0.000832s | 0.000846s | 0.000844s | byte equality observed |
| optional_test_assign.test | 10 | 0.000786s | 0.000776s | 0.000792s | byte equality observed |
| optional_test_cmp_none.test | 10 | 0.000786s | 0.000768s | 0.000794s | byte equality observed |
| optional_test_constructors.test | 10 | 0.000809s | 0.000784s | 0.000836s | byte equality observed |
| optional_test_conversions_from_U.test | 10 | 0.000807s | 0.000794s | 0.000787s | byte equality observed |
| optional_test_convert_assign.test | 10 | 0.000780s | 0.000777s | 0.000803s | byte equality observed |
| optional_test_convert_from_T.test | 10 | 0.000823s | 0.000775s | 0.000780s | byte equality observed |
| optional_test_emplace.test | 10 | 0.000838s | 0.000808s | 0.000790s | byte equality observed |
| optional_test_empty_braces.test | 10 | 0.000791s | 0.000802s | 0.000805s | byte equality observed |
| optional_test_flat_map.test | 10 | 0.000808s | 0.000808s | 0.000800s | byte equality observed |
| optional_test_hash.test | 10 | 0.000812s | 0.000806s | 0.000814s | byte equality observed |
| optional_test_inplace_factory.test | 10 | 0.000809s | 0.000809s | 0.000839s | byte equality observed |
| optional_test_io.test | 10 | 0.000830s | 0.000824s | 0.000838s | byte equality observed |
| optional_test_make_optional.test | 10 | 0.000806s | 0.000799s | 0.000782s | byte equality observed |
| optional_test_map.test | 10 | 0.000814s | 0.000804s | 0.000794s | byte equality observed |
| optional_test_member_T.test | 10 | 0.000801s | 0.000802s | 0.000837s | byte equality observed |
| optional_test_minimum_requirements.test | 10 | 0.000811s | 0.000804s | 0.000846s | byte equality observed |
| optional_test_move.test | 10 | 0.000804s | 0.000805s | 0.000783s | byte equality observed |
| optional_test_msvc_bug_workaround.test | 10 | 0.000782s | 0.000784s | 0.000810s | byte equality observed |
| optional_test_noexcept_move.test | 10 | 0.000368s | 0.000378s | 0.000770s | byte equality observed |
| optional_test_ranges_find.test | 10 | 0.000780s | 0.000811s | 0.000776s | byte equality observed |
| optional_test_ref_assign_const_int.test | 10 | 0.000778s | 0.000800s | 0.000775s | byte equality observed |
| optional_test_ref_assign_mutable_int.test | 10 | 0.000802s | 0.000788s | 0.000772s | byte equality observed |
| optional_test_ref_assign_portable_minimum.test | 10 | 0.000816s | 0.000806s | 0.000789s | byte equality observed |
| optional_test_ref_convert_assign_const_int.test | 10 | 0.000794s | 0.000795s | 0.000776s | byte equality observed |
| optional_test_ref_convert_assign_mutable_int.test | 10 | 0.000778s | 0.000814s | 0.000797s | byte equality observed |
| optional_test_ref_convert_assign_non_int.test | 10 | 0.000811s | 0.000788s | 0.000822s | byte equality observed |
| optional_test_ref_converting_ctor.test | 10 | 0.000811s | 0.000797s | 0.000810s | byte equality observed |
| optional_test_ref_move.test | 10 | 0.000810s | 0.000780s | 0.000830s | byte equality observed |
| optional_test_ref_portable_minimum.test | 10 | 0.000838s | 0.000795s | 0.000834s | byte equality observed |
| optional_test_ref_to_val.test | 10 | 0.000817s | 0.000812s | 0.000797s | byte equality observed |
| optional_test_static_properties.test | 10 | 0.000815s | 0.000828s | 0.000824s | byte equality observed |
| optional_test_swap.test | 10 | 0.000810s | 0.000795s | 0.000818s | byte equality observed |
| optional_test_tc_base.test | 10 | 0.000816s | 0.000807s | 0.000801s | byte equality observed |
| optional_test_tie.test | 10 | 0.000788s | 0.000813s | 0.000763s | byte equality observed |
| optional_test_value_access.test | 10 | 0.000792s | 0.000834s | 0.000822s | byte equality observed |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_pass.test | 10 | 0.000776s | 0.000741s | 0.000765s | byte equality observed |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_pass.test | 10 | 0.000788s | 0.000784s | 0.000787s | byte equality observed |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_pass.test | 10 | 0.000781s | 0.000770s | 0.000835s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
