# libs/optional/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| optional_test.test | RUN | 0.207708 | 1.292943 | 0.736699 | 0.001102 | 0.001366 | 0.001112 |
| optional_test_assign.test | RUN | 0.101491 | 0.265594 | 0.326247 | 0.001207 | 0.001235 | 0.001081 |
| optional_test_swap.test | RUN | 0.110578 | 0.334156 | 0.365755 | 0.001055 | 0.001100 | 0.001036 |
| optional_test_constexpr.test | COMPILE | 0.073112 | 0.176683 | 0.211444 | — | — | — |
| optional_test_wuninitialized.test | COMPILE | 0.109861 | 0.441169 | 0.341382 | — | — | — |
| optional_test_fwd_header.test | COMPILE | 0.069046 | 0.168721 | 0.197844 | — | — | — |
| optional_test_conversions_from_U.test | RUN | 0.116019 | 0.343505 | 0.402324 | 0.001268 | 0.001251 | 0.001036 |
| optional_test_constructors.test | RUN | 0.240566 | 1.298918 | 1.054811 | 0.001137 | 0.001250 | 0.001071 |
| optional_test_convert_from_T.test | RUN | 0.108438 | 0.277506 | 0.342015 | 0.001186 | 0.001234 | 0.001006 |
| optional_test_convert_assign.test | RUN | 0.108091 | 0.277134 | 0.325962 | 0.001221 | 0.001149 | 0.001048 |
| optional_test_empty_braces.test | RUN | 0.098945 | 0.264017 | 0.340782 | 0.001122 | 0.001182 | 0.001099 |
| optional_test_make_optional.test | RUN | 0.151450 | 0.422561 | 0.528454 | 0.001202 | 0.001220 | 0.001029 |
| optional_test_flat_map.test | RUN | 0.154757 | 0.486147 | 0.603450 | 0.001053 | 0.001411 | 0.001044 |
| optional_test_hash.test | RUN | 0.126234 | 0.387530 | 0.439929 | 0.001249 | 0.001113 | 0.001026 |
| optional_test_map.test | RUN | 0.151558 | 0.469999 | 0.627668 | 0.001232 | 0.001082 | 0.001020 |
| optional_test_tie.test | RUN | 0.113576 | 0.304635 | 0.342294 | 0.001097 | 0.001308 | 0.001063 |
| optional_test_ranges_find.test | RUN | 0.098270 | 0.256541 | 0.328622 | 0.000919 | 0.001136 | 0.000956 |
| optional_test_ref_assign_portable_minimum.test | RUN | 0.133148 | 0.790984 | 0.466080 | 0.001059 | 0.001188 | 0.001007 |
| optional_test_ref_assign_mutable_int.test | RUN | 0.109793 | 0.331820 | 0.349515 | 0.001119 | 0.001275 | 0.001028 |
| optional_test_ref_assign_const_int.test | RUN | 0.109181 | 0.342323 | 0.371395 | 0.001198 | 0.001248 | 0.001062 |
| optional_test_ref_converting_ctor.test | RUN | 0.120471 | 0.468126 | 0.408032 | 0.001075 | 0.001195 | 0.000968 |
| optional_test_ref_convert_assign_non_int.test | RUN | 0.108708 | 0.314620 | 0.350727 | 0.001126 | 0.001107 | 0.000971 |
| optional_test_ref_convert_assign_mutable_int.test | RUN | 0.104278 | 0.282594 | 0.329919 | 0.001120 | 0.001251 | 0.001043 |
| optional_test_ref_convert_assign_const_int.test | RUN | 0.099293 | 0.288405 | 0.330501 | 0.001192 | 0.001024 | 0.001050 |
| optional_test_ref_portable_minimum.test | RUN | 0.458563 | 1.582248 | 1.224118 | 0.001193 | 0.001259 | 0.001005 |
| optional_test_ref_move.test | RUN | 0.109413 | 0.299151 | 0.347946 | 0.001132 | 0.001156 | 0.001035 |
| optional_test_ref_to_val.test | RUN | 0.135151 | 0.621505 | 0.488452 | 0.001112 | 0.001141 | 0.001028 |
| optional_test_inplace_factory.test | RUN | 0.140219 | 0.570706 | 0.444096 | 0.001157 | 0.001260 | 0.001041 |
| optional_test_io.test | RUN | 0.131428 | 0.628847 | 0.468023 | 0.001228 | 0.001199 | 0.001079 |
| optional_test_move.test | RUN | 0.124265 | 0.413822 | 0.409049 | 0.001143 | 0.001085 | 0.000953 |
| optional_test_noexcept_move.test | RUN | 0.072165 | 0.179801 | 0.183989 | 0.000478 | 0.000485 | 0.000961 |
| optional_test_cmp_none.test | RUN | 0.107730 | 0.278179 | 0.338201 | 0.001157 | 0.001154 | 0.001023 |
| optional_test_value_access.test | RUN | 0.131521 | 0.507691 | 0.452705 | 0.001086 | 0.001396 | 0.001134 |
| optional_test_emplace.test | RUN | 0.127090 | 0.487091 | 0.449101 | 0.001282 | 0.001202 | 0.000950 |
| optional_test_minimum_requirements.test | RUN | 0.117751 | 0.387701 | 0.400933 | 0.001031 | 0.001073 | 0.000982 |
| optional_test_msvc_bug_workaround.test | RUN | 0.098998 | 0.262647 | 0.326586 | 0.001082 | 0.001216 | 0.001063 |
| optional_test_member_T.test | RUN | 0.101577 | 0.261796 | 0.319237 | 0.001018 | 0.001291 | 0.001063 |
| optional_test_tc_base.test | RUN | 0.102700 | 0.263036 | 0.322152 | 0.001032 | 0.001073 | 0.001056 |
| optional_test_sfinae_friendly_ctor.test | COMPILE | 0.075335 | 0.180060 | 0.212964 | — | — | — |
| optional_test_path_assignment.test | COMPILE | 0.071759 | 0.174690 | 0.193729 | — | — | — |
| optional_test_fail_const_swap.test | COMPILE_FAIL | 0.068561 | 0.158952 | 0.180911 | — | — | — |
| optional_test_ref_convert_assign_const_int_prevented.test | COMPILE_FAIL | 0.092717 | 0.225390 | 0.289646 | — | — | — |
| optional_test_fail1.test | COMPILE_FAIL | 0.065741 | 0.159446 | 0.190659 | — | — | — |
| optional_test_fail3a.test | COMPILE_FAIL | 0.067162 | 0.159027 | 0.191948 | — | — | — |
| optional_test_fail3b.test | COMPILE_FAIL | 0.068004 | 0.163679 | 0.193397 | — | — | — |
| optional_test_ref_fail1.test | COMPILE_FAIL | 0.066340 | 0.159706 | 0.185722 | — | — | — |
| optional_test_ref_fail3.test | COMPILE_FAIL | 0.066133 | 0.161095 | 0.185146 | — | — | — |
| optional_test_ref_fail4.test | COMPILE_FAIL | 0.066284 | 0.161031 | 0.190040 | — | — | — |
| optional_test_ref_fail_convert_from_temporary_optional_T.test | COMPILE_FAIL | 0.067522 | 0.157633 | 0.187452 | — | — | — |
| optional_test_inplace_fail.test | COMPILE_FAIL | 0.109738 | 0.254792 | 0.331139 | — | — | — |
| optional_test_inplace_fail2.test | COMPILE_FAIL | 0.111932 | 0.256855 | 0.326364 | — | — | — |
| optional_test_fail_implicit_bool_convert.test | COMPILE_FAIL | 0.064933 | 0.161878 | 0.186126 | — | — | — |
| optional_test_fail_copying_a_moveable_type.test | COMPILE_FAIL | 0.068359 | 0.164475 | 0.189874 | — | — | — |
| optional_test_fail_optional_rvalue_ref.test | COMPILE_FAIL | 0.062917 | 0.154974 | 0.183505 | — | — | — |
| optional_test_ref_fail_init_from_Trefref.test | COMPILE_FAIL | 0.067034 | 0.157235 | 0.184807 | — | — | — |
| optional_test_ref_fail_init_from_Urefref.test | COMPILE_FAIL | 0.068253 | 0.161380 | 0.189246 | — | — | — |
| optional_test_ref_fail_assign_from_Trefref.test | COMPILE_FAIL | 0.067606 | 0.162677 | 0.182361 | — | — | — |
| optional_test_ref_fail_assign_from_Urefref.test | COMPILE_FAIL | 0.065098 | 0.160639 | 0.187275 | — | — | — |
| optional_test_fail_convert_from_null.test | COMPILE_FAIL | 0.066259 | 0.158131 | 0.182353 | — | — | — |
| optional_test_fail_explicit_convert_in_value_or.test | COMPILE_FAIL | 0.067321 | 0.160237 | 0.186599 | — | — | — |
| optional_test_fail_explicit_convert_in_value_or_call.test | COMPILE_FAIL | 0.066114 | 0.162111 | 0.184066 | — | — | — |
| optional_test_fail_io_without_io.test | COMPILE_FAIL | 0.090648 | 0.211260 | 0.273974 | — | — | — |
| optional_test_fail_none_io_without_io.test | COMPILE_FAIL | 0.072016 | 0.180203 | 0.228977 | — | — | — |
| optional_test_fail_convert_assign_of_enums.test | COMPILE_FAIL | 0.068377 | 0.162894 | 0.193405 | — | — | — |
| optional_test_static_properties.test | RUN | 0.157309 | 0.376197 | 0.490905 | 0.001056 | 0.001309 | 0.001120 |
| optional_test_maybe_uninitialized_warning.test | COMPILE | 0.069810 | 0.176359 | 0.204580 | — | — | — |
| optional_test_deleted_default_ctor.test | COMPILE | 0.071004 | 0.180045 | 0.212411 | — | — | — |
| optional_test_constructible_from_other.test | COMPILE | 0.069991 | 0.172378 | 0.195673 | — | — | — |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_pass.test | RUN | 0.081132 | 0.219022 | 0.274609 | 0.001265 | 0.001255 | 0.001075 |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_fail.test | RUN_FAIL | 0.083755 | 0.226707 | 0.278155 | 0.001239 | 0.001104 | 0.001062 |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_pass.test | RUN | 0.083344 | 0.221775 | 0.268772 | 0.001083 | 0.001059 | 0.001081 |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_fail.test | RUN_FAIL | 0.085508 | 0.227671 | 0.263579 | 0.001072 | 0.001174 | 0.001058 |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_pass.test | RUN | 0.065991 | 0.161350 | 0.171646 | 0.000777 | 0.000771 | 0.000704 |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_fail.test | COMPILE_FAIL | 0.036226 | 0.126549 | 0.190309 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.995× | 1.000×, 0.990× | 0.988× |
| clang | 1.007× | 1.002×, 1.013× | 0.997× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1363 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| optional_test.test | 10 | 0.000870s | 0.000898s | 0.000855s | byte equality observed |
| optional_test_assign.test | 10 | 0.000801s | 0.000801s | 0.000816s | byte equality observed |
| optional_test_cmp_none.test | 10 | 0.000800s | 0.000822s | 0.000814s | byte equality observed |
| optional_test_constructors.test | 10 | 0.000836s | 0.000859s | 0.000845s | byte equality observed |
| optional_test_conversions_from_U.test | 10 | 0.000832s | 0.000816s | 0.000825s | byte equality observed |
| optional_test_convert_assign.test | 10 | 0.000840s | 0.000814s | 0.000816s | byte equality observed |
| optional_test_convert_from_T.test | 10 | 0.000810s | 0.000792s | 0.000826s | byte equality observed |
| optional_test_emplace.test | 10 | 0.000848s | 0.000827s | 0.000886s | byte equality observed |
| optional_test_empty_braces.test | 10 | 0.000841s | 0.000815s | 0.000807s | byte equality observed |
| optional_test_flat_map.test | 10 | 0.000818s | 0.000821s | 0.000799s | byte equality observed |
| optional_test_hash.test | 10 | 0.000843s | 0.000844s | 0.000841s | byte equality observed |
| optional_test_inplace_factory.test | 10 | 0.000836s | 0.000806s | 0.000821s | byte equality observed |
| optional_test_io.test | 10 | 0.000819s | 0.000816s | 0.000839s | byte equality observed |
| optional_test_make_optional.test | 10 | 0.000833s | 0.000800s | 0.000824s | byte equality observed |
| optional_test_map.test | 10 | 0.000821s | 0.000843s | 0.000825s | byte equality observed |
| optional_test_member_T.test | 10 | 0.000810s | 0.000827s | 0.000803s | byte equality observed |
| optional_test_minimum_requirements.test | 10 | 0.000841s | 0.000846s | 0.000818s | byte equality observed |
| optional_test_move.test | 10 | 0.000795s | 0.000813s | 0.000813s | byte equality observed |
| optional_test_msvc_bug_workaround.test | 10 | 0.000809s | 0.000819s | 0.000801s | byte equality observed |
| optional_test_noexcept_move.test | 10 | 0.000375s | 0.000368s | 0.000794s | byte equality observed |
| optional_test_ranges_find.test | 10 | 0.000815s | 0.000796s | 0.000825s | byte equality observed |
| optional_test_ref_assign_const_int.test | 10 | 0.000810s | 0.000791s | 0.000792s | byte equality observed |
| optional_test_ref_assign_mutable_int.test | 10 | 0.000822s | 0.000797s | 0.000797s | byte equality observed |
| optional_test_ref_assign_portable_minimum.test | 10 | 0.000840s | 0.000822s | 0.000823s | byte equality observed |
| optional_test_ref_convert_assign_const_int.test | 10 | 0.000831s | 0.000819s | 0.000812s | byte equality observed |
| optional_test_ref_convert_assign_mutable_int.test | 10 | 0.000843s | 0.000814s | 0.000828s | byte equality observed |
| optional_test_ref_convert_assign_non_int.test | 10 | 0.000807s | 0.000810s | 0.000809s | byte equality observed |
| optional_test_ref_converting_ctor.test | 10 | 0.000820s | 0.000809s | 0.000808s | byte equality observed |
| optional_test_ref_move.test | 10 | 0.000821s | 0.000816s | 0.000808s | byte equality observed |
| optional_test_ref_portable_minimum.test | 10 | 0.000848s | 0.000844s | 0.000852s | byte equality observed |
| optional_test_ref_to_val.test | 10 | 0.000830s | 0.000822s | 0.000831s | byte equality observed |
| optional_test_static_properties.test | 10 | 0.000844s | 0.000832s | 0.000813s | byte equality observed |
| optional_test_swap.test | 10 | 0.000816s | 0.000829s | 0.000806s | byte equality observed |
| optional_test_tc_base.test | 10 | 0.000812s | 0.000810s | 0.000792s | byte equality observed |
| optional_test_tie.test | 10 | 0.000816s | 0.000810s | 0.000819s | byte equality observed |
| optional_test_value_access.test | 10 | 0.000848s | 0.000845s | 0.000825s | byte equality observed |
| optional_xconfig_NO_LEGAL_CONVERT_FROM_REF_pass.test | 10 | 0.000786s | 0.000819s | 0.000808s | byte equality observed |
| optional_xconfig_NO_PROPER_ASSIGN_FROM_CONST_INT_pass.test | 10 | 0.000811s | 0.000828s | 0.000805s | byte equality observed |
| optional_xconfig_NO_PROPER_CONVERT_FROM_CONST_INT_pass.test | 10 | 0.000801s | 0.000810s | 0.000826s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
