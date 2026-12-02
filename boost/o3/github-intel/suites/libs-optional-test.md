# libs/optional/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| optional_test.test | RUN | 0.210169 | 1.319578 | 0.739510 | 0.001199 | 0.001274 | 0.001158 |
| optional_test_assign.test | RUN | 0.107071 | 0.272532 | 0.323968 | 0.001348 | 0.001401 | 0.001264 |
| optional_test_swap.test | RUN | 0.112882 | 0.333148 | 0.368451 | 0.001229 | 0.001180 | 0.001115 |
| optional_test_constexpr.test | COMPILE | 0.076047 | 0.180892 | 0.210667 | — | — | — |
| optional_test_wuninitialized.test | COMPILE | 0.110450 | 0.451728 | 0.339780 | — | — | — |
| optional_test_fwd_header.test | COMPILE | 0.068941 | 0.175186 | 0.204238 | — | — | — |
| optional_test_conversions_from_U.test | RUN | 0.121296 | 0.350198 | 0.392110 | 0.001264 | 0.001445 | 0.001077 |
| optional_test_constructors.test | RUN | 0.251094 | 1.304732 | 1.055748 | 0.001163 | 0.001184 | 0.001186 |
| optional_test_convert_from_T.test | RUN | 0.106017 | 0.287667 | 0.355217 | 0.001365 | 0.001256 | 0.001055 |
| optional_test_convert_assign.test | RUN | 0.107350 | 0.272458 | 0.328208 | 0.001061 | 0.001193 | 0.001095 |
| optional_test_empty_braces.test | RUN | 0.108010 | 0.271602 | 0.330458 | 0.001322 | 0.001228 | 0.001140 |
| optional_test_make_optional.test | RUN | 0.146618 | 0.430886 | 0.538483 | 0.001421 | 0.001252 | 0.001044 |
| optional_test_flat_map.test | RUN | 0.164351 | 0.499944 | 0.602552 | 0.001296 | 0.001106 | 0.000987 |
| optional_test_hash.test | RUN | 0.134160 | 0.400868 | 0.447757 | 0.001280 | 0.001317 | 0.001081 |
| optional_test_map.test | RUN | 0.168955 | 0.481813 | 0.621086 | 0.001383 | 0.001147 | 0.001136 |
| optional_test_tie.test | RUN | 0.118420 | 0.304712 | 0.362169 | 0.001207 | 0.001159 | 0.001006 |
| optional_test_ranges_find.test | RUN | 0.103305 | 0.261217 | 0.315863 | 0.001098 | 0.001289 | 0.001071 |
| optional_test_ref_assign_portable_minimum.test | RUN | 0.134468 | 0.796738 | 0.470222 | 0.001117 | 0.001258 | 0.001099 |
| optional_test_ref_assign_mutable_int.test | RUN | 0.109804 | 0.330364 | 0.358724 | 0.001432 | 0.001282 | 0.001098 |
| optional_test_ref_assign_const_int.test | RUN | 0.113655 | 0.343347 | 0.359858 | 0.001444 | 0.001270 | 0.001008 |
| optional_test_ref_converting_ctor.test | RUN | 0.123050 | 0.479405 | 0.396376 | 0.001192 | 0.001321 | 0.000989 |
| optional_test_ref_convert_assign_non_int.test | RUN | 0.110222 | 0.320036 | 0.358822 | 0.001206 | 0.001111 | 0.001094 |
| optional_test_ref_convert_assign_mutable_int.test | RUN | 0.104875 | 0.289772 | 0.337196 | 0.001436 | 0.001171 | 0.001163 |
| optional_test_ref_convert_assign_const_int.test | RUN | 0.107428 | 0.287080 | 0.333122 | 0.001241 | 0.001149 | 0.001031 |
| optional_test_ref_portable_minimum.test | RUN | 0.452006 | 1.579448 | 1.225665 | 0.001204 | 0.001293 | 0.001051 |
| optional_test_ref_move.test | RUN | 0.115292 | 0.299522 | 0.354106 | 0.001264 | 0.001331 | 0.001095 |
| optional_test_ref_to_val.test | RUN | 0.139953 | 0.623464 | 0.501124 | 0.001028 | 0.001206 | 0.001062 |
| optional_test_inplace_factory.test | RUN | 0.142429 | 0.567270 | 0.444710 | 0.001308 | 0.001209 | 0.001137 |
| optional_test_io.test | RUN | 0.138864 | 0.639444 | 0.467101 | 0.001216 | 0.001404 | 0.001248 |
| optional_test_move.test | RUN | 0.125434 | 0.423622 | 0.397228 | 0.001192 | 0.001194 | 0.001110 |
| optional_test_noexcept_move.test | RUN | 0.070544 | 0.181525 | 0.209760 | 0.000482 | 0.000500 | 0.001112 |
| optional_test_cmp_none.test | RUN | 0.110773 | 0.292295 | 0.339307 | 0.001221 | 0.001188 | 0.001106 |
| optional_test_value_access.test | RUN | 0.133010 | 0.503919 | 0.453327 | 0.001339 | 0.001357 | 0.001104 |
| optional_test_emplace.test | RUN | 0.128091 | 0.492232 | 0.451194 | 0.001370 | 0.001132 | 0.001079 |
| optional_test_minimum_requirements.test | RUN | 0.119740 | 0.387304 | 0.409712 | 0.000908 | 0.001190 | 0.001102 |
| optional_test_msvc_bug_workaround.test | RUN | 0.108045 | 0.269626 | 0.332900 | 0.001514 | 0.001234 | 0.001049 |
| optional_test_member_T.test | RUN | 0.108542 | 0.265183 | 0.323581 | 0.001303 | 0.001112 | 0.001041 |
| optional_test_tc_base.test | RUN | 0.105181 | 0.273654 | 0.328638 | 0.001282 | 0.001309 | 0.001123 |
| optional_test_sfinae_friendly_ctor.test | COMPILE | 0.078634 | 0.182315 | 0.211042 | — | — | — |
| optional_test_path_assignment.test | COMPILE | 0.073664 | 0.178899 | 0.205073 | — | — | — |
| optional_test_fail_const_swap.test | COMPILE_FAIL | 0.068805 | 0.165177 | 0.190109 | — | — | — |
| optional_test_ref_convert_assign_const_int_prevented.test | COMPILE_FAIL | 0.096819 | 0.231110 | 0.292369 | — | — | — |
| optional_test_fail1.test | COMPILE_FAIL | 0.065114 | 0.163473 | 0.189815 | — | — | — |
| optional_test_fail3a.test | COMPILE_FAIL | 0.068454 | 0.164344 | 0.188613 | — | — | — |
| optional_test_fail3b.test | COMPILE_FAIL | 0.063365 | 0.161676 | 0.196224 | — | — | — |
| optional_test_ref_fail1.test | COMPILE_FAIL | 0.067410 | 0.163844 | 0.193815 | — | — | — |
| optional_test_ref_fail3.test | COMPILE_FAIL | 0.064097 | 0.162679 | 0.188299 | — | — | — |
| optional_test_ref_fail4.test | COMPILE_FAIL | 0.071543 | 0.162788 | 0.188088 | — | — | — |
| optional_test_ref_fail_convert_from_temporary_optional_T.test | COMPILE_FAIL | 0.068158 | 0.166877 | 0.189804 | — | — | — |
| optional_test_inplace_fail.test | COMPILE_FAIL | 0.113193 | 0.256434 | 0.334525 | — | — | — |
| optional_test_inplace_fail2.test | COMPILE_FAIL | 0.113530 | 0.258900 | 0.335186 | — | — | — |
| optional_test_fail_implicit_bool_convert.test | COMPILE_FAIL | 0.068099 | 0.164649 | 0.186817 | — | — | — |
| optional_test_fail_copying_a_moveable_type.test | COMPILE_FAIL | 0.072016 | 0.167765 | 0.193956 | — | — | — |
| optional_test_fail_optional_rvalue_ref.test | COMPILE_FAIL | 0.065175 | 0.160816 | 0.185611 | — | — | — |
| optional_test_ref_fail_init_from_Trefref.test | COMPILE_FAIL | 0.068860 | 0.164256 | 0.191753 | — | — | — |
| optional_test_ref_fail_init_from_Urefref.test | COMPILE_FAIL | 0.068008 | 0.163118 | 0.193073 | — | — | — |
| optional_test_ref_fail_assign_from_Trefref.test | COMPILE_FAIL | 0.070316 | 0.164630 | 0.192376 | — | — | — |
| optional_test_ref_fail_assign_from_Urefref.test | COMPILE_FAIL | 0.068438 | 0.160845 | 0.190242 | — | — | — |
| optional_test_fail_convert_from_null.test | COMPILE_FAIL | 0.063917 | 0.163564 | 0.189022 | — | — | — |
| optional_test_fail_explicit_convert_in_value_or.test | COMPILE_FAIL | 0.068866 | 0.164324 | 0.189523 | — | — | — |
| optional_test_fail_explicit_convert_in_value_or_call.test | COMPILE_FAIL | 0.069025 | 0.164848 | 0.189546 | — | — | — |
| optional_test_fail_io_without_io.test | COMPILE_FAIL | 0.095742 | 0.215460 | 0.280090 | — | — | — |
| optional_test_fail_none_io_without_io.test | COMPILE_FAIL | 0.076403 | 0.183866 | 0.234580 | — | — | — |
| optional_test_fail_convert_assign_of_enums.test | COMPILE_FAIL | 0.072186 | 0.165596 | 0.195273 | — | — | — |
| optional_test_static_properties.test | RUN | 0.162520 | 0.380757 | 0.491225 | 0.001129 | 0.001244 | 0.001150 |
| optional_test_maybe_uninitialized_warning.test | COMPILE | 0.073453 | 0.180809 | 0.212681 | — | — | — |
| optional_test_deleted_default_ctor.test | COMPILE | 0.075400 | 0.182958 | 0.212307 | — | — | — |
| optional_test_constructible_from_other.test | COMPILE | 0.072111 | 0.171166 | 0.199356 | — | — | — |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_pass.test | RUN | 0.087549 | 0.224215 | 0.279260 | 0.001322 | 0.001161 | 0.001047 |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_fail.test | RUN_FAIL | 0.086556 | 0.227809 | 0.272917 | 0.001126 | 0.001114 | 0.001195 |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_pass.test | RUN | 0.084628 | 0.221986 | 0.278726 | 0.001214 | 0.001035 | 0.001135 |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_fail.test | RUN_FAIL | 0.092231 | 0.231769 | 0.266286 | 0.001208 | 0.001142 | 0.001100 |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_pass.test | RUN | 0.067939 | 0.136641 | 0.181295 | 0.000918 | 0.000837 | 0.000762 |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_fail.test | COMPILE_FAIL | 0.038126 | 0.147302 | 0.179121 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.993× | 0.995×, 0.992× | 0.996× |
| clang | 1.017× | 1.025×, 1.010× | 0.998× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| optional_test.test | 10 | 0.000865s | 0.000856s | 0.000872s | byte equality observed |
| optional_test_assign.test | 10 | 0.000802s | 0.000794s | 0.000809s | byte equality observed |
| optional_test_cmp_none.test | 10 | 0.000816s | 0.000804s | 0.000817s | byte equality observed |
| optional_test_constructors.test | 10 | 0.000847s | 0.000806s | 0.000838s | byte equality observed |
| optional_test_conversions_from_U.test | 10 | 0.000814s | 0.000814s | 0.000853s | byte equality observed |
| optional_test_convert_assign.test | 10 | 0.000839s | 0.000830s | 0.000822s | byte equality observed |
| optional_test_convert_from_T.test | 10 | 0.000835s | 0.000774s | 0.000836s | byte equality observed |
| optional_test_emplace.test | 10 | 0.000810s | 0.000822s | 0.000821s | byte equality observed |
| optional_test_empty_braces.test | 10 | 0.000799s | 0.000789s | 0.000814s | byte equality observed |
| optional_test_flat_map.test | 10 | 0.000805s | 0.000805s | 0.000810s | byte equality observed |
| optional_test_hash.test | 10 | 0.000806s | 0.000802s | 0.000817s | byte equality observed |
| optional_test_inplace_factory.test | 10 | 0.000808s | 0.000820s | 0.000795s | byte equality observed |
| optional_test_io.test | 10 | 0.000839s | 0.000834s | 0.000819s | byte equality observed |
| optional_test_make_optional.test | 10 | 0.000830s | 0.000825s | 0.000857s | byte equality observed |
| optional_test_map.test | 10 | 0.000815s | 0.000820s | 0.000818s | byte equality observed |
| optional_test_member_T.test | 10 | 0.000823s | 0.000795s | 0.000832s | byte equality observed |
| optional_test_minimum_requirements.test | 10 | 0.000841s | 0.000816s | 0.000835s | byte equality observed |
| optional_test_move.test | 10 | 0.000820s | 0.000796s | 0.000830s | byte equality observed |
| optional_test_msvc_bug_workaround.test | 10 | 0.000816s | 0.000796s | 0.000821s | byte equality observed |
| optional_test_noexcept_move.test | 10 | 0.000372s | 0.000377s | 0.000830s | byte equality observed |
| optional_test_ranges_find.test | 10 | 0.000806s | 0.000802s | 0.000814s | byte equality observed |
| optional_test_ref_assign_const_int.test | 10 | 0.000793s | 0.000814s | 0.000809s | byte equality observed |
| optional_test_ref_assign_mutable_int.test | 10 | 0.000806s | 0.000847s | 0.000824s | byte equality observed |
| optional_test_ref_assign_portable_minimum.test | 10 | 0.000833s | 0.000846s | 0.000813s | byte equality observed |
| optional_test_ref_convert_assign_const_int.test | 10 | 0.000819s | 0.000812s | 0.000826s | byte equality observed |
| optional_test_ref_convert_assign_mutable_int.test | 10 | 0.000809s | 0.000823s | 0.000829s | byte equality observed |
| optional_test_ref_convert_assign_non_int.test | 10 | 0.000843s | 0.000806s | 0.000816s | byte equality observed |
| optional_test_ref_converting_ctor.test | 10 | 0.000815s | 0.000823s | 0.000818s | byte equality observed |
| optional_test_ref_move.test | 10 | 0.000836s | 0.000829s | 0.000832s | byte equality observed |
| optional_test_ref_portable_minimum.test | 10 | 0.000834s | 0.000840s | 0.000864s | byte equality observed |
| optional_test_ref_to_val.test | 10 | 0.000821s | 0.000796s | 0.000826s | byte equality observed |
| optional_test_static_properties.test | 10 | 0.000797s | 0.000805s | 0.000805s | byte equality observed |
| optional_test_swap.test | 10 | 0.000818s | 0.000816s | 0.000804s | byte equality observed |
| optional_test_tc_base.test | 10 | 0.000831s | 0.000828s | 0.000804s | byte equality observed |
| optional_test_tie.test | 10 | 0.000792s | 0.000823s | 0.000807s | byte equality observed |
| optional_test_value_access.test | 10 | 0.000840s | 0.000869s | 0.000844s | byte equality observed |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_pass.test | 10 | 0.000803s | 0.000789s | 0.000808s | byte equality observed |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_pass.test | 10 | 0.000816s | 0.000796s | 0.000814s | byte equality observed |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_pass.test | 10 | 0.000812s | 0.000800s | 0.000830s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
