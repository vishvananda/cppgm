# libs/type_traits/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| type_with_alignment_test.test | RUN | 0.095130 | 0.279201 | 0.369512 | 0.001298 | 0.001290 | 0.001128 |
| type_traits_test.test | RUN | 0.130046 | 0.281775 | 0.369861 | 0.000479 | 0.000459 | 0.001032 |
| type_identity_test.test | RUN | 0.248778 | 0.963999 | 1.929062 | 0.001253 | 0.001270 | 0.001089 |
| tricky_rvalue_test.test | RUN | 0.085954 | 0.223304 | 0.295311 | 0.001261 | 0.001196 | 0.000966 |
| tricky_partial_spec_test.test | RUN | 0.109106 | 0.313752 | 0.455073 | 0.001139 | 0.001283 | 0.001011 |
| tricky_is_enum_test.test | RUN | 0.085375 | 0.208133 | 0.265171 | 0.001202 | 0.001188 | 0.000928 |
| tricky_incomplete_type_test.test | RUN | 0.138732 | 0.319683 | 0.449346 | 0.001133 | 0.001211 | 0.001042 |
| tricky_function_type_test.test | RUN | 0.115821 | 0.342551 | 0.509650 | 0.001146 | 0.001291 | 0.001056 |
| tricky_add_pointer_test.test | RUN | 0.172342 | 0.576017 | 1.114571 | 0.001165 | 0.001397 | 0.001071 |
| tricky_abstract_type_test.test | RUN | 0.089212 | 0.211262 | 0.278799 | 0.001152 | 0.001242 | 0.001076 |
| remove_volatile_test.test | RUN | 0.224293 | 0.832241 | 1.729857 | 0.001217 | 0.001427 | 0.001088 |
| remove_reference_test.test | RUN | 0.231680 | 0.869604 | 1.810791 | 0.001241 | 0.001308 | 0.001069 |
| remove_pointer_test.test | RUN | 0.242885 | 0.917675 | 1.906500 | 0.001551 | 0.001273 | 0.001132 |
| remove_extent_test.test | RUN | 0.229213 | 0.875737 | 1.840399 | 0.001286 | 0.001333 | 0.001033 |
| remove_cv_test.test | RUN | 0.226968 | 0.873916 | 1.824393 | 0.001264 | 0.001381 | 0.001187 |
| remove_cv_ref_test.test | RUN | 0.479525 | 2.163717 | 4.418136 | 0.001156 | 0.001138 | 0.001123 |
| remove_const_test.test | RUN | 0.223231 | 0.831497 | 1.764607 | 0.001459 | 0.001259 | 0.001144 |
| remove_bounds_test.test | RUN | 0.232701 | 0.881627 | 1.832127 | 0.001246 | 0.001214 | 0.001098 |
| remove_all_extents_test.test | RUN | 0.234671 | 0.879906 | 1.731042 | 0.000999 | 0.001297 | 0.001099 |
| rank_test.test | RUN | 0.090791 | 0.217528 | 0.297700 | 0.001367 | 0.001300 | 0.001069 |
| promote_mpl_test.test | RUN | 0.077024 | 0.192860 | 0.207412 | 0.000486 | 0.000470 | 0.001031 |
| promote_enum_test.test | RUN | 0.017461 | 0.046867 | 0.050959 | 0.000443 | 0.000496 | 0.001045 |
| promote_enum_msvc_bug_test.test | RUN | 0.015072 | 0.039955 | 0.042444 | 0.000481 | 0.000472 | 0.001041 |
| promote_basic_test.test | RUN | 0.019486 | 0.052296 | 0.048208 | 0.000527 | 0.000511 | 0.001012 |
| negation_test.test | RUN | 0.086814 | 0.209973 | 0.269254 | 0.001159 | 0.001246 | 0.001041 |
| mpl_interop_test3.test | RUN | 0.071466 | 0.182355 | 0.188399 | 0.000468 | 0.000462 | 0.001098 |
| mpl_interop_test2.test | RUN | 0.024727 | 0.051440 | 0.052984 | 0.000511 | 0.000494 | 0.001050 |
| mpl_interop_test1.test | RUN | 0.014664 | 0.037633 | 0.037057 | 0.000521 | 0.000492 | 0.001094 |
| make_void_test.test | RUN | 0.089539 | 0.210753 | 0.294886 | 0.001349 | 0.001287 | 0.001089 |
| make_unsigned_test.test | RUN | 0.105036 | 0.289374 | 0.401590 | 0.001253 | 0.001228 | 0.001141 |
| make_signed_test.test | RUN | 0.101404 | 0.289252 | 0.407285 | 0.001158 | 0.001313 | 0.001037 |
| is_volatile_test.test | RUN | 0.095959 | 0.244546 | 0.341839 | 0.001253 | 0.001145 | 0.001110 |
| is_void_test.test | RUN | 0.089739 | 0.227036 | 0.309584 | 0.001144 | 0.001353 | 0.001049 |
| is_virtual_base_of_test.test | RUN | 0.099487 | 0.289640 | 0.432812 | 0.001337 | 0.001139 | 0.001081 |
| is_unsigned_test.test | RUN | 0.092436 | 0.236789 | 0.327026 | 0.001160 | 0.000995 | 0.001064 |
| is_unscoped_enum_test.test | RUN | 0.093745 | 0.212747 | 0.276048 | 0.001143 | 0.001186 | 0.001106 |
| is_union_test.test | RUN | 0.093153 | 0.271032 | 0.385030 | 0.001205 | 0.001157 | 0.001194 |
| is_unbounded_array_test.test | RUN | 0.089934 | 0.227651 | 0.310244 | 0.001114 | 0.001144 | 0.001100 |
| is_trivially_copyable_test.test | RUN | 0.144899 | 0.475638 | 0.780750 | 0.001445 | 0.001224 | 0.001045 |
| is_swappable_test.test | RUN | 0.123457 | 0.353797 | 0.575164 | 0.001170 | 0.001181 | 0.001016 |
| is_stateless_test.test | RUN | 0.132255 | 0.411072 | 0.653997 | 0.001274 | 0.001216 | 0.001172 |
| is_signed_test.test | RUN | 0.089996 | 0.240064 | 0.326561 | 0.001152 | 0.001293 | 0.000968 |
| is_scoped_enum_test.test | RUN | 0.093150 | 0.212633 | 0.276613 | 0.001418 | 0.001221 | 0.001132 |
| is_scalar_test.test | RUN | 0.119887 | 0.368610 | 0.566846 | 0.001112 | 0.001143 | 0.001228 |
| is_same_test.test | RUN | 0.088816 | 0.223852 | 0.296481 | 0.001347 | 0.001219 | 0.001159 |
| is_rvalue_reference_test.test | RUN | 0.091584 | 0.248085 | 0.357212 | 0.001148 | 0.001241 | 0.001132 |
| is_reference_test.test | RUN | 0.097277 | 0.259461 | 0.348904 | 0.001198 | 0.001175 | 0.001102 |
| is_polymorphic_test.test | RUN | 0.098211 | 0.265862 | 0.390481 | 0.001203 | 0.001301 | 0.001106 |
| is_pointer_test.test | RUN | 0.096648 | 0.260803 | 0.388552 | 0.001262 | 0.001138 | 0.001111 |
| is_pod_test.test | RUN | 0.123776 | 0.418221 | 0.688519 | 0.001428 | 0.001354 | 0.001147 |
| is_object_test.test | RUN | 0.087727 | 0.218467 | 0.289939 | 0.001156 | 0.001199 | 0.001172 |
| is_nothrow_swappable_test.test | RUN | 0.127580 | 0.390645 | 0.637800 | 0.001203 | 0.001316 | 0.001159 |
| is_nothrow_move_constructible_test.test | RUN | 0.128116 | 0.406777 | 0.662364 | 0.001312 | 0.001313 | 0.001276 |
| is_nothrow_move_assignable_test.test | RUN | 0.122851 | 0.405714 | 0.664726 | 0.001174 | 0.001222 | 0.001129 |
| is_noncopyable_test.test | RUN | 0.089663 | 0.225130 | 0.297787 | 0.001090 | 0.001266 | 0.001163 |
| is_member_pointer_test.test | RUN | 0.093353 | 0.215549 | 0.307713 | 0.001152 | 0.001387 | 0.001114 |
| is_member_obj_test.test | RUN | 0.092413 | 0.226442 | 0.317621 | 0.001398 | 0.001389 | 0.001076 |
| is_member_func_test.test | RUN | 0.093109 | 0.244966 | 0.337877 | 0.001196 | 0.001335 | 0.001140 |
| is_lvalue_reference_test.test | RUN | 0.095310 | 0.256571 | 0.355276 | 0.001160 | 0.001311 | 0.001066 |
| is_list_constructible_test.test | RUN | 0.111731 | 0.299254 | 0.398754 | 0.001261 | 0.001054 | 0.001160 |
| is_integral_test.test | RUN | 0.112075 | 0.353939 | 0.555098 | 0.001401 | 0.001170 | 0.001067 |
| is_fundamental_test.test | RUN | 0.111802 | 0.361097 | 0.579011 | 0.001104 | 0.001189 | 0.001142 |
| is_function_test.test | RUN | 0.092453 | 0.243796 | 0.333492 | 0.001266 | 0.001287 | 0.001259 |
| is_floating_point_test.test | RUN | 0.100138 | 0.253031 | 0.368206 | 0.001298 | 0.001250 | 0.001086 |
| is_float_test.test | RUN | 0.094623 | 0.260536 | 0.371390 | 0.001402 | 0.001433 | 0.001094 |
| is_final_test.test | RUN | 0.096052 | 0.262294 | 0.381441 | 0.001140 | 0.001237 | 0.001105 |
| is_enum_test.test | RUN | 0.088996 | 0.215794 | 0.295716 | 0.001184 | 0.001196 | 0.000995 |
| is_empty_test.test | RUN | 0.098944 | 0.239492 | 0.328560 | 0.001288 | 0.001291 | 0.001066 |
| is_detected_test.test | RUN | 0.089860 | 0.208638 | 0.265568 | 0.001328 | 0.001192 | 0.001164 |
| is_detected_exact_test.test | RUN | 0.084693 | 0.207460 | 0.273886 | 0.001384 | 0.001313 | 0.001106 |
| is_destructible_test.test | RUN | 0.118571 | 0.400294 | 0.634983 | 0.001112 | 0.001288 | 0.001079 |
| is_default_constr_test.test | RUN | 0.125989 | 0.420763 | 0.654342 | 0.001202 | 0.001169 | 0.001060 |
| is_copy_constructible_test.test | RUN | 0.131457 | 0.444853 | 0.688794 | 0.001672 | 0.001146 | 0.001264 |
| is_copy_assignable_test.test | RUN | 0.128587 | 0.424930 | 0.681570 | 0.001114 | 0.001194 | 0.001174 |
| is_convertible_test.test | RUN | 0.119847 | 0.384388 | 0.564327 | 0.001204 | 0.001357 | 0.001072 |
| is_constructible_test.test | RUN | 0.101697 | 0.280519 | 0.391707 | 0.001178 | 0.001454 | 0.001074 |
| is_const_test.test | RUN | 0.092863 | 0.238217 | 0.330386 | 0.001262 | 0.001224 | 0.001110 |
| is_compound_test.test | RUN | 0.085670 | 0.210766 | 0.267840 | 0.001151 | 0.001242 | 0.001094 |
| is_complex_test.test | RUN | 0.115732 | 0.277694 | 0.372906 | 0.001065 | 0.001376 | 0.001093 |
| is_complete_test.test | RUN | 0.103848 | 0.288814 | 0.424744 | 0.001079 | 0.001235 | 0.001073 |
| is_class_test.test | RUN | 0.094882 | 0.250201 | 0.357638 | 0.001128 | 0.001053 | 0.001064 |
| is_bounded_array_test.test | RUN | 0.091541 | 0.226766 | 0.298237 | 0.001263 | 0.001248 | 0.001100 |
| is_base_of_test.test | RUN | 0.096453 | 0.251234 | 0.348684 | 0.001245 | 0.001271 | 0.001109 |
| is_base_and_derived_test.test | RUN | 0.096781 | 0.247271 | 0.344620 | 0.001300 | 0.001137 | 0.001147 |
| is_assignable_test.test | RUN | 0.112593 | 0.346018 | 0.538910 | 0.001219 | 0.001231 | 0.001121 |
| is_array_test.test | RUN | 0.092233 | 0.236968 | 0.332265 | 0.001212 | 0.001293 | 0.001102 |
| is_arithmetic_test.test | RUN | 0.113073 | 0.354125 | 0.541998 | 0.001118 | 0.001470 | 0.001128 |
| is_abstract_test.test | RUN | 0.199549 | 0.951676 | 2.029892 | 0.001223 | 0.001471 | 0.001134 |
| integral_constant_test.test | RUN | 0.013875 | 0.038207 | 0.038876 | 0.000433 | 0.000528 | 0.001057 |
| has_virtual_destructor_test.test | RUN | 0.099104 | 0.284735 | 0.390242 | 0.001155 | 0.001415 | 0.001138 |
| has_unary_plus_test.test | RUN | 0.187879 | 1.019072 | 1.484565 | 0.001230 | 0.001357 | 0.001455 |
| has_unary_minus_test.test | RUN | 0.184618 | 1.014553 | 1.445078 | 0.001144 | 0.001226 | 0.001158 |
| has_trivial_move_constructor_test.test | RUN | 0.128262 | 0.413680 | 0.698325 | 0.001159 | 0.001213 | 0.001115 |
| has_trivial_move_assign_test.test | RUN | 0.126963 | 0.421384 | 0.654722 | 0.001209 | 0.001278 | 0.001240 |
| has_trivial_destructor_test.test | RUN | 0.124604 | 0.419900 | 0.696965 | 0.001250 | 0.001194 | 0.001228 |
| has_trivial_copy_test.test | RUN | 0.128181 | 0.446153 | 0.713112 | 0.001167 | 0.001426 | 0.001282 |
| has_trivial_constr_test.test | RUN | 0.130507 | 0.450958 | 0.705476 | 0.001154 | 0.001356 | 0.001194 |
| has_trivial_assign_test.test | RUN | 0.129834 | 0.440414 | 0.697605 | 0.001272 | 0.001433 | 0.001208 |
| has_right_shift_test.test | RUN | 0.197957 | 0.791519 | 1.613291 | 0.001353 | 0.001292 | 0.001400 |
| has_right_shift_assign_test.test | RUN | 0.185920 | 0.776216 | 1.493711 | 0.000973 | 0.001239 | 0.001095 |
| has_prefix_classes3_test.test | RUN | 0.138917 | 0.458397 | 0.724507 | 0.001628 | 0.001369 | 0.001237 |
| has_prefix_classes2_test.test | RUN | 0.141455 | 0.441248 | 0.709677 | 0.001357 | 0.001336 | 0.001190 |
| has_prefix_classes1_test.test | RUN | 0.141786 | 0.452719 | 0.734279 | 0.001321 | 0.001282 | 0.001305 |
| has_prefix_classes0_test.test | RUN | 0.140887 | 0.451445 | 0.720797 | 0.001356 | 0.001264 | 0.001190 |
| has_pre_increment_test.test | RUN | 0.190533 | 0.984515 | 1.520724 | 0.001372 | 0.001154 | 0.001166 |
| has_pre_decrement_test.test | RUN | 0.191641 | 0.983965 | 1.499228 | 0.001153 | 0.001165 | 0.001083 |
| has_postfix_classes3_test.test | RUN | 0.137071 | 0.454681 | 0.738263 | 0.001377 | 0.001307 | 0.001268 |
| has_postfix_classes2_test.test | RUN | 0.135500 | 0.452502 | 0.719265 | 0.001138 | 0.001186 | 0.001210 |
| has_postfix_classes1_test.test | RUN | 0.136407 | 0.459081 | 0.745114 | 0.001145 | 0.001246 | 0.001141 |
| has_postfix_classes0_test.test | RUN | 0.136108 | 0.457157 | 0.729346 | 0.001118 | 0.001288 | 0.001161 |
| has_post_increment_test.test | RUN | 0.180958 | 0.982127 | 1.573918 | 0.001390 | 0.001196 | 0.001272 |
| has_post_decrement_test.test | RUN | 0.183882 | 0.982893 | 1.569696 | 0.001191 | 0.001324 | 0.001317 |
| has_plus_test.test | RUN | 0.186075 | 0.761573 | 1.483655 | 0.001362 | 0.001297 | 0.001317 |
| has_plus_assign_test.test | RUN | 0.190442 | 0.764193 | 1.471746 | 0.001216 | 0.001149 | 0.001304 |
| has_operator_new_test.test | RUN | 0.125619 | 0.401363 | 0.669148 | 0.001390 | 0.001264 | 0.001351 |
| has_nothrow_destructor_test.test | RUN | 0.130705 | 0.443774 | 0.727051 | 0.001236 | 0.001231 | 0.001093 |
| has_nothrow_copy_test.test | RUN | 0.125652 | 0.414228 | 0.674006 | 0.001128 | 0.001384 | 0.001169 |
| has_nothrow_constr_test.test | RUN | 0.122881 | 0.415819 | 0.641394 | 0.001216 | 0.001241 | 0.001138 |
| has_nothrow_assign_test.test | RUN | 0.128941 | 0.402784 | 0.688730 | 0.001354 | 0.001439 | 0.001238 |
| has_not_equal_to_test.test | RUN | 0.190015 | 0.994590 | 1.498272 | 0.001197 | 0.001207 | 0.001342 |
| has_negate_test.test | RUN | 0.179317 | 0.747457 | 1.435810 | 0.001295 | 0.001196 | 0.001346 |
| has_multiplies_test.test | RUN | 0.194916 | 0.759979 | 1.462384 | 0.001149 | 0.001215 | 0.001294 |
| has_multiplies_assign_test.test | RUN | 0.194260 | 0.757003 | 1.431475 | 0.001287 | 0.001456 | 0.001374 |
| has_modulus_test.test | RUN | 0.187818 | 0.763584 | 1.442536 | 0.001360 | 0.001175 | 0.001231 |
| has_modulus_assign_test.test | RUN | 0.186169 | 0.771966 | 1.487367 | 0.001210 | 0.001143 | 0.001372 |
| has_minus_test.test | RUN | 0.190389 | 0.782113 | 1.485437 | 0.001111 | 0.001223 | 0.001191 |
| has_minus_assign_test.test | RUN | 0.197118 | 0.776911 | 1.475449 | 0.001252 | 0.001294 | 0.001154 |
| has_logical_or_test.test | RUN | 0.186195 | 0.766536 | 1.462141 | 0.001187 | 0.001241 | 0.001212 |
| has_logical_not_test.test | RUN | 0.182156 | 0.746945 | 1.446091 | 0.001147 | 0.001159 | 0.001164 |
| has_logical_and_test.test | RUN | 0.186795 | 0.766318 | 1.478660 | 0.001102 | 0.001193 | 0.001270 |
| has_less_test.test | RUN | 0.182870 | 0.961399 | 1.465086 | 0.001391 | 0.001331 | 0.001147 |
| has_less_equal_test.test | RUN | 0.185082 | 0.976976 | 1.469724 | 0.001208 | 0.001130 | 0.001150 |
| has_left_shift_test.test | RUN | 0.205088 | 0.989708 | 1.860690 | 0.001244 | 0.001328 | 0.000915 |
| has_left_shift_assign_test.test | RUN | 0.187475 | 0.774337 | 1.485052 | 0.001222 | 0.001404 | 0.001326 |
| has_greater_test.test | RUN | 0.187585 | 0.966376 | 1.464043 | 0.001315 | 0.001415 | 0.001206 |
| has_greater_equal_test.test | RUN | 0.187929 | 1.007966 | 1.467008 | 0.001144 | 0.001518 | 0.001246 |
| has_equal_to_test.test | RUN | 0.185220 | 0.997073 | 1.525715 | 0.001305 | 0.001178 | 0.001058 |
| has_divides_test.test | RUN | 0.182029 | 0.760139 | 1.498994 | 0.001106 | 0.001286 | 0.000973 |
| has_divides_assign_test.test | RUN | 0.185919 | 0.760373 | 1.444770 | 0.001198 | 0.001269 | 0.001083 |
| has_dereference_test.test | RUN | 0.184296 | 0.750752 | 1.386932 | 0.001210 | 0.001367 | 0.001190 |
| has_complement_test.test | RUN | 0.182026 | 1.002540 | 1.499309 | 0.001180 | 0.001476 | 0.001060 |
| has_bit_xor_test.test | RUN | 0.181013 | 0.773313 | 1.489008 | 0.001292 | 0.001475 | 0.001058 |
| has_bit_xor_assign_test.test | RUN | 0.187622 | 0.772801 | 1.455755 | 0.001141 | 0.001410 | 0.001258 |
| has_bit_or_test.test | RUN | 0.181818 | 0.777185 | 1.443491 | 0.001200 | 0.001444 | 0.001293 |
| has_bit_or_assign_test.test | RUN | 0.183534 | 0.793047 | 1.555140 | 0.001111 | 0.001419 | 0.001187 |
| has_bit_and_test.test | RUN | 0.183479 | 0.782260 | 1.561700 | 0.001084 | 0.001344 | 0.001165 |
| has_bit_and_assign_test.test | RUN | 0.182140 | 0.768745 | 1.445356 | 0.001190 | 0.001396 | 0.001299 |
| has_binary_classes9_test.test | RUN | 0.198408 | 0.924572 | 1.654364 | 0.001063 | 0.001514 | 0.001156 |
| has_binary_classes8_test.test | RUN | 0.202166 | 0.933264 | 1.684623 | 0.001085 | 0.001571 | 0.001273 |
| has_binary_classes7_test.test | RUN | 0.196884 | 0.935471 | 1.655765 | 0.001037 | 0.001333 | 0.001180 |
| has_binary_classes6_test.test | RUN | 0.198951 | 0.893030 | 1.688901 | 0.001178 | 0.001487 | 0.001044 |
| has_binary_classes5_test.test | RUN | 0.199281 | 0.919255 | 1.664505 | 0.001155 | 0.001483 | 0.001276 |
| has_binary_classes4_test.test | RUN | 0.198035 | 0.944639 | 1.695307 | 0.000991 | 0.001248 | 0.001124 |
| has_binary_classes3_test.test | RUN | 0.196315 | 0.937145 | 1.639239 | 0.001156 | 0.001307 | 0.001294 |
| has_binary_classes2_test.test | RUN | 0.200070 | 0.932172 | 1.697177 | 0.001152 | 0.001406 | 0.001101 |
| has_binary_classes1_test.test | RUN | 0.199468 | 0.927385 | 1.657502 | 0.001105 | 0.001305 | 0.001306 |
| has_binary_classes0_test.test | RUN | 0.198184 | 0.936083 | 1.651722 | 0.001035 | 0.001148 | 0.001260 |
| function_traits_test.test | RUN | 0.091431 | 0.246325 | 0.352532 | 0.001321 | 0.001313 | 0.001262 |
| floating_point_promotion_test.test | RUN | 0.090289 | 0.238607 | 0.327199 | 0.001335 | 0.001300 | 0.001128 |
| extent_test.test | RUN | 0.091034 | 0.243856 | 0.334040 | 0.001318 | 0.001328 | 0.001121 |
| enable_if_test.test | RUN | 0.084370 | 0.206500 | 0.270824 | 0.001044 | 0.001149 | 0.001295 |
| disjunction_test.test | RUN | 0.086131 | 0.213533 | 0.283753 | 0.001071 | 0.001322 | 0.001136 |
| detected_test.test | RUN | 0.086166 | 0.200873 | 0.262566 | 0.001289 | 0.001479 | 0.001155 |
| detected_or_test.test | RUN | 0.085894 | 0.215621 | 0.282090 | 0.001215 | 0.000902 | 0.001297 |
| decay_test.test | RUN | 0.222994 | 0.816138 | 1.610405 | 0.001092 | 0.001408 | 0.001230 |
| cxx14_aliases_test.test | RUN | 0.138095 | 0.309517 | 0.435994 | 0.001309 | 0.001234 | 0.001061 |
| copy_reference_test.test | RUN | 0.084087 | 0.210819 | 0.285400 | 0.001127 | 0.001286 | 0.001119 |
| copy_cv_test.test | RUN | 0.088003 | 0.224727 | 0.297305 | 0.001121 | 0.001294 | 0.001283 |
| copy_cv_ref_test.test | RUN | 0.126777 | 0.368393 | 0.680362 | 0.001157 | 0.001351 | 0.001165 |
| conjunction_test.test | RUN | 0.087159 | 0.213921 | 0.282014 | 0.001067 | 0.001291 | 0.001280 |
| conditional_test.test | RUN | 0.087359 | 0.207970 | 0.272343 | 0.001099 | 0.001404 | 0.001177 |
| common_type_test.test | RUN | 0.118686 | 0.327754 | 0.532242 | 0.001139 | 0.001321 | 0.001187 |
| common_type_sfinae_test.test | RUN | 0.089239 | 0.204958 | 0.266110 | 0.001299 | 0.001146 | 0.001017 |
| common_type_sfinae2_test.test | RUN | 0.088979 | 0.219976 | 0.271306 | 0.001206 | 0.001197 | 0.001122 |
| common_type_6_test.test | RUN | 0.088362 | 0.220599 | 0.292101 | 0.001070 | 0.001433 | 0.001106 |
| common_type_5_test.test | RUN | 0.095748 | 0.218556 | 0.292550 | 0.001216 | 0.001595 | 0.001138 |
| common_type_4_test.test | RUN | 0.094206 | 0.239757 | 0.333563 | 0.001021 | 0.001248 | 0.001085 |
| common_type_3_test.test | RUN | 0.082707 | 0.206323 | 0.255429 | 0.001216 | 0.001138 | 0.001299 |
| common_type_2_test.test | RUN | 0.116182 | 0.326393 | 0.516134 | 0.001153 | 0.001512 | 0.000998 |
| alignment_of_test.test | RUN | 0.095815 | 0.264295 | 0.351125 | 0.001181 | 0.001290 | 0.001146 |
| alignment_of_a2_test.test | RUN | 0.093319 | 0.264133 | 0.349656 | 0.001248 | 0.001354 | 0.001200 |
| aligned_storage_test.test | RUN | 0.095892 | 0.257008 | 0.324431 | 0.001196 | 0.001385 | 0.001168 |
| aligned_storage_empy_test.test | RUN | 0.107260 | 0.293212 | 0.430052 | 0.001088 | 0.001373 | 0.001189 |
| aligned_storage_a2_test.test | RUN | 0.097195 | 0.255068 | 0.323163 | 0.001155 | 0.001584 | 0.001162 |
| add_volatile_test.test | RUN | 0.196799 | 0.727212 | 1.484022 | 0.001310 | 0.001301 | 0.001075 |
| add_rvalue_reference_test.test | RUN | 0.222437 | 0.817202 | 1.668495 | 0.001127 | 0.001210 | 0.001138 |
| add_reference_test.test | RUN | 0.219287 | 0.805217 | 1.685494 | 0.001050 | 0.001411 | 0.001193 |
| add_pointer_test.test | RUN | 0.139640 | 0.457295 | 0.882353 | 0.001218 | 0.001267 | 0.001108 |
| add_lvalue_reference_test.test | RUN | 0.205634 | 0.799019 | 1.674348 | 0.001059 | 0.001204 | 0.001123 |
| add_cv_test.test | RUN | 0.197731 | 0.745344 | 1.534378 | 0.001210 | 0.001382 | 0.001154 |
| add_const_test.test | RUN | 0.209291 | 0.759099 | 1.562154 | 0.001232 | 0.001248 | 0.001216 |
| is_virtual_base_of_fail.test | COMPILE_FAIL | 0.077860 | 0.200837 | 0.259945 | — | — | — |
| is_stateless_fail.test | COMPILE_FAIL | 0.086018 | 0.199318 | 0.265963 | — | — | — |
| is_polymorphic_fail.test | COMPILE_FAIL | 0.082622 | 0.179293 | 0.244867 | — | — | — |
| is_nothrow_move_constructible_fail.test | COMPILE_FAIL | 0.080566 | 0.192207 | 0.252179 | — | — | — |
| is_nothrow_move_assignable_fail.test | COMPILE_FAIL | 0.080879 | 0.191644 | 0.250496 | — | — | — |
| is_list_constructible_fail.test | COMPILE_FAIL | 0.080534 | 0.187769 | 0.240485 | — | — | — |
| is_empty_fail.test | COMPILE_FAIL | 0.082082 | 0.189599 | 0.248216 | — | — | — |
| is_destructible_fail.test | COMPILE_FAIL | 0.079166 | 0.189756 | 0.247901 | — | — | — |
| is_default_constructible_fail.test | COMPILE_FAIL | 0.080436 | 0.187465 | 0.249355 | — | — | — |
| is_copy_constructible_fail.test | COMPILE_FAIL | 0.080911 | 0.191254 | 0.244414 | — | — | — |
| is_copy_assignable_fail.test | COMPILE_FAIL | 0.080979 | 0.191593 | 0.248982 | — | — | — |
| is_convertible_fail.test | COMPILE_FAIL | 0.080308 | 0.189317 | 0.247234 | — | — | — |
| is_convertible2_fail.test | COMPILE_FAIL | 0.080071 | 0.191792 | 0.248837 | — | — | — |
| is_constructible_fail.test | COMPILE_FAIL | 0.081345 | 0.196331 | 0.247165 | — | — | — |
| is_base_of_fail.test | COMPILE_FAIL | 0.077511 | 0.189680 | 0.247043 | — | — | — |
| is_assignable_fail.test | COMPILE_FAIL | 0.078267 | 0.190171 | 0.247839 | — | — | — |
| has_nothrow_destruct_fail.test | COMPILE_FAIL | 0.078075 | 0.190945 | 0.246379 | — | — | — |
| has_nothrow_copy_fail.test | COMPILE_FAIL | 0.080598 | 0.190490 | 0.248325 | — | — | — |
| has_nothrow_cons_fail.test | COMPILE_FAIL | 0.079795 | 0.194121 | 0.249512 | — | — | — |
| has_nothrow_assign_fail.test | COMPILE_FAIL | 0.080990 | 0.191844 | 0.249538 | — | — | — |
| common_type_fail.test | COMPILE_FAIL | 0.080145 | 0.189300 | 0.249863 | — | — | — |
| common_type2_fail.test | COMPILE_FAIL | 0.080507 | 0.194821 | 0.247334 | — | — | — |
| has_nothrow_assign_test_no_intrinsics.test | RUN | 0.124615 | 0.411252 | 0.685617 | 0.001046 | 0.001378 | 0.001131 |
| has_nothrow_constr_test_no_intrinsics.test | RUN | 0.119964 | 0.416299 | 0.673619 | 0.001256 | 0.001228 | 0.001154 |
| has_nothrow_copy_test_no_intrinsics.test | RUN | 0.121896 | 0.415282 | 0.677956 | 0.000935 | 0.000883 | 0.001021 |
| is_nothrow_move_assignable_test_no_intrinsics.test | RUN | 0.127802 | 0.412835 | 0.663387 | 0.000851 | 0.000921 | 0.000956 |
| is_nothrow_move_constructible_test_no_intrinsics.test | RUN | 0.081430 | 0.301941 | 0.391434 | 0.000859 | 0.000906 | 0.000833 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.999× | 0.996×, 1.002× | 1.007× |
| clang | 1.027× | 1.022×, 1.033× | 0.992× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| add_const_test.test | 10 | 0.000784s | 0.000766s | 0.000764s | byte equality observed |
| add_cv_test.test | 10 | 0.000774s | 0.000772s | 0.000784s | byte equality observed |
| add_lvalue_reference_test.test | 10 | 0.000769s | 0.000793s | 0.000798s | byte equality observed |
| add_pointer_test.test | 10 | 0.000766s | 0.000792s | 0.000800s | byte equality observed |
| add_reference_test.test | 10 | 0.000770s | 0.000796s | 0.000775s | byte equality observed |
| add_rvalue_reference_test.test | 10 | 0.000779s | 0.000788s | 0.000789s | byte equality observed |
| add_volatile_test.test | 10 | 0.000789s | 0.000791s | 0.000746s | byte equality observed |
| aligned_storage_a2_test.test | 10 | 0.000828s | 0.000810s | 0.000810s | byte equality observed |
| aligned_storage_empy_test.test | 10 | 0.000789s | 0.000773s | 0.000770s | byte equality observed |
| aligned_storage_test.test | 10 | 0.000837s | 0.000818s | 0.000827s | byte equality observed |
| alignment_of_a2_test.test | 10 | 0.000778s | 0.000813s | 0.000811s | byte equality observed |
| alignment_of_test.test | 10 | 0.000784s | 0.000766s | 0.000816s | byte equality observed |
| common_type_2_test.test | 10 | 0.000763s | 0.000762s | 0.000802s | byte equality observed |
| common_type_3_test.test | 10 | 0.000768s | 0.000779s | 0.000793s | byte equality observed |
| common_type_4_test.test | 10 | 0.000767s | 0.000790s | 0.000781s | byte equality observed |
| common_type_5_test.test | 10 | 0.000779s | 0.000755s | 0.000781s | byte equality observed |
| common_type_6_test.test | 10 | 0.000794s | 0.000746s | 0.000786s | byte equality observed |
| common_type_sfinae2_test.test | 10 | 0.000798s | 0.000795s | 0.000763s | byte equality observed |
| common_type_sfinae_test.test | 10 | 0.000788s | 0.000791s | 0.000777s | byte equality observed |
| common_type_test.test | 10 | 0.000780s | 0.000778s | 0.000766s | byte equality observed |
| conditional_test.test | 10 | 0.000773s | 0.000770s | 0.000782s | byte equality observed |
| conjunction_test.test | 10 | 0.000763s | 0.000757s | 0.000783s | byte equality observed |
| copy_cv_ref_test.test | 10 | 0.000764s | 0.000751s | 0.000789s | byte equality observed |
| copy_cv_test.test | 10 | 0.000759s | 0.000777s | 0.000781s | byte equality observed |
| copy_reference_test.test | 10 | 0.000776s | 0.000756s | 0.000743s | byte equality observed |
| cxx14_aliases_test.test | 10 | 0.000788s | 0.000779s | 0.000745s | byte equality observed |
| decay_test.test | 10 | 0.000793s | 0.000808s | 0.000768s | byte equality observed |
| detected_or_test.test | 10 | 0.000788s | 0.000795s | 0.000770s | byte equality observed |
| detected_test.test | 10 | 0.000771s | 0.000791s | 0.000785s | byte equality observed |
| disjunction_test.test | 10 | 0.000772s | 0.000761s | 0.000798s | byte equality observed |
| enable_if_test.test | 10 | 0.000765s | 0.000768s | 0.000786s | byte equality observed |
| extent_test.test | 10 | 0.000765s | 0.000738s | 0.000778s | byte equality observed |
| floating_point_promotion_test.test | 10 | 0.000788s | 0.000757s | 0.000797s | byte equality observed |
| function_traits_test.test | 10 | 0.000771s | 0.000777s | 0.000789s | byte equality observed |
| has_binary_classes0_test.test | 10 | 0.000776s | 0.000784s | 0.000786s | byte equality observed |
| has_binary_classes1_test.test | 10 | 0.000767s | 0.000783s | 0.000768s | byte equality observed |
| has_binary_classes2_test.test | 10 | 0.000754s | 0.000786s | 0.000763s | byte equality observed |
| has_binary_classes3_test.test | 10 | 0.000786s | 0.000754s | 0.000783s | byte equality observed |
| has_binary_classes4_test.test | 10 | 0.000770s | 0.000781s | 0.000777s | byte equality observed |
| has_binary_classes5_test.test | 10 | 0.000787s | 0.000770s | 0.000764s | byte equality observed |
| has_binary_classes6_test.test | 10 | 0.000761s | 0.000789s | 0.000779s | byte equality observed |
| has_binary_classes7_test.test | 10 | 0.000775s | 0.000765s | 0.000763s | byte equality observed |
| has_binary_classes8_test.test | 10 | 0.000756s | 0.000750s | 0.000758s | byte equality observed |
| has_binary_classes9_test.test | 10 | 0.000765s | 0.000762s | 0.000780s | byte equality observed |
| has_bit_and_assign_test.test | 10 | 0.000770s | 0.000746s | 0.000750s | byte equality observed |
| has_bit_and_test.test | 10 | 0.000785s | 0.000770s | 0.000786s | byte equality observed |
| has_bit_or_assign_test.test | 10 | 0.000802s | 0.000776s | 0.000767s | byte equality observed |
| has_bit_or_test.test | 10 | 0.000778s | 0.000783s | 0.000759s | byte equality observed |
| has_bit_xor_assign_test.test | 10 | 0.000783s | 0.000764s | 0.000767s | byte equality observed |
| has_bit_xor_test.test | 10 | 0.000789s | 0.000774s | 0.000768s | byte equality observed |
| has_complement_test.test | 10 | 0.000786s | 0.000787s | 0.000779s | byte equality observed |
| has_dereference_test.test | 10 | 0.000772s | 0.000799s | 0.000794s | byte equality observed |
| has_divides_assign_test.test | 10 | 0.000769s | 0.000790s | 0.000781s | byte equality observed |
| has_divides_test.test | 10 | 0.000791s | 0.000769s | 0.000773s | byte equality observed |
| has_equal_to_test.test | 10 | 0.000777s | 0.000757s | 0.000778s | byte equality observed |
| has_greater_equal_test.test | 10 | 0.000794s | 0.000785s | 0.000736s | byte equality observed |
| has_greater_test.test | 10 | 0.000808s | 0.000795s | 0.000755s | byte equality observed |
| has_left_shift_assign_test.test | 10 | 0.000783s | 0.000767s | 0.000779s | byte equality observed |
| has_left_shift_test.test | 10 | 0.000772s | 0.000780s | 0.000768s | byte equality observed |
| has_less_equal_test.test | 10 | 0.000756s | 0.000789s | 0.000770s | byte equality observed |
| has_less_test.test | 10 | 0.000767s | 0.000796s | 0.000778s | byte equality observed |
| has_logical_and_test.test | 10 | 0.000779s | 0.000788s | 0.000768s | byte equality observed |
| has_logical_not_test.test | 10 | 0.000791s | 0.000770s | 0.000772s | byte equality observed |
| has_logical_or_test.test | 10 | 0.000781s | 0.000761s | 0.000791s | byte equality observed |
| has_minus_assign_test.test | 10 | 0.000774s | 0.000770s | 0.000755s | byte equality observed |
| has_minus_test.test | 10 | 0.000782s | 0.000756s | 0.000785s | byte equality observed |
| has_modulus_assign_test.test | 10 | 0.000761s | 0.000767s | 0.000791s | byte equality observed |
| has_modulus_test.test | 10 | 0.000778s | 0.000760s | 0.000795s | byte equality observed |
| has_multiplies_assign_test.test | 10 | 0.000773s | 0.000779s | 0.000778s | byte equality observed |
| has_multiplies_test.test | 10 | 0.000765s | 0.000768s | 0.000766s | byte equality observed |
| has_negate_test.test | 10 | 0.000774s | 0.000760s | 0.000777s | byte equality observed |
| has_not_equal_to_test.test | 10 | 0.000784s | 0.000750s | 0.000764s | byte equality observed |
| has_nothrow_assign_test.test | 10 | 0.000785s | 0.000783s | 0.000782s | byte equality observed |
| has_nothrow_assign_test_no_intrinsics.test | 10 | 0.000775s | 0.000771s | 0.000745s | byte equality observed |
| has_nothrow_constr_test.test | 10 | 0.000764s | 0.000762s | 0.000754s | byte equality observed |
| has_nothrow_constr_test_no_intrinsics.test | 10 | 0.000782s | 0.000772s | 0.000776s | byte equality observed |
| has_nothrow_copy_test.test | 10 | 0.000770s | 0.000761s | 0.000808s | byte equality observed |
| has_nothrow_copy_test_no_intrinsics.test | 10 | 0.000775s | 0.000752s | 0.000816s | byte equality observed |
| has_nothrow_destructor_test.test | 10 | 0.000776s | 0.000750s | 0.000816s | byte equality observed |
| has_operator_new_test.test | 10 | 0.000784s | 0.000754s | 0.000792s | byte equality observed |
| has_plus_assign_test.test | 10 | 0.000784s | 0.000752s | 0.000770s | byte equality observed |
| has_plus_test.test | 10 | 0.000779s | 0.000771s | 0.000775s | byte equality observed |
| has_post_decrement_test.test | 10 | 0.000776s | 0.000769s | 0.000744s | byte equality observed |
| has_post_increment_test.test | 10 | 0.000768s | 0.000794s | 0.000758s | byte equality observed |
| has_postfix_classes0_test.test | 10 | 0.000773s | 0.000782s | 0.000791s | byte equality observed |
| has_postfix_classes1_test.test | 10 | 0.000787s | 0.000798s | 0.000768s | byte equality observed |
| has_postfix_classes2_test.test | 10 | 0.000775s | 0.000798s | 0.000779s | byte equality observed |
| has_postfix_classes3_test.test | 10 | 0.000776s | 0.000751s | 0.000805s | byte equality observed |
| has_pre_decrement_test.test | 10 | 0.000784s | 0.000760s | 0.000805s | byte equality observed |
| has_pre_increment_test.test | 10 | 0.000765s | 0.000754s | 0.000812s | byte equality observed |
| has_prefix_classes0_test.test | 10 | 0.000772s | 0.000790s | 0.000803s | byte equality observed |
| has_prefix_classes1_test.test | 10 | 0.000792s | 0.000793s | 0.000785s | byte equality observed |
| has_prefix_classes2_test.test | 10 | 0.000784s | 0.000775s | 0.000770s | byte equality observed |
| has_prefix_classes3_test.test | 10 | 0.000773s | 0.000768s | 0.000766s | byte equality observed |
| has_right_shift_assign_test.test | 10 | 0.000774s | 0.000745s | 0.000785s | byte equality observed |
| has_right_shift_test.test | 10 | 0.000787s | 0.000763s | 0.000769s | byte equality observed |
| has_trivial_assign_test.test | 10 | 0.000793s | 0.000780s | 0.000810s | byte equality observed |
| has_trivial_constr_test.test | 10 | 0.000801s | 0.000780s | 0.000793s | native test oracle; output varies |
| has_trivial_copy_test.test | 10 | 0.000816s | 0.000788s | 0.000805s | native test oracle; output varies |
| has_trivial_destructor_test.test | 10 | 0.000779s | 0.000797s | 0.000775s | byte equality observed |
| has_trivial_move_assign_test.test | 10 | 0.000780s | 0.000752s | 0.000756s | byte equality observed |
| has_trivial_move_constructor_test.test | 10 | 0.000768s | 0.000790s | 0.000769s | byte equality observed |
| has_unary_minus_test.test | 10 | 0.000768s | 0.000787s | 0.000742s | byte equality observed |
| has_unary_plus_test.test | 10 | 0.000779s | 0.000793s | 0.000766s | byte equality observed |
| has_virtual_destructor_test.test | 10 | 0.000772s | 0.000799s | 0.000758s | byte equality observed |
| integral_constant_test.test | 10 | 0.000369s | 0.000367s | 0.000780s | byte equality observed |
| is_abstract_test.test | 10 | 0.000765s | 0.000763s | 0.000796s | byte equality observed |
| is_arithmetic_test.test | 10 | 0.000768s | 0.000755s | 0.000810s | byte equality observed |
| is_array_test.test | 10 | 0.000784s | 0.000750s | 0.000800s | byte equality observed |
| is_assignable_test.test | 10 | 0.000762s | 0.000789s | 0.000778s | byte equality observed |
| is_base_and_derived_test.test | 10 | 0.000772s | 0.000790s | 0.000760s | byte equality observed |
| is_base_of_test.test | 10 | 0.000764s | 0.000796s | 0.000777s | byte equality observed |
| is_bounded_array_test.test | 10 | 0.000773s | 0.000763s | 0.000762s | byte equality observed |
| is_class_test.test | 10 | 0.000766s | 0.000768s | 0.000767s | byte equality observed |
| is_complete_test.test | 10 | 0.000781s | 0.000753s | 0.000789s | byte equality observed |
| is_complex_test.test | 10 | 0.000803s | 0.000762s | 0.000787s | byte equality observed |
| is_compound_test.test | 10 | 0.000768s | 0.000791s | 0.000804s | byte equality observed |
| is_const_test.test | 10 | 0.000783s | 0.000790s | 0.000801s | byte equality observed |
| is_constructible_test.test | 10 | 0.000782s | 0.000763s | 0.000818s | byte equality observed |
| is_convertible_test.test | 10 | 0.000750s | 0.000753s | 0.000781s | byte equality observed |
| is_copy_assignable_test.test | 10 | 0.000787s | 0.000760s | 0.000796s | byte equality observed |
| is_copy_constructible_test.test | 10 | 0.000777s | 0.000773s | 0.000797s | byte equality observed |
| is_default_constr_test.test | 10 | 0.000777s | 0.000777s | 0.000802s | byte equality observed |
| is_destructible_test.test | 10 | 0.000795s | 0.000768s | 0.000785s | byte equality observed |
| is_detected_exact_test.test | 10 | 0.000769s | 0.000796s | 0.000800s | byte equality observed |
| is_detected_test.test | 10 | 0.000758s | 0.000795s | 0.000767s | byte equality observed |
| is_empty_test.test | 10 | 0.000765s | 0.000794s | 0.000761s | byte equality observed |
| is_enum_test.test | 10 | 0.000758s | 0.000764s | 0.000777s | byte equality observed |
| is_final_test.test | 10 | 0.000779s | 0.000747s | 0.000789s | byte equality observed |
| is_float_test.test | 10 | 0.000760s | 0.000783s | 0.000772s | byte equality observed |
| is_floating_point_test.test | 10 | 0.000777s | 0.000786s | 0.000754s | byte equality observed |
| is_function_test.test | 10 | 0.000774s | 0.000790s | 0.000780s | byte equality observed |
| is_fundamental_test.test | 10 | 0.000773s | 0.000766s | 0.000785s | byte equality observed |
| is_integral_test.test | 10 | 0.000789s | 0.000789s | 0.000771s | byte equality observed |
| is_list_constructible_test.test | 10 | 0.000783s | 0.000757s | 0.000784s | byte equality observed |
| is_lvalue_reference_test.test | 10 | 0.000769s | 0.000767s | 0.000785s | byte equality observed |
| is_member_func_test.test | 10 | 0.000785s | 0.000765s | 0.000784s | byte equality observed |
| is_member_obj_test.test | 10 | 0.000770s | 0.000761s | 0.000795s | byte equality observed |
| is_member_pointer_test.test | 10 | 0.000773s | 0.000785s | 0.000806s | byte equality observed |
| is_noncopyable_test.test | 10 | 0.000781s | 0.000820s | 0.000801s | byte equality observed |
| is_nothrow_move_assignable_test.test | 10 | 0.000775s | 0.000779s | 0.000774s | byte equality observed |
| is_nothrow_move_assignable_test_no_intrinsics.test | 10 | 0.000792s | 0.000804s | 0.000785s | byte equality observed |
| is_nothrow_move_constructible_test.test | 10 | 0.000776s | 0.000805s | 0.000804s | byte equality observed |
| is_nothrow_move_constructible_test_no_intrinsics.test | 10 | 0.000761s | 0.000754s | 0.000818s | byte equality observed |
| is_nothrow_swappable_test.test | 10 | 0.000771s | 0.000743s | 0.000812s | byte equality observed |
| is_object_test.test | 10 | 0.000763s | 0.000769s | 0.000795s | byte equality observed |
| is_pod_test.test | 10 | 0.000798s | 0.000756s | 0.000769s | byte equality observed |
| is_pointer_test.test | 10 | 0.000780s | 0.000762s | 0.000785s | byte equality observed |
| is_polymorphic_test.test | 10 | 0.000782s | 0.000769s | 0.000799s | byte equality observed |
| is_reference_test.test | 10 | 0.000777s | 0.000773s | 0.000766s | byte equality observed |
| is_rvalue_reference_test.test | 10 | 0.000767s | 0.000777s | 0.000782s | byte equality observed |
| is_same_test.test | 10 | 0.000784s | 0.000774s | 0.000770s | byte equality observed |
| is_scalar_test.test | 10 | 0.000762s | 0.000761s | 0.000801s | byte equality observed |
| is_scoped_enum_test.test | 10 | 0.000805s | 0.000745s | 0.000786s | byte equality observed |
| is_signed_test.test | 10 | 0.000762s | 0.000794s | 0.000798s | byte equality observed |
| is_stateless_test.test | 10 | 0.000764s | 0.000801s | 0.000822s | byte equality observed |
| is_swappable_test.test | 10 | 0.000793s | 0.000800s | 0.000784s | byte equality observed |
| is_trivially_copyable_test.test | 10 | 0.000796s | 0.000811s | 0.000794s | byte equality observed |
| is_unbounded_array_test.test | 10 | 0.000776s | 0.000763s | 0.000770s | byte equality observed |
| is_union_test.test | 10 | 0.000761s | 0.000755s | 0.000803s | byte equality observed |
| is_unscoped_enum_test.test | 10 | 0.000756s | 0.000759s | 0.000806s | byte equality observed |
| is_unsigned_test.test | 10 | 0.000773s | 0.000745s | 0.000762s | byte equality observed |
| is_virtual_base_of_test.test | 10 | 0.000778s | 0.000779s | 0.000807s | byte equality observed |
| is_void_test.test | 10 | 0.000786s | 0.000776s | 0.000789s | byte equality observed |
| is_volatile_test.test | 10 | 0.000776s | 0.000765s | 0.000803s | byte equality observed |
| make_signed_test.test | 10 | 0.000792s | 0.000764s | 0.000812s | byte equality observed |
| make_unsigned_test.test | 10 | 0.000786s | 0.000778s | 0.000797s | byte equality observed |
| make_void_test.test | 10 | 0.000762s | 0.000772s | 0.000799s | byte equality observed |
| mpl_interop_test1.test | 10 | 0.000363s | 0.000360s | 0.000770s | byte equality observed |
| mpl_interop_test2.test | 10 | 0.000360s | 0.000378s | 0.000794s | byte equality observed |
| mpl_interop_test3.test | 10 | 0.000360s | 0.000367s | 0.000766s | byte equality observed |
| negation_test.test | 10 | 0.000765s | 0.000777s | 0.000761s | byte equality observed |
| promote_basic_test.test | 10 | 0.000368s | 0.000359s | 0.000770s | byte equality observed |
| promote_enum_msvc_bug_test.test | 10 | 0.000362s | 0.000367s | 0.000762s | byte equality observed |
| promote_enum_test.test | 10 | 0.000362s | 0.000359s | 0.000806s | byte equality observed |
| promote_mpl_test.test | 10 | 0.000359s | 0.000362s | 0.000775s | byte equality observed |
| rank_test.test | 10 | 0.000774s | 0.000760s | 0.000805s | byte equality observed |
| remove_all_extents_test.test | 10 | 0.000787s | 0.000748s | 0.000777s | byte equality observed |
| remove_bounds_test.test | 10 | 0.000779s | 0.000765s | 0.000777s | byte equality observed |
| remove_const_test.test | 10 | 0.000771s | 0.000774s | 0.000779s | byte equality observed |
| remove_cv_ref_test.test | 10 | 0.000772s | 0.000775s | 0.000781s | byte equality observed |
| remove_cv_test.test | 10 | 0.000753s | 0.000797s | 0.000781s | byte equality observed |
| remove_extent_test.test | 10 | 0.000765s | 0.000784s | 0.000781s | byte equality observed |
| remove_pointer_test.test | 10 | 0.000781s | 0.000792s | 0.000763s | byte equality observed |
| remove_reference_test.test | 10 | 0.000796s | 0.000803s | 0.000771s | byte equality observed |
| remove_volatile_test.test | 10 | 0.000796s | 0.000791s | 0.000773s | byte equality observed |
| tricky_abstract_type_test.test | 10 | 0.000787s | 0.000766s | 0.000773s | byte equality observed |
| tricky_add_pointer_test.test | 10 | 0.000779s | 0.000793s | 0.000750s | byte equality observed |
| tricky_function_type_test.test | 10 | 0.000807s | 0.000784s | 0.000783s | byte equality observed |
| tricky_incomplete_type_test.test | 10 | 0.000789s | 0.000775s | 0.000766s | byte equality observed |
| tricky_is_enum_test.test | 10 | 0.000807s | 0.000763s | 0.000793s | byte equality observed |
| tricky_partial_spec_test.test | 10 | 0.000805s | 0.000774s | 0.000816s | byte equality observed |
| tricky_rvalue_test.test | 10 | 0.000772s | 0.000778s | 0.000804s | byte equality observed |
| type_identity_test.test | 10 | 0.000774s | 0.000802s | 0.000782s | byte equality observed |
| type_traits_test.test | 10 | 0.000367s | 0.000366s | 0.000790s | byte equality observed |
| type_with_alignment_test.test | 10 | 0.000829s | 0.000806s | 0.000823s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
