# libs/optional/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| optional_test.test | RUN | 0.213998 | 1.330195 | 0.763230 | 0.001308 | 0.001576 | 0.001539 |
| optional_test_assign.test | RUN | 0.105862 | 0.271493 | 0.331775 | 0.001236 | 0.001227 | 0.001416 |
| optional_test_swap.test | RUN | 0.116990 | 0.338805 | 0.381067 | 0.001243 | 0.001232 | 0.001383 |
| optional_test_constexpr.test | COMPILE | 0.076459 | 0.183193 | 0.214430 | — | — | — |
| optional_test_wuninitialized.test | COMPILE | 0.112609 | 0.448813 | 0.351033 | — | — | — |
| optional_test_fwd_header.test | COMPILE | 0.077523 | 0.180324 | 0.211478 | — | — | — |
| optional_test_conversions_from_U.test | RUN | 0.122996 | 0.353090 | 0.426032 | 0.001308 | 0.001442 | 0.001287 |
| optional_test_constructors.test | RUN | 0.254917 | 1.360253 | 1.096242 | 0.001204 | 0.001238 | 0.001471 |
| optional_test_convert_from_T.test | RUN | 0.112431 | 0.293205 | 0.364970 | 0.001230 | 0.001505 | 0.001461 |
| optional_test_convert_assign.test | RUN | 0.110354 | 0.280043 | 0.353193 | 0.001285 | 0.001227 | 0.001411 |
| optional_test_empty_braces.test | RUN | 0.109986 | 0.273103 | 0.350207 | 0.001413 | 0.001453 | 0.001327 |
| optional_test_make_optional.test | RUN | 0.151793 | 0.431214 | 0.547854 | 0.001409 | 0.001238 | 0.001263 |
| optional_test_flat_map.test | RUN | 0.167476 | 0.536525 | 0.623106 | 0.001258 | 0.001236 | 0.001242 |
| optional_test_hash.test | RUN | 0.135545 | 0.401890 | 0.456067 | 0.001296 | 0.000983 | 0.001288 |
| optional_test_map.test | RUN | 0.172359 | 0.492025 | 0.647886 | 0.001254 | 0.001232 | 0.001347 |
| optional_test_tie.test | RUN | 0.118821 | 0.318371 | 0.369915 | 0.001244 | 0.001360 | 0.001269 |
| optional_test_ranges_find.test | RUN | 0.105530 | 0.265236 | 0.336582 | 0.001193 | 0.001209 | 0.001188 |
| optional_test_ref_assign_portable_minimum.test | RUN | 0.142038 | 0.800238 | 0.490750 | 0.001262 | 0.001233 | 0.001270 |
| optional_test_ref_assign_mutable_int.test | RUN | 0.115184 | 0.337790 | 0.369271 | 0.001264 | 0.001429 | 0.001334 |
| optional_test_ref_assign_const_int.test | RUN | 0.114170 | 0.350779 | 0.374571 | 0.001349 | 0.001317 | 0.001277 |
| optional_test_ref_converting_ctor.test | RUN | 0.123059 | 0.495421 | 0.413669 | 0.001166 | 0.001429 | 0.001342 |
| optional_test_ref_convert_assign_non_int.test | RUN | 0.113835 | 0.320835 | 0.369803 | 0.001172 | 0.001206 | 0.001184 |
| optional_test_ref_convert_assign_mutable_int.test | RUN | 0.111067 | 0.296718 | 0.344995 | 0.001444 | 0.001239 | 0.001336 |
| optional_test_ref_convert_assign_const_int.test | RUN | 0.106619 | 0.286663 | 0.339991 | 0.001341 | 0.001208 | 0.001189 |
| optional_test_ref_portable_minimum.test | RUN | 0.472297 | 1.622925 | 1.241325 | 0.001265 | 0.001354 | 0.001214 |
| optional_test_ref_move.test | RUN | 0.116147 | 0.305517 | 0.364222 | 0.001211 | 0.001466 | 0.001320 |
| optional_test_ref_to_val.test | RUN | 0.138317 | 0.637706 | 0.509427 | 0.001361 | 0.001295 | 0.001315 |
| optional_test_inplace_factory.test | RUN | 0.142496 | 0.575232 | 0.452809 | 0.001458 | 0.001444 | 0.001214 |
| optional_test_io.test | RUN | 0.138169 | 0.648544 | 0.479631 | 0.001354 | 0.001377 | 0.001129 |
| optional_test_move.test | RUN | 0.130984 | 0.428807 | 0.409707 | 0.001185 | 0.001294 | 0.001144 |
| optional_test_noexcept_move.test | RUN | 0.075561 | 0.181038 | 0.219174 | 0.000499 | 0.000560 | 0.001187 |
| optional_test_cmp_none.test | RUN | 0.110138 | 0.297296 | 0.348762 | 0.001320 | 0.001268 | 0.001367 |
| optional_test_value_access.test | RUN | 0.137330 | 0.515474 | 0.462635 | 0.001307 | 0.001283 | 0.001328 |
| optional_test_emplace.test | RUN | 0.133470 | 0.498072 | 0.465684 | 0.001177 | 0.001458 | 0.001444 |
| optional_test_minimum_requirements.test | RUN | 0.121593 | 0.396671 | 0.414439 | 0.001263 | 0.001343 | 0.001223 |
| optional_test_msvc_bug_workaround.test | RUN | 0.110837 | 0.268017 | 0.344194 | 0.001183 | 0.001135 | 0.001236 |
| optional_test_member_T.test | RUN | 0.109520 | 0.269760 | 0.330335 | 0.001143 | 0.001483 | 0.001285 |
| optional_test_tc_base.test | RUN | 0.108034 | 0.272169 | 0.340632 | 0.001134 | 0.001245 | 0.001301 |
| optional_test_sfinae_friendly_ctor.test | COMPILE | 0.081328 | 0.185489 | 0.228311 | — | — | — |
| optional_test_path_assignment.test | COMPILE | 0.077077 | 0.183168 | 0.211483 | — | — | — |
| optional_test_fail_const_swap.test | COMPILE_FAIL | 0.071728 | 0.163135 | 0.186490 | — | — | — |
| optional_test_ref_convert_assign_const_int_prevented.test | COMPILE_FAIL | 0.097139 | 0.229486 | 0.301476 | — | — | — |
| optional_test_fail1.test | COMPILE_FAIL | 0.070539 | 0.161654 | 0.196755 | — | — | — |
| optional_test_fail3a.test | COMPILE_FAIL | 0.072171 | 0.171729 | 0.200816 | — | — | — |
| optional_test_fail3b.test | COMPILE_FAIL | 0.072310 | 0.168944 | 0.200787 | — | — | — |
| optional_test_ref_fail1.test | COMPILE_FAIL | 0.071085 | 0.166703 | 0.201206 | — | — | — |
| optional_test_ref_fail3.test | COMPILE_FAIL | 0.069420 | 0.171583 | 0.191823 | — | — | — |
| optional_test_ref_fail4.test | COMPILE_FAIL | 0.070652 | 0.165493 | 0.194665 | — | — | — |
| optional_test_ref_fail_convert_from_temporary_optional_T.test | COMPILE_FAIL | 0.071199 | 0.169180 | 0.190732 | — | — | — |
| optional_test_inplace_fail.test | COMPILE_FAIL | 0.116201 | 0.274029 | 0.339822 | — | — | — |
| optional_test_inplace_fail2.test | COMPILE_FAIL | 0.115740 | 0.266839 | 0.339611 | — | — | — |
| optional_test_fail_implicit_bool_convert.test | COMPILE_FAIL | 0.069297 | 0.168249 | 0.194423 | — | — | — |
| optional_test_fail_copying_a_moveable_type.test | COMPILE_FAIL | 0.072890 | 0.169824 | 0.196399 | — | — | — |
| optional_test_fail_optional_rvalue_ref.test | COMPILE_FAIL | 0.069249 | 0.168247 | 0.193968 | — | — | — |
| optional_test_ref_fail_init_from_Trefref.test | COMPILE_FAIL | 0.072261 | 0.168423 | 0.195682 | — | — | — |
| optional_test_ref_fail_init_from_Urefref.test | COMPILE_FAIL | 0.071605 | 0.167441 | 0.194280 | — | — | — |
| optional_test_ref_fail_assign_from_Trefref.test | COMPILE_FAIL | 0.070941 | 0.166341 | 0.194018 | — | — | — |
| optional_test_ref_fail_assign_from_Urefref.test | COMPILE_FAIL | 0.072119 | 0.168351 | 0.195643 | — | — | — |
| optional_test_fail_convert_from_null.test | COMPILE_FAIL | 0.071043 | 0.177700 | 0.192905 | — | — | — |
| optional_test_fail_explicit_convert_in_value_or.test | COMPILE_FAIL | 0.070479 | 0.167207 | 0.197543 | — | — | — |
| optional_test_fail_explicit_convert_in_value_or_call.test | COMPILE_FAIL | 0.070266 | 0.168150 | 0.193545 | — | — | — |
| optional_test_fail_io_without_io.test | COMPILE_FAIL | 0.095703 | 0.222053 | 0.290076 | — | — | — |
| optional_test_fail_none_io_without_io.test | COMPILE_FAIL | 0.076228 | 0.186095 | 0.236339 | — | — | — |
| optional_test_fail_convert_assign_of_enums.test | COMPILE_FAIL | 0.071663 | 0.172373 | 0.198097 | — | — | — |
| optional_test_static_properties.test | RUN | 0.166282 | 0.387887 | 0.510017 | 0.001238 | 0.001342 | 0.001223 |
| optional_test_maybe_uninitialized_warning.test | COMPILE | 0.074533 | 0.182979 | 0.213368 | — | — | — |
| optional_test_deleted_default_ctor.test | COMPILE | 0.076246 | 0.198407 | 0.222006 | — | — | — |
| optional_test_constructible_from_other.test | COMPILE | 0.074878 | 0.174677 | 0.201744 | — | — | — |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_pass.test | RUN | 0.087263 | 0.230833 | 0.283280 | 0.001256 | 0.001332 | 0.001216 |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_fail.test | RUN_FAIL | 0.088545 | 0.234651 | 0.277944 | 0.001191 | 0.001100 | 0.001197 |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_pass.test | RUN | 0.085994 | 0.230461 | 0.276228 | 0.001159 | 0.001129 | 0.001250 |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_fail.test | RUN_FAIL | 0.091395 | 0.240152 | 0.264669 | 0.001011 | 0.000883 | 0.001300 |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_pass.test | RUN | 0.076190 | 0.148156 | 0.218011 | 0.000926 | 0.000903 | 0.000835 |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_fail.test | COMPILE_FAIL | 0.054563 | 0.139738 | 0.185121 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.998× | 0.996×, 1.000× | 1.004× |
| clang | 1.013× | 1.023×, 1.004× | 1.007× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| optional_test.test | 10 | 0.000877s | 0.000880s | 0.000888s | byte equality observed |
| optional_test_assign.test | 10 | 0.000809s | 0.000811s | 0.000855s | byte equality observed |
| optional_test_cmp_none.test | 10 | 0.000823s | 0.000806s | 0.000858s | byte equality observed |
| optional_test_constructors.test | 10 | 0.000829s | 0.000839s | 0.000858s | byte equality observed |
| optional_test_conversions_from_U.test | 10 | 0.000820s | 0.000840s | 0.000833s | byte equality observed |
| optional_test_convert_assign.test | 10 | 0.000859s | 0.000828s | 0.000848s | byte equality observed |
| optional_test_convert_from_T.test | 10 | 0.000861s | 0.000854s | 0.000829s | byte equality observed |
| optional_test_emplace.test | 10 | 0.000863s | 0.000830s | 0.000819s | byte equality observed |
| optional_test_empty_braces.test | 10 | 0.000829s | 0.000825s | 0.000837s | byte equality observed |
| optional_test_flat_map.test | 10 | 0.000829s | 0.000841s | 0.000832s | byte equality observed |
| optional_test_hash.test | 10 | 0.000823s | 0.000835s | 0.000835s | byte equality observed |
| optional_test_inplace_factory.test | 10 | 0.000830s | 0.000836s | 0.000846s | byte equality observed |
| optional_test_io.test | 10 | 0.000837s | 0.000848s | 0.000875s | byte equality observed |
| optional_test_make_optional.test | 10 | 0.000848s | 0.000832s | 0.000848s | byte equality observed |
| optional_test_map.test | 10 | 0.000830s | 0.000841s | 0.000852s | byte equality observed |
| optional_test_member_T.test | 10 | 0.000827s | 0.000853s | 0.000848s | byte equality observed |
| optional_test_minimum_requirements.test | 10 | 0.000857s | 0.000860s | 0.000857s | byte equality observed |
| optional_test_move.test | 10 | 0.000839s | 0.000827s | 0.000828s | byte equality observed |
| optional_test_msvc_bug_workaround.test | 10 | 0.000826s | 0.000821s | 0.000828s | byte equality observed |
| optional_test_noexcept_move.test | 10 | 0.000377s | 0.000379s | 0.000799s | byte equality observed |
| optional_test_ranges_find.test | 10 | 0.000814s | 0.000803s | 0.000827s | byte equality observed |
| optional_test_ref_assign_const_int.test | 10 | 0.000827s | 0.000814s | 0.000835s | byte equality observed |
| optional_test_ref_assign_mutable_int.test | 10 | 0.000819s | 0.000843s | 0.000828s | byte equality observed |
| optional_test_ref_assign_portable_minimum.test | 10 | 0.000839s | 0.000830s | 0.000827s | byte equality observed |
| optional_test_ref_convert_assign_const_int.test | 10 | 0.000835s | 0.000829s | 0.000853s | byte equality observed |
| optional_test_ref_convert_assign_mutable_int.test | 10 | 0.000826s | 0.000849s | 0.000861s | byte equality observed |
| optional_test_ref_convert_assign_non_int.test | 10 | 0.000818s | 0.000825s | 0.000831s | byte equality observed |
| optional_test_ref_converting_ctor.test | 10 | 0.000841s | 0.000844s | 0.000849s | byte equality observed |
| optional_test_ref_move.test | 10 | 0.000832s | 0.000810s | 0.000836s | byte equality observed |
| optional_test_ref_portable_minimum.test | 10 | 0.000853s | 0.000830s | 0.000824s | byte equality observed |
| optional_test_ref_to_val.test | 10 | 0.000845s | 0.000816s | 0.000820s | byte equality observed |
| optional_test_static_properties.test | 10 | 0.000832s | 0.000810s | 0.000809s | byte equality observed |
| optional_test_swap.test | 10 | 0.000810s | 0.000796s | 0.000833s | byte equality observed |
| optional_test_tc_base.test | 10 | 0.000822s | 0.000843s | 0.000834s | byte equality observed |
| optional_test_tie.test | 10 | 0.000828s | 0.000853s | 0.000851s | byte equality observed |
| optional_test_value_access.test | 10 | 0.000869s | 0.000859s | 0.000862s | byte equality observed |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_pass.test | 10 | 0.000829s | 0.000802s | 0.000793s | byte equality observed |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_pass.test | 10 | 0.000821s | 0.000808s | 0.000826s | byte equality observed |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_pass.test | 10 | 0.000829s | 0.000821s | 0.000832s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
