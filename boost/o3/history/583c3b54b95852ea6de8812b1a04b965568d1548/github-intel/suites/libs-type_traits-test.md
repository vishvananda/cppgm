# libs/type_traits/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| type_with_alignment_test.test | RUN | 0.095217 | 0.265843 | 0.382440 | 0.001272 | 0.001244 | 0.001183 |
| type_traits_test.test | RUN | 0.130577 | 0.278601 | 0.362193 | 0.000514 | 0.000452 | 0.001140 |
| type_identity_test.test | RUN | 0.249167 | 0.946852 | 2.015593 | 0.001280 | 0.001204 | 0.001187 |
| tricky_rvalue_test.test | RUN | 0.088729 | 0.212984 | 0.300096 | 0.001299 | 0.001197 | 0.001053 |
| tricky_partial_spec_test.test | RUN | 0.109400 | 0.307234 | 0.491874 | 0.001161 | 0.001123 | 0.001157 |
| tricky_is_enum_test.test | RUN | 0.085361 | 0.203063 | 0.271397 | 0.001271 | 0.001060 | 0.001441 |
| tricky_incomplete_type_test.test | RUN | 0.137651 | 0.319835 | 0.450372 | 0.001156 | 0.001263 | 0.001214 |
| tricky_function_type_test.test | RUN | 0.116207 | 0.331964 | 0.522031 | 0.001204 | 0.001200 | 0.001280 |
| tricky_add_pointer_test.test | RUN | 0.172499 | 0.565764 | 1.134333 | 0.001193 | 0.001177 | 0.001323 |
| tricky_abstract_type_test.test | RUN | 0.089908 | 0.206659 | 0.284602 | 0.001353 | 0.001250 | 0.000960 |
| remove_volatile_test.test | RUN | 0.226532 | 0.818450 | 1.749743 | 0.001293 | 0.001300 | 0.001184 |
| remove_reference_test.test | RUN | 0.235890 | 0.859174 | 1.867954 | 0.001271 | 0.001192 | 0.001255 |
| remove_pointer_test.test | RUN | 0.244890 | 0.902173 | 1.956430 | 0.001349 | 0.001222 | 0.001202 |
| remove_extent_test.test | RUN | 0.235269 | 0.866714 | 1.848761 | 0.001340 | 0.001272 | 0.001211 |
| remove_cv_test.test | RUN | 0.235634 | 0.863023 | 1.866758 | 0.001447 | 0.001310 | 0.001244 |
| remove_cv_ref_test.test | RUN | 0.492758 | 2.096744 | 4.483381 | 0.001195 | 0.001128 | 0.001120 |
| remove_const_test.test | RUN | 0.222462 | 0.801940 | 1.753629 | 0.001384 | 0.001345 | 0.001309 |
| remove_bounds_test.test | RUN | 0.237364 | 0.868368 | 1.886647 | 0.001186 | 0.001169 | 0.001158 |
| remove_all_extents_test.test | RUN | 0.239854 | 0.870778 | 1.784080 | 0.001128 | 0.001326 | 0.001259 |
| rank_test.test | RUN | 0.093910 | 0.219838 | 0.306743 | 0.001232 | 0.001277 | 0.001188 |
| promote_mpl_test.test | RUN | 0.079396 | 0.196185 | 0.218620 | 0.000490 | 0.000500 | 0.001211 |
| promote_enum_test.test | RUN | 0.017857 | 0.047202 | 0.055023 | 0.000519 | 0.000478 | 0.001173 |
| promote_enum_msvc_bug_test.test | RUN | 0.016288 | 0.038746 | 0.045955 | 0.000431 | 0.000462 | 0.001181 |
| promote_basic_test.test | RUN | 0.018621 | 0.053570 | 0.056834 | 0.000544 | 0.000501 | 0.001184 |
| negation_test.test | RUN | 0.087652 | 0.198512 | 0.265823 | 0.001244 | 0.001075 | 0.001221 |
| mpl_interop_test3.test | RUN | 0.075246 | 0.187012 | 0.205888 | 0.000532 | 0.000445 | 0.001082 |
| mpl_interop_test2.test | RUN | 0.025963 | 0.054564 | 0.054864 | 0.000582 | 0.000446 | 0.001164 |
| mpl_interop_test1.test | RUN | 0.015257 | 0.036643 | 0.041644 | 0.000473 | 0.000502 | 0.001122 |
| make_void_test.test | RUN | 0.091125 | 0.215070 | 0.295443 | 0.001182 | 0.001357 | 0.001303 |
| make_unsigned_test.test | RUN | 0.105265 | 0.284073 | 0.411932 | 0.001287 | 0.001227 | 0.001268 |
| make_signed_test.test | RUN | 0.105174 | 0.288616 | 0.408374 | 0.001214 | 0.001199 | 0.001118 |
| is_volatile_test.test | RUN | 0.098666 | 0.244613 | 0.352928 | 0.001136 | 0.001199 | 0.001131 |
| is_void_test.test | RUN | 0.094017 | 0.228608 | 0.314747 | 0.001483 | 0.001151 | 0.001302 |
| is_virtual_base_of_test.test | RUN | 0.104798 | 0.291525 | 0.450029 | 0.001155 | 0.001174 | 0.001061 |
| is_unsigned_test.test | RUN | 0.091758 | 0.236605 | 0.340880 | 0.001045 | 0.001406 | 0.001159 |
| is_unscoped_enum_test.test | RUN | 0.093489 | 0.207209 | 0.282925 | 0.001188 | 0.001168 | 0.001258 |
| is_union_test.test | RUN | 0.098337 | 0.267841 | 0.388089 | 0.001313 | 0.001235 | 0.001356 |
| is_unbounded_array_test.test | RUN | 0.091192 | 0.225516 | 0.323132 | 0.001208 | 0.001212 | 0.001308 |
| is_trivially_copyable_test.test | RUN | 0.144769 | 0.468636 | 0.786989 | 0.001322 | 0.001168 | 0.001254 |
| is_swappable_test.test | RUN | 0.119730 | 0.360307 | 0.577084 | 0.001143 | 0.001222 | 0.001115 |
| is_stateless_test.test | RUN | 0.134616 | 0.413030 | 0.661074 | 0.001377 | 0.001212 | 0.001290 |
| is_signed_test.test | RUN | 0.093027 | 0.234315 | 0.331477 | 0.001522 | 0.001322 | 0.001008 |
| is_scoped_enum_test.test | RUN | 0.090238 | 0.212139 | 0.280117 | 0.001416 | 0.001262 | 0.001321 |
| is_scalar_test.test | RUN | 0.116205 | 0.371043 | 0.564756 | 0.001285 | 0.001254 | 0.001274 |
| is_same_test.test | RUN | 0.089685 | 0.223080 | 0.309182 | 0.001357 | 0.001241 | 0.001302 |
| is_rvalue_reference_test.test | RUN | 0.093091 | 0.249219 | 0.361211 | 0.001368 | 0.001224 | 0.001152 |
| is_reference_test.test | RUN | 0.095642 | 0.250213 | 0.356494 | 0.001523 | 0.001196 | 0.001158 |
| is_polymorphic_test.test | RUN | 0.098760 | 0.262801 | 0.391274 | 0.001235 | 0.001219 | 0.001232 |
| is_pointer_test.test | RUN | 0.097442 | 0.254748 | 0.372055 | 0.001532 | 0.001236 | 0.001163 |
| is_pod_test.test | RUN | 0.125161 | 0.409648 | 0.684643 | 0.001300 | 0.001258 | 0.001164 |
| is_object_test.test | RUN | 0.089807 | 0.219498 | 0.297784 | 0.001288 | 0.001173 | 0.001139 |
| is_nothrow_swappable_test.test | RUN | 0.130759 | 0.392823 | 0.622244 | 0.001242 | 0.001285 | 0.001235 |
| is_nothrow_move_constructible_test.test | RUN | 0.122966 | 0.391911 | 0.671155 | 0.000940 | 0.001036 | 0.001208 |
| is_nothrow_move_assignable_test.test | RUN | 0.122845 | 0.404687 | 0.677311 | 0.001114 | 0.001278 | 0.001263 |
| is_noncopyable_test.test | RUN | 0.090719 | 0.218915 | 0.285244 | 0.001168 | 0.001190 | 0.001158 |
| is_member_pointer_test.test | RUN | 0.097037 | 0.219623 | 0.302146 | 0.001274 | 0.001201 | 0.001221 |
| is_member_obj_test.test | RUN | 0.090939 | 0.227160 | 0.318503 | 0.001225 | 0.001016 | 0.001087 |
| is_member_func_test.test | RUN | 0.090860 | 0.242163 | 0.338408 | 0.001320 | 0.001201 | 0.001125 |
| is_lvalue_reference_test.test | RUN | 0.093759 | 0.252605 | 0.369294 | 0.001122 | 0.001162 | 0.001138 |
| is_list_constructible_test.test | RUN | 0.115938 | 0.294917 | 0.405587 | 0.001256 | 0.001240 | 0.001195 |
| is_integral_test.test | RUN | 0.111733 | 0.348854 | 0.554158 | 0.001109 | 0.001124 | 0.001247 |
| is_fundamental_test.test | RUN | 0.110844 | 0.359156 | 0.571704 | 0.001116 | 0.001160 | 0.001111 |
| is_function_test.test | RUN | 0.095751 | 0.242162 | 0.332286 | 0.001080 | 0.001322 | 0.001218 |
| is_floating_point_test.test | RUN | 0.100124 | 0.255344 | 0.363983 | 0.001403 | 0.001301 | 0.001116 |
| is_float_test.test | RUN | 0.095804 | 0.257075 | 0.373232 | 0.001014 | 0.001063 | 0.001099 |
| is_final_test.test | RUN | 0.096562 | 0.254511 | 0.373825 | 0.001232 | 0.001201 | 0.001167 |
| is_enum_test.test | RUN | 0.087958 | 0.220103 | 0.293108 | 0.001317 | 0.001075 | 0.001047 |
| is_empty_test.test | RUN | 0.098240 | 0.240270 | 0.332533 | 0.001316 | 0.001150 | 0.001251 |
| is_detected_test.test | RUN | 0.087995 | 0.200189 | 0.276814 | 0.001281 | 0.001181 | 0.001041 |
| is_detected_exact_test.test | RUN | 0.087007 | 0.208768 | 0.274698 | 0.001063 | 0.001115 | 0.001058 |
| is_destructible_test.test | RUN | 0.119573 | 0.387700 | 0.663593 | 0.001325 | 0.001239 | 0.001214 |
| is_default_constr_test.test | RUN | 0.129796 | 0.410929 | 0.662116 | 0.001257 | 0.001181 | 0.001177 |
| is_copy_constructible_test.test | RUN | 0.128189 | 0.426790 | 0.722207 | 0.000905 | 0.001247 | 0.001160 |
| is_copy_assignable_test.test | RUN | 0.127524 | 0.424013 | 0.721749 | 0.001182 | 0.001244 | 0.001107 |
| is_convertible_test.test | RUN | 0.125369 | 0.384375 | 0.582913 | 0.001248 | 0.001230 | 0.000956 |
| is_constructible_test.test | RUN | 0.105653 | 0.271881 | 0.418548 | 0.001175 | 0.001085 | 0.001182 |
| is_const_test.test | RUN | 0.092375 | 0.237938 | 0.349178 | 0.001277 | 0.000923 | 0.001113 |
| is_compound_test.test | RUN | 0.090564 | 0.213509 | 0.291014 | 0.001320 | 0.001089 | 0.001268 |
| is_complex_test.test | RUN | 0.117432 | 0.275455 | 0.390206 | 0.001429 | 0.001227 | 0.001268 |
| is_complete_test.test | RUN | 0.105710 | 0.285933 | 0.430028 | 0.001320 | 0.001084 | 0.001164 |
| is_class_test.test | RUN | 0.095513 | 0.250669 | 0.367638 | 0.001249 | 0.001217 | 0.001119 |
| is_bounded_array_test.test | RUN | 0.089708 | 0.228376 | 0.318585 | 0.001313 | 0.001152 | 0.001216 |
| is_base_of_test.test | RUN | 0.095521 | 0.246398 | 0.363642 | 0.001227 | 0.001259 | 0.001082 |
| is_base_and_derived_test.test | RUN | 0.093964 | 0.246497 | 0.348506 | 0.001279 | 0.001300 | 0.001098 |
| is_assignable_test.test | RUN | 0.113731 | 0.351512 | 0.535232 | 0.001164 | 0.001287 | 0.001445 |
| is_array_test.test | RUN | 0.092556 | 0.240340 | 0.344812 | 0.001477 | 0.000996 | 0.001165 |
| is_arithmetic_test.test | RUN | 0.114037 | 0.357729 | 0.575221 | 0.001260 | 0.001337 | 0.001195 |
| is_abstract_test.test | RUN | 0.206863 | 0.940736 | 1.995721 | 0.001254 | 0.001362 | 0.001236 |
| integral_constant_test.test | RUN | 0.013825 | 0.039206 | 0.040463 | 0.000448 | 0.000539 | 0.001228 |
| has_virtual_destructor_test.test | RUN | 0.098353 | 0.277810 | 0.422569 | 0.001193 | 0.001219 | 0.001389 |
| has_unary_plus_test.test | RUN | 0.188564 | 1.008613 | 1.479087 | 0.001141 | 0.001246 | 0.001207 |
| has_unary_minus_test.test | RUN | 0.187515 | 1.011467 | 1.437817 | 0.001180 | 0.001213 | 0.001185 |
| has_trivial_move_constructor_test.test | RUN | 0.129394 | 0.413046 | 0.702510 | 0.001511 | 0.001204 | 0.001327 |
| has_trivial_move_assign_test.test | RUN | 0.122436 | 0.415484 | 0.690460 | 0.001288 | 0.001250 | 0.001154 |
| has_trivial_destructor_test.test | RUN | 0.131190 | 0.416790 | 0.676537 | 0.001194 | 0.001202 | 0.001140 |
| has_trivial_copy_test.test | RUN | 0.132383 | 0.437322 | 0.716622 | 0.001122 | 0.001392 | 0.001221 |
| has_trivial_constr_test.test | RUN | 0.131337 | 0.447339 | 0.715562 | 0.001246 | 0.001221 | 0.001213 |
| has_trivial_assign_test.test | RUN | 0.132711 | 0.435237 | 0.718680 | 0.001247 | 0.001200 | 0.001281 |
| has_right_shift_test.test | RUN | 0.196776 | 0.799953 | 1.564142 | 0.001446 | 0.001170 | 0.001002 |
| has_right_shift_assign_test.test | RUN | 0.187128 | 0.755401 | 1.430163 | 0.001205 | 0.001239 | 0.001119 |
| has_prefix_classes3_test.test | RUN | 0.137141 | 0.453016 | 0.753316 | 0.001184 | 0.001300 | 0.001118 |
| has_prefix_classes2_test.test | RUN | 0.143880 | 0.451237 | 0.728905 | 0.001243 | 0.001087 | 0.001129 |
| has_prefix_classes1_test.test | RUN | 0.139521 | 0.456384 | 0.698816 | 0.001211 | 0.001182 | 0.001197 |
| has_prefix_classes0_test.test | RUN | 0.141428 | 0.452565 | 0.743576 | 0.001148 | 0.001204 | 0.001140 |
| has_pre_increment_test.test | RUN | 0.186097 | 0.965202 | 1.454364 | 0.001530 | 0.001217 | 0.001236 |
| has_pre_decrement_test.test | RUN | 0.184598 | 0.962793 | 1.421386 | 0.001206 | 0.000913 | 0.001183 |
| has_postfix_classes3_test.test | RUN | 0.139854 | 0.448544 | 0.754299 | 0.001305 | 0.001328 | 0.001278 |
| has_postfix_classes2_test.test | RUN | 0.141009 | 0.448963 | 0.701465 | 0.001275 | 0.001084 | 0.001055 |
| has_postfix_classes1_test.test | RUN | 0.138917 | 0.453179 | 0.742276 | 0.001519 | 0.001272 | 0.001118 |
| has_postfix_classes0_test.test | RUN | 0.139369 | 0.452409 | 0.726070 | 0.001154 | 0.001286 | 0.001136 |
| has_post_increment_test.test | RUN | 0.187213 | 0.957302 | 1.474527 | 0.001261 | 0.001415 | 0.001102 |
| has_post_decrement_test.test | RUN | 0.188082 | 0.979756 | 1.467431 | 0.001184 | 0.001221 | 0.001069 |
| has_plus_test.test | RUN | 0.188726 | 0.732918 | 1.516824 | 0.001324 | 0.001321 | 0.001342 |
| has_plus_assign_test.test | RUN | 0.192536 | 0.756007 | 1.519235 | 0.001246 | 0.001117 | 0.001154 |
| has_operator_new_test.test | RUN | 0.128230 | 0.397908 | 0.662638 | 0.001395 | 0.001136 | 0.001168 |
| has_nothrow_destructor_test.test | RUN | 0.132533 | 0.437267 | 0.725063 | 0.001139 | 0.001229 | 0.001116 |
| has_nothrow_copy_test.test | RUN | 0.126972 | 0.419223 | 0.686001 | 0.001351 | 0.001336 | 0.001215 |
| has_nothrow_constr_test.test | RUN | 0.124804 | 0.407100 | 0.676368 | 0.001166 | 0.001214 | 0.000883 |
| has_nothrow_assign_test.test | RUN | 0.128515 | 0.410645 | 0.653094 | 0.001418 | 0.001208 | 0.001203 |
| has_not_equal_to_test.test | RUN | 0.194996 | 0.949220 | 1.463579 | 0.001200 | 0.001322 | 0.001254 |
| has_negate_test.test | RUN | 0.184312 | 0.736088 | 1.432994 | 0.001199 | 0.001146 | 0.001382 |
| has_multiplies_test.test | RUN | 0.193609 | 0.749754 | 1.486163 | 0.001230 | 0.001275 | 0.001254 |
| has_multiplies_assign_test.test | RUN | 0.196173 | 0.743212 | 1.437010 | 0.001389 | 0.001318 | 0.001142 |
| has_modulus_test.test | RUN | 0.190976 | 0.749967 | 1.436988 | 0.001260 | 0.001276 | 0.001287 |
| has_modulus_assign_test.test | RUN | 0.191235 | 0.753519 | 1.517807 | 0.001225 | 0.001283 | 0.001362 |
| has_minus_test.test | RUN | 0.196115 | 0.770056 | 1.445218 | 0.001184 | 0.001165 | 0.001104 |
| has_minus_assign_test.test | RUN | 0.194452 | 0.754335 | 1.520120 | 0.001408 | 0.001168 | 0.001206 |
| has_logical_or_test.test | RUN | 0.187967 | 0.764979 | 1.436378 | 0.001494 | 0.001334 | 0.001246 |
| has_logical_not_test.test | RUN | 0.180340 | 0.731665 | 1.451988 | 0.001236 | 0.001187 | 0.001393 |
| has_logical_and_test.test | RUN | 0.184755 | 0.757808 | 1.431855 | 0.001090 | 0.001165 | 0.001134 |
| has_less_test.test | RUN | 0.188933 | 0.955895 | 1.481907 | 0.001381 | 0.001366 | 0.001150 |
| has_less_equal_test.test | RUN | 0.189045 | 0.969995 | 1.445823 | 0.001375 | 0.001212 | 0.001281 |
| has_left_shift_test.test | RUN | 0.205778 | 0.945066 | 1.868463 | 0.001200 | 0.001293 | 0.001155 |
| has_left_shift_assign_test.test | RUN | 0.188944 | 0.743000 | 1.432448 | 0.001129 | 0.001392 | 0.001188 |
| has_greater_test.test | RUN | 0.188967 | 0.949144 | 1.499595 | 0.001451 | 0.001301 | 0.001164 |
| has_greater_equal_test.test | RUN | 0.188765 | 0.989223 | 1.448955 | 0.001413 | 0.001359 | 0.001202 |
| has_equal_to_test.test | RUN | 0.189187 | 0.985834 | 1.444095 | 0.001292 | 0.001170 | 0.001258 |
| has_divides_test.test | RUN | 0.190009 | 0.737638 | 1.487090 | 0.001057 | 0.001230 | 0.001273 |
| has_divides_assign_test.test | RUN | 0.189147 | 0.744593 | 1.478796 | 0.001385 | 0.001195 | 0.001178 |
| has_dereference_test.test | RUN | 0.182442 | 0.718054 | 1.369984 | 0.001454 | 0.001279 | 0.001383 |
| has_complement_test.test | RUN | 0.183117 | 0.962335 | 1.423213 | 0.001235 | 0.001178 | 0.001318 |
| has_bit_xor_test.test | RUN | 0.189694 | 0.756651 | 1.493195 | 0.001167 | 0.001202 | 0.001195 |
| has_bit_xor_assign_test.test | RUN | 0.188250 | 0.735415 | 1.494400 | 0.001322 | 0.001285 | 0.001239 |
| has_bit_or_test.test | RUN | 0.186968 | 0.736298 | 1.397361 | 0.001235 | 0.001386 | 0.001099 |
| has_bit_or_assign_test.test | RUN | 0.187846 | 0.754162 | 1.479283 | 0.001182 | 0.001237 | 0.001251 |
| has_bit_and_test.test | RUN | 0.189373 | 0.744240 | 1.448110 | 0.001154 | 0.001259 | 0.001170 |
| has_bit_and_assign_test.test | RUN | 0.189591 | 0.740998 | 1.450533 | 0.001247 | 0.001233 | 0.001173 |
| has_binary_classes9_test.test | RUN | 0.201226 | 0.891646 | 1.641761 | 0.001456 | 0.001474 | 0.001252 |
| has_binary_classes8_test.test | RUN | 0.202590 | 0.901539 | 1.668372 | 0.001188 | 0.001348 | 0.001288 |
| has_binary_classes7_test.test | RUN | 0.205863 | 0.907921 | 1.679840 | 0.001105 | 0.001173 | 0.001129 |
| has_binary_classes6_test.test | RUN | 0.203597 | 0.859932 | 1.671440 | 0.001306 | 0.001281 | 0.001279 |
| has_binary_classes5_test.test | RUN | 0.208047 | 0.877251 | 1.650299 | 0.001492 | 0.001286 | 0.001312 |
| has_binary_classes4_test.test | RUN | 0.203165 | 0.892421 | 1.696298 | 0.001216 | 0.001321 | 0.001465 |
| has_binary_classes3_test.test | RUN | 0.202821 | 0.919238 | 1.685388 | 0.001203 | 0.001202 | 0.000946 |
| has_binary_classes2_test.test | RUN | 0.208352 | 0.901100 | 1.656532 | 0.001292 | 0.001273 | 0.001199 |
| has_binary_classes1_test.test | RUN | 0.209939 | 0.900645 | 1.645527 | 0.001309 | 0.001350 | 0.001246 |
| has_binary_classes0_test.test | RUN | 0.207169 | 0.916611 | 1.665240 | 0.001140 | 0.001092 | 0.001068 |
| function_traits_test.test | RUN | 0.093436 | 0.235834 | 0.361755 | 0.001344 | 0.001254 | 0.001186 |
| floating_point_promotion_test.test | RUN | 0.096303 | 0.234966 | 0.317569 | 0.001187 | 0.001347 | 0.001231 |
| extent_test.test | RUN | 0.096025 | 0.239023 | 0.342780 | 0.001237 | 0.001294 | 0.000848 |
| enable_if_test.test | RUN | 0.086913 | 0.202123 | 0.272870 | 0.001029 | 0.001159 | 0.001213 |
| disjunction_test.test | RUN | 0.088191 | 0.209558 | 0.288783 | 0.001099 | 0.001276 | 0.001063 |
| detected_test.test | RUN | 0.091635 | 0.201346 | 0.251915 | 0.001139 | 0.001166 | 0.001236 |
| detected_or_test.test | RUN | 0.090471 | 0.211039 | 0.279200 | 0.001418 | 0.001129 | 0.001171 |
| decay_test.test | RUN | 0.232162 | 0.808922 | 1.579214 | 0.001277 | 0.001435 | 0.001192 |
| cxx14_aliases_test.test | RUN | 0.143719 | 0.313885 | 0.433420 | 0.001416 | 0.001292 | 0.001033 |
| copy_reference_test.test | RUN | 0.087958 | 0.208845 | 0.284489 | 0.001451 | 0.001134 | 0.001084 |
| copy_cv_test.test | RUN | 0.094834 | 0.218059 | 0.315678 | 0.001454 | 0.001178 | 0.001079 |
| copy_cv_ref_test.test | RUN | 0.131255 | 0.369054 | 0.640436 | 0.001164 | 0.001218 | 0.001303 |
| conjunction_test.test | RUN | 0.089203 | 0.218389 | 0.288754 | 0.001455 | 0.001146 | 0.001312 |
| conditional_test.test | RUN | 0.086210 | 0.204665 | 0.278902 | 0.001064 | 0.001235 | 0.001148 |
| common_type_test.test | RUN | 0.122115 | 0.320284 | 0.537394 | 0.001130 | 0.001378 | 0.001273 |
| common_type_sfinae_test.test | RUN | 0.087188 | 0.197831 | 0.256389 | 0.001374 | 0.001158 | 0.001334 |
| common_type_sfinae2_test.test | RUN | 0.091586 | 0.208672 | 0.291691 | 0.001045 | 0.001208 | 0.001026 |
| common_type_6_test.test | RUN | 0.089556 | 0.213147 | 0.296144 | 0.001047 | 0.001205 | 0.001170 |
| common_type_5_test.test | RUN | 0.091622 | 0.213598 | 0.296983 | 0.001208 | 0.001336 | 0.001324 |
| common_type_4_test.test | RUN | 0.098928 | 0.231070 | 0.341077 | 0.001311 | 0.001026 | 0.001143 |
| common_type_3_test.test | RUN | 0.085126 | 0.198469 | 0.261194 | 0.001426 | 0.001140 | 0.001144 |
| common_type_2_test.test | RUN | 0.114419 | 0.301547 | 0.535039 | 0.001145 | 0.001174 | 0.001137 |
| alignment_of_test.test | RUN | 0.097634 | 0.237218 | 0.357925 | 0.001335 | 0.001098 | 0.001142 |
| alignment_of_a2_test.test | RUN | 0.095743 | 0.253815 | 0.350197 | 0.001262 | 0.001106 | 0.001252 |
| aligned_storage_test.test | RUN | 0.099553 | 0.248178 | 0.325828 | 0.001438 | 0.001170 | 0.001260 |
| aligned_storage_empy_test.test | RUN | 0.112429 | 0.280989 | 0.424294 | 0.001157 | 0.001156 | 0.001096 |
| aligned_storage_a2_test.test | RUN | 0.099984 | 0.242182 | 0.322701 | 0.001372 | 0.001326 | 0.001375 |
| add_volatile_test.test | RUN | 0.204934 | 0.710032 | 1.502383 | 0.001170 | 0.001055 | 0.001186 |
| add_rvalue_reference_test.test | RUN | 0.224069 | 0.801432 | 1.703855 | 0.001322 | 0.001190 | 0.001355 |
| add_reference_test.test | RUN | 0.218981 | 0.792654 | 1.707441 | 0.001337 | 0.001222 | 0.001329 |
| add_pointer_test.test | RUN | 0.146466 | 0.443885 | 0.893320 | 0.001106 | 0.001188 | 0.001246 |
| add_lvalue_reference_test.test | RUN | 0.219914 | 0.780181 | 1.682094 | 0.001268 | 0.001120 | 0.001171 |
| add_cv_test.test | RUN | 0.208013 | 0.746822 | 1.578965 | 0.001325 | 0.001177 | 0.001165 |
| add_const_test.test | RUN | 0.208179 | 0.746368 | 1.570249 | 0.001130 | 0.001174 | 0.001096 |
| is_virtual_base_of_fail.test | COMPILE_FAIL | 0.080968 | 0.198549 | 0.263205 | — | — | — |
| is_stateless_fail.test | COMPILE_FAIL | 0.086555 | 0.201733 | 0.269280 | — | — | — |
| is_polymorphic_fail.test | COMPILE_FAIL | 0.081381 | 0.190514 | 0.255525 | — | — | — |
| is_nothrow_move_constructible_fail.test | COMPILE_FAIL | 0.081412 | 0.187839 | 0.252700 | — | — | — |
| is_nothrow_move_assignable_fail.test | COMPILE_FAIL | 0.080202 | 0.191767 | 0.248635 | — | — | — |
| is_list_constructible_fail.test | COMPILE_FAIL | 0.083533 | 0.188821 | 0.239791 | — | — | — |
| is_empty_fail.test | COMPILE_FAIL | 0.082933 | 0.194601 | 0.249230 | — | — | — |
| is_destructible_fail.test | COMPILE_FAIL | 0.082063 | 0.187030 | 0.247212 | — | — | — |
| is_default_constructible_fail.test | COMPILE_FAIL | 0.081481 | 0.192359 | 0.246766 | — | — | — |
| is_copy_constructible_fail.test | COMPILE_FAIL | 0.083652 | 0.192251 | 0.249020 | — | — | — |
| is_copy_assignable_fail.test | COMPILE_FAIL | 0.081759 | 0.185729 | 0.247444 | — | — | — |
| is_convertible_fail.test | COMPILE_FAIL | 0.081998 | 0.191309 | 0.248473 | — | — | — |
| is_convertible2_fail.test | COMPILE_FAIL | 0.082685 | 0.193434 | 0.248341 | — | — | — |
| is_constructible_fail.test | COMPILE_FAIL | 0.082549 | 0.191832 | 0.249399 | — | — | — |
| is_base_of_fail.test | COMPILE_FAIL | 0.081617 | 0.189299 | 0.238258 | — | — | — |
| is_assignable_fail.test | COMPILE_FAIL | 0.081593 | 0.187668 | 0.246799 | — | — | — |
| has_nothrow_destruct_fail.test | COMPILE_FAIL | 0.080778 | 0.190552 | 0.252530 | — | — | — |
| has_nothrow_copy_fail.test | COMPILE_FAIL | 0.082682 | 0.193408 | 0.250127 | — | — | — |
| has_nothrow_cons_fail.test | COMPILE_FAIL | 0.079043 | 0.189317 | 0.239134 | — | — | — |
| has_nothrow_assign_fail.test | COMPILE_FAIL | 0.082310 | 0.189547 | 0.249346 | — | — | — |
| common_type_fail.test | COMPILE_FAIL | 0.078654 | 0.190299 | 0.251464 | — | — | — |
| common_type2_fail.test | COMPILE_FAIL | 0.057131 | 0.189677 | 0.248194 | — | — | — |
| has_nothrow_assign_test_no_intrinsics.test | RUN | 0.129256 | 0.405136 | 0.679620 | 0.001316 | 0.001270 | 0.001336 |
| has_nothrow_constr_test_no_intrinsics.test | RUN | 0.122320 | 0.412103 | 0.666242 | 0.001026 | 0.001158 | 0.001135 |
| has_nothrow_copy_test_no_intrinsics.test | RUN | 0.125610 | 0.410578 | 0.695567 | 0.001094 | 0.001182 | 0.001129 |
| is_nothrow_move_assignable_test_no_intrinsics.test | RUN | 0.122430 | 0.410948 | 0.683416 | 0.001163 | 0.000819 | 0.000833 |
| is_nothrow_move_constructible_test_no_intrinsics.test | RUN | 0.082613 | 0.302776 | 0.438132 | 0.000940 | 0.000834 | 0.000900 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.000× | 0.994×, 1.005× | 0.999× |
| clang | 1.020× | 1.024×, 1.015× | 0.997× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| add_const_test.test | 10 | 0.000791s | 0.000773s | 0.000783s | byte equality observed |
| add_cv_test.test | 10 | 0.000772s | 0.000800s | 0.000769s | byte equality observed |
| add_lvalue_reference_test.test | 10 | 0.000795s | 0.000805s | 0.000786s | byte equality observed |
| add_pointer_test.test | 10 | 0.000798s | 0.000794s | 0.000769s | byte equality observed |
| add_reference_test.test | 10 | 0.000805s | 0.000781s | 0.000801s | byte equality observed |
| add_rvalue_reference_test.test | 10 | 0.000791s | 0.000810s | 0.000784s | byte equality observed |
| add_volatile_test.test | 10 | 0.000792s | 0.000802s | 0.000762s | byte equality observed |
| aligned_storage_a2_test.test | 10 | 0.000813s | 0.000821s | 0.000816s | byte equality observed |
| aligned_storage_empy_test.test | 10 | 0.000773s | 0.000791s | 0.000783s | byte equality observed |
| aligned_storage_test.test | 10 | 0.000836s | 0.000822s | 0.000820s | byte equality observed |
| alignment_of_a2_test.test | 10 | 0.000795s | 0.000773s | 0.000785s | byte equality observed |
| alignment_of_test.test | 10 | 0.000787s | 0.000799s | 0.000802s | byte equality observed |
| common_type_2_test.test | 10 | 0.000775s | 0.000804s | 0.000796s | byte equality observed |
| common_type_3_test.test | 10 | 0.000775s | 0.000807s | 0.000797s | byte equality observed |
| common_type_4_test.test | 10 | 0.000763s | 0.000812s | 0.000788s | byte equality observed |
| common_type_5_test.test | 10 | 0.000780s | 0.000814s | 0.000769s | byte equality observed |
| common_type_6_test.test | 10 | 0.000788s | 0.000781s | 0.000767s | byte equality observed |
| common_type_sfinae2_test.test | 10 | 0.000765s | 0.000785s | 0.000790s | byte equality observed |
| common_type_sfinae_test.test | 10 | 0.000769s | 0.000777s | 0.000782s | byte equality observed |
| common_type_test.test | 10 | 0.000795s | 0.000777s | 0.000760s | byte equality observed |
| conditional_test.test | 10 | 0.000780s | 0.000795s | 0.000764s | byte equality observed |
| conjunction_test.test | 10 | 0.000779s | 0.000787s | 0.000773s | byte equality observed |
| copy_cv_ref_test.test | 10 | 0.000763s | 0.000799s | 0.000780s | byte equality observed |
| copy_cv_test.test | 10 | 0.000793s | 0.000773s | 0.000795s | byte equality observed |
| copy_reference_test.test | 10 | 0.000802s | 0.000797s | 0.000796s | byte equality observed |
| cxx14_aliases_test.test | 10 | 0.000784s | 0.000792s | 0.000777s | byte equality observed |
| decay_test.test | 10 | 0.000785s | 0.000805s | 0.000790s | byte equality observed |
| detected_or_test.test | 10 | 0.000794s | 0.000784s | 0.000816s | byte equality observed |
| detected_test.test | 10 | 0.000784s | 0.000790s | 0.000807s | byte equality observed |
| disjunction_test.test | 10 | 0.000798s | 0.000759s | 0.000809s | byte equality observed |
| enable_if_test.test | 10 | 0.000799s | 0.000750s | 0.000803s | byte equality observed |
| extent_test.test | 10 | 0.000796s | 0.000768s | 0.000802s | byte equality observed |
| floating_point_promotion_test.test | 10 | 0.000785s | 0.000778s | 0.000796s | byte equality observed |
| function_traits_test.test | 10 | 0.000780s | 0.000816s | 0.000781s | byte equality observed |
| has_binary_classes0_test.test | 10 | 0.000765s | 0.000822s | 0.000790s | byte equality observed |
| has_binary_classes1_test.test | 10 | 0.000762s | 0.000805s | 0.000786s | byte equality observed |
| has_binary_classes2_test.test | 10 | 0.000779s | 0.000798s | 0.000762s | byte equality observed |
| has_binary_classes3_test.test | 10 | 0.000797s | 0.000804s | 0.000774s | byte equality observed |
| has_binary_classes4_test.test | 10 | 0.000796s | 0.000780s | 0.000793s | byte equality observed |
| has_binary_classes5_test.test | 10 | 0.000791s | 0.000767s | 0.000783s | byte equality observed |
| has_binary_classes6_test.test | 10 | 0.000782s | 0.000790s | 0.000782s | byte equality observed |
| has_binary_classes7_test.test | 10 | 0.000787s | 0.000806s | 0.000754s | byte equality observed |
| has_binary_classes8_test.test | 10 | 0.000787s | 0.000815s | 0.000756s | byte equality observed |
| has_binary_classes9_test.test | 10 | 0.000777s | 0.000808s | 0.000772s | byte equality observed |
| has_bit_and_assign_test.test | 10 | 0.000784s | 0.000785s | 0.000769s | byte equality observed |
| has_bit_and_test.test | 10 | 0.000793s | 0.000807s | 0.000809s | byte equality observed |
| has_bit_or_assign_test.test | 10 | 0.000801s | 0.000799s | 0.000796s | byte equality observed |
| has_bit_or_test.test | 10 | 0.000798s | 0.000765s | 0.000782s | byte equality observed |
| has_bit_xor_assign_test.test | 10 | 0.000799s | 0.000767s | 0.000778s | byte equality observed |
| has_bit_xor_test.test | 10 | 0.000774s | 0.000774s | 0.000757s | byte equality observed |
| has_complement_test.test | 10 | 0.000797s | 0.000785s | 0.000768s | byte equality observed |
| has_dereference_test.test | 10 | 0.000790s | 0.000785s | 0.000764s | byte equality observed |
| has_divides_assign_test.test | 10 | 0.000780s | 0.000798s | 0.000757s | byte equality observed |
| has_divides_test.test | 10 | 0.000779s | 0.000802s | 0.000770s | byte equality observed |
| has_equal_to_test.test | 10 | 0.000786s | 0.000793s | 0.000796s | byte equality observed |
| has_greater_equal_test.test | 10 | 0.000777s | 0.000777s | 0.000798s | byte equality observed |
| has_greater_test.test | 10 | 0.000788s | 0.000789s | 0.000753s | byte equality observed |
| has_left_shift_assign_test.test | 10 | 0.000776s | 0.000811s | 0.000774s | byte equality observed |
| has_left_shift_test.test | 10 | 0.000766s | 0.000787s | 0.000763s | byte equality observed |
| has_less_equal_test.test | 10 | 0.000799s | 0.000776s | 0.000769s | byte equality observed |
| has_less_test.test | 10 | 0.000789s | 0.000777s | 0.000794s | byte equality observed |
| has_logical_and_test.test | 10 | 0.000783s | 0.000786s | 0.000784s | byte equality observed |
| has_logical_not_test.test | 10 | 0.000800s | 0.000773s | 0.000767s | byte equality observed |
| has_logical_or_test.test | 10 | 0.000765s | 0.000785s | 0.000774s | byte equality observed |
| has_minus_assign_test.test | 10 | 0.000785s | 0.000805s | 0.000771s | byte equality observed |
| has_minus_test.test | 10 | 0.000787s | 0.000782s | 0.000766s | byte equality observed |
| has_modulus_assign_test.test | 10 | 0.000780s | 0.000766s | 0.000780s | byte equality observed |
| has_modulus_test.test | 10 | 0.000794s | 0.000784s | 0.000800s | byte equality observed |
| has_multiplies_assign_test.test | 10 | 0.000783s | 0.000751s | 0.000825s | byte equality observed |
| has_multiplies_test.test | 10 | 0.000789s | 0.000794s | 0.000783s | byte equality observed |
| has_negate_test.test | 10 | 0.000807s | 0.000813s | 0.000804s | byte equality observed |
| has_not_equal_to_test.test | 10 | 0.000780s | 0.000781s | 0.000790s | byte equality observed |
| has_nothrow_assign_test.test | 10 | 0.000771s | 0.000806s | 0.000774s | byte equality observed |
| has_nothrow_assign_test_no_intrinsics.test | 10 | 0.000769s | 0.000792s | 0.000768s | byte equality observed |
| has_nothrow_constr_test.test | 10 | 0.000787s | 0.000785s | 0.000792s | byte equality observed |
| has_nothrow_constr_test_no_intrinsics.test | 10 | 0.000766s | 0.000754s | 0.000797s | byte equality observed |
| has_nothrow_copy_test.test | 10 | 0.000758s | 0.000765s | 0.000795s | byte equality observed |
| has_nothrow_copy_test_no_intrinsics.test | 10 | 0.000791s | 0.000758s | 0.000771s | byte equality observed |
| has_nothrow_destructor_test.test | 10 | 0.000799s | 0.000767s | 0.000785s | byte equality observed |
| has_operator_new_test.test | 10 | 0.000797s | 0.000795s | 0.000789s | byte equality observed |
| has_plus_assign_test.test | 10 | 0.000804s | 0.000794s | 0.000791s | byte equality observed |
| has_plus_test.test | 10 | 0.000820s | 0.000773s | 0.000775s | byte equality observed |
| has_post_decrement_test.test | 10 | 0.000805s | 0.000755s | 0.000785s | byte equality observed |
| has_post_increment_test.test | 10 | 0.000804s | 0.000779s | 0.000786s | byte equality observed |
| has_postfix_classes0_test.test | 10 | 0.000788s | 0.000784s | 0.000802s | byte equality observed |
| has_postfix_classes1_test.test | 10 | 0.000778s | 0.000776s | 0.000780s | byte equality observed |
| has_postfix_classes2_test.test | 10 | 0.000785s | 0.000783s | 0.000767s | byte equality observed |
| has_postfix_classes3_test.test | 10 | 0.000778s | 0.000813s | 0.000759s | byte equality observed |
| has_pre_decrement_test.test | 10 | 0.000781s | 0.000779s | 0.000757s | byte equality observed |
| has_pre_increment_test.test | 10 | 0.000760s | 0.000755s | 0.000787s | byte equality observed |
| has_prefix_classes0_test.test | 10 | 0.000768s | 0.000776s | 0.000788s | byte equality observed |
| has_prefix_classes1_test.test | 10 | 0.000787s | 0.000759s | 0.000759s | byte equality observed |
| has_prefix_classes2_test.test | 10 | 0.000789s | 0.000774s | 0.000793s | byte equality observed |
| has_prefix_classes3_test.test | 10 | 0.000800s | 0.000773s | 0.000785s | byte equality observed |
| has_right_shift_assign_test.test | 10 | 0.000794s | 0.000773s | 0.000789s | byte equality observed |
| has_right_shift_test.test | 10 | 0.000810s | 0.000781s | 0.000789s | byte equality observed |
| has_trivial_assign_test.test | 10 | 0.000792s | 0.000799s | 0.000816s | byte equality observed |
| has_trivial_constr_test.test | 10 | 0.000825s | 0.000803s | 0.000821s | native test oracle; output varies |
| has_trivial_copy_test.test | 10 | 0.000808s | 0.000813s | 0.000845s | native test oracle; output varies |
| has_trivial_destructor_test.test | 10 | 0.000761s | 0.000765s | 0.000762s | byte equality observed |
| has_trivial_move_assign_test.test | 10 | 0.000768s | 0.000755s | 0.000772s | byte equality observed |
| has_trivial_move_constructor_test.test | 10 | 0.000777s | 0.000770s | 0.000759s | byte equality observed |
| has_unary_minus_test.test | 10 | 0.000776s | 0.000797s | 0.000758s | byte equality observed |
| has_unary_plus_test.test | 10 | 0.000779s | 0.000827s | 0.000778s | byte equality observed |
| has_virtual_destructor_test.test | 10 | 0.000771s | 0.000805s | 0.000777s | byte equality observed |
| integral_constant_test.test | 10 | 0.000365s | 0.000371s | 0.000760s | byte equality observed |
| is_abstract_test.test | 10 | 0.000779s | 0.000771s | 0.000761s | byte equality observed |
| is_arithmetic_test.test | 10 | 0.000779s | 0.000751s | 0.000777s | byte equality observed |
| is_array_test.test | 10 | 0.000779s | 0.000781s | 0.000792s | byte equality observed |
| is_assignable_test.test | 10 | 0.000781s | 0.000804s | 0.000786s | byte equality observed |
| is_base_and_derived_test.test | 10 | 0.000766s | 0.000828s | 0.000791s | byte equality observed |
| is_base_of_test.test | 10 | 0.000782s | 0.000778s | 0.000785s | byte equality observed |
| is_bounded_array_test.test | 10 | 0.000780s | 0.000781s | 0.000768s | byte equality observed |
| is_class_test.test | 10 | 0.000783s | 0.000798s | 0.000762s | byte equality observed |
| is_complete_test.test | 10 | 0.000801s | 0.000790s | 0.000792s | byte equality observed |
| is_complex_test.test | 10 | 0.000808s | 0.000763s | 0.000751s | byte equality observed |
| is_compound_test.test | 10 | 0.000800s | 0.000786s | 0.000767s | byte equality observed |
| is_const_test.test | 10 | 0.000792s | 0.000764s | 0.000747s | byte equality observed |
| is_constructible_test.test | 10 | 0.000774s | 0.000795s | 0.000759s | byte equality observed |
| is_convertible_test.test | 10 | 0.000758s | 0.000809s | 0.000786s | byte equality observed |
| is_copy_assignable_test.test | 10 | 0.000774s | 0.000784s | 0.000742s | byte equality observed |
| is_copy_constructible_test.test | 10 | 0.000766s | 0.000805s | 0.000778s | byte equality observed |
| is_default_constr_test.test | 10 | 0.000789s | 0.000818s | 0.000759s | byte equality observed |
| is_destructible_test.test | 10 | 0.000783s | 0.000804s | 0.000790s | byte equality observed |
| is_detected_exact_test.test | 10 | 0.000809s | 0.000776s | 0.000806s | byte equality observed |
| is_detected_test.test | 10 | 0.000794s | 0.000773s | 0.000779s | byte equality observed |
| is_empty_test.test | 10 | 0.000801s | 0.000756s | 0.000773s | byte equality observed |
| is_enum_test.test | 10 | 0.000773s | 0.000767s | 0.000768s | byte equality observed |
| is_final_test.test | 10 | 0.000786s | 0.000801s | 0.000767s | byte equality observed |
| is_float_test.test | 10 | 0.000787s | 0.000763s | 0.000785s | byte equality observed |
| is_floating_point_test.test | 10 | 0.000760s | 0.000759s | 0.000795s | byte equality observed |
| is_function_test.test | 10 | 0.000770s | 0.000764s | 0.000749s | byte equality observed |
| is_fundamental_test.test | 10 | 0.000784s | 0.000773s | 0.000778s | byte equality observed |
| is_integral_test.test | 10 | 0.000811s | 0.000759s | 0.000793s | byte equality observed |
| is_list_constructible_test.test | 10 | 0.000799s | 0.000755s | 0.000796s | byte equality observed |
| is_lvalue_reference_test.test | 10 | 0.000780s | 0.000775s | 0.000787s | byte equality observed |
| is_member_func_test.test | 10 | 0.000807s | 0.000766s | 0.000794s | byte equality observed |
| is_member_obj_test.test | 10 | 0.000802s | 0.000780s | 0.000796s | byte equality observed |
| is_member_pointer_test.test | 10 | 0.000795s | 0.000784s | 0.000801s | byte equality observed |
| is_noncopyable_test.test | 10 | 0.000773s | 0.000791s | 0.000777s | byte equality observed |
| is_nothrow_move_assignable_test.test | 10 | 0.000789s | 0.000795s | 0.000775s | byte equality observed |
| is_nothrow_move_assignable_test_no_intrinsics.test | 10 | 0.000807s | 0.000756s | 0.000812s | byte equality observed |
| is_nothrow_move_constructible_test.test | 10 | 0.000801s | 0.000825s | 0.000792s | byte equality observed |
| is_nothrow_move_constructible_test_no_intrinsics.test | 10 | 0.000791s | 0.000761s | 0.000802s | byte equality observed |
| is_nothrow_swappable_test.test | 10 | 0.000778s | 0.000783s | 0.000770s | byte equality observed |
| is_object_test.test | 10 | 0.000777s | 0.000798s | 0.000805s | byte equality observed |
| is_pod_test.test | 10 | 0.000801s | 0.000812s | 0.000782s | byte equality observed |
| is_pointer_test.test | 10 | 0.000807s | 0.000770s | 0.000809s | byte equality observed |
| is_polymorphic_test.test | 10 | 0.000793s | 0.000787s | 0.000794s | byte equality observed |
| is_reference_test.test | 10 | 0.000811s | 0.000774s | 0.000782s | byte equality observed |
| is_rvalue_reference_test.test | 10 | 0.000806s | 0.000806s | 0.000759s | byte equality observed |
| is_same_test.test | 10 | 0.000799s | 0.000817s | 0.000754s | byte equality observed |
| is_scalar_test.test | 10 | 0.000792s | 0.000810s | 0.000741s | byte equality observed |
| is_scoped_enum_test.test | 10 | 0.000782s | 0.000820s | 0.000768s | byte equality observed |
| is_signed_test.test | 10 | 0.000766s | 0.000824s | 0.000808s | byte equality observed |
| is_stateless_test.test | 10 | 0.000763s | 0.000811s | 0.000764s | byte equality observed |
| is_swappable_test.test | 10 | 0.000801s | 0.000802s | 0.000790s | byte equality observed |
| is_trivially_copyable_test.test | 10 | 0.000791s | 0.000795s | 0.000788s | byte equality observed |
| is_unbounded_array_test.test | 10 | 0.000786s | 0.000787s | 0.000811s | byte equality observed |
| is_union_test.test | 10 | 0.000768s | 0.000777s | 0.000784s | byte equality observed |
| is_unscoped_enum_test.test | 10 | 0.000773s | 0.000779s | 0.000794s | byte equality observed |
| is_unsigned_test.test | 10 | 0.000792s | 0.000793s | 0.000785s | byte equality observed |
| is_virtual_base_of_test.test | 10 | 0.000800s | 0.000779s | 0.000790s | byte equality observed |
| is_void_test.test | 10 | 0.000814s | 0.000771s | 0.000767s | byte equality observed |
| is_volatile_test.test | 10 | 0.000771s | 0.000787s | 0.000793s | byte equality observed |
| make_signed_test.test | 10 | 0.000782s | 0.000797s | 0.000786s | byte equality observed |
| make_unsigned_test.test | 10 | 0.000774s | 0.000792s | 0.000772s | byte equality observed |
| make_void_test.test | 10 | 0.000776s | 0.000766s | 0.000785s | byte equality observed |
| mpl_interop_test1.test | 10 | 0.000371s | 0.000366s | 0.000790s | byte equality observed |
| mpl_interop_test2.test | 10 | 0.000370s | 0.000366s | 0.000788s | byte equality observed |
| mpl_interop_test3.test | 10 | 0.000369s | 0.000362s | 0.000772s | byte equality observed |
| negation_test.test | 10 | 0.000784s | 0.000770s | 0.000775s | byte equality observed |
| promote_basic_test.test | 10 | 0.000364s | 0.000361s | 0.000772s | byte equality observed |
| promote_enum_msvc_bug_test.test | 10 | 0.000366s | 0.000366s | 0.000767s | byte equality observed |
| promote_enum_test.test | 10 | 0.000379s | 0.000366s | 0.000807s | byte equality observed |
| promote_mpl_test.test | 10 | 0.000369s | 0.000364s | 0.000770s | byte equality observed |
| rank_test.test | 10 | 0.000784s | 0.000775s | 0.000755s | byte equality observed |
| remove_all_extents_test.test | 10 | 0.000807s | 0.000790s | 0.000787s | byte equality observed |
| remove_bounds_test.test | 10 | 0.000794s | 0.000783s | 0.000792s | byte equality observed |
| remove_const_test.test | 10 | 0.000783s | 0.000779s | 0.000782s | byte equality observed |
| remove_cv_ref_test.test | 10 | 0.000783s | 0.000788s | 0.000782s | byte equality observed |
| remove_cv_test.test | 10 | 0.000795s | 0.000789s | 0.000765s | byte equality observed |
| remove_extent_test.test | 10 | 0.000792s | 0.000793s | 0.000743s | byte equality observed |
| remove_pointer_test.test | 10 | 0.000772s | 0.000772s | 0.000760s | byte equality observed |
| remove_reference_test.test | 10 | 0.000762s | 0.000771s | 0.000753s | byte equality observed |
| remove_volatile_test.test | 10 | 0.000765s | 0.000777s | 0.000759s | byte equality observed |
| tricky_abstract_type_test.test | 10 | 0.000765s | 0.000783s | 0.000787s | byte equality observed |
| tricky_add_pointer_test.test | 10 | 0.000769s | 0.000779s | 0.000792s | byte equality observed |
| tricky_function_type_test.test | 10 | 0.000780s | 0.000760s | 0.000807s | byte equality observed |
| tricky_incomplete_type_test.test | 10 | 0.000790s | 0.000773s | 0.000790s | byte equality observed |
| tricky_is_enum_test.test | 10 | 0.000782s | 0.000777s | 0.000786s | byte equality observed |
| tricky_partial_spec_test.test | 10 | 0.000784s | 0.000761s | 0.000774s | byte equality observed |
| tricky_rvalue_test.test | 10 | 0.000788s | 0.000775s | 0.000786s | byte equality observed |
| type_identity_test.test | 10 | 0.000791s | 0.000767s | 0.000807s | byte equality observed |
| type_traits_test.test | 10 | 0.000372s | 0.000365s | 0.000803s | byte equality observed |
| type_with_alignment_test.test | 10 | 0.000826s | 0.000827s | 0.000844s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
