# libs/type_traits/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| type_with_alignment_test.test | RUN | 0.094238 | 0.277184 | 0.382099 | 0.001356 | 0.001396 | 0.001109 |
| type_traits_test.test | RUN | 0.128897 | 0.273358 | 0.378530 | 0.000442 | 0.000438 | 0.001086 |
| type_identity_test.test | RUN | 0.246935 | 0.957015 | 1.964890 | 0.001325 | 0.001368 | 0.001386 |
| tricky_rvalue_test.test | RUN | 0.087251 | 0.222602 | 0.296077 | 0.001306 | 0.001310 | 0.001202 |
| tricky_partial_spec_test.test | RUN | 0.107859 | 0.310816 | 0.493057 | 0.001198 | 0.001264 | 0.001236 |
| tricky_is_enum_test.test | RUN | 0.084731 | 0.207121 | 0.271577 | 0.001349 | 0.001096 | 0.001501 |
| tricky_incomplete_type_test.test | RUN | 0.133756 | 0.319874 | 0.439607 | 0.001184 | 0.001420 | 0.001232 |
| tricky_function_type_test.test | RUN | 0.111244 | 0.332886 | 0.521056 | 0.001248 | 0.001320 | 0.001351 |
| tricky_add_pointer_test.test | RUN | 0.168564 | 0.566316 | 1.143453 | 0.001176 | 0.001316 | 0.001212 |
| tricky_abstract_type_test.test | RUN | 0.087332 | 0.215328 | 0.288112 | 0.001242 | 0.001303 | 0.001238 |
| remove_volatile_test.test | RUN | 0.222485 | 0.840732 | 1.761040 | 0.001238 | 0.001323 | 0.001266 |
| remove_reference_test.test | RUN | 0.232744 | 0.879270 | 1.855141 | 0.001281 | 0.001483 | 0.001223 |
| remove_pointer_test.test | RUN | 0.239369 | 0.894185 | 1.962638 | 0.001463 | 0.001336 | 0.001426 |
| remove_extent_test.test | RUN | 0.230023 | 0.896382 | 1.842046 | 0.001226 | 0.001287 | 0.001328 |
| remove_cv_test.test | RUN | 0.226683 | 0.877645 | 1.887206 | 0.001190 | 0.001458 | 0.001344 |
| remove_cv_ref_test.test | RUN | 0.477814 | 2.157118 | 4.490678 | 0.001338 | 0.001134 | 0.001380 |
| remove_const_test.test | RUN | 0.221943 | 0.829299 | 1.774776 | 0.001448 | 0.001289 | 0.001372 |
| remove_bounds_test.test | RUN | 0.229061 | 0.892126 | 1.893117 | 0.001165 | 0.001414 | 0.001376 |
| remove_all_extents_test.test | RUN | 0.230464 | 0.874468 | 1.758923 | 0.001218 | 0.001303 | 0.001392 |
| rank_test.test | RUN | 0.086223 | 0.222725 | 0.304552 | 0.001247 | 0.001392 | 0.001387 |
| promote_mpl_test.test | RUN | 0.076860 | 0.195805 | 0.214242 | 0.000436 | 0.000542 | 0.001173 |
| promote_enum_test.test | RUN | 0.016494 | 0.047891 | 0.054220 | 0.000503 | 0.000517 | 0.001255 |
| promote_enum_msvc_bug_test.test | RUN | 0.014571 | 0.039359 | 0.043013 | 0.000511 | 0.000506 | 0.001174 |
| promote_basic_test.test | RUN | 0.019477 | 0.053759 | 0.056041 | 0.000502 | 0.000528 | 0.001212 |
| negation_test.test | RUN | 0.084206 | 0.210347 | 0.275542 | 0.001232 | 0.001292 | 0.001120 |
| mpl_interop_test3.test | RUN | 0.071968 | 0.181911 | 0.194908 | 0.000516 | 0.000492 | 0.001392 |
| mpl_interop_test2.test | RUN | 0.025347 | 0.051421 | 0.052781 | 0.000521 | 0.000495 | 0.001250 |
| mpl_interop_test1.test | RUN | 0.013532 | 0.037901 | 0.040156 | 0.000490 | 0.000564 | 0.001180 |
| make_void_test.test | RUN | 0.088357 | 0.216797 | 0.290964 | 0.001232 | 0.001254 | 0.001344 |
| make_unsigned_test.test | RUN | 0.104241 | 0.286921 | 0.407213 | 0.001185 | 0.001510 | 0.001279 |
| make_signed_test.test | RUN | 0.103792 | 0.288677 | 0.411086 | 0.001121 | 0.001173 | 0.001137 |
| is_volatile_test.test | RUN | 0.094135 | 0.243608 | 0.342116 | 0.001165 | 0.001274 | 0.001302 |
| is_void_test.test | RUN | 0.091778 | 0.229721 | 0.318850 | 0.001387 | 0.001260 | 0.001413 |
| is_virtual_base_of_test.test | RUN | 0.101426 | 0.287324 | 0.436820 | 0.001024 | 0.001309 | 0.001136 |
| is_unsigned_test.test | RUN | 0.090583 | 0.238684 | 0.321803 | 0.001079 | 0.001125 | 0.001187 |
| is_unscoped_enum_test.test | RUN | 0.092360 | 0.211744 | 0.279555 | 0.001522 | 0.000916 | 0.001184 |
| is_union_test.test | RUN | 0.094592 | 0.268022 | 0.395439 | 0.001495 | 0.001321 | 0.001396 |
| is_unbounded_array_test.test | RUN | 0.089629 | 0.229518 | 0.311227 | 0.000939 | 0.001206 | 0.001301 |
| is_trivially_copyable_test.test | RUN | 0.138251 | 0.475771 | 0.806728 | 0.001376 | 0.001414 | 0.001459 |
| is_swappable_test.test | RUN | 0.117797 | 0.352132 | 0.606134 | 0.001212 | 0.001220 | 0.001328 |
| is_stateless_test.test | RUN | 0.132497 | 0.399809 | 0.645061 | 0.001226 | 0.001474 | 0.001241 |
| is_signed_test.test | RUN | 0.091495 | 0.236628 | 0.343777 | 0.001143 | 0.001254 | 0.001254 |
| is_scoped_enum_test.test | RUN | 0.086039 | 0.213861 | 0.272367 | 0.001262 | 0.001338 | 0.001285 |
| is_scalar_test.test | RUN | 0.118480 | 0.377275 | 0.601110 | 0.001160 | 0.001271 | 0.001257 |
| is_same_test.test | RUN | 0.087233 | 0.226396 | 0.315342 | 0.001318 | 0.001242 | 0.001494 |
| is_rvalue_reference_test.test | RUN | 0.094437 | 0.249016 | 0.345555 | 0.001165 | 0.001351 | 0.001268 |
| is_reference_test.test | RUN | 0.091465 | 0.255277 | 0.353119 | 0.001188 | 0.001430 | 0.001402 |
| is_polymorphic_test.test | RUN | 0.099425 | 0.264942 | 0.385927 | 0.001200 | 0.001264 | 0.001439 |
| is_pointer_test.test | RUN | 0.094246 | 0.259542 | 0.368165 | 0.001516 | 0.001148 | 0.001360 |
| is_pod_test.test | RUN | 0.117872 | 0.417002 | 0.673003 | 0.001198 | 0.001443 | 0.001233 |
| is_object_test.test | RUN | 0.088919 | 0.220009 | 0.299483 | 0.001040 | 0.001398 | 0.001245 |
| is_nothrow_swappable_test.test | RUN | 0.130133 | 0.396723 | 0.630977 | 0.001332 | 0.001236 | 0.001365 |
| is_nothrow_move_constructible_test.test | RUN | 0.123625 | 0.401140 | 0.649958 | 0.001291 | 0.001340 | 0.001115 |
| is_nothrow_move_assignable_test.test | RUN | 0.120182 | 0.412962 | 0.640630 | 0.001189 | 0.001249 | 0.001214 |
| is_noncopyable_test.test | RUN | 0.087159 | 0.223965 | 0.307853 | 0.001525 | 0.001266 | 0.001348 |
| is_member_pointer_test.test | RUN | 0.091452 | 0.226208 | 0.300694 | 0.001169 | 0.001179 | 0.001432 |
| is_member_obj_test.test | RUN | 0.089778 | 0.228872 | 0.309794 | 0.001344 | 0.001306 | 0.001220 |
| is_member_func_test.test | RUN | 0.089298 | 0.247038 | 0.341453 | 0.001280 | 0.001220 | 0.001137 |
| is_lvalue_reference_test.test | RUN | 0.094232 | 0.256072 | 0.363591 | 0.001240 | 0.001386 | 0.001240 |
| is_list_constructible_test.test | RUN | 0.112666 | 0.297141 | 0.404679 | 0.001254 | 0.001115 | 0.001347 |
| is_integral_test.test | RUN | 0.107371 | 0.351606 | 0.543960 | 0.001144 | 0.001122 | 0.001195 |
| is_fundamental_test.test | RUN | 0.109904 | 0.365932 | 0.571962 | 0.001060 | 0.001139 | 0.001162 |
| is_function_test.test | RUN | 0.093055 | 0.239542 | 0.336511 | 0.001220 | 0.001160 | 0.001480 |
| is_floating_point_test.test | RUN | 0.098857 | 0.258098 | 0.362077 | 0.001363 | 0.001262 | 0.001190 |
| is_float_test.test | RUN | 0.096372 | 0.255265 | 0.376178 | 0.001492 | 0.001198 | 0.001446 |
| is_final_test.test | RUN | 0.093714 | 0.261713 | 0.376598 | 0.001142 | 0.001101 | 0.001300 |
| is_enum_test.test | RUN | 0.087113 | 0.210717 | 0.292054 | 0.001203 | 0.001021 | 0.001149 |
| is_empty_test.test | RUN | 0.096325 | 0.241638 | 0.330214 | 0.001403 | 0.001284 | 0.001457 |
| is_detected_test.test | RUN | 0.086817 | 0.207948 | 0.275023 | 0.001297 | 0.001223 | 0.001314 |
| is_detected_exact_test.test | RUN | 0.088076 | 0.205820 | 0.267156 | 0.001355 | 0.001152 | 0.001272 |
| is_destructible_test.test | RUN | 0.118663 | 0.399651 | 0.632155 | 0.001223 | 0.001476 | 0.001352 |
| is_default_constr_test.test | RUN | 0.123442 | 0.407803 | 0.661626 | 0.001230 | 0.001432 | 0.001328 |
| is_copy_constructible_test.test | RUN | 0.129100 | 0.431409 | 0.698050 | 0.001508 | 0.001397 | 0.001190 |
| is_copy_assignable_test.test | RUN | 0.127297 | 0.423654 | 0.696285 | 0.001334 | 0.001316 | 0.001287 |
| is_convertible_test.test | RUN | 0.120995 | 0.380533 | 0.568114 | 0.001259 | 0.001426 | 0.001252 |
| is_constructible_test.test | RUN | 0.102353 | 0.277910 | 0.394487 | 0.001273 | 0.001158 | 0.001176 |
| is_const_test.test | RUN | 0.090641 | 0.243670 | 0.327415 | 0.001151 | 0.001128 | 0.001260 |
| is_compound_test.test | RUN | 0.085784 | 0.209788 | 0.271567 | 0.001244 | 0.001377 | 0.001276 |
| is_complex_test.test | RUN | 0.115573 | 0.279836 | 0.382389 | 0.001299 | 0.001340 | 0.001281 |
| is_complete_test.test | RUN | 0.104762 | 0.285842 | 0.428640 | 0.001310 | 0.001301 | 0.001152 |
| is_class_test.test | RUN | 0.097441 | 0.249514 | 0.357533 | 0.001279 | 0.001163 | 0.001182 |
| is_bounded_array_test.test | RUN | 0.089245 | 0.227406 | 0.307026 | 0.001294 | 0.001262 | 0.001171 |
| is_base_of_test.test | RUN | 0.096649 | 0.253529 | 0.361615 | 0.001212 | 0.001495 | 0.001308 |
| is_base_and_derived_test.test | RUN | 0.095515 | 0.247725 | 0.350254 | 0.001186 | 0.001256 | 0.001218 |
| is_assignable_test.test | RUN | 0.114016 | 0.350437 | 0.523406 | 0.001280 | 0.000949 | 0.001185 |
| is_array_test.test | RUN | 0.091846 | 0.237097 | 0.337713 | 0.001270 | 0.001181 | 0.001287 |
| is_arithmetic_test.test | RUN | 0.112860 | 0.354851 | 0.535177 | 0.001202 | 0.001383 | 0.001256 |
| is_abstract_test.test | RUN | 0.204102 | 0.962179 | 1.971680 | 0.001177 | 0.001436 | 0.001182 |
| integral_constant_test.test | RUN | 0.013704 | 0.036348 | 0.039318 | 0.000497 | 0.000531 | 0.001264 |
| has_virtual_destructor_test.test | RUN | 0.098501 | 0.276531 | 0.419164 | 0.001125 | 0.001351 | 0.001194 |
| has_unary_plus_test.test | RUN | 0.187192 | 0.982539 | 1.473740 | 0.001305 | 0.001262 | 0.001338 |
| has_unary_minus_test.test | RUN | 0.185264 | 0.988171 | 1.443844 | 0.001288 | 0.001292 | 0.001188 |
| has_trivial_move_constructor_test.test | RUN | 0.124653 | 0.423750 | 0.680675 | 0.001143 | 0.001298 | 0.001372 |
| has_trivial_move_assign_test.test | RUN | 0.124088 | 0.405171 | 0.650317 | 0.001191 | 0.001420 | 0.001236 |
| has_trivial_destructor_test.test | RUN | 0.123895 | 0.415891 | 0.686521 | 0.001200 | 0.001390 | 0.001202 |
| has_trivial_copy_test.test | RUN | 0.127648 | 0.441004 | 0.687937 | 0.001486 | 0.001383 | 0.001403 |
| has_trivial_constr_test.test | RUN | 0.127588 | 0.438856 | 0.710812 | 0.001349 | 0.001511 | 0.001370 |
| has_trivial_assign_test.test | RUN | 0.128814 | 0.443268 | 0.687141 | 0.001320 | 0.001381 | 0.001390 |
| has_right_shift_test.test | RUN | 0.188825 | 0.813760 | 1.593654 | 0.001274 | 0.001156 | 0.001238 |
| has_right_shift_assign_test.test | RUN | 0.179411 | 0.754557 | 1.472458 | 0.001185 | 0.001328 | 0.001176 |
| has_prefix_classes3_test.test | RUN | 0.132166 | 0.450471 | 0.724262 | 0.001378 | 0.001259 | 0.001265 |
| has_prefix_classes2_test.test | RUN | 0.137070 | 0.449136 | 0.713626 | 0.001133 | 0.001175 | 0.001399 |
| has_prefix_classes1_test.test | RUN | 0.137225 | 0.450510 | 0.730683 | 0.001276 | 0.001384 | 0.001342 |
| has_prefix_classes0_test.test | RUN | 0.134317 | 0.448236 | 0.722238 | 0.001055 | 0.001396 | 0.001376 |
| has_pre_increment_test.test | RUN | 0.185075 | 0.986464 | 1.484997 | 0.001217 | 0.001233 | 0.001100 |
| has_pre_decrement_test.test | RUN | 0.182705 | 0.986935 | 1.485962 | 0.001273 | 0.001252 | 0.001116 |
| has_postfix_classes3_test.test | RUN | 0.137815 | 0.450790 | 0.732918 | 0.001299 | 0.001172 | 0.001417 |
| has_postfix_classes2_test.test | RUN | 0.136676 | 0.445679 | 0.717284 | 0.001342 | 0.001192 | 0.001221 |
| has_postfix_classes1_test.test | RUN | 0.142211 | 0.457347 | 0.733001 | 0.001284 | 0.001363 | 0.001332 |
| has_postfix_classes0_test.test | RUN | 0.137224 | 0.454921 | 0.723586 | 0.001188 | 0.001207 | 0.001232 |
| has_post_increment_test.test | RUN | 0.183221 | 0.978939 | 1.504026 | 0.001288 | 0.001216 | 0.001127 |
| has_post_decrement_test.test | RUN | 0.181135 | 0.995708 | 1.494884 | 0.001212 | 0.001198 | 0.001174 |
| has_plus_test.test | RUN | 0.185390 | 0.759999 | 1.478593 | 0.001167 | 0.001272 | 0.001368 |
| has_plus_assign_test.test | RUN | 0.187520 | 0.766753 | 1.478140 | 0.001192 | 0.001177 | 0.001196 |
| has_operator_new_test.test | RUN | 0.124369 | 0.398821 | 0.665758 | 0.001499 | 0.001166 | 0.001219 |
| has_nothrow_destructor_test.test | RUN | 0.128017 | 0.448759 | 0.729736 | 0.001270 | 0.001308 | 0.001266 |
| has_nothrow_copy_test.test | RUN | 0.125104 | 0.417675 | 0.670234 | 0.001170 | 0.001302 | 0.001275 |
| has_nothrow_constr_test.test | RUN | 0.118736 | 0.412627 | 0.689254 | 0.001097 | 0.001184 | 0.001294 |
| has_nothrow_assign_test.test | RUN | 0.124210 | 0.409712 | 0.674421 | 0.001180 | 0.001403 | 0.001255 |
| has_not_equal_to_test.test | RUN | 0.187992 | 0.962979 | 1.479071 | 0.001288 | 0.001375 | 0.001209 |
| has_negate_test.test | RUN | 0.183330 | 0.732142 | 1.385080 | 0.001378 | 0.001330 | 0.001430 |
| has_multiplies_test.test | RUN | 0.180957 | 0.743459 | 1.489851 | 0.001083 | 0.001127 | 0.001228 |
| has_multiplies_assign_test.test | RUN | 0.186029 | 0.744842 | 1.489321 | 0.001253 | 0.001414 | 0.001129 |
| has_modulus_test.test | RUN | 0.183998 | 0.759549 | 1.474429 | 0.001393 | 0.001142 | 0.001318 |
| has_modulus_assign_test.test | RUN | 0.182027 | 0.758809 | 1.455100 | 0.001325 | 0.001225 | 0.001455 |
| has_minus_test.test | RUN | 0.188033 | 0.765424 | 1.514233 | 0.001110 | 0.001340 | 0.001328 |
| has_minus_assign_test.test | RUN | 0.190615 | 0.766943 | 1.518636 | 0.001379 | 0.001348 | 0.001070 |
| has_logical_or_test.test | RUN | 0.184655 | 0.781109 | 1.480107 | 0.001206 | 0.001360 | 0.001374 |
| has_logical_not_test.test | RUN | 0.179069 | 0.747694 | 1.418554 | 0.001182 | 0.001350 | 0.001309 |
| has_logical_and_test.test | RUN | 0.181731 | 0.765642 | 1.502436 | 0.001046 | 0.001232 | 0.001362 |
| has_less_test.test | RUN | 0.184649 | 0.974435 | 1.507005 | 0.001206 | 0.001341 | 0.001311 |
| has_less_equal_test.test | RUN | 0.187685 | 0.968231 | 1.480009 | 0.001493 | 0.001504 | 0.001346 |
| has_left_shift_test.test | RUN | 0.201419 | 0.973992 | 1.820044 | 0.001099 | 0.001321 | 0.001368 |
| has_left_shift_assign_test.test | RUN | 0.182398 | 0.754205 | 1.491658 | 0.001285 | 0.001534 | 0.001263 |
| has_greater_test.test | RUN | 0.186821 | 0.967196 | 1.507581 | 0.001216 | 0.001369 | 0.001144 |
| has_greater_equal_test.test | RUN | 0.188119 | 0.997709 | 1.427427 | 0.001187 | 0.001345 | 0.001421 |
| has_equal_to_test.test | RUN | 0.185862 | 0.999030 | 1.515179 | 0.001188 | 0.001489 | 0.001114 |
| has_divides_test.test | RUN | 0.180869 | 0.758670 | 1.440244 | 0.001345 | 0.001420 | 0.001130 |
| has_divides_assign_test.test | RUN | 0.188050 | 0.748579 | 1.469607 | 0.001302 | 0.001331 | 0.001109 |
| has_dereference_test.test | RUN | 0.180961 | 0.751384 | 1.372884 | 0.001608 | 0.001238 | 0.001218 |
| has_complement_test.test | RUN | 0.180950 | 0.967735 | 1.490101 | 0.001194 | 0.001378 | 0.001380 |
| has_bit_xor_test.test | RUN | 0.182531 | 0.765357 | 1.434218 | 0.001172 | 0.001354 | 0.001364 |
| has_bit_xor_assign_test.test | RUN | 0.183809 | 0.752469 | 1.476436 | 0.001284 | 0.001281 | 0.001232 |
| has_bit_or_test.test | RUN | 0.182040 | 0.756349 | 1.427103 | 0.001580 | 0.001391 | 0.001274 |
| has_bit_or_assign_test.test | RUN | 0.181525 | 0.769450 | 1.490373 | 0.001273 | 0.001401 | 0.001246 |
| has_bit_and_test.test | RUN | 0.181991 | 0.754695 | 1.431462 | 0.001275 | 0.001265 | 0.001203 |
| has_bit_and_assign_test.test | RUN | 0.179039 | 0.751767 | 1.484086 | 0.001223 | 0.001478 | 0.001126 |
| has_binary_classes9_test.test | RUN | 0.197474 | 0.907677 | 1.639637 | 0.001172 | 0.001408 | 0.001310 |
| has_binary_classes8_test.test | RUN | 0.199652 | 0.900317 | 1.684591 | 0.001185 | 0.001365 | 0.001441 |
| has_binary_classes7_test.test | RUN | 0.200945 | 0.898913 | 1.683502 | 0.001115 | 0.001270 | 0.001129 |
| has_binary_classes6_test.test | RUN | 0.199584 | 0.877145 | 1.657583 | 0.001188 | 0.001434 | 0.001178 |
| has_binary_classes5_test.test | RUN | 0.201823 | 0.889216 | 1.651893 | 0.001499 | 0.001485 | 0.001424 |
| has_binary_classes4_test.test | RUN | 0.196450 | 0.903526 | 1.681259 | 0.001270 | 0.001449 | 0.001392 |
| has_binary_classes3_test.test | RUN | 0.197703 | 0.911098 | 1.681653 | 0.001112 | 0.001312 | 0.000979 |
| has_binary_classes2_test.test | RUN | 0.202109 | 0.924406 | 1.622255 | 0.001230 | 0.001400 | 0.001195 |
| has_binary_classes1_test.test | RUN | 0.199269 | 0.899660 | 1.636931 | 0.001176 | 0.001288 | 0.001401 |
| has_binary_classes0_test.test | RUN | 0.202487 | 0.917353 | 1.636382 | 0.001128 | 0.001009 | 0.001276 |
| function_traits_test.test | RUN | 0.090624 | 0.235941 | 0.339832 | 0.001191 | 0.001218 | 0.001240 |
| floating_point_promotion_test.test | RUN | 0.090001 | 0.229504 | 0.321332 | 0.001406 | 0.001459 | 0.000938 |
| extent_test.test | RUN | 0.090845 | 0.238927 | 0.347446 | 0.001334 | 0.001364 | 0.001246 |
| enable_if_test.test | RUN | 0.083149 | 0.204058 | 0.258267 | 0.001238 | 0.001343 | 0.001140 |
| disjunction_test.test | RUN | 0.083284 | 0.210907 | 0.276212 | 0.001120 | 0.001364 | 0.001194 |
| detected_test.test | RUN | 0.085816 | 0.200206 | 0.261481 | 0.001173 | 0.001276 | 0.001200 |
| detected_or_test.test | RUN | 0.087872 | 0.213950 | 0.275091 | 0.001145 | 0.001306 | 0.001121 |
| decay_test.test | RUN | 0.223982 | 0.816945 | 1.555789 | 0.001231 | 0.001340 | 0.001225 |
| cxx14_aliases_test.test | RUN | 0.141469 | 0.304144 | 0.428318 | 0.001189 | 0.001340 | 0.001218 |
| copy_reference_test.test | RUN | 0.089113 | 0.215587 | 0.281698 | 0.001231 | 0.001227 | 0.001372 |
| copy_cv_test.test | RUN | 0.092647 | 0.222301 | 0.314430 | 0.000965 | 0.001439 | 0.001218 |
| copy_cv_ref_test.test | RUN | 0.124666 | 0.370767 | 0.640284 | 0.001114 | 0.001314 | 0.001196 |
| conjunction_test.test | RUN | 0.085485 | 0.210178 | 0.285658 | 0.001354 | 0.001197 | 0.001204 |
| conditional_test.test | RUN | 0.086152 | 0.211629 | 0.282686 | 0.001159 | 0.001234 | 0.001148 |
| common_type_test.test | RUN | 0.116235 | 0.323617 | 0.531486 | 0.001192 | 0.001237 | 0.001403 |
| common_type_sfinae_test.test | RUN | 0.088308 | 0.201341 | 0.255221 | 0.001397 | 0.001175 | 0.001166 |
| common_type_sfinae2_test.test | RUN | 0.087848 | 0.212043 | 0.284348 | 0.001105 | 0.001315 | 0.001134 |
| common_type_6_test.test | RUN | 0.091024 | 0.215128 | 0.293648 | 0.001158 | 0.001254 | 0.001257 |
| common_type_5_test.test | RUN | 0.090601 | 0.217527 | 0.289532 | 0.001254 | 0.001319 | 0.001221 |
| common_type_4_test.test | RUN | 0.095775 | 0.236706 | 0.338385 | 0.001265 | 0.001391 | 0.001118 |
| common_type_3_test.test | RUN | 0.087169 | 0.197181 | 0.262339 | 0.001224 | 0.001068 | 0.001139 |
| common_type_2_test.test | RUN | 0.117424 | 0.318594 | 0.525363 | 0.001123 | 0.001257 | 0.001081 |
| alignment_of_test.test | RUN | 0.094584 | 0.254770 | 0.352683 | 0.001165 | 0.001274 | 0.001220 |
| alignment_of_a2_test.test | RUN | 0.095490 | 0.254966 | 0.350139 | 0.001316 | 0.001192 | 0.001271 |
| aligned_storage_test.test | RUN | 0.096232 | 0.250617 | 0.325063 | 0.001472 | 0.001293 | 0.001224 |
| aligned_storage_empy_test.test | RUN | 0.113166 | 0.284282 | 0.435979 | 0.001283 | 0.001439 | 0.001229 |
| aligned_storage_a2_test.test | RUN | 0.098115 | 0.249602 | 0.318039 | 0.001398 | 0.001412 | 0.001356 |
| add_volatile_test.test | RUN | 0.201096 | 0.717918 | 1.516470 | 0.001290 | 0.001173 | 0.001028 |
| add_rvalue_reference_test.test | RUN | 0.226422 | 0.796158 | 1.670179 | 0.001109 | 0.001113 | 0.001259 |
| add_reference_test.test | RUN | 0.219717 | 0.803005 | 1.735370 | 0.001126 | 0.001439 | 0.001263 |
| add_pointer_test.test | RUN | 0.140415 | 0.457409 | 0.886863 | 0.001165 | 0.001193 | 0.001379 |
| add_lvalue_reference_test.test | RUN | 0.222800 | 0.807908 | 1.652988 | 0.001278 | 0.001321 | 0.001257 |
| add_cv_test.test | RUN | 0.206264 | 0.737863 | 1.591806 | 0.001163 | 0.001145 | 0.001160 |
| add_const_test.test | RUN | 0.209102 | 0.739177 | 1.587679 | 0.001193 | 0.001098 | 0.001227 |
| is_virtual_base_of_fail.test | COMPILE_FAIL | 0.079348 | 0.195386 | 0.258321 | — | — | — |
| is_stateless_fail.test | COMPILE_FAIL | 0.086735 | 0.198844 | 0.265931 | — | — | — |
| is_polymorphic_fail.test | COMPILE_FAIL | 0.078733 | 0.188013 | 0.251137 | — | — | — |
| is_nothrow_move_constructible_fail.test | COMPILE_FAIL | 0.080259 | 0.189962 | 0.249572 | — | — | — |
| is_nothrow_move_assignable_fail.test | COMPILE_FAIL | 0.080594 | 0.191829 | 0.245679 | — | — | — |
| is_list_constructible_fail.test | COMPILE_FAIL | 0.080878 | 0.188824 | 0.242652 | — | — | — |
| is_empty_fail.test | COMPILE_FAIL | 0.080356 | 0.192454 | 0.246510 | — | — | — |
| is_destructible_fail.test | COMPILE_FAIL | 0.079563 | 0.191800 | 0.245333 | — | — | — |
| is_default_constructible_fail.test | COMPILE_FAIL | 0.079210 | 0.191506 | 0.247779 | — | — | — |
| is_copy_constructible_fail.test | COMPILE_FAIL | 0.079847 | 0.190048 | 0.247421 | — | — | — |
| is_copy_assignable_fail.test | COMPILE_FAIL | 0.080519 | 0.189752 | 0.248116 | — | — | — |
| is_convertible_fail.test | COMPILE_FAIL | 0.080854 | 0.189371 | 0.246560 | — | — | — |
| is_convertible2_fail.test | COMPILE_FAIL | 0.081718 | 0.194723 | 0.250555 | — | — | — |
| is_constructible_fail.test | COMPILE_FAIL | 0.080642 | 0.185820 | 0.248244 | — | — | — |
| is_base_of_fail.test | COMPILE_FAIL | 0.080518 | 0.190717 | 0.246974 | — | — | — |
| is_assignable_fail.test | COMPILE_FAIL | 0.079393 | 0.184375 | 0.245611 | — | — | — |
| has_nothrow_destruct_fail.test | COMPILE_FAIL | 0.079288 | 0.184567 | 0.247501 | — | — | — |
| has_nothrow_copy_fail.test | COMPILE_FAIL | 0.080677 | 0.193723 | 0.252649 | — | — | — |
| has_nothrow_cons_fail.test | COMPILE_FAIL | 0.081078 | 0.191845 | 0.248277 | — | — | — |
| has_nothrow_assign_fail.test | COMPILE_FAIL | 0.079808 | 0.192012 | 0.248641 | — | — | — |
| common_type_fail.test | COMPILE_FAIL | 0.079875 | 0.190925 | 0.250533 | — | — | — |
| common_type2_fail.test | COMPILE_FAIL | 0.081654 | 0.191247 | 0.247314 | — | — | — |
| has_nothrow_assign_test_no_intrinsics.test | RUN | 0.126206 | 0.405326 | 0.687124 | 0.001250 | 0.001333 | 0.001276 |
| has_nothrow_constr_test_no_intrinsics.test | RUN | 0.118554 | 0.409274 | 0.672790 | 0.001244 | 0.001216 | 0.001270 |
| has_nothrow_copy_test_no_intrinsics.test | RUN | 0.122043 | 0.408505 | 0.674467 | 0.001045 | 0.001168 | 0.000872 |
| is_nothrow_move_assignable_test_no_intrinsics.test | RUN | 0.123124 | 0.400848 | 0.667889 | 0.000888 | 0.000965 | 0.000877 |
| is_nothrow_move_constructible_test_no_intrinsics.test | RUN | 0.080742 | 0.316664 | 0.399228 | 0.000953 | 0.000879 | 0.000869 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.997× | 0.998×, 0.997× | 0.993× |
| clang | 1.029× | 1.028×, 1.030× | 0.992× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| add_const_test.test | 10 | 0.000798s | 0.000799s | 0.000808s | byte equality observed |
| add_cv_test.test | 10 | 0.000815s | 0.000787s | 0.000816s | byte equality observed |
| add_lvalue_reference_test.test | 10 | 0.000809s | 0.000791s | 0.000805s | byte equality observed |
| add_pointer_test.test | 10 | 0.000806s | 0.000792s | 0.000785s | byte equality observed |
| add_reference_test.test | 10 | 0.000814s | 0.000803s | 0.000787s | byte equality observed |
| add_rvalue_reference_test.test | 10 | 0.000782s | 0.000824s | 0.000799s | byte equality observed |
| add_volatile_test.test | 10 | 0.000781s | 0.000819s | 0.000790s | byte equality observed |
| aligned_storage_a2_test.test | 10 | 0.000831s | 0.000850s | 0.000848s | byte equality observed |
| aligned_storage_empy_test.test | 10 | 0.000810s | 0.000803s | 0.000797s | byte equality observed |
| aligned_storage_test.test | 10 | 0.000842s | 0.000822s | 0.000840s | byte equality observed |
| alignment_of_a2_test.test | 10 | 0.000792s | 0.000804s | 0.000811s | byte equality observed |
| alignment_of_test.test | 10 | 0.000815s | 0.000804s | 0.000779s | byte equality observed |
| common_type_2_test.test | 10 | 0.000797s | 0.000778s | 0.000783s | byte equality observed |
| common_type_3_test.test | 10 | 0.000803s | 0.000792s | 0.000796s | byte equality observed |
| common_type_4_test.test | 10 | 0.000788s | 0.000815s | 0.000784s | byte equality observed |
| common_type_5_test.test | 10 | 0.000798s | 0.000795s | 0.000786s | byte equality observed |
| common_type_6_test.test | 10 | 0.000782s | 0.000801s | 0.000829s | byte equality observed |
| common_type_sfinae2_test.test | 10 | 0.000795s | 0.000812s | 0.000772s | byte equality observed |
| common_type_sfinae_test.test | 10 | 0.000791s | 0.000806s | 0.000776s | byte equality observed |
| common_type_test.test | 10 | 0.000785s | 0.000812s | 0.000796s | byte equality observed |
| conditional_test.test | 10 | 0.000792s | 0.000795s | 0.000780s | byte equality observed |
| conjunction_test.test | 10 | 0.000812s | 0.000804s | 0.000800s | byte equality observed |
| copy_cv_ref_test.test | 10 | 0.000797s | 0.000787s | 0.000805s | byte equality observed |
| copy_cv_test.test | 10 | 0.000800s | 0.000781s | 0.000822s | byte equality observed |
| copy_reference_test.test | 10 | 0.000803s | 0.000779s | 0.000822s | byte equality observed |
| cxx14_aliases_test.test | 10 | 0.000771s | 0.000778s | 0.000804s | byte equality observed |
| decay_test.test | 10 | 0.000796s | 0.000822s | 0.000804s | byte equality observed |
| detected_or_test.test | 10 | 0.000801s | 0.000797s | 0.000797s | byte equality observed |
| detected_test.test | 10 | 0.000795s | 0.000800s | 0.000789s | byte equality observed |
| disjunction_test.test | 10 | 0.000787s | 0.000804s | 0.000785s | byte equality observed |
| enable_if_test.test | 10 | 0.000776s | 0.000795s | 0.000784s | byte equality observed |
| extent_test.test | 10 | 0.000802s | 0.000815s | 0.000792s | byte equality observed |
| floating_point_promotion_test.test | 10 | 0.000781s | 0.000800s | 0.000790s | byte equality observed |
| function_traits_test.test | 10 | 0.000804s | 0.000781s | 0.000786s | byte equality observed |
| has_binary_classes0_test.test | 10 | 0.000792s | 0.000789s | 0.000788s | byte equality observed |
| has_binary_classes1_test.test | 10 | 0.000810s | 0.000799s | 0.000809s | byte equality observed |
| has_binary_classes2_test.test | 10 | 0.000804s | 0.000802s | 0.000804s | byte equality observed |
| has_binary_classes3_test.test | 10 | 0.000789s | 0.000797s | 0.000827s | byte equality observed |
| has_binary_classes4_test.test | 10 | 0.000789s | 0.000778s | 0.000799s | byte equality observed |
| has_binary_classes5_test.test | 10 | 0.000777s | 0.000781s | 0.000800s | byte equality observed |
| has_binary_classes6_test.test | 10 | 0.000805s | 0.000791s | 0.000809s | byte equality observed |
| has_binary_classes7_test.test | 10 | 0.000800s | 0.000811s | 0.000796s | byte equality observed |
| has_binary_classes8_test.test | 10 | 0.000807s | 0.000808s | 0.000810s | byte equality observed |
| has_binary_classes9_test.test | 10 | 0.000810s | 0.000779s | 0.000788s | byte equality observed |
| has_bit_and_assign_test.test | 10 | 0.000799s | 0.000778s | 0.000786s | byte equality observed |
| has_bit_and_test.test | 10 | 0.000801s | 0.000810s | 0.000808s | byte equality observed |
| has_bit_or_assign_test.test | 10 | 0.000776s | 0.000807s | 0.000799s | byte equality observed |
| has_bit_or_test.test | 10 | 0.000791s | 0.000799s | 0.000799s | byte equality observed |
| has_bit_xor_assign_test.test | 10 | 0.000792s | 0.000807s | 0.000804s | byte equality observed |
| has_bit_xor_test.test | 10 | 0.000785s | 0.000778s | 0.000812s | byte equality observed |
| has_complement_test.test | 10 | 0.000809s | 0.000811s | 0.000805s | byte equality observed |
| has_dereference_test.test | 10 | 0.000799s | 0.000804s | 0.000804s | byte equality observed |
| has_divides_assign_test.test | 10 | 0.000789s | 0.000797s | 0.000816s | byte equality observed |
| has_divides_test.test | 10 | 0.000789s | 0.000804s | 0.000794s | byte equality observed |
| has_equal_to_test.test | 10 | 0.000799s | 0.000794s | 0.000796s | byte equality observed |
| has_greater_equal_test.test | 10 | 0.000805s | 0.000779s | 0.000791s | byte equality observed |
| has_greater_test.test | 10 | 0.000812s | 0.000816s | 0.000777s | byte equality observed |
| has_left_shift_assign_test.test | 10 | 0.000792s | 0.000785s | 0.000813s | byte equality observed |
| has_left_shift_test.test | 10 | 0.000798s | 0.000800s | 0.000792s | byte equality observed |
| has_less_equal_test.test | 10 | 0.000777s | 0.000792s | 0.000774s | byte equality observed |
| has_less_test.test | 10 | 0.000798s | 0.000797s | 0.000791s | byte equality observed |
| has_logical_and_test.test | 10 | 0.000801s | 0.000777s | 0.000804s | byte equality observed |
| has_logical_not_test.test | 10 | 0.000797s | 0.000776s | 0.000799s | byte equality observed |
| has_logical_or_test.test | 10 | 0.000824s | 0.000797s | 0.000800s | byte equality observed |
| has_minus_assign_test.test | 10 | 0.000816s | 0.000795s | 0.000799s | byte equality observed |
| has_minus_test.test | 10 | 0.000782s | 0.000812s | 0.000805s | byte equality observed |
| has_modulus_assign_test.test | 10 | 0.000794s | 0.000778s | 0.000789s | byte equality observed |
| has_modulus_test.test | 10 | 0.000791s | 0.000799s | 0.000781s | byte equality observed |
| has_multiplies_assign_test.test | 10 | 0.000792s | 0.000811s | 0.000814s | byte equality observed |
| has_multiplies_test.test | 10 | 0.000808s | 0.000799s | 0.000794s | byte equality observed |
| has_negate_test.test | 10 | 0.000831s | 0.000784s | 0.000804s | byte equality observed |
| has_not_equal_to_test.test | 10 | 0.000810s | 0.000790s | 0.000803s | byte equality observed |
| has_nothrow_assign_test.test | 10 | 0.000814s | 0.000814s | 0.000784s | byte equality observed |
| has_nothrow_assign_test_no_intrinsics.test | 10 | 0.000825s | 0.000794s | 0.000789s | byte equality observed |
| has_nothrow_constr_test.test | 10 | 0.000805s | 0.000789s | 0.000782s | byte equality observed |
| has_nothrow_constr_test_no_intrinsics.test | 10 | 0.000805s | 0.000775s | 0.000799s | byte equality observed |
| has_nothrow_copy_test.test | 10 | 0.000798s | 0.000793s | 0.000790s | byte equality observed |
| has_nothrow_copy_test_no_intrinsics.test | 10 | 0.000803s | 0.000836s | 0.000803s | byte equality observed |
| has_nothrow_destructor_test.test | 10 | 0.000775s | 0.000813s | 0.000814s | byte equality observed |
| has_operator_new_test.test | 10 | 0.000784s | 0.000792s | 0.000829s | byte equality observed |
| has_plus_assign_test.test | 10 | 0.000781s | 0.000782s | 0.000810s | byte equality observed |
| has_plus_test.test | 10 | 0.000812s | 0.000786s | 0.000811s | byte equality observed |
| has_post_decrement_test.test | 10 | 0.000787s | 0.000790s | 0.000797s | byte equality observed |
| has_post_increment_test.test | 10 | 0.000825s | 0.000795s | 0.000815s | byte equality observed |
| has_postfix_classes0_test.test | 10 | 0.000811s | 0.000813s | 0.000814s | byte equality observed |
| has_postfix_classes1_test.test | 10 | 0.000814s | 0.000837s | 0.000795s | byte equality observed |
| has_postfix_classes2_test.test | 10 | 0.000807s | 0.000815s | 0.000804s | byte equality observed |
| has_postfix_classes3_test.test | 10 | 0.000802s | 0.000796s | 0.000814s | byte equality observed |
| has_pre_decrement_test.test | 10 | 0.000801s | 0.000805s | 0.000806s | byte equality observed |
| has_pre_increment_test.test | 10 | 0.000800s | 0.000779s | 0.000798s | byte equality observed |
| has_prefix_classes0_test.test | 10 | 0.000796s | 0.000800s | 0.000780s | byte equality observed |
| has_prefix_classes1_test.test | 10 | 0.000791s | 0.000804s | 0.000802s | byte equality observed |
| has_prefix_classes2_test.test | 10 | 0.000808s | 0.000798s | 0.000784s | byte equality observed |
| has_prefix_classes3_test.test | 10 | 0.000809s | 0.000776s | 0.000811s | byte equality observed |
| has_right_shift_assign_test.test | 10 | 0.000800s | 0.000799s | 0.000800s | byte equality observed |
| has_right_shift_test.test | 10 | 0.000821s | 0.000769s | 0.000815s | byte equality observed |
| has_trivial_assign_test.test | 10 | 0.000825s | 0.000809s | 0.000843s | byte equality observed |
| has_trivial_constr_test.test | 10 | 0.000830s | 0.000791s | 0.000840s | native test oracle; output varies |
| has_trivial_copy_test.test | 10 | 0.000840s | 0.000826s | 0.000849s | native test oracle; output varies |
| has_trivial_destructor_test.test | 10 | 0.000801s | 0.000784s | 0.000798s | byte equality observed |
| has_trivial_move_assign_test.test | 10 | 0.000786s | 0.000790s | 0.000802s | byte equality observed |
| has_trivial_move_constructor_test.test | 10 | 0.000783s | 0.000767s | 0.000811s | byte equality observed |
| has_unary_minus_test.test | 10 | 0.000796s | 0.000769s | 0.000787s | byte equality observed |
| has_unary_plus_test.test | 10 | 0.000793s | 0.000796s | 0.000817s | byte equality observed |
| has_virtual_destructor_test.test | 10 | 0.000805s | 0.000800s | 0.000816s | byte equality observed |
| integral_constant_test.test | 10 | 0.000370s | 0.000367s | 0.000800s | byte equality observed |
| is_abstract_test.test | 10 | 0.000797s | 0.000795s | 0.000761s | byte equality observed |
| is_arithmetic_test.test | 10 | 0.000800s | 0.000817s | 0.000785s | byte equality observed |
| is_array_test.test | 10 | 0.000803s | 0.000796s | 0.000803s | byte equality observed |
| is_assignable_test.test | 10 | 0.000798s | 0.000801s | 0.000807s | byte equality observed |
| is_base_and_derived_test.test | 10 | 0.000793s | 0.000779s | 0.000830s | byte equality observed |
| is_base_of_test.test | 10 | 0.000804s | 0.000777s | 0.000794s | byte equality observed |
| is_bounded_array_test.test | 10 | 0.000821s | 0.000800s | 0.000806s | byte equality observed |
| is_class_test.test | 10 | 0.000821s | 0.000821s | 0.000800s | byte equality observed |
| is_complete_test.test | 10 | 0.000798s | 0.000795s | 0.000791s | byte equality observed |
| is_complex_test.test | 10 | 0.000791s | 0.000802s | 0.000784s | byte equality observed |
| is_compound_test.test | 10 | 0.000793s | 0.000781s | 0.000778s | byte equality observed |
| is_const_test.test | 10 | 0.000807s | 0.000787s | 0.000810s | byte equality observed |
| is_constructible_test.test | 10 | 0.000811s | 0.000764s | 0.000805s | byte equality observed |
| is_convertible_test.test | 10 | 0.000806s | 0.000767s | 0.000812s | byte equality observed |
| is_copy_assignable_test.test | 10 | 0.000804s | 0.000760s | 0.000790s | byte equality observed |
| is_copy_constructible_test.test | 10 | 0.000795s | 0.000775s | 0.000801s | byte equality observed |
| is_default_constr_test.test | 10 | 0.000799s | 0.000787s | 0.000817s | byte equality observed |
| is_destructible_test.test | 10 | 0.000784s | 0.000804s | 0.000820s | byte equality observed |
| is_detected_exact_test.test | 10 | 0.000781s | 0.000814s | 0.000824s | byte equality observed |
| is_detected_test.test | 10 | 0.000798s | 0.000802s | 0.000794s | byte equality observed |
| is_empty_test.test | 10 | 0.000794s | 0.000793s | 0.000807s | byte equality observed |
| is_enum_test.test | 10 | 0.000774s | 0.000797s | 0.000795s | byte equality observed |
| is_final_test.test | 10 | 0.000785s | 0.000799s | 0.000798s | byte equality observed |
| is_float_test.test | 10 | 0.000784s | 0.000813s | 0.000798s | byte equality observed |
| is_floating_point_test.test | 10 | 0.000787s | 0.000797s | 0.000794s | byte equality observed |
| is_function_test.test | 10 | 0.000807s | 0.000801s | 0.000790s | byte equality observed |
| is_fundamental_test.test | 10 | 0.000796s | 0.000779s | 0.000775s | byte equality observed |
| is_integral_test.test | 10 | 0.000782s | 0.000794s | 0.000815s | byte equality observed |
| is_list_constructible_test.test | 10 | 0.000790s | 0.000806s | 0.000807s | byte equality observed |
| is_lvalue_reference_test.test | 10 | 0.000762s | 0.000787s | 0.000804s | byte equality observed |
| is_member_func_test.test | 10 | 0.000796s | 0.000822s | 0.000810s | byte equality observed |
| is_member_obj_test.test | 10 | 0.000788s | 0.000799s | 0.000789s | byte equality observed |
| is_member_pointer_test.test | 10 | 0.000787s | 0.000793s | 0.000821s | byte equality observed |
| is_noncopyable_test.test | 10 | 0.000799s | 0.000809s | 0.000763s | byte equality observed |
| is_nothrow_move_assignable_test.test | 10 | 0.000802s | 0.000778s | 0.000766s | byte equality observed |
| is_nothrow_move_assignable_test_no_intrinsics.test | 10 | 0.000796s | 0.000797s | 0.000785s | byte equality observed |
| is_nothrow_move_constructible_test.test | 10 | 0.000782s | 0.000814s | 0.000789s | byte equality observed |
| is_nothrow_move_constructible_test_no_intrinsics.test | 10 | 0.000792s | 0.000814s | 0.000790s | byte equality observed |
| is_nothrow_swappable_test.test | 10 | 0.000784s | 0.000794s | 0.000792s | byte equality observed |
| is_object_test.test | 10 | 0.000758s | 0.000792s | 0.000808s | byte equality observed |
| is_pod_test.test | 10 | 0.000773s | 0.000774s | 0.000816s | byte equality observed |
| is_pointer_test.test | 10 | 0.000772s | 0.000792s | 0.000807s | byte equality observed |
| is_polymorphic_test.test | 10 | 0.000789s | 0.000809s | 0.000812s | byte equality observed |
| is_reference_test.test | 10 | 0.000778s | 0.000808s | 0.000799s | byte equality observed |
| is_rvalue_reference_test.test | 10 | 0.000801s | 0.000786s | 0.000802s | byte equality observed |
| is_same_test.test | 10 | 0.000794s | 0.000782s | 0.000810s | byte equality observed |
| is_scalar_test.test | 10 | 0.000786s | 0.000776s | 0.000811s | byte equality observed |
| is_scoped_enum_test.test | 10 | 0.000790s | 0.000770s | 0.000806s | byte equality observed |
| is_signed_test.test | 10 | 0.000781s | 0.000794s | 0.000807s | byte equality observed |
| is_stateless_test.test | 10 | 0.000813s | 0.000813s | 0.000821s | byte equality observed |
| is_swappable_test.test | 10 | 0.000814s | 0.000812s | 0.000804s | byte equality observed |
| is_trivially_copyable_test.test | 10 | 0.000818s | 0.000791s | 0.000818s | byte equality observed |
| is_unbounded_array_test.test | 10 | 0.000817s | 0.000821s | 0.000816s | byte equality observed |
| is_union_test.test | 10 | 0.000773s | 0.000810s | 0.000826s | byte equality observed |
| is_unscoped_enum_test.test | 10 | 0.000783s | 0.000785s | 0.000810s | byte equality observed |
| is_unsigned_test.test | 10 | 0.000778s | 0.000765s | 0.000791s | byte equality observed |
| is_virtual_base_of_test.test | 10 | 0.000794s | 0.000804s | 0.000809s | byte equality observed |
| is_void_test.test | 10 | 0.000805s | 0.000813s | 0.000777s | byte equality observed |
| is_volatile_test.test | 10 | 0.000790s | 0.000807s | 0.000797s | byte equality observed |
| make_signed_test.test | 10 | 0.000810s | 0.000809s | 0.000796s | byte equality observed |
| make_unsigned_test.test | 10 | 0.000815s | 0.000816s | 0.000796s | byte equality observed |
| make_void_test.test | 10 | 0.000803s | 0.000802s | 0.000801s | byte equality observed |
| mpl_interop_test1.test | 10 | 0.000375s | 0.000367s | 0.000793s | byte equality observed |
| mpl_interop_test2.test | 10 | 0.000368s | 0.000379s | 0.000802s | byte equality observed |
| mpl_interop_test3.test | 10 | 0.000362s | 0.000366s | 0.000818s | byte equality observed |
| negation_test.test | 10 | 0.000776s | 0.000803s | 0.000806s | byte equality observed |
| promote_basic_test.test | 10 | 0.000371s | 0.000370s | 0.000809s | byte equality observed |
| promote_enum_msvc_bug_test.test | 10 | 0.000370s | 0.000369s | 0.000834s | byte equality observed |
| promote_enum_test.test | 10 | 0.000376s | 0.000376s | 0.000820s | byte equality observed |
| promote_mpl_test.test | 10 | 0.000366s | 0.000362s | 0.000789s | byte equality observed |
| rank_test.test | 10 | 0.000793s | 0.000797s | 0.000763s | byte equality observed |
| remove_all_extents_test.test | 10 | 0.000793s | 0.000794s | 0.000807s | byte equality observed |
| remove_bounds_test.test | 10 | 0.000799s | 0.000807s | 0.000791s | byte equality observed |
| remove_const_test.test | 10 | 0.000788s | 0.000804s | 0.000800s | byte equality observed |
| remove_cv_ref_test.test | 10 | 0.000798s | 0.000800s | 0.000803s | byte equality observed |
| remove_cv_test.test | 10 | 0.000798s | 0.000793s | 0.000805s | byte equality observed |
| remove_extent_test.test | 10 | 0.000790s | 0.000772s | 0.000796s | byte equality observed |
| remove_pointer_test.test | 10 | 0.000782s | 0.000779s | 0.000821s | byte equality observed |
| remove_reference_test.test | 10 | 0.000789s | 0.000770s | 0.000823s | byte equality observed |
| remove_volatile_test.test | 10 | 0.000780s | 0.000762s | 0.000813s | byte equality observed |
| tricky_abstract_type_test.test | 10 | 0.000796s | 0.000792s | 0.000798s | byte equality observed |
| tricky_add_pointer_test.test | 10 | 0.000805s | 0.000790s | 0.000796s | byte equality observed |
| tricky_function_type_test.test | 10 | 0.000799s | 0.000776s | 0.000769s | byte equality observed |
| tricky_incomplete_type_test.test | 10 | 0.000809s | 0.000785s | 0.000761s | byte equality observed |
| tricky_is_enum_test.test | 10 | 0.000794s | 0.000764s | 0.000783s | byte equality observed |
| tricky_partial_spec_test.test | 10 | 0.000790s | 0.000789s | 0.000800s | byte equality observed |
| tricky_rvalue_test.test | 10 | 0.000825s | 0.000811s | 0.000820s | byte equality observed |
| type_identity_test.test | 10 | 0.000797s | 0.000805s | 0.000797s | byte equality observed |
| type_traits_test.test | 10 | 0.000371s | 0.000387s | 0.000794s | byte equality observed |
| type_with_alignment_test.test | 10 | 0.000842s | 0.000851s | 0.000862s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
