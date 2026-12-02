# libs/type_traits/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| type_with_alignment_test.test | RUN | 0.093983 | 0.265612 | 0.381790 | 0.001198 | 0.001338 | 0.001052 |
| type_traits_test.test | RUN | 0.129436 | 0.281747 | 0.377657 | 0.000452 | 0.000524 | 0.001081 |
| type_identity_test.test | RUN | 0.243913 | 0.955720 | 1.995473 | 0.001203 | 0.001203 | 0.001212 |
| tricky_rvalue_test.test | RUN | 0.086691 | 0.209968 | 0.295375 | 0.001201 | 0.001527 | 0.001256 |
| tricky_partial_spec_test.test | RUN | 0.106424 | 0.309839 | 0.485429 | 0.001204 | 0.001262 | 0.001541 |
| tricky_is_enum_test.test | RUN | 0.082684 | 0.207864 | 0.267442 | 0.001329 | 0.001247 | 0.001383 |
| tricky_incomplete_type_test.test | RUN | 0.134288 | 0.313799 | 0.435380 | 0.001110 | 0.001151 | 0.001317 |
| tricky_function_type_test.test | RUN | 0.108643 | 0.328845 | 0.512569 | 0.001123 | 0.001140 | 0.001106 |
| tricky_add_pointer_test.test | RUN | 0.158883 | 0.577385 | 1.127565 | 0.001161 | 0.001218 | 0.001258 |
| tricky_abstract_type_test.test | RUN | 0.086106 | 0.212470 | 0.282425 | 0.001217 | 0.001335 | 0.001352 |
| remove_volatile_test.test | RUN | 0.219356 | 0.826109 | 1.757719 | 0.001131 | 0.001351 | 0.001463 |
| remove_reference_test.test | RUN | 0.227534 | 0.863123 | 1.837061 | 0.000904 | 0.001365 | 0.001185 |
| remove_pointer_test.test | RUN | 0.235458 | 0.893317 | 1.941254 | 0.001197 | 0.001299 | 0.001270 |
| remove_extent_test.test | RUN | 0.229108 | 0.878411 | 1.840028 | 0.001154 | 0.001507 | 0.001206 |
| remove_cv_test.test | RUN | 0.228081 | 0.893030 | 1.861938 | 0.001218 | 0.001261 | 0.001182 |
| remove_cv_ref_test.test | RUN | 0.474516 | 2.132522 | 4.526929 | 0.001239 | 0.001117 | 0.001316 |
| remove_const_test.test | RUN | 0.213396 | 0.815549 | 1.756218 | 0.001252 | 0.001350 | 0.001324 |
| remove_bounds_test.test | RUN | 0.227860 | 0.860643 | 1.832740 | 0.001279 | 0.001346 | 0.001207 |
| remove_all_extents_test.test | RUN | 0.227999 | 0.864454 | 1.856585 | 0.001064 | 0.001320 | 0.001258 |
| rank_test.test | RUN | 0.084831 | 0.221647 | 0.283886 | 0.001250 | 0.001211 | 0.001154 |
| promote_mpl_test.test | RUN | 0.077451 | 0.193951 | 0.206143 | 0.000441 | 0.000519 | 0.001138 |
| promote_enum_test.test | RUN | 0.017072 | 0.047930 | 0.050945 | 0.000433 | 0.000499 | 0.001124 |
| promote_enum_msvc_bug_test.test | RUN | 0.015442 | 0.040793 | 0.044315 | 0.000484 | 0.000498 | 0.001316 |
| promote_basic_test.test | RUN | 0.018098 | 0.054338 | 0.051656 | 0.000454 | 0.000443 | 0.001138 |
| negation_test.test | RUN | 0.080974 | 0.209472 | 0.255723 | 0.001216 | 0.001287 | 0.001183 |
| mpl_interop_test3.test | RUN | 0.070394 | 0.183007 | 0.197794 | 0.000505 | 0.000512 | 0.001284 |
| mpl_interop_test2.test | RUN | 0.025234 | 0.052108 | 0.053874 | 0.000387 | 0.000491 | 0.001213 |
| mpl_interop_test1.test | RUN | 0.014948 | 0.035988 | 0.038215 | 0.000463 | 0.000484 | 0.001043 |
| make_void_test.test | RUN | 0.085835 | 0.213476 | 0.308544 | 0.001196 | 0.001293 | 0.001228 |
| make_unsigned_test.test | RUN | 0.101835 | 0.283811 | 0.418380 | 0.001165 | 0.001150 | 0.001118 |
| make_signed_test.test | RUN | 0.100508 | 0.282156 | 0.412095 | 0.001205 | 0.001322 | 0.001239 |
| is_volatile_test.test | RUN | 0.094411 | 0.242153 | 0.340565 | 0.001110 | 0.001155 | 0.001292 |
| is_void_test.test | RUN | 0.090773 | 0.229213 | 0.309407 | 0.001210 | 0.001172 | 0.001248 |
| is_virtual_base_of_test.test | RUN | 0.100686 | 0.288330 | 0.433414 | 0.001259 | 0.001169 | 0.001174 |
| is_unsigned_test.test | RUN | 0.089190 | 0.213590 | 0.323593 | 0.001072 | 0.001302 | 0.001118 |
| is_unscoped_enum_test.test | RUN | 0.090427 | 0.211551 | 0.272584 | 0.001090 | 0.001182 | 0.001198 |
| is_union_test.test | RUN | 0.095172 | 0.264090 | 0.390716 | 0.001256 | 0.001512 | 0.001186 |
| is_unbounded_array_test.test | RUN | 0.086638 | 0.225398 | 0.313953 | 0.001475 | 0.001372 | 0.001440 |
| is_trivially_copyable_test.test | RUN | 0.137908 | 0.470922 | 0.789198 | 0.001167 | 0.001254 | 0.001226 |
| is_swappable_test.test | RUN | 0.113742 | 0.355334 | 0.584960 | 0.001084 | 0.001211 | 0.001172 |
| is_stateless_test.test | RUN | 0.130286 | 0.404854 | 0.657536 | 0.001320 | 0.001337 | 0.001324 |
| is_signed_test.test | RUN | 0.091360 | 0.231529 | 0.331698 | 0.001046 | 0.001243 | 0.001156 |
| is_scoped_enum_test.test | RUN | 0.088164 | 0.210361 | 0.267712 | 0.001189 | 0.001176 | 0.001221 |
| is_scalar_test.test | RUN | 0.115985 | 0.371959 | 0.573997 | 0.001067 | 0.001264 | 0.001226 |
| is_same_test.test | RUN | 0.086761 | 0.225375 | 0.304299 | 0.001371 | 0.001348 | 0.001274 |
| is_rvalue_reference_test.test | RUN | 0.091189 | 0.250680 | 0.354205 | 0.001016 | 0.001503 | 0.001157 |
| is_reference_test.test | RUN | 0.092836 | 0.252501 | 0.355036 | 0.000855 | 0.001166 | 0.001275 |
| is_polymorphic_test.test | RUN | 0.097478 | 0.257406 | 0.376054 | 0.001225 | 0.001127 | 0.001194 |
| is_pointer_test.test | RUN | 0.092533 | 0.252949 | 0.363992 | 0.001203 | 0.001119 | 0.001260 |
| is_pod_test.test | RUN | 0.118717 | 0.411742 | 0.676517 | 0.001254 | 0.001241 | 0.001492 |
| is_object_test.test | RUN | 0.085923 | 0.220741 | 0.297224 | 0.001091 | 0.001387 | 0.001287 |
| is_nothrow_swappable_test.test | RUN | 0.123788 | 0.386874 | 0.616993 | 0.001067 | 0.001308 | 0.001354 |
| is_nothrow_move_constructible_test.test | RUN | 0.118071 | 0.396834 | 0.641932 | 0.001333 | 0.001161 | 0.001076 |
| is_nothrow_move_assignable_test.test | RUN | 0.118750 | 0.402880 | 0.643666 | 0.001129 | 0.001259 | 0.001193 |
| is_noncopyable_test.test | RUN | 0.086036 | 0.225831 | 0.298940 | 0.001355 | 0.001197 | 0.001159 |
| is_member_pointer_test.test | RUN | 0.088310 | 0.220475 | 0.304024 | 0.001066 | 0.001201 | 0.001184 |
| is_member_obj_test.test | RUN | 0.086446 | 0.223906 | 0.308694 | 0.001178 | 0.001089 | 0.001331 |
| is_member_func_test.test | RUN | 0.089310 | 0.238667 | 0.328805 | 0.001058 | 0.001504 | 0.001105 |
| is_lvalue_reference_test.test | RUN | 0.091159 | 0.250913 | 0.369500 | 0.001333 | 0.001365 | 0.001216 |
| is_list_constructible_test.test | RUN | 0.105213 | 0.296377 | 0.401206 | 0.001056 | 0.001064 | 0.001034 |
| is_integral_test.test | RUN | 0.110756 | 0.351479 | 0.548272 | 0.001322 | 0.001183 | 0.001210 |
| is_fundamental_test.test | RUN | 0.111405 | 0.364301 | 0.560231 | 0.001156 | 0.001220 | 0.001171 |
| is_function_test.test | RUN | 0.088858 | 0.235635 | 0.328529 | 0.001328 | 0.001282 | 0.001008 |
| is_floating_point_test.test | RUN | 0.093453 | 0.254632 | 0.361520 | 0.001120 | 0.001409 | 0.001101 |
| is_float_test.test | RUN | 0.090960 | 0.254589 | 0.371480 | 0.001324 | 0.001502 | 0.001139 |
| is_final_test.test | RUN | 0.090556 | 0.258945 | 0.377881 | 0.001208 | 0.001145 | 0.001048 |
| is_enum_test.test | RUN | 0.084974 | 0.217789 | 0.292271 | 0.001320 | 0.001181 | 0.001165 |
| is_empty_test.test | RUN | 0.089789 | 0.237504 | 0.334486 | 0.001159 | 0.001414 | 0.001231 |
| is_detected_test.test | RUN | 0.084399 | 0.202213 | 0.271963 | 0.001238 | 0.001310 | 0.001210 |
| is_detected_exact_test.test | RUN | 0.083547 | 0.209550 | 0.271338 | 0.001153 | 0.001241 | 0.001228 |
| is_destructible_test.test | RUN | 0.115568 | 0.405545 | 0.629655 | 0.001197 | 0.001456 | 0.001221 |
| is_default_constr_test.test | RUN | 0.121381 | 0.413420 | 0.648412 | 0.001027 | 0.001445 | 0.001244 |
| is_copy_constructible_test.test | RUN | 0.127407 | 0.440266 | 0.684582 | 0.001275 | 0.001389 | 0.000873 |
| is_copy_assignable_test.test | RUN | 0.125951 | 0.433697 | 0.689403 | 0.001243 | 0.001255 | 0.001193 |
| is_convertible_test.test | RUN | 0.117500 | 0.382606 | 0.556801 | 0.001131 | 0.001240 | 0.001119 |
| is_constructible_test.test | RUN | 0.099287 | 0.275116 | 0.387692 | 0.001104 | 0.001324 | 0.001099 |
| is_const_test.test | RUN | 0.089429 | 0.241576 | 0.327843 | 0.001211 | 0.001138 | 0.001297 |
| is_compound_test.test | RUN | 0.085298 | 0.207224 | 0.269097 | 0.001419 | 0.001087 | 0.001211 |
| is_complex_test.test | RUN | 0.111294 | 0.273977 | 0.374290 | 0.001064 | 0.001582 | 0.001286 |
| is_complete_test.test | RUN | 0.099823 | 0.288193 | 0.419215 | 0.001156 | 0.001232 | 0.001352 |
| is_class_test.test | RUN | 0.091990 | 0.251125 | 0.350104 | 0.001318 | 0.001205 | 0.001208 |
| is_bounded_array_test.test | RUN | 0.088310 | 0.224079 | 0.304928 | 0.001370 | 0.001380 | 0.001152 |
| is_base_of_test.test | RUN | 0.092962 | 0.253171 | 0.347408 | 0.001177 | 0.001251 | 0.001346 |
| is_base_and_derived_test.test | RUN | 0.089509 | 0.246917 | 0.345623 | 0.001113 | 0.001110 | 0.001254 |
| is_assignable_test.test | RUN | 0.107788 | 0.350340 | 0.534087 | 0.001164 | 0.001216 | 0.001341 |
| is_array_test.test | RUN | 0.088271 | 0.239018 | 0.321101 | 0.001224 | 0.001212 | 0.001253 |
| is_arithmetic_test.test | RUN | 0.107190 | 0.344956 | 0.543596 | 0.001174 | 0.001390 | 0.001173 |
| is_abstract_test.test | RUN | 0.201631 | 0.955080 | 1.979582 | 0.001186 | 0.001477 | 0.001188 |
| integral_constant_test.test | RUN | 0.013427 | 0.038616 | 0.041098 | 0.000491 | 0.000522 | 0.001129 |
| has_virtual_destructor_test.test | RUN | 0.097138 | 0.277954 | 0.386234 | 0.001086 | 0.001443 | 0.001249 |
| has_unary_plus_test.test | RUN | 0.182628 | 1.006656 | 1.447431 | 0.001250 | 0.001264 | 0.001361 |
| has_unary_minus_test.test | RUN | 0.179889 | 0.997725 | 1.416737 | 0.001217 | 0.001367 | 0.001144 |
| has_trivial_move_constructor_test.test | RUN | 0.121078 | 0.413282 | 0.695774 | 0.001234 | 0.001057 | 0.001298 |
| has_trivial_move_assign_test.test | RUN | 0.127162 | 0.415726 | 0.642080 | 0.001186 | 0.001398 | 0.001303 |
| has_trivial_destructor_test.test | RUN | 0.123356 | 0.416206 | 0.679288 | 0.001232 | 0.001200 | 0.001112 |
| has_trivial_copy_test.test | RUN | 0.126880 | 0.436451 | 0.694144 | 0.001278 | 0.001436 | 0.001198 |
| has_trivial_constr_test.test | RUN | 0.123051 | 0.438463 | 0.689929 | 0.001060 | 0.001420 | 0.001289 |
| has_trivial_assign_test.test | RUN | 0.126515 | 0.424084 | 0.681700 | 0.001247 | 0.001504 | 0.001461 |
| has_right_shift_test.test | RUN | 0.192101 | 0.792535 | 1.593706 | 0.001190 | 0.001135 | 0.001176 |
| has_right_shift_assign_test.test | RUN | 0.181646 | 0.752998 | 1.489229 | 0.001162 | 0.001283 | 0.001159 |
| has_prefix_classes3_test.test | RUN | 0.131334 | 0.445951 | 0.707237 | 0.001283 | 0.001254 | 0.001293 |
| has_prefix_classes2_test.test | RUN | 0.135531 | 0.447767 | 0.699067 | 0.001242 | 0.001124 | 0.001408 |
| has_prefix_classes1_test.test | RUN | 0.135509 | 0.448715 | 0.678685 | 0.001201 | 0.001266 | 0.001126 |
| has_prefix_classes0_test.test | RUN | 0.132343 | 0.449770 | 0.721211 | 0.001118 | 0.001131 | 0.001134 |
| has_pre_increment_test.test | RUN | 0.180602 | 1.012919 | 1.420959 | 0.001307 | 0.001203 | 0.001133 |
| has_pre_decrement_test.test | RUN | 0.181417 | 1.009275 | 1.415689 | 0.001265 | 0.001215 | 0.001057 |
| has_postfix_classes3_test.test | RUN | 0.134505 | 0.446429 | 0.746347 | 0.001262 | 0.001192 | 0.001157 |
| has_postfix_classes2_test.test | RUN | 0.133017 | 0.440978 | 0.721750 | 0.001241 | 0.001213 | 0.001241 |
| has_postfix_classes1_test.test | RUN | 0.138254 | 0.443536 | 0.699239 | 0.001136 | 0.001490 | 0.001352 |
| has_postfix_classes0_test.test | RUN | 0.135112 | 0.446111 | 0.740442 | 0.001278 | 0.001133 | 0.001164 |
| has_post_increment_test.test | RUN | 0.179919 | 0.999829 | 1.451083 | 0.001190 | 0.001303 | 0.001164 |
| has_post_decrement_test.test | RUN | 0.181577 | 1.027023 | 1.428816 | 0.001077 | 0.001119 | 0.001151 |
| has_plus_test.test | RUN | 0.184908 | 0.755735 | 1.420759 | 0.001147 | 0.001389 | 0.001312 |
| has_plus_assign_test.test | RUN | 0.191405 | 0.752348 | 1.429154 | 0.001181 | 0.001239 | 0.001103 |
| has_operator_new_test.test | RUN | 0.124193 | 0.392814 | 0.636295 | 0.001226 | 0.001416 | 0.001147 |
| has_nothrow_destructor_test.test | RUN | 0.130540 | 0.431301 | 0.690413 | 0.001186 | 0.001246 | 0.001073 |
| has_nothrow_copy_test.test | RUN | 0.124564 | 0.416139 | 0.653894 | 0.001106 | 0.001218 | 0.001183 |
| has_nothrow_constr_test.test | RUN | 0.120331 | 0.403142 | 0.662318 | 0.001062 | 0.001148 | 0.001339 |
| has_nothrow_assign_test.test | RUN | 0.123983 | 0.400600 | 0.660057 | 0.001126 | 0.001311 | 0.001124 |
| has_not_equal_to_test.test | RUN | 0.182629 | 0.938042 | 1.490397 | 0.001227 | 0.001188 | 0.001322 |
| has_negate_test.test | RUN | 0.174345 | 0.721502 | 1.393915 | 0.001056 | 0.001373 | 0.001166 |
| has_multiplies_test.test | RUN | 0.180663 | 0.734578 | 1.461765 | 0.001173 | 0.001094 | 0.001178 |
| has_multiplies_assign_test.test | RUN | 0.178874 | 0.726944 | 1.455650 | 0.001193 | 0.001270 | 0.001024 |
| has_modulus_test.test | RUN | 0.182138 | 0.738829 | 1.444953 | 0.001098 | 0.001271 | 0.001203 |
| has_modulus_assign_test.test | RUN | 0.181639 | 0.742435 | 1.424329 | 0.001162 | 0.001146 | 0.001105 |
| has_minus_test.test | RUN | 0.190590 | 0.753625 | 1.471766 | 0.001310 | 0.001149 | 0.001346 |
| has_minus_assign_test.test | RUN | 0.189396 | 0.744502 | 1.487919 | 0.001172 | 0.001237 | 0.001151 |
| has_logical_or_test.test | RUN | 0.182372 | 0.745374 | 1.455363 | 0.001348 | 0.001227 | 0.001263 |
| has_logical_not_test.test | RUN | 0.179601 | 0.725393 | 1.399031 | 0.001100 | 0.001514 | 0.001164 |
| has_logical_and_test.test | RUN | 0.187154 | 0.753713 | 1.478510 | 0.001266 | 0.001207 | 0.001293 |
| has_less_test.test | RUN | 0.183204 | 0.939375 | 1.471640 | 0.001131 | 0.001230 | 0.001121 |
| has_less_equal_test.test | RUN | 0.185984 | 0.954917 | 1.466689 | 0.001016 | 0.001213 | 0.001313 |
| has_left_shift_test.test | RUN | 0.201254 | 0.926796 | 1.815596 | 0.001127 | 0.001208 | 0.001342 |
| has_left_shift_assign_test.test | RUN | 0.184623 | 0.745343 | 1.483367 | 0.001149 | 0.001116 | 0.001485 |
| has_greater_test.test | RUN | 0.182779 | 0.944030 | 1.483511 | 0.001167 | 0.001424 | 0.001279 |
| has_greater_equal_test.test | RUN | 0.183379 | 0.949243 | 1.449428 | 0.001185 | 0.001276 | 0.001229 |
| has_equal_to_test.test | RUN | 0.185624 | 0.954905 | 1.437813 | 0.001181 | 0.001198 | 0.001249 |
| has_divides_test.test | RUN | 0.183400 | 0.744985 | 1.489386 | 0.001143 | 0.001353 | 0.001303 |
| has_divides_assign_test.test | RUN | 0.183943 | 0.710488 | 1.481466 | 0.001436 | 0.001439 | 0.001037 |
| has_dereference_test.test | RUN | 0.184357 | 0.754060 | 1.382744 | 0.001232 | 0.001304 | 0.001145 |
| has_complement_test.test | RUN | 0.181550 | 0.970624 | 1.410016 | 0.001172 | 0.001468 | 0.001290 |
| has_bit_xor_test.test | RUN | 0.182583 | 0.760475 | 1.519752 | 0.001186 | 0.001484 | 0.001122 |
| has_bit_xor_assign_test.test | RUN | 0.182764 | 0.750996 | 1.515151 | 0.001164 | 0.001469 | 0.001152 |
| has_bit_or_test.test | RUN | 0.181232 | 0.771760 | 1.413783 | 0.001253 | 0.001378 | 0.001352 |
| has_bit_or_assign_test.test | RUN | 0.180104 | 0.768316 | 1.416849 | 0.001083 | 0.001419 | 0.001327 |
| has_bit_and_test.test | RUN | 0.182698 | 0.760967 | 1.493671 | 0.001166 | 0.001268 | 0.001207 |
| has_bit_and_assign_test.test | RUN | 0.181167 | 0.738751 | 1.475499 | 0.001184 | 0.001559 | 0.001214 |
| has_binary_classes9_test.test | RUN | 0.202437 | 0.896912 | 1.641496 | 0.001094 | 0.001528 | 0.001342 |
| has_binary_classes8_test.test | RUN | 0.203643 | 0.911237 | 1.624129 | 0.001204 | 0.001215 | 0.001227 |
| has_binary_classes7_test.test | RUN | 0.201107 | 0.892429 | 1.688581 | 0.001188 | 0.001223 | 0.001301 |
| has_binary_classes6_test.test | RUN | 0.193720 | 0.847428 | 1.687317 | 0.001176 | 0.001416 | 0.001259 |
| has_binary_classes5_test.test | RUN | 0.201768 | 0.866440 | 1.659715 | 0.001193 | 0.001393 | 0.001251 |
| has_binary_classes4_test.test | RUN | 0.201670 | 0.894302 | 1.625845 | 0.001225 | 0.001334 | 0.001276 |
| has_binary_classes3_test.test | RUN | 0.204104 | 0.897038 | 1.692197 | 0.001247 | 0.001378 | 0.001027 |
| has_binary_classes2_test.test | RUN | 0.200483 | 0.907148 | 1.690540 | 0.001182 | 0.001336 | 0.001061 |
| has_binary_classes1_test.test | RUN | 0.200471 | 0.876668 | 1.638837 | 0.001180 | 0.001235 | 0.001217 |
| has_binary_classes0_test.test | RUN | 0.208274 | 0.885002 | 1.608208 | 0.001165 | 0.001262 | 0.001095 |
| function_traits_test.test | RUN | 0.092428 | 0.244287 | 0.341633 | 0.001182 | 0.001216 | 0.001180 |
| floating_point_promotion_test.test | RUN | 0.092690 | 0.233843 | 0.321853 | 0.001118 | 0.001233 | 0.001279 |
| extent_test.test | RUN | 0.092926 | 0.227984 | 0.324181 | 0.001165 | 0.001122 | 0.001181 |
| enable_if_test.test | RUN | 0.083963 | 0.198621 | 0.260302 | 0.001099 | 0.001148 | 0.001474 |
| disjunction_test.test | RUN | 0.084376 | 0.209048 | 0.276475 | 0.001083 | 0.001184 | 0.001138 |
| detected_test.test | RUN | 0.086687 | 0.201148 | 0.258017 | 0.001161 | 0.001233 | 0.001229 |
| detected_or_test.test | RUN | 0.091344 | 0.210982 | 0.284332 | 0.001136 | 0.001342 | 0.001272 |
| decay_test.test | RUN | 0.221236 | 0.804587 | 1.613950 | 0.001208 | 0.001185 | 0.001197 |
| cxx14_aliases_test.test | RUN | 0.133266 | 0.306186 | 0.422304 | 0.001355 | 0.001124 | 0.001329 |
| copy_reference_test.test | RUN | 0.086542 | 0.203768 | 0.286563 | 0.001262 | 0.001311 | 0.001222 |
| copy_cv_test.test | RUN | 0.092066 | 0.214938 | 0.293670 | 0.001170 | 0.001412 | 0.001191 |
| copy_cv_ref_test.test | RUN | 0.124281 | 0.372081 | 0.698704 | 0.001319 | 0.001351 | 0.001232 |
| conjunction_test.test | RUN | 0.086068 | 0.210588 | 0.282004 | 0.001016 | 0.001011 | 0.001434 |
| conditional_test.test | RUN | 0.085630 | 0.208449 | 0.272022 | 0.001133 | 0.001305 | 0.001322 |
| common_type_test.test | RUN | 0.118252 | 0.312076 | 0.523152 | 0.001226 | 0.001228 | 0.001158 |
| common_type_sfinae_test.test | RUN | 0.084596 | 0.196067 | 0.265759 | 0.001334 | 0.001321 | 0.001141 |
| common_type_sfinae2_test.test | RUN | 0.085757 | 0.206367 | 0.272678 | 0.001370 | 0.001229 | 0.001252 |
| common_type_6_test.test | RUN | 0.091140 | 0.203971 | 0.289753 | 0.000864 | 0.001154 | 0.001332 |
| common_type_5_test.test | RUN | 0.091650 | 0.211085 | 0.285349 | 0.001422 | 0.001097 | 0.001244 |
| common_type_4_test.test | RUN | 0.094822 | 0.233079 | 0.332241 | 0.001204 | 0.001356 | 0.001272 |
| common_type_3_test.test | RUN | 0.082777 | 0.193705 | 0.254580 | 0.001434 | 0.001063 | 0.001209 |
| common_type_2_test.test | RUN | 0.116406 | 0.309461 | 0.524185 | 0.001112 | 0.001315 | 0.001198 |
| alignment_of_test.test | RUN | 0.096620 | 0.253519 | 0.345567 | 0.001227 | 0.001180 | 0.001324 |
| alignment_of_a2_test.test | RUN | 0.091587 | 0.249449 | 0.343244 | 0.001255 | 0.001183 | 0.001290 |
| aligned_storage_test.test | RUN | 0.095566 | 0.251692 | 0.329744 | 0.001189 | 0.001307 | 0.001258 |
| aligned_storage_empy_test.test | RUN | 0.108491 | 0.277279 | 0.425682 | 0.001182 | 0.001370 | 0.001356 |
| aligned_storage_a2_test.test | RUN | 0.099690 | 0.242395 | 0.321517 | 0.001287 | 0.001339 | 0.001356 |
| add_volatile_test.test | RUN | 0.197063 | 0.706498 | 1.486711 | 0.001401 | 0.001293 | 0.001257 |
| add_rvalue_reference_test.test | RUN | 0.223173 | 0.795021 | 1.709643 | 0.001308 | 0.000868 | 0.001357 |
| add_reference_test.test | RUN | 0.218311 | 0.792512 | 1.651934 | 0.001199 | 0.001246 | 0.001238 |
| add_pointer_test.test | RUN | 0.142993 | 0.452968 | 0.882059 | 0.001079 | 0.001188 | 0.001295 |
| add_lvalue_reference_test.test | RUN | 0.216133 | 0.796062 | 1.650408 | 0.001296 | 0.001089 | 0.001242 |
| add_cv_test.test | RUN | 0.204759 | 0.734186 | 1.567245 | 0.001038 | 0.001230 | 0.001193 |
| add_const_test.test | RUN | 0.204992 | 0.727118 | 1.585522 | 0.001062 | 0.001252 | 0.001237 |
| is_virtual_base_of_fail.test | COMPILE_FAIL | 0.078080 | 0.194002 | 0.253738 | — | — | — |
| is_stateless_fail.test | COMPILE_FAIL | 0.082783 | 0.200410 | 0.265554 | — | — | — |
| is_polymorphic_fail.test | COMPILE_FAIL | 0.076764 | 0.188216 | 0.251540 | — | — | — |
| is_nothrow_move_constructible_fail.test | COMPILE_FAIL | 0.080662 | 0.180481 | 0.249070 | — | — | — |
| is_nothrow_move_assignable_fail.test | COMPILE_FAIL | 0.079616 | 0.188463 | 0.247115 | — | — | — |
| is_list_constructible_fail.test | COMPILE_FAIL | 0.080044 | 0.180560 | 0.244161 | — | — | — |
| is_empty_fail.test | COMPILE_FAIL | 0.079799 | 0.189759 | 0.243697 | — | — | — |
| is_destructible_fail.test | COMPILE_FAIL | 0.079812 | 0.183312 | 0.249923 | — | — | — |
| is_default_constructible_fail.test | COMPILE_FAIL | 0.078634 | 0.185472 | 0.242215 | — | — | — |
| is_copy_constructible_fail.test | COMPILE_FAIL | 0.079948 | 0.187605 | 0.249713 | — | — | — |
| is_copy_assignable_fail.test | COMPILE_FAIL | 0.080361 | 0.189597 | 0.245443 | — | — | — |
| is_convertible_fail.test | COMPILE_FAIL | 0.079470 | 0.193250 | 0.250515 | — | — | — |
| is_convertible2_fail.test | COMPILE_FAIL | 0.079908 | 0.192115 | 0.243745 | — | — | — |
| is_constructible_fail.test | COMPILE_FAIL | 0.079564 | 0.191897 | 0.249059 | — | — | — |
| is_base_of_fail.test | COMPILE_FAIL | 0.079502 | 0.190443 | 0.243457 | — | — | — |
| is_assignable_fail.test | COMPILE_FAIL | 0.077513 | 0.187550 | 0.249619 | — | — | — |
| has_nothrow_destruct_fail.test | COMPILE_FAIL | 0.078385 | 0.188754 | 0.244298 | — | — | — |
| has_nothrow_copy_fail.test | COMPILE_FAIL | 0.078551 | 0.187712 | 0.252161 | — | — | — |
| has_nothrow_cons_fail.test | COMPILE_FAIL | 0.078495 | 0.190982 | 0.246314 | — | — | — |
| has_nothrow_assign_fail.test | COMPILE_FAIL | 0.078707 | 0.190243 | 0.258683 | — | — | — |
| common_type_fail.test | COMPILE_FAIL | 0.077780 | 0.186155 | 0.254119 | — | — | — |
| common_type2_fail.test | COMPILE_FAIL | 0.080014 | 0.187189 | 0.243719 | — | — | — |
| has_nothrow_assign_test_no_intrinsics.test | RUN | 0.122981 | 0.412295 | 0.679116 | 0.001192 | 0.001549 | 0.001309 |
| has_nothrow_constr_test_no_intrinsics.test | RUN | 0.117232 | 0.408051 | 0.676775 | 0.001128 | 0.001111 | 0.001134 |
| has_nothrow_copy_test_no_intrinsics.test | RUN | 0.119988 | 0.420047 | 0.680266 | 0.001103 | 0.001122 | 0.000912 |
| is_nothrow_move_assignable_test_no_intrinsics.test | RUN | 0.119433 | 0.403790 | 0.657505 | 0.000828 | 0.001238 | 0.001233 |
| is_nothrow_move_constructible_test_no_intrinsics.test | RUN | 0.076753 | 0.286584 | 0.409299 | 0.000861 | 0.000857 | 0.000958 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.000× | 1.004×, 0.996× | 0.994× |
| clang | 1.034× | 1.037×, 1.031× | 1.007× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| add_const_test.test | 10 | 0.000797s | 0.000785s | 0.000800s | byte equality observed |
| add_cv_test.test | 10 | 0.000799s | 0.000784s | 0.000799s | byte equality observed |
| add_lvalue_reference_test.test | 10 | 0.000789s | 0.000773s | 0.000785s | byte equality observed |
| add_pointer_test.test | 10 | 0.000793s | 0.000777s | 0.000768s | byte equality observed |
| add_reference_test.test | 10 | 0.000796s | 0.000766s | 0.000794s | byte equality observed |
| add_rvalue_reference_test.test | 10 | 0.000802s | 0.000794s | 0.000766s | byte equality observed |
| add_volatile_test.test | 10 | 0.000824s | 0.000794s | 0.000776s | byte equality observed |
| aligned_storage_a2_test.test | 10 | 0.000828s | 0.000837s | 0.000856s | byte equality observed |
| aligned_storage_empy_test.test | 10 | 0.000792s | 0.000789s | 0.000810s | byte equality observed |
| aligned_storage_test.test | 10 | 0.000825s | 0.000828s | 0.000826s | byte equality observed |
| alignment_of_a2_test.test | 10 | 0.000817s | 0.000789s | 0.000793s | byte equality observed |
| alignment_of_test.test | 10 | 0.000793s | 0.000789s | 0.000804s | byte equality observed |
| common_type_2_test.test | 10 | 0.000801s | 0.000789s | 0.000817s | byte equality observed |
| common_type_3_test.test | 10 | 0.000778s | 0.000800s | 0.000815s | byte equality observed |
| common_type_4_test.test | 10 | 0.000780s | 0.000774s | 0.000803s | byte equality observed |
| common_type_5_test.test | 10 | 0.000800s | 0.000778s | 0.000806s | byte equality observed |
| common_type_6_test.test | 10 | 0.000783s | 0.000771s | 0.000816s | byte equality observed |
| common_type_sfinae2_test.test | 10 | 0.000783s | 0.000795s | 0.000801s | byte equality observed |
| common_type_sfinae_test.test | 10 | 0.000788s | 0.000788s | 0.000800s | byte equality observed |
| common_type_test.test | 10 | 0.000790s | 0.000798s | 0.000824s | byte equality observed |
| conditional_test.test | 10 | 0.000793s | 0.000801s | 0.000801s | byte equality observed |
| conjunction_test.test | 10 | 0.000786s | 0.000799s | 0.000817s | byte equality observed |
| copy_cv_ref_test.test | 10 | 0.000800s | 0.000787s | 0.000805s | byte equality observed |
| copy_cv_test.test | 10 | 0.000805s | 0.000797s | 0.000785s | byte equality observed |
| copy_reference_test.test | 10 | 0.000813s | 0.000810s | 0.000788s | byte equality observed |
| cxx14_aliases_test.test | 10 | 0.000790s | 0.000773s | 0.000810s | byte equality observed |
| decay_test.test | 10 | 0.000810s | 0.000793s | 0.000808s | byte equality observed |
| detected_or_test.test | 10 | 0.000793s | 0.000778s | 0.000813s | byte equality observed |
| detected_test.test | 10 | 0.000772s | 0.000772s | 0.000778s | byte equality observed |
| disjunction_test.test | 10 | 0.000797s | 0.000784s | 0.000783s | byte equality observed |
| enable_if_test.test | 10 | 0.000783s | 0.000808s | 0.000806s | byte equality observed |
| extent_test.test | 10 | 0.000787s | 0.000788s | 0.000805s | byte equality observed |
| floating_point_promotion_test.test | 10 | 0.000793s | 0.000788s | 0.000805s | byte equality observed |
| function_traits_test.test | 10 | 0.000778s | 0.000773s | 0.000797s | byte equality observed |
| has_binary_classes0_test.test | 10 | 0.000799s | 0.000779s | 0.000788s | byte equality observed |
| has_binary_classes1_test.test | 10 | 0.000791s | 0.000812s | 0.000832s | byte equality observed |
| has_binary_classes2_test.test | 10 | 0.000795s | 0.000755s | 0.000823s | byte equality observed |
| has_binary_classes3_test.test | 10 | 0.000777s | 0.000775s | 0.000796s | byte equality observed |
| has_binary_classes4_test.test | 10 | 0.000803s | 0.000788s | 0.000824s | byte equality observed |
| has_binary_classes5_test.test | 10 | 0.000785s | 0.000787s | 0.000793s | byte equality observed |
| has_binary_classes6_test.test | 10 | 0.000794s | 0.000790s | 0.000814s | byte equality observed |
| has_binary_classes7_test.test | 10 | 0.000793s | 0.000784s | 0.000801s | byte equality observed |
| has_binary_classes8_test.test | 10 | 0.000788s | 0.000783s | 0.000822s | byte equality observed |
| has_binary_classes9_test.test | 10 | 0.000800s | 0.000795s | 0.000797s | byte equality observed |
| has_bit_and_assign_test.test | 10 | 0.000800s | 0.000765s | 0.000790s | byte equality observed |
| has_bit_and_test.test | 10 | 0.000804s | 0.000775s | 0.000797s | byte equality observed |
| has_bit_or_assign_test.test | 10 | 0.000786s | 0.000784s | 0.000790s | byte equality observed |
| has_bit_or_test.test | 10 | 0.000799s | 0.000778s | 0.000800s | byte equality observed |
| has_bit_xor_assign_test.test | 10 | 0.000783s | 0.000777s | 0.000794s | byte equality observed |
| has_bit_xor_test.test | 10 | 0.000784s | 0.000809s | 0.000804s | byte equality observed |
| has_complement_test.test | 10 | 0.000775s | 0.000798s | 0.000822s | byte equality observed |
| has_dereference_test.test | 10 | 0.000804s | 0.000773s | 0.000789s | byte equality observed |
| has_divides_assign_test.test | 10 | 0.000805s | 0.000778s | 0.000776s | byte equality observed |
| has_divides_test.test | 10 | 0.000808s | 0.000773s | 0.000770s | byte equality observed |
| has_equal_to_test.test | 10 | 0.000804s | 0.000778s | 0.000800s | byte equality observed |
| has_greater_equal_test.test | 10 | 0.000787s | 0.000811s | 0.000769s | byte equality observed |
| has_greater_test.test | 10 | 0.000795s | 0.000802s | 0.000773s | byte equality observed |
| has_left_shift_assign_test.test | 10 | 0.000790s | 0.000790s | 0.000804s | byte equality observed |
| has_left_shift_test.test | 10 | 0.000795s | 0.000777s | 0.000785s | byte equality observed |
| has_less_equal_test.test | 10 | 0.000792s | 0.000801s | 0.000796s | byte equality observed |
| has_less_test.test | 10 | 0.000776s | 0.000822s | 0.000816s | byte equality observed |
| has_logical_and_test.test | 10 | 0.000780s | 0.000789s | 0.000790s | byte equality observed |
| has_logical_not_test.test | 10 | 0.000796s | 0.000776s | 0.000802s | byte equality observed |
| has_logical_or_test.test | 10 | 0.000796s | 0.000768s | 0.000787s | byte equality observed |
| has_minus_assign_test.test | 10 | 0.000784s | 0.000799s | 0.000806s | byte equality observed |
| has_minus_test.test | 10 | 0.000794s | 0.000761s | 0.000795s | byte equality observed |
| has_modulus_assign_test.test | 10 | 0.000795s | 0.000791s | 0.000778s | byte equality observed |
| has_modulus_test.test | 10 | 0.000785s | 0.000811s | 0.000796s | byte equality observed |
| has_multiplies_assign_test.test | 10 | 0.000794s | 0.000803s | 0.000784s | byte equality observed |
| has_multiplies_test.test | 10 | 0.000802s | 0.000791s | 0.000813s | byte equality observed |
| has_negate_test.test | 10 | 0.000774s | 0.000811s | 0.000815s | byte equality observed |
| has_not_equal_to_test.test | 10 | 0.000793s | 0.000782s | 0.000786s | byte equality observed |
| has_nothrow_assign_test.test | 10 | 0.000789s | 0.000777s | 0.000785s | byte equality observed |
| has_nothrow_assign_test_no_intrinsics.test | 10 | 0.000791s | 0.000784s | 0.000822s | byte equality observed |
| has_nothrow_constr_test.test | 10 | 0.000788s | 0.000796s | 0.000818s | byte equality observed |
| has_nothrow_constr_test_no_intrinsics.test | 10 | 0.000801s | 0.000801s | 0.000833s | byte equality observed |
| has_nothrow_copy_test.test | 10 | 0.000792s | 0.000784s | 0.000822s | byte equality observed |
| has_nothrow_copy_test_no_intrinsics.test | 10 | 0.000818s | 0.000815s | 0.000810s | byte equality observed |
| has_nothrow_destructor_test.test | 10 | 0.000793s | 0.000798s | 0.000834s | byte equality observed |
| has_operator_new_test.test | 10 | 0.000793s | 0.000791s | 0.000812s | byte equality observed |
| has_plus_assign_test.test | 10 | 0.000795s | 0.000799s | 0.000792s | byte equality observed |
| has_plus_test.test | 10 | 0.000785s | 0.000786s | 0.000816s | byte equality observed |
| has_post_decrement_test.test | 10 | 0.000790s | 0.000791s | 0.000831s | byte equality observed |
| has_post_increment_test.test | 10 | 0.000804s | 0.000781s | 0.000818s | byte equality observed |
| has_postfix_classes0_test.test | 10 | 0.000795s | 0.000784s | 0.000837s | byte equality observed |
| has_postfix_classes1_test.test | 10 | 0.000789s | 0.000810s | 0.000846s | byte equality observed |
| has_postfix_classes2_test.test | 10 | 0.000784s | 0.000799s | 0.000817s | byte equality observed |
| has_postfix_classes3_test.test | 10 | 0.000798s | 0.000789s | 0.000800s | byte equality observed |
| has_pre_decrement_test.test | 10 | 0.000785s | 0.000794s | 0.000810s | byte equality observed |
| has_pre_increment_test.test | 10 | 0.000801s | 0.000801s | 0.000800s | byte equality observed |
| has_prefix_classes0_test.test | 10 | 0.000794s | 0.000807s | 0.000796s | byte equality observed |
| has_prefix_classes1_test.test | 10 | 0.000770s | 0.000812s | 0.000786s | byte equality observed |
| has_prefix_classes2_test.test | 10 | 0.000791s | 0.000814s | 0.000796s | byte equality observed |
| has_prefix_classes3_test.test | 10 | 0.000786s | 0.000807s | 0.000792s | byte equality observed |
| has_right_shift_assign_test.test | 10 | 0.000789s | 0.000805s | 0.000798s | byte equality observed |
| has_right_shift_test.test | 10 | 0.000791s | 0.000789s | 0.000794s | byte equality observed |
| has_trivial_assign_test.test | 10 | 0.000805s | 0.000813s | 0.000837s | byte equality observed |
| has_trivial_constr_test.test | 10 | 0.000821s | 0.000831s | 0.000845s | native test oracle; output varies |
| has_trivial_copy_test.test | 10 | 0.000822s | 0.000833s | 0.000827s | native test oracle; output varies |
| has_trivial_destructor_test.test | 10 | 0.000800s | 0.000826s | 0.000786s | byte equality observed |
| has_trivial_move_assign_test.test | 10 | 0.000769s | 0.000791s | 0.000806s | byte equality observed |
| has_trivial_move_constructor_test.test | 10 | 0.000783s | 0.000802s | 0.000783s | byte equality observed |
| has_unary_minus_test.test | 10 | 0.000792s | 0.000807s | 0.000809s | byte equality observed |
| has_unary_plus_test.test | 10 | 0.000789s | 0.000811s | 0.000801s | byte equality observed |
| has_virtual_destructor_test.test | 10 | 0.000776s | 0.000796s | 0.000794s | byte equality observed |
| integral_constant_test.test | 10 | 0.000375s | 0.000367s | 0.000811s | byte equality observed |
| is_abstract_test.test | 10 | 0.000780s | 0.000809s | 0.000799s | byte equality observed |
| is_arithmetic_test.test | 10 | 0.000794s | 0.000807s | 0.000790s | byte equality observed |
| is_array_test.test | 10 | 0.000793s | 0.000803s | 0.000793s | byte equality observed |
| is_assignable_test.test | 10 | 0.000815s | 0.000788s | 0.000801s | byte equality observed |
| is_base_and_derived_test.test | 10 | 0.000813s | 0.000785s | 0.000809s | byte equality observed |
| is_base_of_test.test | 10 | 0.000817s | 0.000784s | 0.000798s | byte equality observed |
| is_bounded_array_test.test | 10 | 0.000794s | 0.000797s | 0.000801s | byte equality observed |
| is_class_test.test | 10 | 0.000780s | 0.000762s | 0.000803s | byte equality observed |
| is_complete_test.test | 10 | 0.000785s | 0.000775s | 0.000820s | byte equality observed |
| is_complex_test.test | 10 | 0.000781s | 0.000807s | 0.000811s | byte equality observed |
| is_compound_test.test | 10 | 0.000803s | 0.000788s | 0.000804s | byte equality observed |
| is_const_test.test | 10 | 0.000775s | 0.000813s | 0.000807s | byte equality observed |
| is_constructible_test.test | 10 | 0.000778s | 0.000780s | 0.000811s | byte equality observed |
| is_convertible_test.test | 10 | 0.000794s | 0.000784s | 0.000783s | byte equality observed |
| is_copy_assignable_test.test | 10 | 0.000796s | 0.000754s | 0.000776s | byte equality observed |
| is_copy_constructible_test.test | 10 | 0.000798s | 0.000799s | 0.000790s | byte equality observed |
| is_default_constr_test.test | 10 | 0.000794s | 0.000802s | 0.000786s | byte equality observed |
| is_destructible_test.test | 10 | 0.000782s | 0.000790s | 0.000797s | byte equality observed |
| is_detected_exact_test.test | 10 | 0.000791s | 0.000785s | 0.000794s | byte equality observed |
| is_detected_test.test | 10 | 0.000790s | 0.000779s | 0.000816s | byte equality observed |
| is_empty_test.test | 10 | 0.000788s | 0.000774s | 0.000809s | byte equality observed |
| is_enum_test.test | 10 | 0.000797s | 0.000786s | 0.000808s | byte equality observed |
| is_final_test.test | 10 | 0.000781s | 0.000780s | 0.000821s | byte equality observed |
| is_float_test.test | 10 | 0.000801s | 0.000800s | 0.000767s | byte equality observed |
| is_floating_point_test.test | 10 | 0.000794s | 0.000815s | 0.000814s | byte equality observed |
| is_function_test.test | 10 | 0.000799s | 0.000812s | 0.000792s | byte equality observed |
| is_fundamental_test.test | 10 | 0.000788s | 0.000788s | 0.000815s | byte equality observed |
| is_integral_test.test | 10 | 0.000804s | 0.000777s | 0.000788s | byte equality observed |
| is_list_constructible_test.test | 10 | 0.000786s | 0.000794s | 0.000791s | byte equality observed |
| is_lvalue_reference_test.test | 10 | 0.000801s | 0.000824s | 0.000819s | byte equality observed |
| is_member_func_test.test | 10 | 0.000798s | 0.000789s | 0.000811s | byte equality observed |
| is_member_obj_test.test | 10 | 0.000796s | 0.000791s | 0.000828s | byte equality observed |
| is_member_pointer_test.test | 10 | 0.000807s | 0.000782s | 0.000789s | byte equality observed |
| is_noncopyable_test.test | 10 | 0.000800s | 0.000804s | 0.000781s | byte equality observed |
| is_nothrow_move_assignable_test.test | 10 | 0.000789s | 0.000794s | 0.000768s | byte equality observed |
| is_nothrow_move_assignable_test_no_intrinsics.test | 10 | 0.000800s | 0.000779s | 0.000778s | byte equality observed |
| is_nothrow_move_constructible_test.test | 10 | 0.000794s | 0.000791s | 0.000772s | byte equality observed |
| is_nothrow_move_constructible_test_no_intrinsics.test | 10 | 0.000784s | 0.000808s | 0.000791s | byte equality observed |
| is_nothrow_swappable_test.test | 10 | 0.000781s | 0.000795s | 0.000775s | byte equality observed |
| is_object_test.test | 10 | 0.000788s | 0.000788s | 0.000791s | byte equality observed |
| is_pod_test.test | 10 | 0.000784s | 0.000808s | 0.000798s | byte equality observed |
| is_pointer_test.test | 10 | 0.000773s | 0.000802s | 0.000780s | byte equality observed |
| is_polymorphic_test.test | 10 | 0.000778s | 0.000798s | 0.000785s | byte equality observed |
| is_reference_test.test | 10 | 0.000784s | 0.000813s | 0.000834s | byte equality observed |
| is_rvalue_reference_test.test | 10 | 0.000778s | 0.000825s | 0.000819s | byte equality observed |
| is_same_test.test | 10 | 0.000772s | 0.000802s | 0.000798s | byte equality observed |
| is_scalar_test.test | 10 | 0.000786s | 0.000770s | 0.000808s | byte equality observed |
| is_scoped_enum_test.test | 10 | 0.000790s | 0.000777s | 0.000800s | byte equality observed |
| is_signed_test.test | 10 | 0.000766s | 0.000799s | 0.000779s | byte equality observed |
| is_stateless_test.test | 10 | 0.000793s | 0.000804s | 0.000808s | byte equality observed |
| is_swappable_test.test | 10 | 0.000800s | 0.000799s | 0.000835s | byte equality observed |
| is_trivially_copyable_test.test | 10 | 0.000798s | 0.000787s | 0.000808s | byte equality observed |
| is_unbounded_array_test.test | 10 | 0.000815s | 0.000771s | 0.000828s | byte equality observed |
| is_union_test.test | 10 | 0.000792s | 0.000765s | 0.000788s | byte equality observed |
| is_unscoped_enum_test.test | 10 | 0.000795s | 0.000782s | 0.000801s | byte equality observed |
| is_unsigned_test.test | 10 | 0.000802s | 0.000790s | 0.000796s | byte equality observed |
| is_virtual_base_of_test.test | 10 | 0.000781s | 0.000790s | 0.000770s | byte equality observed |
| is_void_test.test | 10 | 0.000785s | 0.000808s | 0.000812s | byte equality observed |
| is_volatile_test.test | 10 | 0.000773s | 0.000793s | 0.000812s | byte equality observed |
| make_signed_test.test | 10 | 0.000785s | 0.000780s | 0.000800s | byte equality observed |
| make_unsigned_test.test | 10 | 0.000791s | 0.000812s | 0.000823s | byte equality observed |
| make_void_test.test | 10 | 0.000806s | 0.000782s | 0.000774s | byte equality observed |
| mpl_interop_test1.test | 10 | 0.000374s | 0.000369s | 0.000796s | byte equality observed |
| mpl_interop_test2.test | 10 | 0.000367s | 0.000380s | 0.000807s | byte equality observed |
| mpl_interop_test3.test | 10 | 0.000370s | 0.000369s | 0.000804s | byte equality observed |
| negation_test.test | 10 | 0.000798s | 0.000795s | 0.000816s | byte equality observed |
| promote_basic_test.test | 10 | 0.000366s | 0.000361s | 0.000804s | byte equality observed |
| promote_enum_msvc_bug_test.test | 10 | 0.000372s | 0.000364s | 0.000811s | byte equality observed |
| promote_enum_test.test | 10 | 0.000369s | 0.000375s | 0.000790s | byte equality observed |
| promote_mpl_test.test | 10 | 0.000365s | 0.000382s | 0.000790s | byte equality observed |
| rank_test.test | 10 | 0.000807s | 0.000810s | 0.000790s | byte equality observed |
| remove_all_extents_test.test | 10 | 0.000801s | 0.000786s | 0.000799s | byte equality observed |
| remove_bounds_test.test | 10 | 0.000803s | 0.000810s | 0.000815s | byte equality observed |
| remove_const_test.test | 10 | 0.000799s | 0.000792s | 0.000819s | byte equality observed |
| remove_cv_ref_test.test | 10 | 0.000803s | 0.000808s | 0.000798s | byte equality observed |
| remove_cv_test.test | 10 | 0.000807s | 0.000804s | 0.000809s | byte equality observed |
| remove_extent_test.test | 10 | 0.000816s | 0.000799s | 0.000804s | byte equality observed |
| remove_pointer_test.test | 10 | 0.000795s | 0.000795s | 0.000808s | byte equality observed |
| remove_reference_test.test | 10 | 0.000782s | 0.000799s | 0.000799s | byte equality observed |
| remove_volatile_test.test | 10 | 0.000822s | 0.000800s | 0.000806s | byte equality observed |
| tricky_abstract_type_test.test | 10 | 0.000792s | 0.000788s | 0.000809s | byte equality observed |
| tricky_add_pointer_test.test | 10 | 0.000783s | 0.000810s | 0.000789s | byte equality observed |
| tricky_function_type_test.test | 10 | 0.000798s | 0.000785s | 0.000800s | byte equality observed |
| tricky_incomplete_type_test.test | 10 | 0.000801s | 0.000803s | 0.000793s | byte equality observed |
| tricky_is_enum_test.test | 10 | 0.000792s | 0.000795s | 0.000802s | byte equality observed |
| tricky_partial_spec_test.test | 10 | 0.000791s | 0.000813s | 0.000787s | byte equality observed |
| tricky_rvalue_test.test | 10 | 0.000780s | 0.000788s | 0.000794s | byte equality observed |
| type_identity_test.test | 10 | 0.000795s | 0.000774s | 0.000821s | byte equality observed |
| type_traits_test.test | 10 | 0.000376s | 0.000372s | 0.000789s | byte equality observed |
| type_with_alignment_test.test | 10 | 0.000849s | 0.000841s | 0.000850s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
