# libs/type_traits/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| type_with_alignment_test.test | RUN | 0.094926 | 0.285455 | 0.385564 | 0.001430 | 0.001322 | 0.001112 |
| type_traits_test.test | RUN | 0.128522 | 0.289627 | 0.377922 | 0.000507 | 0.000497 | 0.001060 |
| type_identity_test.test | RUN | 0.244927 | 0.977118 | 1.974386 | 0.001299 | 0.001452 | 0.001248 |
| tricky_rvalue_test.test | RUN | 0.088315 | 0.226874 | 0.292832 | 0.001345 | 0.001428 | 0.001185 |
| tricky_partial_spec_test.test | RUN | 0.103186 | 0.318800 | 0.479474 | 0.001206 | 0.001450 | 0.001280 |
| tricky_is_enum_test.test | RUN | 0.082411 | 0.209249 | 0.267994 | 0.001217 | 0.001271 | 0.001204 |
| tricky_incomplete_type_test.test | RUN | 0.137460 | 0.325946 | 0.437752 | 0.001236 | 0.001439 | 0.001314 |
| tricky_function_type_test.test | RUN | 0.115259 | 0.345952 | 0.519527 | 0.001275 | 0.001334 | 0.001290 |
| tricky_add_pointer_test.test | RUN | 0.169519 | 0.582490 | 1.120845 | 0.001248 | 0.001513 | 0.001249 |
| tricky_abstract_type_test.test | RUN | 0.089742 | 0.218563 | 0.284430 | 0.001253 | 0.001279 | 0.001267 |
| remove_volatile_test.test | RUN | 0.221441 | 0.855438 | 1.761576 | 0.001349 | 0.001586 | 0.001215 |
| remove_reference_test.test | RUN | 0.231091 | 0.883357 | 1.852529 | 0.001190 | 0.001609 | 0.001339 |
| remove_pointer_test.test | RUN | 0.240447 | 0.913703 | 1.967606 | 0.001289 | 0.001241 | 0.001218 |
| remove_extent_test.test | RUN | 0.231944 | 0.911521 | 1.865389 | 0.001240 | 0.001540 | 0.001187 |
| remove_cv_test.test | RUN | 0.228174 | 0.914802 | 1.879762 | 0.001205 | 0.001587 | 0.001356 |
| remove_cv_ref_test.test | RUN | 0.491256 | 2.221355 | 4.587928 | 0.001215 | 0.001517 | 0.001189 |
| remove_const_test.test | RUN | 0.222887 | 0.831663 | 1.768698 | 0.001413 | 0.001538 | 0.001224 |
| remove_bounds_test.test | RUN | 0.234055 | 0.920865 | 1.838323 | 0.001253 | 0.001278 | 0.001370 |
| remove_all_extents_test.test | RUN | 0.232660 | 0.893017 | 1.879470 | 0.001100 | 0.001544 | 0.001125 |
| rank_test.test | RUN | 0.091489 | 0.219735 | 0.284417 | 0.001196 | 0.001263 | 0.001200 |
| promote_mpl_test.test | RUN | 0.077927 | 0.197679 | 0.209480 | 0.000494 | 0.000499 | 0.001386 |
| promote_enum_test.test | RUN | 0.017123 | 0.047479 | 0.052382 | 0.000464 | 0.000717 | 0.001133 |
| promote_enum_msvc_bug_test.test | RUN | 0.015962 | 0.041660 | 0.044908 | 0.000502 | 0.000644 | 0.001334 |
| promote_basic_test.test | RUN | 0.018905 | 0.054742 | 0.052820 | 0.000494 | 0.000630 | 0.001249 |
| negation_test.test | RUN | 0.086667 | 0.208480 | 0.255174 | 0.001109 | 0.001454 | 0.001338 |
| mpl_interop_test3.test | RUN | 0.071534 | 0.184103 | 0.199824 | 0.000497 | 0.000427 | 0.001254 |
| mpl_interop_test2.test | RUN | 0.025712 | 0.056204 | 0.053334 | 0.000505 | 0.000468 | 0.001104 |
| mpl_interop_test1.test | RUN | 0.014925 | 0.038881 | 0.039127 | 0.000499 | 0.000643 | 0.001281 |
| make_void_test.test | RUN | 0.089040 | 0.221010 | 0.302454 | 0.000971 | 0.001249 | 0.001208 |
| make_unsigned_test.test | RUN | 0.104482 | 0.291377 | 0.399251 | 0.001075 | 0.001398 | 0.001246 |
| make_signed_test.test | RUN | 0.105123 | 0.297871 | 0.426462 | 0.001191 | 0.001559 | 0.001207 |
| is_volatile_test.test | RUN | 0.090363 | 0.250823 | 0.339820 | 0.001262 | 0.001534 | 0.001526 |
| is_void_test.test | RUN | 0.089992 | 0.234823 | 0.309002 | 0.001271 | 0.001615 | 0.001216 |
| is_virtual_base_of_test.test | RUN | 0.104128 | 0.298124 | 0.443516 | 0.001380 | 0.001296 | 0.001258 |
| is_unsigned_test.test | RUN | 0.094852 | 0.240497 | 0.335912 | 0.001155 | 0.001119 | 0.001361 |
| is_unscoped_enum_test.test | RUN | 0.088518 | 0.222913 | 0.269752 | 0.001260 | 0.001452 | 0.001365 |
| is_union_test.test | RUN | 0.095168 | 0.270853 | 0.384940 | 0.001351 | 0.001447 | 0.001347 |
| is_unbounded_array_test.test | RUN | 0.089329 | 0.229906 | 0.314147 | 0.001177 | 0.001561 | 0.001266 |
| is_trivially_copyable_test.test | RUN | 0.140430 | 0.486205 | 0.780163 | 0.001314 | 0.001401 | 0.001163 |
| is_swappable_test.test | RUN | 0.118157 | 0.369409 | 0.579124 | 0.001024 | 0.001608 | 0.001289 |
| is_stateless_test.test | RUN | 0.132587 | 0.415052 | 0.658906 | 0.001431 | 0.001406 | 0.001251 |
| is_signed_test.test | RUN | 0.091693 | 0.238854 | 0.323845 | 0.001237 | 0.001610 | 0.001129 |
| is_scoped_enum_test.test | RUN | 0.087395 | 0.221914 | 0.271491 | 0.001189 | 0.001475 | 0.001285 |
| is_scalar_test.test | RUN | 0.114236 | 0.384165 | 0.583670 | 0.001175 | 0.001296 | 0.001206 |
| is_same_test.test | RUN | 0.089132 | 0.226614 | 0.314015 | 0.001469 | 0.001226 | 0.001255 |
| is_rvalue_reference_test.test | RUN | 0.095147 | 0.261133 | 0.358439 | 0.001368 | 0.001383 | 0.001184 |
| is_reference_test.test | RUN | 0.093503 | 0.255931 | 0.351798 | 0.001299 | 0.001423 | 0.001127 |
| is_polymorphic_test.test | RUN | 0.095747 | 0.273348 | 0.384526 | 0.001092 | 0.001079 | 0.001306 |
| is_pointer_test.test | RUN | 0.095644 | 0.262374 | 0.375944 | 0.001169 | 0.001333 | 0.001211 |
| is_pod_test.test | RUN | 0.126262 | 0.442477 | 0.672413 | 0.001324 | 0.001595 | 0.001391 |
| is_object_test.test | RUN | 0.088044 | 0.223374 | 0.291885 | 0.001373 | 0.001302 | 0.001379 |
| is_nothrow_swappable_test.test | RUN | 0.127334 | 0.397043 | 0.642089 | 0.001274 | 0.001555 | 0.001250 |
| is_nothrow_move_constructible_test.test | RUN | 0.124394 | 0.407481 | 0.645740 | 0.001404 | 0.001349 | 0.001440 |
| is_nothrow_move_assignable_test.test | RUN | 0.125048 | 0.432882 | 0.648885 | 0.001204 | 0.001501 | 0.001386 |
| is_noncopyable_test.test | RUN | 0.088676 | 0.221684 | 0.300824 | 0.001406 | 0.001341 | 0.001150 |
| is_member_pointer_test.test | RUN | 0.089086 | 0.233571 | 0.302642 | 0.001188 | 0.001484 | 0.001274 |
| is_member_obj_test.test | RUN | 0.091223 | 0.231788 | 0.320962 | 0.001110 | 0.001268 | 0.001415 |
| is_member_func_test.test | RUN | 0.095919 | 0.247770 | 0.341762 | 0.001388 | 0.001348 | 0.001176 |
| is_lvalue_reference_test.test | RUN | 0.092996 | 0.265202 | 0.370906 | 0.001314 | 0.001572 | 0.001290 |
| is_list_constructible_test.test | RUN | 0.108973 | 0.303406 | 0.412543 | 0.001301 | 0.001666 | 0.001238 |
| is_integral_test.test | RUN | 0.110811 | 0.355057 | 0.553968 | 0.001321 | 0.001364 | 0.001169 |
| is_fundamental_test.test | RUN | 0.113189 | 0.375889 | 0.573347 | 0.001147 | 0.001503 | 0.001216 |
| is_function_test.test | RUN | 0.090772 | 0.247911 | 0.333325 | 0.001178 | 0.001406 | 0.001226 |
| is_floating_point_test.test | RUN | 0.096481 | 0.260288 | 0.361623 | 0.001205 | 0.001422 | 0.001261 |
| is_float_test.test | RUN | 0.094403 | 0.261945 | 0.373646 | 0.001352 | 0.001489 | 0.001238 |
| is_final_test.test | RUN | 0.095015 | 0.264055 | 0.384571 | 0.001141 | 0.001238 | 0.001082 |
| is_enum_test.test | RUN | 0.090940 | 0.224597 | 0.294759 | 0.001103 | 0.001346 | 0.001220 |
| is_empty_test.test | RUN | 0.092967 | 0.245543 | 0.337578 | 0.001308 | 0.001242 | 0.001313 |
| is_detected_test.test | RUN | 0.087735 | 0.213819 | 0.271678 | 0.001310 | 0.001265 | 0.001319 |
| is_detected_exact_test.test | RUN | 0.087147 | 0.211852 | 0.271138 | 0.001059 | 0.001450 | 0.001181 |
| is_destructible_test.test | RUN | 0.119440 | 0.413056 | 0.663735 | 0.001298 | 0.001710 | 0.001196 |
| is_default_constr_test.test | RUN | 0.124590 | 0.439659 | 0.663948 | 0.001214 | 0.001196 | 0.001219 |
| is_copy_constructible_test.test | RUN | 0.130087 | 0.443181 | 0.733845 | 0.001213 | 0.001404 | 0.001167 |
| is_copy_assignable_test.test | RUN | 0.128888 | 0.435963 | 0.726970 | 0.001390 | 0.001392 | 0.001105 |
| is_convertible_test.test | RUN | 0.121249 | 0.392150 | 0.598270 | 0.001254 | 0.001538 | 0.001139 |
| is_constructible_test.test | RUN | 0.102266 | 0.282007 | 0.430767 | 0.001189 | 0.001192 | 0.001518 |
| is_const_test.test | RUN | 0.092482 | 0.246335 | 0.343512 | 0.001299 | 0.001233 | 0.001141 |
| is_compound_test.test | RUN | 0.086490 | 0.218328 | 0.285005 | 0.001326 | 0.001420 | 0.001139 |
| is_complex_test.test | RUN | 0.116627 | 0.285678 | 0.389483 | 0.001275 | 0.001261 | 0.001188 |
| is_complete_test.test | RUN | 0.101255 | 0.295907 | 0.431414 | 0.001129 | 0.001246 | 0.001166 |
| is_class_test.test | RUN | 0.096179 | 0.258783 | 0.363608 | 0.001266 | 0.001578 | 0.001015 |
| is_bounded_array_test.test | RUN | 0.088513 | 0.235132 | 0.317461 | 0.001346 | 0.001258 | 0.001168 |
| is_base_of_test.test | RUN | 0.092638 | 0.255577 | 0.354442 | 0.001284 | 0.001380 | 0.001208 |
| is_base_and_derived_test.test | RUN | 0.094541 | 0.251158 | 0.350038 | 0.001199 | 0.001627 | 0.001269 |
| is_assignable_test.test | RUN | 0.111436 | 0.355679 | 0.535587 | 0.001356 | 0.001379 | 0.001220 |
| is_array_test.test | RUN | 0.089728 | 0.248506 | 0.334660 | 0.001165 | 0.001366 | 0.001224 |
| is_arithmetic_test.test | RUN | 0.112292 | 0.364159 | 0.546085 | 0.001097 | 0.001604 | 0.001211 |
| is_abstract_test.test | RUN | 0.199587 | 1.003210 | 2.016852 | 0.001193 | 0.001265 | 0.001204 |
| integral_constant_test.test | RUN | 0.013262 | 0.038673 | 0.041378 | 0.000558 | 0.000683 | 0.001205 |
| has_virtual_destructor_test.test | RUN | 0.097216 | 0.278741 | 0.389202 | 0.001259 | 0.001545 | 0.001192 |
| has_unary_plus_test.test | RUN | 0.179457 | 0.997736 | 1.476933 | 0.001329 | 0.001600 | 0.001400 |
| has_unary_minus_test.test | RUN | 0.180408 | 1.012748 | 1.432850 | 0.001369 | 0.001620 | 0.001500 |
| has_trivial_move_constructor_test.test | RUN | 0.122825 | 0.422242 | 0.690975 | 0.001310 | 0.001382 | 0.001276 |
| has_trivial_move_assign_test.test | RUN | 0.124129 | 0.420620 | 0.663471 | 0.001240 | 0.001485 | 0.001326 |
| has_trivial_destructor_test.test | RUN | 0.124163 | 0.424302 | 0.696212 | 0.001284 | 0.001334 | 0.001176 |
| has_trivial_copy_test.test | RUN | 0.124443 | 0.447862 | 0.692011 | 0.001364 | 0.001697 | 0.001194 |
| has_trivial_constr_test.test | RUN | 0.126899 | 0.453604 | 0.710024 | 0.001065 | 0.001621 | 0.001366 |
| has_trivial_assign_test.test | RUN | 0.124989 | 0.448905 | 0.690903 | 0.001207 | 0.001503 | 0.001416 |
| has_right_shift_test.test | RUN | 0.190663 | 0.831215 | 1.564742 | 0.001236 | 0.001418 | 0.001146 |
| has_right_shift_assign_test.test | RUN | 0.184597 | 0.780595 | 1.467888 | 0.001177 | 0.001317 | 0.001192 |
| has_prefix_classes3_test.test | RUN | 0.133671 | 0.463836 | 0.743965 | 0.001133 | 0.001255 | 0.001242 |
| has_prefix_classes2_test.test | RUN | 0.134345 | 0.452862 | 0.736615 | 0.001100 | 0.001284 | 0.001454 |
| has_prefix_classes1_test.test | RUN | 0.134462 | 0.457113 | 0.699780 | 0.001256 | 0.001435 | 0.001377 |
| has_prefix_classes0_test.test | RUN | 0.136225 | 0.472918 | 0.739006 | 0.001208 | 0.001404 | 0.001089 |
| has_pre_increment_test.test | RUN | 0.182487 | 1.015359 | 1.450902 | 0.001268 | 0.001426 | 0.001112 |
| has_pre_decrement_test.test | RUN | 0.183280 | 1.020872 | 1.425626 | 0.001269 | 0.001064 | 0.001204 |
| has_postfix_classes3_test.test | RUN | 0.138176 | 0.459293 | 0.745978 | 0.001062 | 0.001353 | 0.001396 |
| has_postfix_classes2_test.test | RUN | 0.135059 | 0.457071 | 0.727052 | 0.001258 | 0.001173 | 0.001143 |
| has_postfix_classes1_test.test | RUN | 0.138184 | 0.464279 | 0.724873 | 0.001476 | 0.001504 | 0.001216 |
| has_postfix_classes0_test.test | RUN | 0.136693 | 0.460889 | 0.712208 | 0.001225 | 0.001538 | 0.001206 |
| has_post_increment_test.test | RUN | 0.179981 | 1.006183 | 1.515676 | 0.001540 | 0.001414 | 0.001175 |
| has_post_decrement_test.test | RUN | 0.179507 | 1.010681 | 1.509417 | 0.001424 | 0.001273 | 0.001039 |
| has_plus_test.test | RUN | 0.184899 | 0.787110 | 1.469495 | 0.001606 | 0.001431 | 0.001238 |
| has_plus_assign_test.test | RUN | 0.193292 | 0.785201 | 1.463567 | 0.001296 | 0.001542 | 0.001102 |
| has_operator_new_test.test | RUN | 0.123549 | 0.401076 | 0.662761 | 0.001279 | 0.001671 | 0.001282 |
| has_nothrow_destructor_test.test | RUN | 0.127506 | 0.449861 | 0.726548 | 0.001092 | 0.001222 | 0.001207 |
| has_nothrow_copy_test.test | RUN | 0.126242 | 0.429427 | 0.668021 | 0.001375 | 0.001504 | 0.001296 |
| has_nothrow_constr_test.test | RUN | 0.121249 | 0.420593 | 0.639972 | 0.001328 | 0.001585 | 0.001147 |
| has_nothrow_assign_test.test | RUN | 0.125398 | 0.415862 | 0.668165 | 0.001295 | 0.001466 | 0.001145 |
| has_not_equal_to_test.test | RUN | 0.186977 | 1.017145 | 1.480897 | 0.001419 | 0.001696 | 0.001217 |
| has_negate_test.test | RUN | 0.181357 | 0.749209 | 1.393063 | 0.001280 | 0.001470 | 0.001246 |
| has_multiplies_test.test | RUN | 0.187480 | 0.809021 | 1.435875 | 0.001239 | 0.001399 | 0.001251 |
| has_multiplies_assign_test.test | RUN | 0.190097 | 0.790455 | 1.432658 | 0.001354 | 0.001496 | 0.001161 |
| has_modulus_test.test | RUN | 0.184562 | 0.794595 | 1.451351 | 0.001169 | 0.001526 | 0.001363 |
| has_modulus_assign_test.test | RUN | 0.185766 | 0.767722 | 1.446280 | 0.001272 | 0.001377 | 0.001456 |
| has_minus_test.test | RUN | 0.191362 | 0.818719 | 1.445832 | 0.001238 | 0.001321 | 0.001292 |
| has_minus_assign_test.test | RUN | 0.192864 | 0.796609 | 1.465088 | 0.001254 | 0.001565 | 0.001212 |
| has_logical_or_test.test | RUN | 0.185320 | 0.803168 | 1.456816 | 0.001348 | 0.001698 | 0.001270 |
| has_logical_not_test.test | RUN | 0.176589 | 0.768454 | 1.421148 | 0.001419 | 0.001374 | 0.001274 |
| has_logical_and_test.test | RUN | 0.186521 | 0.807630 | 1.444621 | 0.001373 | 0.001510 | 0.001173 |
| has_less_test.test | RUN | 0.182744 | 0.981571 | 1.450187 | 0.001236 | 0.001409 | 0.001060 |
| has_less_equal_test.test | RUN | 0.189235 | 0.993817 | 1.455956 | 0.001194 | 0.001589 | 0.001396 |
| has_left_shift_test.test | RUN | 0.205228 | 1.005992 | 1.836701 | 0.001195 | 0.001420 | 0.001087 |
| has_left_shift_assign_test.test | RUN | 0.182837 | 0.787348 | 1.442596 | 0.001170 | 0.001492 | 0.001362 |
| has_greater_test.test | RUN | 0.189123 | 0.991975 | 1.464644 | 0.001009 | 0.001641 | 0.001030 |
| has_greater_equal_test.test | RUN | 0.191135 | 1.047053 | 1.445697 | 0.001495 | 0.001445 | 0.001197 |
| has_equal_to_test.test | RUN | 0.184061 | 1.051803 | 1.502660 | 0.001176 | 0.001370 | 0.001101 |
| has_divides_test.test | RUN | 0.181710 | 0.780928 | 1.482813 | 0.001241 | 0.001526 | 0.001082 |
| has_divides_assign_test.test | RUN | 0.186775 | 0.781430 | 1.437373 | 0.001162 | 0.001412 | 0.001104 |
| has_dereference_test.test | RUN | 0.183036 | 0.754331 | 1.372454 | 0.001505 | 0.001501 | 0.001190 |
| has_complement_test.test | RUN | 0.180112 | 0.999574 | 1.489287 | 0.001239 | 0.001508 | 0.001139 |
| has_bit_xor_test.test | RUN | 0.180569 | 0.787104 | 1.442551 | 0.001140 | 0.001461 | 0.001270 |
| has_bit_xor_assign_test.test | RUN | 0.186826 | 0.781262 | 1.476252 | 0.001374 | 0.001300 | 0.001182 |
| has_bit_or_test.test | RUN | 0.183200 | 0.773926 | 1.437931 | 0.001473 | 0.001381 | 0.001213 |
| has_bit_or_assign_test.test | RUN | 0.185504 | 0.794451 | 1.485135 | 0.001423 | 0.001561 | 0.001106 |
| has_bit_and_test.test | RUN | 0.183340 | 0.770784 | 1.477465 | 0.001239 | 0.001508 | 0.001105 |
| has_bit_and_assign_test.test | RUN | 0.185328 | 0.793841 | 1.422264 | 0.001292 | 0.001383 | 0.001222 |
| has_binary_classes9_test.test | RUN | 0.197515 | 0.920394 | 1.651398 | 0.001502 | 0.001603 | 0.001323 |
| has_binary_classes8_test.test | RUN | 0.208385 | 0.937690 | 1.688266 | 0.001209 | 0.001437 | 0.001087 |
| has_binary_classes7_test.test | RUN | 0.196246 | 0.950893 | 1.678472 | 0.001279 | 0.001508 | 0.001147 |
| has_binary_classes6_test.test | RUN | 0.199170 | 0.892548 | 1.639171 | 0.001293 | 0.001294 | 0.001242 |
| has_binary_classes5_test.test | RUN | 0.199614 | 0.910748 | 1.640275 | 0.001527 | 0.001572 | 0.001288 |
| has_binary_classes4_test.test | RUN | 0.195568 | 0.935750 | 1.681887 | 0.001281 | 0.001424 | 0.001083 |
| has_binary_classes3_test.test | RUN | 0.202621 | 0.913739 | 1.638321 | 0.001208 | 0.001284 | 0.001239 |
| has_binary_classes2_test.test | RUN | 0.201739 | 0.917146 | 1.669147 | 0.001404 | 0.001197 | 0.001161 |
| has_binary_classes1_test.test | RUN | 0.205087 | 0.958210 | 1.611572 | 0.001303 | 0.001436 | 0.001244 |
| has_binary_classes0_test.test | RUN | 0.204940 | 0.962425 | 1.639441 | 0.001210 | 0.001273 | 0.001194 |
| function_traits_test.test | RUN | 0.092127 | 0.240673 | 0.340482 | 0.001494 | 0.001205 | 0.001272 |
| floating_point_promotion_test.test | RUN | 0.089262 | 0.230385 | 0.324515 | 0.001464 | 0.001536 | 0.001303 |
| extent_test.test | RUN | 0.090909 | 0.238256 | 0.325069 | 0.001428 | 0.001201 | 0.001172 |
| enable_if_test.test | RUN | 0.085233 | 0.209211 | 0.268175 | 0.001238 | 0.001422 | 0.001264 |
| disjunction_test.test | RUN | 0.089471 | 0.220199 | 0.279802 | 0.001379 | 0.001505 | 0.001243 |
| detected_test.test | RUN | 0.090432 | 0.204178 | 0.262851 | 0.001394 | 0.001245 | 0.001334 |
| detected_or_test.test | RUN | 0.089131 | 0.210168 | 0.277587 | 0.001310 | 0.001282 | 0.001121 |
| decay_test.test | RUN | 0.223437 | 0.837920 | 1.601415 | 0.001392 | 0.001178 | 0.001235 |
| cxx14_aliases_test.test | RUN | 0.142823 | 0.310598 | 0.428049 | 0.001322 | 0.001318 | 0.001218 |
| copy_reference_test.test | RUN | 0.093744 | 0.209927 | 0.281862 | 0.001371 | 0.001353 | 0.001262 |
| copy_cv_test.test | RUN | 0.092613 | 0.224933 | 0.302608 | 0.001303 | 0.001294 | 0.001200 |
| copy_cv_ref_test.test | RUN | 0.125233 | 0.372527 | 0.680131 | 0.001206 | 0.001257 | 0.001198 |
| conjunction_test.test | RUN | 0.085691 | 0.213913 | 0.279312 | 0.001174 | 0.001364 | 0.001301 |
| conditional_test.test | RUN | 0.087213 | 0.216129 | 0.268921 | 0.001131 | 0.001109 | 0.001242 |
| common_type_test.test | RUN | 0.120738 | 0.322187 | 0.537172 | 0.001336 | 0.001231 | 0.001177 |
| common_type_sfinae_test.test | RUN | 0.086558 | 0.205967 | 0.257948 | 0.001253 | 0.001264 | 0.001149 |
| common_type_sfinae2_test.test | RUN | 0.091257 | 0.212458 | 0.286974 | 0.001381 | 0.001357 | 0.001298 |
| common_type_6_test.test | RUN | 0.089137 | 0.220540 | 0.295297 | 0.001272 | 0.001237 | 0.001203 |
| common_type_5_test.test | RUN | 0.093081 | 0.218842 | 0.294223 | 0.001478 | 0.001514 | 0.001194 |
| common_type_4_test.test | RUN | 0.098295 | 0.236017 | 0.333087 | 0.001332 | 0.001188 | 0.001190 |
| common_type_3_test.test | RUN | 0.084759 | 0.204538 | 0.256215 | 0.001268 | 0.001340 | 0.001135 |
| common_type_2_test.test | RUN | 0.117849 | 0.325753 | 0.525281 | 0.001257 | 0.001601 | 0.001122 |
| alignment_of_test.test | RUN | 0.096731 | 0.256948 | 0.350894 | 0.001314 | 0.001582 | 0.000940 |
| alignment_of_a2_test.test | RUN | 0.095570 | 0.262509 | 0.341102 | 0.001333 | 0.001313 | 0.001202 |
| aligned_storage_test.test | RUN | 0.100065 | 0.255356 | 0.328667 | 0.001308 | 0.001304 | 0.001242 |
| aligned_storage_empy_test.test | RUN | 0.115606 | 0.288829 | 0.427072 | 0.001465 | 0.001563 | 0.001081 |
| aligned_storage_a2_test.test | RUN | 0.098254 | 0.252844 | 0.322429 | 0.001357 | 0.001583 | 0.001386 |
| add_volatile_test.test | RUN | 0.203616 | 0.720851 | 1.462572 | 0.001253 | 0.001411 | 0.001329 |
| add_rvalue_reference_test.test | RUN | 0.225768 | 0.836890 | 1.683160 | 0.001185 | 0.001349 | 0.001304 |
| add_reference_test.test | RUN | 0.217896 | 0.814627 | 1.666092 | 0.001187 | 0.001574 | 0.001338 |
| add_pointer_test.test | RUN | 0.145076 | 0.450680 | 0.885699 | 0.001284 | 0.001191 | 0.001439 |
| add_lvalue_reference_test.test | RUN | 0.217065 | 0.801830 | 1.713233 | 0.001395 | 0.001208 | 0.001208 |
| add_cv_test.test | RUN | 0.205401 | 0.761292 | 1.611703 | 0.001359 | 0.001160 | 0.001303 |
| add_const_test.test | RUN | 0.207327 | 0.744586 | 1.529534 | 0.001263 | 0.001340 | 0.001390 |
| is_virtual_base_of_fail.test | COMPILE_FAIL | 0.080867 | 0.202504 | 0.254338 | — | — | — |
| is_stateless_fail.test | COMPILE_FAIL | 0.086001 | 0.203765 | 0.265193 | — | — | — |
| is_polymorphic_fail.test | COMPILE_FAIL | 0.082220 | 0.188502 | 0.255447 | — | — | — |
| is_nothrow_move_constructible_fail.test | COMPILE_FAIL | 0.082128 | 0.195196 | 0.245645 | — | — | — |
| is_nothrow_move_assignable_fail.test | COMPILE_FAIL | 0.082301 | 0.191614 | 0.246766 | — | — | — |
| is_list_constructible_fail.test | COMPILE_FAIL | 0.080022 | 0.192225 | 0.247331 | — | — | — |
| is_empty_fail.test | COMPILE_FAIL | 0.083240 | 0.191663 | 0.251333 | — | — | — |
| is_destructible_fail.test | COMPILE_FAIL | 0.079872 | 0.192808 | 0.250315 | — | — | — |
| is_default_constructible_fail.test | COMPILE_FAIL | 0.081743 | 0.189911 | 0.249814 | — | — | — |
| is_copy_constructible_fail.test | COMPILE_FAIL | 0.081875 | 0.187252 | 0.251204 | — | — | — |
| is_copy_assignable_fail.test | COMPILE_FAIL | 0.079995 | 0.192132 | 0.250431 | — | — | — |
| is_convertible_fail.test | COMPILE_FAIL | 0.082101 | 0.195705 | 0.249143 | — | — | — |
| is_convertible2_fail.test | COMPILE_FAIL | 0.082894 | 0.185052 | 0.248571 | — | — | — |
| is_constructible_fail.test | COMPILE_FAIL | 0.081337 | 0.184847 | 0.251376 | — | — | — |
| is_base_of_fail.test | COMPILE_FAIL | 0.080032 | 0.195432 | 0.249246 | — | — | — |
| is_assignable_fail.test | COMPILE_FAIL | 0.079553 | 0.192089 | 0.248792 | — | — | — |
| has_nothrow_destruct_fail.test | COMPILE_FAIL | 0.082407 | 0.183835 | 0.249400 | — | — | — |
| has_nothrow_copy_fail.test | COMPILE_FAIL | 0.084840 | 0.183941 | 0.252130 | — | — | — |
| has_nothrow_cons_fail.test | COMPILE_FAIL | 0.081727 | 0.193811 | 0.251492 | — | — | — |
| has_nothrow_assign_fail.test | COMPILE_FAIL | 0.081735 | 0.192689 | 0.250991 | — | — | — |
| common_type_fail.test | COMPILE_FAIL | 0.082180 | 0.192757 | 0.250984 | — | — | — |
| common_type2_fail.test | COMPILE_FAIL | 0.082495 | 0.189474 | 0.252374 | — | — | — |
| has_nothrow_assign_test_no_intrinsics.test | RUN | 0.125835 | 0.416407 | 0.703913 | 0.001142 | 0.001405 | 0.001520 |
| has_nothrow_constr_test_no_intrinsics.test | RUN | 0.121461 | 0.421262 | 0.690635 | 0.001318 | 0.001188 | 0.001238 |
| has_nothrow_copy_test_no_intrinsics.test | RUN | 0.123907 | 0.422753 | 0.682350 | 0.001270 | 0.000931 | 0.001229 |
| is_nothrow_move_assignable_test_no_intrinsics.test | RUN | 0.128095 | 0.410650 | 0.673918 | 0.000920 | 0.000876 | 0.000926 |
| is_nothrow_move_constructible_test_no_intrinsics.test | RUN | 0.084571 | 0.317510 | 0.398619 | 0.000913 | 0.000978 | 0.000944 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.995× | 0.996×, 0.993× | 1.004× |
| clang | 1.028× | 1.033×, 1.024× | 1.003× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| add_const_test.test | 10 | 0.000801s | 0.000802s | 0.000815s | byte equality observed |
| add_cv_test.test | 10 | 0.000822s | 0.000797s | 0.000820s | byte equality observed |
| add_lvalue_reference_test.test | 10 | 0.000812s | 0.000798s | 0.000805s | byte equality observed |
| add_pointer_test.test | 10 | 0.000793s | 0.000815s | 0.000782s | byte equality observed |
| add_reference_test.test | 10 | 0.000804s | 0.000821s | 0.000805s | byte equality observed |
| add_rvalue_reference_test.test | 10 | 0.000809s | 0.000790s | 0.000819s | byte equality observed |
| add_volatile_test.test | 10 | 0.000815s | 0.000802s | 0.000838s | byte equality observed |
| aligned_storage_a2_test.test | 10 | 0.000835s | 0.000842s | 0.000845s | byte equality observed |
| aligned_storage_empy_test.test | 10 | 0.000805s | 0.000815s | 0.000788s | byte equality observed |
| aligned_storage_test.test | 10 | 0.000846s | 0.000852s | 0.000837s | byte equality observed |
| alignment_of_a2_test.test | 10 | 0.000834s | 0.000815s | 0.000801s | byte equality observed |
| alignment_of_test.test | 10 | 0.000802s | 0.000833s | 0.000789s | byte equality observed |
| common_type_2_test.test | 10 | 0.000797s | 0.000798s | 0.000809s | byte equality observed |
| common_type_3_test.test | 10 | 0.000790s | 0.000803s | 0.000774s | byte equality observed |
| common_type_4_test.test | 10 | 0.000795s | 0.000790s | 0.000789s | byte equality observed |
| common_type_5_test.test | 10 | 0.000796s | 0.000806s | 0.000811s | byte equality observed |
| common_type_6_test.test | 10 | 0.000810s | 0.000803s | 0.000822s | byte equality observed |
| common_type_sfinae2_test.test | 10 | 0.000811s | 0.000814s | 0.000824s | byte equality observed |
| common_type_sfinae_test.test | 10 | 0.000801s | 0.000802s | 0.000797s | byte equality observed |
| common_type_test.test | 10 | 0.000816s | 0.000804s | 0.000816s | byte equality observed |
| conditional_test.test | 10 | 0.000796s | 0.000815s | 0.000798s | byte equality observed |
| conjunction_test.test | 10 | 0.000819s | 0.000795s | 0.000788s | byte equality observed |
| copy_cv_ref_test.test | 10 | 0.000808s | 0.000793s | 0.000802s | byte equality observed |
| copy_cv_test.test | 10 | 0.000800s | 0.000785s | 0.000782s | byte equality observed |
| copy_reference_test.test | 10 | 0.000813s | 0.000785s | 0.000781s | byte equality observed |
| cxx14_aliases_test.test | 10 | 0.000801s | 0.000795s | 0.000815s | byte equality observed |
| decay_test.test | 10 | 0.000790s | 0.000796s | 0.000804s | byte equality observed |
| detected_or_test.test | 10 | 0.000802s | 0.000786s | 0.000810s | byte equality observed |
| detected_test.test | 10 | 0.000805s | 0.000786s | 0.000814s | byte equality observed |
| disjunction_test.test | 10 | 0.000827s | 0.000782s | 0.000782s | byte equality observed |
| enable_if_test.test | 10 | 0.000827s | 0.000764s | 0.000787s | byte equality observed |
| extent_test.test | 10 | 0.000800s | 0.000817s | 0.000776s | byte equality observed |
| floating_point_promotion_test.test | 10 | 0.000817s | 0.000803s | 0.000783s | byte equality observed |
| function_traits_test.test | 10 | 0.000820s | 0.000805s | 0.000795s | byte equality observed |
| has_binary_classes0_test.test | 10 | 0.000808s | 0.000817s | 0.000794s | byte equality observed |
| has_binary_classes1_test.test | 10 | 0.000796s | 0.000811s | 0.000827s | byte equality observed |
| has_binary_classes2_test.test | 10 | 0.000795s | 0.000793s | 0.000816s | byte equality observed |
| has_binary_classes3_test.test | 10 | 0.000804s | 0.000786s | 0.000834s | byte equality observed |
| has_binary_classes4_test.test | 10 | 0.000800s | 0.000804s | 0.000793s | byte equality observed |
| has_binary_classes5_test.test | 10 | 0.000797s | 0.000801s | 0.000802s | byte equality observed |
| has_binary_classes6_test.test | 10 | 0.000794s | 0.000800s | 0.000823s | byte equality observed |
| has_binary_classes7_test.test | 10 | 0.000795s | 0.000791s | 0.000820s | byte equality observed |
| has_binary_classes8_test.test | 10 | 0.000813s | 0.000804s | 0.000822s | byte equality observed |
| has_binary_classes9_test.test | 10 | 0.000780s | 0.000799s | 0.000830s | byte equality observed |
| has_bit_and_assign_test.test | 10 | 0.000793s | 0.000790s | 0.000802s | byte equality observed |
| has_bit_and_test.test | 10 | 0.000784s | 0.000795s | 0.000815s | byte equality observed |
| has_bit_or_assign_test.test | 10 | 0.000798s | 0.000799s | 0.000775s | byte equality observed |
| has_bit_or_test.test | 10 | 0.000788s | 0.000820s | 0.000796s | byte equality observed |
| has_bit_xor_assign_test.test | 10 | 0.000799s | 0.000803s | 0.000816s | byte equality observed |
| has_bit_xor_test.test | 10 | 0.000806s | 0.000814s | 0.000824s | byte equality observed |
| has_complement_test.test | 10 | 0.000807s | 0.000788s | 0.000830s | byte equality observed |
| has_dereference_test.test | 10 | 0.000788s | 0.000817s | 0.000798s | byte equality observed |
| has_divides_assign_test.test | 10 | 0.000800s | 0.000831s | 0.000806s | byte equality observed |
| has_divides_test.test | 10 | 0.000798s | 0.000817s | 0.000805s | byte equality observed |
| has_equal_to_test.test | 10 | 0.000813s | 0.000830s | 0.000832s | byte equality observed |
| has_greater_equal_test.test | 10 | 0.000801s | 0.000823s | 0.000775s | byte equality observed |
| has_greater_test.test | 10 | 0.000797s | 0.000797s | 0.000782s | byte equality observed |
| has_left_shift_assign_test.test | 10 | 0.000797s | 0.000817s | 0.000770s | byte equality observed |
| has_left_shift_test.test | 10 | 0.000812s | 0.000823s | 0.000779s | byte equality observed |
| has_less_equal_test.test | 10 | 0.000819s | 0.000844s | 0.000800s | byte equality observed |
| has_less_test.test | 10 | 0.000814s | 0.000850s | 0.000828s | byte equality observed |
| has_logical_and_test.test | 10 | 0.000800s | 0.000831s | 0.000842s | byte equality observed |
| has_logical_not_test.test | 10 | 0.000793s | 0.000808s | 0.000838s | byte equality observed |
| has_logical_or_test.test | 10 | 0.000794s | 0.000804s | 0.000799s | byte equality observed |
| has_minus_assign_test.test | 10 | 0.000805s | 0.000806s | 0.000794s | byte equality observed |
| has_minus_test.test | 10 | 0.000806s | 0.000817s | 0.000806s | byte equality observed |
| has_modulus_assign_test.test | 10 | 0.000806s | 0.000810s | 0.000806s | byte equality observed |
| has_modulus_test.test | 10 | 0.000806s | 0.000821s | 0.000821s | byte equality observed |
| has_multiplies_assign_test.test | 10 | 0.000794s | 0.000822s | 0.000817s | byte equality observed |
| has_multiplies_test.test | 10 | 0.000802s | 0.000786s | 0.000795s | byte equality observed |
| has_negate_test.test | 10 | 0.000780s | 0.000803s | 0.000794s | byte equality observed |
| has_not_equal_to_test.test | 10 | 0.000797s | 0.000785s | 0.000815s | byte equality observed |
| has_nothrow_assign_test.test | 10 | 0.000795s | 0.000800s | 0.000813s | byte equality observed |
| has_nothrow_assign_test_no_intrinsics.test | 10 | 0.000796s | 0.000798s | 0.000798s | byte equality observed |
| has_nothrow_constr_test.test | 10 | 0.000787s | 0.000786s | 0.000830s | byte equality observed |
| has_nothrow_constr_test_no_intrinsics.test | 10 | 0.000794s | 0.000780s | 0.000839s | byte equality observed |
| has_nothrow_copy_test.test | 10 | 0.000794s | 0.000796s | 0.000815s | byte equality observed |
| has_nothrow_copy_test_no_intrinsics.test | 10 | 0.000800s | 0.000785s | 0.000790s | byte equality observed |
| has_nothrow_destructor_test.test | 10 | 0.000797s | 0.000809s | 0.000793s | byte equality observed |
| has_operator_new_test.test | 10 | 0.000805s | 0.000775s | 0.000773s | byte equality observed |
| has_plus_assign_test.test | 10 | 0.000807s | 0.000777s | 0.000800s | byte equality observed |
| has_plus_test.test | 10 | 0.000821s | 0.000775s | 0.000789s | byte equality observed |
| has_post_decrement_test.test | 10 | 0.000816s | 0.000784s | 0.000802s | byte equality observed |
| has_post_increment_test.test | 10 | 0.000804s | 0.000783s | 0.000811s | byte equality observed |
| has_postfix_classes0_test.test | 10 | 0.000807s | 0.000794s | 0.000807s | byte equality observed |
| has_postfix_classes1_test.test | 10 | 0.000827s | 0.000817s | 0.000784s | byte equality observed |
| has_postfix_classes2_test.test | 10 | 0.000788s | 0.000799s | 0.000810s | byte equality observed |
| has_postfix_classes3_test.test | 10 | 0.000811s | 0.000784s | 0.000795s | byte equality observed |
| has_pre_decrement_test.test | 10 | 0.000811s | 0.000801s | 0.000814s | byte equality observed |
| has_pre_increment_test.test | 10 | 0.000820s | 0.000804s | 0.000811s | byte equality observed |
| has_prefix_classes0_test.test | 10 | 0.000798s | 0.000817s | 0.000826s | byte equality observed |
| has_prefix_classes1_test.test | 10 | 0.000791s | 0.000824s | 0.000785s | byte equality observed |
| has_prefix_classes2_test.test | 10 | 0.000792s | 0.000809s | 0.000820s | byte equality observed |
| has_prefix_classes3_test.test | 10 | 0.000797s | 0.000802s | 0.000807s | byte equality observed |
| has_right_shift_assign_test.test | 10 | 0.000781s | 0.000800s | 0.000787s | byte equality observed |
| has_right_shift_test.test | 10 | 0.000815s | 0.000815s | 0.000801s | byte equality observed |
| has_trivial_assign_test.test | 10 | 0.000822s | 0.000814s | 0.000844s | byte equality observed |
| has_trivial_constr_test.test | 10 | 0.000807s | 0.000822s | 0.000844s | native test oracle; output varies |
| has_trivial_copy_test.test | 10 | 0.000829s | 0.000843s | 0.000857s | native test oracle; output varies |
| has_trivial_destructor_test.test | 10 | 0.000807s | 0.000815s | 0.000789s | byte equality observed |
| has_trivial_move_assign_test.test | 10 | 0.000798s | 0.000791s | 0.000803s | byte equality observed |
| has_trivial_move_constructor_test.test | 10 | 0.000817s | 0.000798s | 0.000794s | byte equality observed |
| has_unary_minus_test.test | 10 | 0.000806s | 0.000785s | 0.000769s | byte equality observed |
| has_unary_plus_test.test | 10 | 0.000812s | 0.000801s | 0.000823s | byte equality observed |
| has_virtual_destructor_test.test | 10 | 0.000813s | 0.000797s | 0.000791s | byte equality observed |
| integral_constant_test.test | 10 | 0.000372s | 0.000381s | 0.000818s | byte equality observed |
| is_abstract_test.test | 10 | 0.000787s | 0.000786s | 0.000834s | byte equality observed |
| is_arithmetic_test.test | 10 | 0.000791s | 0.000804s | 0.000824s | byte equality observed |
| is_array_test.test | 10 | 0.000788s | 0.000808s | 0.000805s | byte equality observed |
| is_assignable_test.test | 10 | 0.000798s | 0.000784s | 0.000786s | byte equality observed |
| is_base_and_derived_test.test | 10 | 0.000792s | 0.000778s | 0.000802s | byte equality observed |
| is_base_of_test.test | 10 | 0.000797s | 0.000809s | 0.000787s | byte equality observed |
| is_bounded_array_test.test | 10 | 0.000824s | 0.000794s | 0.000807s | byte equality observed |
| is_class_test.test | 10 | 0.000819s | 0.000780s | 0.000806s | byte equality observed |
| is_complete_test.test | 10 | 0.000793s | 0.000789s | 0.000810s | byte equality observed |
| is_complex_test.test | 10 | 0.000788s | 0.000789s | 0.000817s | byte equality observed |
| is_compound_test.test | 10 | 0.000795s | 0.000792s | 0.000825s | byte equality observed |
| is_const_test.test | 10 | 0.000789s | 0.000798s | 0.000813s | byte equality observed |
| is_constructible_test.test | 10 | 0.000801s | 0.000824s | 0.000809s | byte equality observed |
| is_convertible_test.test | 10 | 0.000786s | 0.000795s | 0.000785s | byte equality observed |
| is_copy_assignable_test.test | 10 | 0.000789s | 0.000807s | 0.000802s | byte equality observed |
| is_copy_constructible_test.test | 10 | 0.000794s | 0.000798s | 0.000803s | byte equality observed |
| is_default_constr_test.test | 10 | 0.000805s | 0.000798s | 0.000791s | byte equality observed |
| is_destructible_test.test | 10 | 0.000820s | 0.000799s | 0.000803s | byte equality observed |
| is_detected_exact_test.test | 10 | 0.000819s | 0.000791s | 0.000818s | byte equality observed |
| is_detected_test.test | 10 | 0.000792s | 0.000785s | 0.000812s | byte equality observed |
| is_empty_test.test | 10 | 0.000796s | 0.000789s | 0.000809s | byte equality observed |
| is_enum_test.test | 10 | 0.000807s | 0.000785s | 0.000790s | byte equality observed |
| is_final_test.test | 10 | 0.000806s | 0.000801s | 0.000777s | byte equality observed |
| is_float_test.test | 10 | 0.000817s | 0.000802s | 0.000807s | byte equality observed |
| is_floating_point_test.test | 10 | 0.000807s | 0.000799s | 0.000792s | byte equality observed |
| is_function_test.test | 10 | 0.000816s | 0.000818s | 0.000797s | byte equality observed |
| is_fundamental_test.test | 10 | 0.000822s | 0.000764s | 0.000830s | byte equality observed |
| is_integral_test.test | 10 | 0.000808s | 0.000782s | 0.000827s | byte equality observed |
| is_list_constructible_test.test | 10 | 0.000813s | 0.000804s | 0.000789s | byte equality observed |
| is_lvalue_reference_test.test | 10 | 0.000812s | 0.000807s | 0.000814s | byte equality observed |
| is_member_func_test.test | 10 | 0.000791s | 0.000824s | 0.000797s | byte equality observed |
| is_member_obj_test.test | 10 | 0.000797s | 0.000802s | 0.000792s | byte equality observed |
| is_member_pointer_test.test | 10 | 0.000804s | 0.000823s | 0.000792s | byte equality observed |
| is_noncopyable_test.test | 10 | 0.000783s | 0.000795s | 0.000798s | byte equality observed |
| is_nothrow_move_assignable_test.test | 10 | 0.000810s | 0.000804s | 0.000785s | byte equality observed |
| is_nothrow_move_assignable_test_no_intrinsics.test | 10 | 0.000803s | 0.000799s | 0.000807s | byte equality observed |
| is_nothrow_move_constructible_test.test | 10 | 0.000825s | 0.000789s | 0.000816s | byte equality observed |
| is_nothrow_move_constructible_test_no_intrinsics.test | 10 | 0.000794s | 0.000799s | 0.000781s | byte equality observed |
| is_nothrow_swappable_test.test | 10 | 0.000799s | 0.000811s | 0.000776s | byte equality observed |
| is_object_test.test | 10 | 0.000773s | 0.000832s | 0.000811s | byte equality observed |
| is_pod_test.test | 10 | 0.000797s | 0.000815s | 0.000819s | byte equality observed |
| is_pointer_test.test | 10 | 0.000801s | 0.000781s | 0.000795s | byte equality observed |
| is_polymorphic_test.test | 10 | 0.000782s | 0.000791s | 0.000772s | byte equality observed |
| is_reference_test.test | 10 | 0.000804s | 0.000801s | 0.000792s | byte equality observed |
| is_rvalue_reference_test.test | 10 | 0.000805s | 0.000806s | 0.000787s | byte equality observed |
| is_same_test.test | 10 | 0.000794s | 0.000820s | 0.000792s | byte equality observed |
| is_scalar_test.test | 10 | 0.000801s | 0.000831s | 0.000790s | byte equality observed |
| is_scoped_enum_test.test | 10 | 0.000802s | 0.000834s | 0.000821s | byte equality observed |
| is_signed_test.test | 10 | 0.000809s | 0.000808s | 0.000772s | byte equality observed |
| is_stateless_test.test | 10 | 0.000821s | 0.000787s | 0.000816s | byte equality observed |
| is_swappable_test.test | 10 | 0.000804s | 0.000789s | 0.000856s | byte equality observed |
| is_trivially_copyable_test.test | 10 | 0.000819s | 0.000812s | 0.000844s | byte equality observed |
| is_unbounded_array_test.test | 10 | 0.000816s | 0.000794s | 0.000819s | byte equality observed |
| is_union_test.test | 10 | 0.000792s | 0.000795s | 0.000794s | byte equality observed |
| is_unscoped_enum_test.test | 10 | 0.000785s | 0.000785s | 0.000814s | byte equality observed |
| is_unsigned_test.test | 10 | 0.000797s | 0.000772s | 0.000817s | byte equality observed |
| is_virtual_base_of_test.test | 10 | 0.000794s | 0.000783s | 0.000818s | byte equality observed |
| is_void_test.test | 10 | 0.000784s | 0.000783s | 0.000800s | byte equality observed |
| is_volatile_test.test | 10 | 0.000784s | 0.000769s | 0.000780s | byte equality observed |
| make_signed_test.test | 10 | 0.000791s | 0.000781s | 0.000800s | byte equality observed |
| make_unsigned_test.test | 10 | 0.000801s | 0.000772s | 0.000797s | byte equality observed |
| make_void_test.test | 10 | 0.000820s | 0.000809s | 0.000803s | byte equality observed |
| mpl_interop_test1.test | 10 | 0.000370s | 0.000378s | 0.000776s | byte equality observed |
| mpl_interop_test2.test | 10 | 0.000377s | 0.000384s | 0.000805s | byte equality observed |
| mpl_interop_test3.test | 10 | 0.000370s | 0.000379s | 0.000799s | byte equality observed |
| negation_test.test | 10 | 0.000797s | 0.000797s | 0.000794s | byte equality observed |
| promote_basic_test.test | 10 | 0.000375s | 0.000371s | 0.000802s | byte equality observed |
| promote_enum_msvc_bug_test.test | 10 | 0.000377s | 0.000372s | 0.000793s | byte equality observed |
| promote_enum_test.test | 10 | 0.000367s | 0.000372s | 0.000779s | byte equality observed |
| promote_mpl_test.test | 10 | 0.000368s | 0.000379s | 0.000825s | byte equality observed |
| rank_test.test | 10 | 0.000809s | 0.000768s | 0.000811s | byte equality observed |
| remove_all_extents_test.test | 10 | 0.000799s | 0.000813s | 0.000806s | byte equality observed |
| remove_bounds_test.test | 10 | 0.000808s | 0.000780s | 0.000795s | byte equality observed |
| remove_const_test.test | 10 | 0.000803s | 0.000791s | 0.000785s | byte equality observed |
| remove_cv_ref_test.test | 10 | 0.000806s | 0.000792s | 0.000824s | byte equality observed |
| remove_cv_test.test | 10 | 0.000795s | 0.000777s | 0.000784s | byte equality observed |
| remove_extent_test.test | 10 | 0.000829s | 0.000803s | 0.000798s | byte equality observed |
| remove_pointer_test.test | 10 | 0.000809s | 0.000796s | 0.000811s | byte equality observed |
| remove_reference_test.test | 10 | 0.000802s | 0.000779s | 0.000813s | byte equality observed |
| remove_volatile_test.test | 10 | 0.000790s | 0.000795s | 0.000801s | byte equality observed |
| tricky_abstract_type_test.test | 10 | 0.000800s | 0.000782s | 0.000800s | byte equality observed |
| tricky_add_pointer_test.test | 10 | 0.000805s | 0.000788s | 0.000811s | byte equality observed |
| tricky_function_type_test.test | 10 | 0.000796s | 0.000797s | 0.000799s | byte equality observed |
| tricky_incomplete_type_test.test | 10 | 0.000829s | 0.000780s | 0.000820s | byte equality observed |
| tricky_is_enum_test.test | 10 | 0.000810s | 0.000813s | 0.000791s | byte equality observed |
| tricky_partial_spec_test.test | 10 | 0.000819s | 0.000794s | 0.000794s | byte equality observed |
| tricky_rvalue_test.test | 10 | 0.000796s | 0.000786s | 0.000805s | byte equality observed |
| type_identity_test.test | 10 | 0.000800s | 0.000801s | 0.000811s | byte equality observed |
| type_traits_test.test | 10 | 0.000374s | 0.000375s | 0.000802s | byte equality observed |
| type_with_alignment_test.test | 10 | 0.000852s | 0.000876s | 0.000838s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
