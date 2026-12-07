# libs/optional/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| optional_test.test | RUN | 0.214605 | 1.342348 | 0.762912 | 0.001244 | 0.001384 | 0.001528 |
| optional_test_assign.test | RUN | 0.107184 | 0.275427 | 0.341204 | 0.001086 | 0.001534 | 0.001375 |
| optional_test_swap.test | RUN | 0.113831 | 0.343744 | 0.376952 | 0.001085 | 0.001248 | 0.001158 |
| optional_test_constexpr.test | COMPILE | 0.076249 | 0.185571 | 0.221915 | — | — | — |
| optional_test_wuninitialized.test | COMPILE | 0.115313 | 0.459897 | 0.357013 | — | — | — |
| optional_test_fwd_header.test | COMPILE | 0.076401 | 0.178938 | 0.207211 | — | — | — |
| optional_test_conversions_from_U.test | RUN | 0.125860 | 0.354662 | 0.419344 | 0.000896 | 0.001462 | 0.001223 |
| optional_test_constructors.test | RUN | 0.259402 | 1.330504 | 1.092626 | 0.001227 | 0.001232 | 0.001530 |
| optional_test_convert_from_T.test | RUN | 0.113941 | 0.293856 | 0.360100 | 0.001384 | 0.001408 | 0.001326 |
| optional_test_convert_assign.test | RUN | 0.112320 | 0.277824 | 0.354393 | 0.001242 | 0.001217 | 0.001388 |
| optional_test_empty_braces.test | RUN | 0.111509 | 0.280355 | 0.337552 | 0.001221 | 0.001427 | 0.001382 |
| optional_test_make_optional.test | RUN | 0.159976 | 0.432243 | 0.558326 | 0.001283 | 0.001348 | 0.001383 |
| optional_test_flat_map.test | RUN | 0.165892 | 0.505406 | 0.624337 | 0.001121 | 0.001089 | 0.001285 |
| optional_test_hash.test | RUN | 0.135661 | 0.404167 | 0.464304 | 0.001330 | 0.001316 | 0.001071 |
| optional_test_map.test | RUN | 0.173589 | 0.492447 | 0.648997 | 0.001368 | 0.001326 | 0.001325 |
| optional_test_tie.test | RUN | 0.122428 | 0.305405 | 0.367685 | 0.001262 | 0.001212 | 0.001210 |
| optional_test_ranges_find.test | RUN | 0.104345 | 0.263599 | 0.337306 | 0.001077 | 0.001460 | 0.001310 |
| optional_test_ref_assign_portable_minimum.test | RUN | 0.137103 | 0.811795 | 0.496637 | 0.001151 | 0.001364 | 0.001274 |
| optional_test_ref_assign_mutable_int.test | RUN | 0.115734 | 0.338771 | 0.364861 | 0.001231 | 0.001485 | 0.001333 |
| optional_test_ref_assign_const_int.test | RUN | 0.118329 | 0.351717 | 0.378359 | 0.001225 | 0.001445 | 0.001578 |
| optional_test_ref_converting_ctor.test | RUN | 0.125399 | 0.485901 | 0.413635 | 0.001292 | 0.001628 | 0.001195 |
| optional_test_ref_convert_assign_non_int.test | RUN | 0.110917 | 0.329228 | 0.368806 | 0.001141 | 0.001356 | 0.001351 |
| optional_test_ref_convert_assign_mutable_int.test | RUN | 0.110987 | 0.299566 | 0.349629 | 0.001313 | 0.001278 | 0.001368 |
| optional_test_ref_convert_assign_const_int.test | RUN | 0.112786 | 0.297570 | 0.347678 | 0.001293 | 0.001412 | 0.001296 |
| optional_test_ref_portable_minimum.test | RUN | 0.472327 | 1.620599 | 1.259036 | 0.001362 | 0.001364 | 0.001244 |
| optional_test_ref_move.test | RUN | 0.113839 | 0.312916 | 0.368989 | 0.001113 | 0.001496 | 0.001520 |
| optional_test_ref_to_val.test | RUN | 0.139136 | 0.637763 | 0.508949 | 0.001231 | 0.001121 | 0.001323 |
| optional_test_inplace_factory.test | RUN | 0.144440 | 0.585141 | 0.458737 | 0.001556 | 0.001205 | 0.001318 |
| optional_test_io.test | RUN | 0.137180 | 0.643876 | 0.479749 | 0.001190 | 0.001199 | 0.001169 |
| optional_test_move.test | RUN | 0.134322 | 0.428553 | 0.412793 | 0.001263 | 0.001152 | 0.001263 |
| optional_test_noexcept_move.test | RUN | 0.077611 | 0.182235 | 0.218102 | 0.000555 | 0.000552 | 0.001223 |
| optional_test_cmp_none.test | RUN | 0.112907 | 0.291988 | 0.350591 | 0.001103 | 0.001273 | 0.001300 |
| optional_test_value_access.test | RUN | 0.134247 | 0.515531 | 0.469867 | 0.001241 | 0.001355 | 0.001333 |
| optional_test_emplace.test | RUN | 0.135087 | 0.496112 | 0.470570 | 0.001284 | 0.001388 | 0.001239 |
| optional_test_minimum_requirements.test | RUN | 0.119720 | 0.397213 | 0.414955 | 0.001182 | 0.001267 | 0.001372 |
| optional_test_msvc_bug_workaround.test | RUN | 0.100329 | 0.273658 | 0.342109 | 0.001420 | 0.001349 | 0.001353 |
| optional_test_member_T.test | RUN | 0.107940 | 0.271638 | 0.336239 | 0.001220 | 0.001370 | 0.001239 |
| optional_test_tc_base.test | RUN | 0.108314 | 0.274884 | 0.336825 | 0.001159 | 0.001256 | 0.001522 |
| optional_test_sfinae_friendly_ctor.test | COMPILE | 0.079506 | 0.189213 | 0.225779 | — | — | — |
| optional_test_path_assignment.test | COMPILE | 0.076674 | 0.185375 | 0.213471 | — | — | — |
| optional_test_fail_const_swap.test | COMPILE_FAIL | 0.072344 | 0.168596 | 0.188512 | — | — | — |
| optional_test_ref_convert_assign_const_int_prevented.test | COMPILE_FAIL | 0.099644 | 0.238265 | 0.310179 | — | — | — |
| optional_test_fail1.test | COMPILE_FAIL | 0.069732 | 0.168113 | 0.201745 | — | — | — |
| optional_test_fail3a.test | COMPILE_FAIL | 0.071555 | 0.171041 | 0.200684 | — | — | — |
| optional_test_fail3b.test | COMPILE_FAIL | 0.073236 | 0.167755 | 0.204942 | — | — | — |
| optional_test_ref_fail1.test | COMPILE_FAIL | 0.072191 | 0.168180 | 0.203454 | — | — | — |
| optional_test_ref_fail3.test | COMPILE_FAIL | 0.070464 | 0.165497 | 0.197418 | — | — | — |
| optional_test_ref_fail4.test | COMPILE_FAIL | 0.072496 | 0.165561 | 0.199204 | — | — | — |
| optional_test_ref_fail_convert_from_temporary_optional_T.test | COMPILE_FAIL | 0.071213 | 0.165496 | 0.196269 | — | — | — |
| optional_test_inplace_fail.test | COMPILE_FAIL | 0.118719 | 0.265370 | 0.345486 | — | — | — |
| optional_test_inplace_fail2.test | COMPILE_FAIL | 0.117467 | 0.266522 | 0.346378 | — | — | — |
| optional_test_fail_implicit_bool_convert.test | COMPILE_FAIL | 0.069650 | 0.168568 | 0.201514 | — | — | — |
| optional_test_fail_copying_a_moveable_type.test | COMPILE_FAIL | 0.071560 | 0.171588 | 0.203551 | — | — | — |
| optional_test_fail_optional_rvalue_ref.test | COMPILE_FAIL | 0.067698 | 0.167107 | 0.195168 | — | — | — |
| optional_test_ref_fail_init_from_Trefref.test | COMPILE_FAIL | 0.071415 | 0.166353 | 0.197235 | — | — | — |
| optional_test_ref_fail_init_from_Urefref.test | COMPILE_FAIL | 0.071193 | 0.166499 | 0.196895 | — | — | — |
| optional_test_ref_fail_assign_from_Trefref.test | COMPILE_FAIL | 0.073149 | 0.166056 | 0.193974 | — | — | — |
| optional_test_ref_fail_assign_from_Urefref.test | COMPILE_FAIL | 0.070738 | 0.167208 | 0.200838 | — | — | — |
| optional_test_fail_convert_from_null.test | COMPILE_FAIL | 0.070483 | 0.167929 | 0.192798 | — | — | — |
| optional_test_fail_explicit_convert_in_value_or.test | COMPILE_FAIL | 0.069634 | 0.167033 | 0.198577 | — | — | — |
| optional_test_fail_explicit_convert_in_value_or_call.test | COMPILE_FAIL | 0.071393 | 0.167247 | 0.196409 | — | — | — |
| optional_test_fail_io_without_io.test | COMPILE_FAIL | 0.095814 | 0.223029 | 0.290652 | — | — | — |
| optional_test_fail_none_io_without_io.test | COMPILE_FAIL | 0.076044 | 0.188084 | 0.239913 | — | — | — |
| optional_test_fail_convert_assign_of_enums.test | COMPILE_FAIL | 0.072954 | 0.169878 | 0.204502 | — | — | — |
| optional_test_static_properties.test | RUN | 0.167852 | 0.390925 | 0.512629 | 0.001466 | 0.001242 | 0.001495 |
| optional_test_maybe_uninitialized_warning.test | COMPILE | 0.075887 | 0.184244 | 0.218484 | — | — | — |
| optional_test_deleted_default_ctor.test | COMPILE | 0.075665 | 0.187118 | 0.224247 | — | — | — |
| optional_test_constructible_from_other.test | COMPILE | 0.072969 | 0.178819 | 0.210071 | — | — | — |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_pass.test | RUN | 0.087626 | 0.232808 | 0.281605 | 0.001367 | 0.001503 | 0.001513 |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_fail.test | RUN_FAIL | 0.090111 | 0.233154 | 0.284839 | 0.001298 | 0.001194 | 0.001248 |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_pass.test | RUN | 0.087329 | 0.229765 | 0.284643 | 0.001067 | 0.001085 | 0.001262 |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_fail.test | RUN_FAIL | 0.090783 | 0.237570 | 0.283003 | 0.001375 | 0.000955 | 0.001338 |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_pass.test | RUN | 0.076141 | 0.163053 | 0.200370 | 0.000936 | 0.000923 | 0.001006 |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_fail.test | COMPILE_FAIL | 0.054011 | 0.153859 | 0.183366 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.003× | 1.002×, 1.004× | 0.995× |
| clang | 1.014× | 1.019×, 1.008× | 0.993× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| optional_test.test | 10 | 0.000846s | 0.000873s | 0.000857s | byte equality observed |
| optional_test_assign.test | 10 | 0.000838s | 0.000799s | 0.000807s | byte equality observed |
| optional_test_cmp_none.test | 10 | 0.000822s | 0.000803s | 0.000823s | byte equality observed |
| optional_test_constructors.test | 10 | 0.000852s | 0.000801s | 0.000829s | byte equality observed |
| optional_test_conversions_from_U.test | 10 | 0.000811s | 0.000812s | 0.000840s | byte equality observed |
| optional_test_convert_assign.test | 10 | 0.000814s | 0.000813s | 0.000810s | byte equality observed |
| optional_test_convert_from_T.test | 10 | 0.000825s | 0.000825s | 0.000834s | byte equality observed |
| optional_test_emplace.test | 10 | 0.000852s | 0.000849s | 0.000846s | byte equality observed |
| optional_test_empty_braces.test | 10 | 0.000841s | 0.000827s | 0.000818s | byte equality observed |
| optional_test_flat_map.test | 10 | 0.000827s | 0.000789s | 0.000804s | byte equality observed |
| optional_test_hash.test | 10 | 0.000835s | 0.000829s | 0.000802s | byte equality observed |
| optional_test_inplace_factory.test | 10 | 0.000824s | 0.000808s | 0.000814s | byte equality observed |
| optional_test_io.test | 10 | 0.000818s | 0.000825s | 0.000821s | byte equality observed |
| optional_test_make_optional.test | 10 | 0.000823s | 0.000831s | 0.000836s | byte equality observed |
| optional_test_map.test | 10 | 0.000808s | 0.000802s | 0.000824s | byte equality observed |
| optional_test_member_T.test | 10 | 0.000798s | 0.000824s | 0.000826s | byte equality observed |
| optional_test_minimum_requirements.test | 10 | 0.000853s | 0.000815s | 0.000871s | byte equality observed |
| optional_test_move.test | 10 | 0.000795s | 0.000791s | 0.000826s | byte equality observed |
| optional_test_msvc_bug_workaround.test | 10 | 0.000809s | 0.000819s | 0.000827s | byte equality observed |
| optional_test_noexcept_move.test | 10 | 0.000377s | 0.000370s | 0.000797s | byte equality observed |
| optional_test_ranges_find.test | 10 | 0.000815s | 0.000832s | 0.000809s | byte equality observed |
| optional_test_ref_assign_const_int.test | 10 | 0.000800s | 0.000797s | 0.000804s | byte equality observed |
| optional_test_ref_assign_mutable_int.test | 10 | 0.000798s | 0.000825s | 0.000810s | byte equality observed |
| optional_test_ref_assign_portable_minimum.test | 10 | 0.000814s | 0.000839s | 0.000798s | byte equality observed |
| optional_test_ref_convert_assign_const_int.test | 10 | 0.000824s | 0.000817s | 0.000817s | byte equality observed |
| optional_test_ref_convert_assign_mutable_int.test | 10 | 0.000808s | 0.000796s | 0.000852s | byte equality observed |
| optional_test_ref_convert_assign_non_int.test | 10 | 0.000819s | 0.000827s | 0.000813s | byte equality observed |
| optional_test_ref_converting_ctor.test | 10 | 0.000820s | 0.000871s | 0.000814s | byte equality observed |
| optional_test_ref_move.test | 10 | 0.000820s | 0.000845s | 0.000843s | byte equality observed |
| optional_test_ref_portable_minimum.test | 10 | 0.000849s | 0.000842s | 0.000860s | byte equality observed |
| optional_test_ref_to_val.test | 10 | 0.000820s | 0.000798s | 0.000806s | byte equality observed |
| optional_test_static_properties.test | 10 | 0.000821s | 0.000815s | 0.000833s | byte equality observed |
| optional_test_swap.test | 10 | 0.000839s | 0.000823s | 0.000850s | byte equality observed |
| optional_test_tc_base.test | 10 | 0.000809s | 0.000819s | 0.000820s | byte equality observed |
| optional_test_tie.test | 10 | 0.000817s | 0.000813s | 0.000817s | byte equality observed |
| optional_test_value_access.test | 10 | 0.000851s | 0.000843s | 0.000847s | byte equality observed |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_pass.test | 10 | 0.000785s | 0.000814s | 0.000786s | byte equality observed |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_pass.test | 10 | 0.000786s | 0.000819s | 0.000816s | byte equality observed |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_pass.test | 10 | 0.000800s | 0.000812s | 0.000833s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
