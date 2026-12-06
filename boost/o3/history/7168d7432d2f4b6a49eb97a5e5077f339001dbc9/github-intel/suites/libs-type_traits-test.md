# libs/type_traits/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| type_with_alignment_test.test | RUN | 0.092011 | 0.273599 | 0.378487 | 0.001207 | 0.001210 | 0.001054 |
| type_traits_test.test | RUN | 0.125696 | 0.275350 | 0.368884 | 0.000445 | 0.000492 | 0.000924 |
| type_identity_test.test | RUN | 0.242550 | 0.922801 | 1.966347 | 0.001145 | 0.001290 | 0.001170 |
| tricky_rvalue_test.test | RUN | 0.084822 | 0.216885 | 0.289911 | 0.001214 | 0.001290 | 0.001167 |
| tricky_partial_spec_test.test | RUN | 0.101248 | 0.307816 | 0.474816 | 0.001172 | 0.001209 | 0.001110 |
| tricky_is_enum_test.test | RUN | 0.079873 | 0.198592 | 0.267020 | 0.001233 | 0.001129 | 0.001167 |
| tricky_incomplete_type_test.test | RUN | 0.132983 | 0.304893 | 0.433688 | 0.001057 | 0.001197 | 0.001123 |
| tricky_function_type_test.test | RUN | 0.111055 | 0.334731 | 0.509079 | 0.001154 | 0.001179 | 0.001134 |
| tricky_add_pointer_test.test | RUN | 0.162773 | 0.548562 | 1.105624 | 0.001154 | 0.001201 | 0.001149 |
| tricky_abstract_type_test.test | RUN | 0.086683 | 0.203120 | 0.277536 | 0.001156 | 0.001167 | 0.001193 |
| remove_volatile_test.test | RUN | 0.221310 | 0.797977 | 1.746696 | 0.001114 | 0.001302 | 0.001121 |
| remove_reference_test.test | RUN | 0.229046 | 0.851535 | 1.822270 | 0.001134 | 0.001285 | 0.001038 |
| remove_pointer_test.test | RUN | 0.234478 | 0.890656 | 1.887599 | 0.001156 | 0.001195 | 0.000950 |
| remove_extent_test.test | RUN | 0.227389 | 0.860262 | 1.803039 | 0.001178 | 0.001306 | 0.001072 |
| remove_cv_test.test | RUN | 0.221774 | 0.860241 | 1.853069 | 0.001076 | 0.001245 | 0.001136 |
| remove_cv_ref_test.test | RUN | 0.476901 | 2.089381 | 4.504864 | 0.000942 | 0.001177 | 0.001142 |
| remove_const_test.test | RUN | 0.217507 | 0.811644 | 1.725425 | 0.001129 | 0.001235 | 0.001196 |
| remove_bounds_test.test | RUN | 0.223824 | 0.853979 | 1.795715 | 0.001116 | 0.001318 | 0.001111 |
| remove_all_extents_test.test | RUN | 0.225980 | 0.853267 | 1.843506 | 0.001165 | 0.001170 | 0.000910 |
| rank_test.test | RUN | 0.083015 | 0.210650 | 0.273211 | 0.001069 | 0.001216 | 0.001033 |
| promote_mpl_test.test | RUN | 0.072885 | 0.189432 | 0.205659 | 0.000467 | 0.000504 | 0.001210 |
| promote_enum_test.test | RUN | 0.016489 | 0.044843 | 0.049214 | 0.000505 | 0.000486 | 0.000933 |
| promote_enum_msvc_bug_test.test | RUN | 0.014581 | 0.037364 | 0.040133 | 0.000398 | 0.000475 | 0.001056 |
| promote_basic_test.test | RUN | 0.018051 | 0.051784 | 0.047853 | 0.000533 | 0.000499 | 0.000992 |
| negation_test.test | RUN | 0.079950 | 0.205853 | 0.244470 | 0.001107 | 0.001120 | 0.000952 |
| mpl_interop_test3.test | RUN | 0.070013 | 0.179684 | 0.190355 | 0.000517 | 0.000480 | 0.001047 |
| mpl_interop_test2.test | RUN | 0.023586 | 0.050549 | 0.048805 | 0.000485 | 0.000496 | 0.000963 |
| mpl_interop_test1.test | RUN | 0.013376 | 0.035309 | 0.033834 | 0.000477 | 0.000446 | 0.001027 |
| make_void_test.test | RUN | 0.087933 | 0.206072 | 0.293746 | 0.001211 | 0.001198 | 0.001120 |
| make_unsigned_test.test | RUN | 0.098625 | 0.282236 | 0.395341 | 0.001096 | 0.001099 | 0.001074 |
| make_signed_test.test | RUN | 0.098921 | 0.282460 | 0.407775 | 0.001160 | 0.001116 | 0.000960 |
| is_volatile_test.test | RUN | 0.092876 | 0.239185 | 0.336011 | 0.001063 | 0.001169 | 0.001055 |
| is_void_test.test | RUN | 0.082027 | 0.219157 | 0.310106 | 0.001266 | 0.001251 | 0.000999 |
| is_virtual_base_of_test.test | RUN | 0.098406 | 0.285634 | 0.419925 | 0.001192 | 0.001060 | 0.001022 |
| is_unsigned_test.test | RUN | 0.087867 | 0.230695 | 0.315380 | 0.001183 | 0.001001 | 0.001051 |
| is_unscoped_enum_test.test | RUN | 0.085792 | 0.206277 | 0.267749 | 0.001045 | 0.001024 | 0.001111 |
| is_union_test.test | RUN | 0.088925 | 0.264467 | 0.385790 | 0.001314 | 0.001290 | 0.001062 |
| is_unbounded_array_test.test | RUN | 0.085492 | 0.224743 | 0.303085 | 0.001260 | 0.001137 | 0.001044 |
| is_trivially_copyable_test.test | RUN | 0.136096 | 0.462641 | 0.774826 | 0.001179 | 0.001271 | 0.001135 |
| is_swappable_test.test | RUN | 0.115100 | 0.350098 | 0.583367 | 0.001038 | 0.001148 | 0.000988 |
| is_stateless_test.test | RUN | 0.123854 | 0.406964 | 0.638244 | 0.001175 | 0.001150 | 0.001012 |
| is_signed_test.test | RUN | 0.086703 | 0.236539 | 0.320647 | 0.001269 | 0.001152 | 0.001075 |
| is_scoped_enum_test.test | RUN | 0.086416 | 0.206632 | 0.276694 | 0.001114 | 0.001280 | 0.001088 |
| is_scalar_test.test | RUN | 0.110940 | 0.362246 | 0.581230 | 0.001061 | 0.001200 | 0.001080 |
| is_same_test.test | RUN | 0.082760 | 0.217590 | 0.295683 | 0.001326 | 0.001211 | 0.001030 |
| is_rvalue_reference_test.test | RUN | 0.089703 | 0.248753 | 0.354201 | 0.001123 | 0.001176 | 0.000956 |
| is_reference_test.test | RUN | 0.089378 | 0.248020 | 0.360280 | 0.001145 | 0.000829 | 0.001082 |
| is_polymorphic_test.test | RUN | 0.096090 | 0.261302 | 0.382135 | 0.001060 | 0.001321 | 0.001153 |
| is_pointer_test.test | RUN | 0.089267 | 0.254031 | 0.380215 | 0.001193 | 0.001201 | 0.001095 |
| is_pod_test.test | RUN | 0.115947 | 0.412918 | 0.657373 | 0.001017 | 0.001259 | 0.001012 |
| is_object_test.test | RUN | 0.084926 | 0.217482 | 0.284071 | 0.001185 | 0.001282 | 0.001077 |
| is_nothrow_swappable_test.test | RUN | 0.122253 | 0.379447 | 0.623520 | 0.001081 | 0.001244 | 0.001027 |
| is_nothrow_move_constructible_test.test | RUN | 0.116024 | 0.393763 | 0.631703 | 0.001279 | 0.001263 | 0.001035 |
| is_nothrow_move_assignable_test.test | RUN | 0.116299 | 0.397198 | 0.632668 | 0.001296 | 0.001194 | 0.001057 |
| is_noncopyable_test.test | RUN | 0.081482 | 0.224568 | 0.297519 | 0.001232 | 0.001102 | 0.001109 |
| is_member_pointer_test.test | RUN | 0.086587 | 0.220171 | 0.290226 | 0.001099 | 0.001173 | 0.001043 |
| is_member_obj_test.test | RUN | 0.086897 | 0.224115 | 0.302793 | 0.000936 | 0.001253 | 0.001161 |
| is_member_func_test.test | RUN | 0.087297 | 0.235230 | 0.330839 | 0.001104 | 0.001245 | 0.001073 |
| is_lvalue_reference_test.test | RUN | 0.089225 | 0.249349 | 0.345320 | 0.001060 | 0.001256 | 0.001010 |
| is_list_constructible_test.test | RUN | 0.108162 | 0.287736 | 0.391854 | 0.001032 | 0.001181 | 0.000993 |
| is_integral_test.test | RUN | 0.103408 | 0.349392 | 0.544338 | 0.001272 | 0.001242 | 0.001038 |
| is_fundamental_test.test | RUN | 0.106568 | 0.356270 | 0.565009 | 0.001228 | 0.001050 | 0.001074 |
| is_function_test.test | RUN | 0.083959 | 0.236873 | 0.321287 | 0.001054 | 0.001104 | 0.001086 |
| is_floating_point_test.test | RUN | 0.093750 | 0.252393 | 0.365522 | 0.001077 | 0.001085 | 0.001049 |
| is_float_test.test | RUN | 0.089913 | 0.254631 | 0.361444 | 0.001282 | 0.001359 | 0.001170 |
| is_final_test.test | RUN | 0.090459 | 0.255742 | 0.374282 | 0.001085 | 0.001148 | 0.001170 |
| is_enum_test.test | RUN | 0.082604 | 0.214082 | 0.280550 | 0.001319 | 0.001151 | 0.001054 |
| is_empty_test.test | RUN | 0.095336 | 0.237694 | 0.323260 | 0.001051 | 0.001257 | 0.001001 |
| is_detected_test.test | RUN | 0.079465 | 0.203365 | 0.264266 | 0.001345 | 0.001210 | 0.001091 |
| is_detected_exact_test.test | RUN | 0.079926 | 0.198725 | 0.263020 | 0.001224 | 0.001113 | 0.001103 |
| is_destructible_test.test | RUN | 0.114520 | 0.392890 | 0.621996 | 0.001164 | 0.001294 | 0.001079 |
| is_default_constr_test.test | RUN | 0.119116 | 0.399844 | 0.640226 | 0.001099 | 0.001286 | 0.001093 |
| is_copy_constructible_test.test | RUN | 0.124674 | 0.418041 | 0.688872 | 0.001202 | 0.001235 | 0.001140 |
| is_copy_assignable_test.test | RUN | 0.120610 | 0.412882 | 0.685862 | 0.001291 | 0.001097 | 0.001041 |
| is_convertible_test.test | RUN | 0.114884 | 0.371827 | 0.550059 | 0.001060 | 0.001267 | 0.000944 |
| is_constructible_test.test | RUN | 0.098908 | 0.275400 | 0.392619 | 0.001053 | 0.001225 | 0.001049 |
| is_const_test.test | RUN | 0.088136 | 0.234482 | 0.325722 | 0.001086 | 0.001061 | 0.001038 |
| is_compound_test.test | RUN | 0.082930 | 0.204631 | 0.270219 | 0.001321 | 0.001116 | 0.001008 |
| is_complex_test.test | RUN | 0.107983 | 0.268545 | 0.374770 | 0.001078 | 0.001243 | 0.001000 |
| is_complete_test.test | RUN | 0.098135 | 0.274683 | 0.415970 | 0.001059 | 0.001124 | 0.000982 |
| is_class_test.test | RUN | 0.088036 | 0.247270 | 0.356826 | 0.001185 | 0.001264 | 0.000998 |
| is_bounded_array_test.test | RUN | 0.083189 | 0.226244 | 0.310173 | 0.001112 | 0.001169 | 0.001073 |
| is_base_of_test.test | RUN | 0.088366 | 0.243366 | 0.350498 | 0.001166 | 0.001212 | 0.001083 |
| is_base_and_derived_test.test | RUN | 0.090382 | 0.238901 | 0.336539 | 0.001076 | 0.001185 | 0.001065 |
| is_assignable_test.test | RUN | 0.106425 | 0.343281 | 0.529564 | 0.001229 | 0.001356 | 0.001125 |
| is_array_test.test | RUN | 0.086353 | 0.236316 | 0.337169 | 0.001152 | 0.001203 | 0.001068 |
| is_arithmetic_test.test | RUN | 0.105840 | 0.351796 | 0.556283 | 0.001140 | 0.001192 | 0.001070 |
| is_abstract_test.test | RUN | 0.198480 | 0.899058 | 2.007516 | 0.001103 | 0.001363 | 0.001065 |
| integral_constant_test.test | RUN | 0.012845 | 0.036414 | 0.037548 | 0.000490 | 0.000512 | 0.001025 |
| has_virtual_destructor_test.test | RUN | 0.094156 | 0.267499 | 0.398997 | 0.001053 | 0.001285 | 0.001113 |
| has_unary_plus_test.test | RUN | 0.179195 | 0.965737 | 1.407627 | 0.001111 | 0.001368 | 0.001131 |
| has_unary_minus_test.test | RUN | 0.176501 | 0.937355 | 1.434953 | 0.001193 | 0.001379 | 0.001019 |
| has_trivial_move_constructor_test.test | RUN | 0.122970 | 0.418281 | 0.680846 | 0.001084 | 0.001342 | 0.001067 |
| has_trivial_move_assign_test.test | RUN | 0.121024 | 0.395987 | 0.680702 | 0.001056 | 0.001278 | 0.001171 |
| has_trivial_destructor_test.test | RUN | 0.124897 | 0.413360 | 0.677105 | 0.001150 | 0.001277 | 0.001140 |
| has_trivial_copy_test.test | RUN | 0.126363 | 0.438034 | 0.697248 | 0.001121 | 0.001324 | 0.001076 |
| has_trivial_constr_test.test | RUN | 0.124051 | 0.440384 | 0.700144 | 0.001306 | 0.001259 | 0.001027 |
| has_trivial_assign_test.test | RUN | 0.123483 | 0.429132 | 0.704196 | 0.001125 | 0.001259 | 0.001241 |
| has_right_shift_test.test | RUN | 0.187166 | 0.780645 | 1.551906 | 0.001198 | 0.001358 | 0.001048 |
| has_right_shift_assign_test.test | RUN | 0.182152 | 0.739098 | 1.435027 | 0.001050 | 0.001120 | 0.001083 |
| has_prefix_classes3_test.test | RUN | 0.129942 | 0.445374 | 0.743858 | 0.001289 | 0.001363 | 0.001168 |
| has_prefix_classes2_test.test | RUN | 0.130489 | 0.437714 | 0.714379 | 0.000986 | 0.001115 | 0.000984 |
| has_prefix_classes1_test.test | RUN | 0.127559 | 0.445207 | 0.684631 | 0.001168 | 0.001264 | 0.001098 |
| has_prefix_classes0_test.test | RUN | 0.127018 | 0.447107 | 0.730869 | 0.001139 | 0.001327 | 0.001111 |
| has_pre_increment_test.test | RUN | 0.176530 | 0.945772 | 1.436284 | 0.001086 | 0.000995 | 0.001057 |
| has_pre_decrement_test.test | RUN | 0.181488 | 0.937855 | 1.391743 | 0.001082 | 0.000985 | 0.001026 |
| has_postfix_classes3_test.test | RUN | 0.131531 | 0.446049 | 0.741607 | 0.001101 | 0.001198 | 0.001133 |
| has_postfix_classes2_test.test | RUN | 0.129043 | 0.433567 | 0.693833 | 0.001094 | 0.001073 | 0.000988 |
| has_postfix_classes1_test.test | RUN | 0.133303 | 0.441577 | 0.714290 | 0.001149 | 0.001144 | 0.001097 |
| has_postfix_classes0_test.test | RUN | 0.131486 | 0.446458 | 0.705459 | 0.001095 | 0.001211 | 0.001101 |
| has_post_increment_test.test | RUN | 0.174674 | 0.937787 | 1.454128 | 0.001199 | 0.001228 | 0.001197 |
| has_post_decrement_test.test | RUN | 0.179711 | 0.939428 | 1.445766 | 0.001157 | 0.001164 | 0.001025 |
| has_plus_test.test | RUN | 0.186688 | 0.730565 | 1.452728 | 0.001272 | 0.001224 | 0.001128 |
| has_plus_assign_test.test | RUN | 0.187144 | 0.731285 | 1.461727 | 0.001118 | 0.001227 | 0.001095 |
| has_operator_new_test.test | RUN | 0.126053 | 0.392533 | 0.650742 | 0.001095 | 0.001345 | 0.001068 |
| has_nothrow_destructor_test.test | RUN | 0.126316 | 0.425639 | 0.704171 | 0.001029 | 0.001166 | 0.001000 |
| has_nothrow_copy_test.test | RUN | 0.120278 | 0.406525 | 0.664076 | 0.001080 | 0.001179 | 0.001176 |
| has_nothrow_constr_test.test | RUN | 0.116402 | 0.397850 | 0.659468 | 0.001002 | 0.001210 | 0.001183 |
| has_nothrow_assign_test.test | RUN | 0.114932 | 0.401532 | 0.628498 | 0.001068 | 0.001327 | 0.001064 |
| has_not_equal_to_test.test | RUN | 0.176859 | 0.933600 | 1.449440 | 0.001110 | 0.001261 | 0.001106 |
| has_negate_test.test | RUN | 0.176638 | 0.723429 | 1.345635 | 0.001041 | 0.001141 | 0.001166 |
| has_multiplies_test.test | RUN | 0.172352 | 0.732070 | 1.475481 | 0.001138 | 0.001068 | 0.001061 |
| has_multiplies_assign_test.test | RUN | 0.179570 | 0.732627 | 1.470101 | 0.001053 | 0.001191 | 0.000985 |
| has_modulus_test.test | RUN | 0.177624 | 0.738159 | 1.433905 | 0.001123 | 0.001266 | 0.001117 |
| has_modulus_assign_test.test | RUN | 0.179154 | 0.728512 | 1.413664 | 0.001125 | 0.001200 | 0.001093 |
| has_minus_test.test | RUN | 0.184363 | 0.738164 | 1.535780 | 0.001022 | 0.001106 | 0.001067 |
| has_minus_assign_test.test | RUN | 0.185631 | 0.737964 | 1.544822 | 0.001065 | 0.001178 | 0.001005 |
| has_logical_or_test.test | RUN | 0.180397 | 0.746881 | 1.436426 | 0.001176 | 0.001249 | 0.001173 |
| has_logical_not_test.test | RUN | 0.172197 | 0.715201 | 1.380809 | 0.001091 | 0.001343 | 0.001173 |
| has_logical_and_test.test | RUN | 0.178633 | 0.738773 | 1.470481 | 0.001084 | 0.001178 | 0.001058 |
| has_less_test.test | RUN | 0.181312 | 0.931730 | 1.477261 | 0.001161 | 0.001195 | 0.000976 |
| has_less_equal_test.test | RUN | 0.177223 | 0.931093 | 1.447895 | 0.001127 | 0.001121 | 0.001110 |
| has_left_shift_test.test | RUN | 0.201150 | 0.925276 | 1.787084 | 0.001045 | 0.001214 | 0.001194 |
| has_left_shift_assign_test.test | RUN | 0.180314 | 0.727046 | 1.485335 | 0.001061 | 0.001250 | 0.001041 |
| has_greater_test.test | RUN | 0.179914 | 0.918811 | 1.491408 | 0.001072 | 0.001201 | 0.000998 |
| has_greater_equal_test.test | RUN | 0.181120 | 0.978284 | 1.411938 | 0.001120 | 0.001197 | 0.001142 |
| has_equal_to_test.test | RUN | 0.181646 | 0.961760 | 1.409540 | 0.001064 | 0.001226 | 0.001182 |
| has_divides_test.test | RUN | 0.179794 | 0.718550 | 1.478002 | 0.001043 | 0.001406 | 0.001037 |
| has_divides_assign_test.test | RUN | 0.182030 | 0.732126 | 1.478051 | 0.001087 | 0.001327 | 0.001021 |
| has_dereference_test.test | RUN | 0.171578 | 0.728755 | 1.348047 | 0.001223 | 0.001343 | 0.001165 |
| has_complement_test.test | RUN | 0.173836 | 0.955801 | 1.388018 | 0.001159 | 0.001320 | 0.001165 |
| has_bit_xor_test.test | RUN | 0.176299 | 0.734727 | 1.471729 | 0.001079 | 0.001152 | 0.001086 |
| has_bit_xor_assign_test.test | RUN | 0.178170 | 0.744081 | 1.467196 | 0.001059 | 0.001201 | 0.001017 |
| has_bit_or_test.test | RUN | 0.177294 | 0.738413 | 1.407678 | 0.001116 | 0.001187 | 0.001122 |
| has_bit_or_assign_test.test | RUN | 0.175953 | 0.734470 | 1.406840 | 0.001128 | 0.001388 | 0.001134 |
| has_bit_and_test.test | RUN | 0.176476 | 0.727089 | 1.472658 | 0.001059 | 0.001141 | 0.001120 |
| has_bit_and_assign_test.test | RUN | 0.177203 | 0.737310 | 1.472763 | 0.001066 | 0.001180 | 0.000990 |
| has_binary_classes9_test.test | RUN | 0.197003 | 0.882407 | 1.603457 | 0.001190 | 0.001277 | 0.001050 |
| has_binary_classes8_test.test | RUN | 0.195489 | 0.870609 | 1.598559 | 0.001252 | 0.001313 | 0.001202 |
| has_binary_classes7_test.test | RUN | 0.197929 | 0.864452 | 1.677661 | 0.001061 | 0.001293 | 0.001090 |
| has_binary_classes6_test.test | RUN | 0.192007 | 0.844774 | 1.667954 | 0.001094 | 0.001245 | 0.001047 |
| has_binary_classes5_test.test | RUN | 0.196339 | 0.864713 | 1.606368 | 0.001189 | 0.001266 | 0.001003 |
| has_binary_classes4_test.test | RUN | 0.195487 | 0.878424 | 1.601560 | 0.001121 | 0.001208 | 0.001123 |
| has_binary_classes3_test.test | RUN | 0.199070 | 0.881225 | 1.691541 | 0.000843 | 0.001360 | 0.001132 |
| has_binary_classes2_test.test | RUN | 0.197429 | 0.895560 | 1.684870 | 0.001068 | 0.001286 | 0.001155 |
| has_binary_classes1_test.test | RUN | 0.191683 | 0.871474 | 1.635946 | 0.001123 | 0.001181 | 0.001087 |
| has_binary_classes0_test.test | RUN | 0.196093 | 0.905116 | 1.620789 | 0.001127 | 0.001241 | 0.001032 |
| function_traits_test.test | RUN | 0.088857 | 0.234001 | 0.327840 | 0.000962 | 0.001362 | 0.001079 |
| floating_point_promotion_test.test | RUN | 0.085071 | 0.230552 | 0.311009 | 0.001067 | 0.001306 | 0.001086 |
| extent_test.test | RUN | 0.089837 | 0.232515 | 0.325432 | 0.001143 | 0.001322 | 0.000997 |
| enable_if_test.test | RUN | 0.083854 | 0.198518 | 0.248239 | 0.001031 | 0.001197 | 0.000989 |
| disjunction_test.test | RUN | 0.086009 | 0.201863 | 0.272133 | 0.001041 | 0.001329 | 0.001015 |
| detected_test.test | RUN | 0.086116 | 0.196811 | 0.258793 | 0.001071 | 0.001130 | 0.001094 |
| detected_or_test.test | RUN | 0.083851 | 0.210600 | 0.274733 | 0.001130 | 0.001176 | 0.001051 |
| decay_test.test | RUN | 0.219782 | 0.787051 | 1.548506 | 0.001057 | 0.001261 | 0.001019 |
| cxx14_aliases_test.test | RUN | 0.134552 | 0.299174 | 0.417577 | 0.001167 | 0.001350 | 0.001036 |
| copy_reference_test.test | RUN | 0.080508 | 0.205308 | 0.263317 | 0.001278 | 0.001281 | 0.001012 |
| copy_cv_test.test | RUN | 0.087749 | 0.216780 | 0.307419 | 0.001101 | 0.001173 | 0.001032 |
| copy_cv_ref_test.test | RUN | 0.121764 | 0.356177 | 0.632129 | 0.001298 | 0.001119 | 0.001043 |
| conjunction_test.test | RUN | 0.083750 | 0.204749 | 0.280150 | 0.001178 | 0.001163 | 0.001091 |
| conditional_test.test | RUN | 0.084460 | 0.202790 | 0.273490 | 0.000969 | 0.001180 | 0.001101 |
| common_type_test.test | RUN | 0.110414 | 0.304432 | 0.522908 | 0.001252 | 0.001258 | 0.001002 |
| common_type_sfinae_test.test | RUN | 0.084541 | 0.193253 | 0.252942 | 0.001133 | 0.001077 | 0.001069 |
| common_type_sfinae2_test.test | RUN | 0.082898 | 0.210371 | 0.282014 | 0.001143 | 0.001075 | 0.000996 |
| common_type_6_test.test | RUN | 0.084061 | 0.209993 | 0.282566 | 0.001169 | 0.001138 | 0.001067 |
| common_type_5_test.test | RUN | 0.087159 | 0.208931 | 0.278830 | 0.001404 | 0.001288 | 0.001066 |
| common_type_4_test.test | RUN | 0.092387 | 0.228587 | 0.328416 | 0.001021 | 0.001275 | 0.001032 |
| common_type_3_test.test | RUN | 0.080391 | 0.194974 | 0.245974 | 0.001186 | 0.001083 | 0.001059 |
| common_type_2_test.test | RUN | 0.107836 | 0.313274 | 0.518283 | 0.001106 | 0.001269 | 0.001130 |
| alignment_of_test.test | RUN | 0.090235 | 0.251524 | 0.334262 | 0.001131 | 0.001353 | 0.001104 |
| alignment_of_a2_test.test | RUN | 0.088204 | 0.248562 | 0.332293 | 0.001120 | 0.000871 | 0.001120 |
| aligned_storage_test.test | RUN | 0.093961 | 0.247931 | 0.317031 | 0.001298 | 0.001285 | 0.001081 |
| aligned_storage_empy_test.test | RUN | 0.105402 | 0.273839 | 0.417885 | 0.001066 | 0.001292 | 0.001186 |
| aligned_storage_a2_test.test | RUN | 0.092553 | 0.242209 | 0.311021 | 0.001150 | 0.001251 | 0.001206 |
| add_volatile_test.test | RUN | 0.194465 | 0.696959 | 1.452482 | 0.001176 | 0.001288 | 0.001105 |
| add_rvalue_reference_test.test | RUN | 0.215649 | 0.795975 | 1.643659 | 0.001163 | 0.001179 | 0.001038 |
| add_reference_test.test | RUN | 0.215293 | 0.769819 | 1.646417 | 0.001246 | 0.001310 | 0.001120 |
| add_pointer_test.test | RUN | 0.137259 | 0.444481 | 0.864073 | 0.001049 | 0.001208 | 0.001179 |
| add_lvalue_reference_test.test | RUN | 0.214461 | 0.776732 | 1.642132 | 0.001122 | 0.000939 | 0.001103 |
| add_cv_test.test | RUN | 0.199318 | 0.722595 | 1.506898 | 0.001064 | 0.001250 | 0.001014 |
| add_const_test.test | RUN | 0.200151 | 0.737297 | 1.534568 | 0.001092 | 0.001167 | 0.001139 |
| is_virtual_base_of_fail.test | COMPILE_FAIL | 0.076541 | 0.192215 | 0.250541 | — | — | — |
| is_stateless_fail.test | COMPILE_FAIL | 0.081213 | 0.199539 | 0.258530 | — | — | — |
| is_polymorphic_fail.test | COMPILE_FAIL | 0.076015 | 0.179165 | 0.243290 | — | — | — |
| is_nothrow_move_constructible_fail.test | COMPILE_FAIL | 0.076853 | 0.183538 | 0.239111 | — | — | — |
| is_nothrow_move_assignable_fail.test | COMPILE_FAIL | 0.077236 | 0.188308 | 0.244825 | — | — | — |
| is_list_constructible_fail.test | COMPILE_FAIL | 0.076078 | 0.186434 | 0.241180 | — | — | — |
| is_empty_fail.test | COMPILE_FAIL | 0.077453 | 0.188755 | 0.239591 | — | — | — |
| is_destructible_fail.test | COMPILE_FAIL | 0.078409 | 0.181919 | 0.242038 | — | — | — |
| is_default_constructible_fail.test | COMPILE_FAIL | 0.076494 | 0.186604 | 0.243327 | — | — | — |
| is_copy_constructible_fail.test | COMPILE_FAIL | 0.077134 | 0.187004 | 0.242474 | — | — | — |
| is_copy_assignable_fail.test | COMPILE_FAIL | 0.073845 | 0.184871 | 0.235408 | — | — | — |
| is_convertible_fail.test | COMPILE_FAIL | 0.079624 | 0.183544 | 0.240325 | — | — | — |
| is_convertible2_fail.test | COMPILE_FAIL | 0.077251 | 0.187928 | 0.240926 | — | — | — |
| is_constructible_fail.test | COMPILE_FAIL | 0.078169 | 0.191849 | 0.243917 | — | — | — |
| is_base_of_fail.test | COMPILE_FAIL | 0.077630 | 0.185594 | 0.239711 | — | — | — |
| is_assignable_fail.test | COMPILE_FAIL | 0.077509 | 0.186010 | 0.235114 | — | — | — |
| has_nothrow_destruct_fail.test | COMPILE_FAIL | 0.079091 | 0.186221 | 0.242772 | — | — | — |
| has_nothrow_copy_fail.test | COMPILE_FAIL | 0.077811 | 0.189260 | 0.247885 | — | — | — |
| has_nothrow_cons_fail.test | COMPILE_FAIL | 0.076933 | 0.184638 | 0.240325 | — | — | — |
| has_nothrow_assign_fail.test | COMPILE_FAIL | 0.078622 | 0.181703 | 0.243162 | — | — | — |
| common_type_fail.test | COMPILE_FAIL | 0.077337 | 0.187181 | 0.246151 | — | — | — |
| common_type2_fail.test | COMPILE_FAIL | 0.078707 | 0.189750 | 0.246453 | — | — | — |
| has_nothrow_assign_test_no_intrinsics.test | RUN | 0.120922 | 0.404381 | 0.675757 | 0.001358 | 0.001308 | 0.000953 |
| has_nothrow_constr_test_no_intrinsics.test | RUN | 0.114782 | 0.406302 | 0.659803 | 0.001292 | 0.001367 | 0.001113 |
| has_nothrow_copy_test_no_intrinsics.test | RUN | 0.119049 | 0.411751 | 0.660425 | 0.000941 | 0.000894 | 0.000777 |
| is_nothrow_move_assignable_test_no_intrinsics.test | RUN | 0.118153 | 0.402758 | 0.648545 | 0.000814 | 0.000871 | 0.000759 |
| is_nothrow_move_constructible_test_no_intrinsics.test | RUN | 0.075526 | 0.286451 | 0.395011 | 0.000868 | 0.000840 | 0.000815 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.996× | 0.999×, 0.994× | 1.000× |
| clang | 1.022× | 1.022×, 1.022× | 1.002× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| add_const_test.test | 10 | 0.000796s | 0.000799s | 0.000807s | byte equality observed |
| add_cv_test.test | 10 | 0.000787s | 0.000792s | 0.000780s | byte equality observed |
| add_lvalue_reference_test.test | 10 | 0.000787s | 0.000821s | 0.000823s | byte equality observed |
| add_pointer_test.test | 10 | 0.000801s | 0.000785s | 0.000804s | byte equality observed |
| add_reference_test.test | 10 | 0.000810s | 0.000796s | 0.000802s | byte equality observed |
| add_rvalue_reference_test.test | 10 | 0.000790s | 0.000815s | 0.000817s | byte equality observed |
| add_volatile_test.test | 10 | 0.000823s | 0.000812s | 0.000796s | byte equality observed |
| aligned_storage_a2_test.test | 10 | 0.000835s | 0.000840s | 0.000830s | byte equality observed |
| aligned_storage_empy_test.test | 10 | 0.000816s | 0.000777s | 0.000788s | byte equality observed |
| aligned_storage_test.test | 10 | 0.000831s | 0.000836s | 0.000844s | byte equality observed |
| alignment_of_a2_test.test | 10 | 0.000786s | 0.000794s | 0.000794s | byte equality observed |
| alignment_of_test.test | 10 | 0.000805s | 0.000812s | 0.000803s | byte equality observed |
| common_type_2_test.test | 10 | 0.000805s | 0.000813s | 0.000791s | byte equality observed |
| common_type_3_test.test | 10 | 0.000807s | 0.000813s | 0.000807s | byte equality observed |
| common_type_4_test.test | 10 | 0.000816s | 0.000804s | 0.000787s | byte equality observed |
| common_type_5_test.test | 10 | 0.000818s | 0.000817s | 0.000803s | byte equality observed |
| common_type_6_test.test | 10 | 0.000822s | 0.000792s | 0.000801s | byte equality observed |
| common_type_sfinae2_test.test | 10 | 0.000815s | 0.000807s | 0.000812s | byte equality observed |
| common_type_sfinae_test.test | 10 | 0.000831s | 0.000813s | 0.000809s | byte equality observed |
| common_type_test.test | 10 | 0.000809s | 0.000820s | 0.000796s | byte equality observed |
| conditional_test.test | 10 | 0.000810s | 0.000824s | 0.000780s | byte equality observed |
| conjunction_test.test | 10 | 0.000803s | 0.000796s | 0.000798s | byte equality observed |
| copy_cv_ref_test.test | 10 | 0.000805s | 0.000807s | 0.000796s | byte equality observed |
| copy_cv_test.test | 10 | 0.000798s | 0.000775s | 0.000808s | byte equality observed |
| copy_reference_test.test | 10 | 0.000805s | 0.000796s | 0.000808s | byte equality observed |
| cxx14_aliases_test.test | 10 | 0.000822s | 0.000780s | 0.000794s | byte equality observed |
| decay_test.test | 10 | 0.000832s | 0.000796s | 0.000806s | byte equality observed |
| detected_or_test.test | 10 | 0.000822s | 0.000782s | 0.000802s | byte equality observed |
| detected_test.test | 10 | 0.000812s | 0.000799s | 0.000788s | byte equality observed |
| disjunction_test.test | 10 | 0.000804s | 0.000807s | 0.000814s | byte equality observed |
| enable_if_test.test | 10 | 0.000794s | 0.000814s | 0.000825s | byte equality observed |
| extent_test.test | 10 | 0.000807s | 0.000805s | 0.000789s | byte equality observed |
| floating_point_promotion_test.test | 10 | 0.000794s | 0.000795s | 0.000774s | byte equality observed |
| function_traits_test.test | 10 | 0.000826s | 0.000793s | 0.000802s | byte equality observed |
| has_binary_classes0_test.test | 10 | 0.000806s | 0.000784s | 0.000805s | byte equality observed |
| has_binary_classes1_test.test | 10 | 0.000817s | 0.000775s | 0.000802s | byte equality observed |
| has_binary_classes2_test.test | 10 | 0.000811s | 0.000780s | 0.000796s | byte equality observed |
| has_binary_classes3_test.test | 10 | 0.000785s | 0.000789s | 0.000790s | byte equality observed |
| has_binary_classes4_test.test | 10 | 0.000795s | 0.000803s | 0.000804s | byte equality observed |
| has_binary_classes5_test.test | 10 | 0.000808s | 0.000794s | 0.000800s | byte equality observed |
| has_binary_classes6_test.test | 10 | 0.000806s | 0.000795s | 0.000813s | byte equality observed |
| has_binary_classes7_test.test | 10 | 0.000809s | 0.000791s | 0.000786s | byte equality observed |
| has_binary_classes8_test.test | 10 | 0.000812s | 0.000784s | 0.000789s | byte equality observed |
| has_binary_classes9_test.test | 10 | 0.000791s | 0.000784s | 0.000795s | byte equality observed |
| has_bit_and_assign_test.test | 10 | 0.000808s | 0.000780s | 0.000821s | byte equality observed |
| has_bit_and_test.test | 10 | 0.000816s | 0.000765s | 0.000785s | byte equality observed |
| has_bit_or_assign_test.test | 10 | 0.000809s | 0.000786s | 0.000785s | byte equality observed |
| has_bit_or_test.test | 10 | 0.000790s | 0.000801s | 0.000820s | byte equality observed |
| has_bit_xor_assign_test.test | 10 | 0.000803s | 0.000801s | 0.000797s | byte equality observed |
| has_bit_xor_test.test | 10 | 0.000805s | 0.000791s | 0.000791s | byte equality observed |
| has_complement_test.test | 10 | 0.000796s | 0.000788s | 0.000791s | byte equality observed |
| has_dereference_test.test | 10 | 0.000778s | 0.000810s | 0.000796s | byte equality observed |
| has_divides_assign_test.test | 10 | 0.000804s | 0.000813s | 0.000830s | byte equality observed |
| has_divides_test.test | 10 | 0.000820s | 0.000810s | 0.000812s | byte equality observed |
| has_equal_to_test.test | 10 | 0.000795s | 0.000811s | 0.000798s | byte equality observed |
| has_greater_equal_test.test | 10 | 0.000812s | 0.000807s | 0.000792s | byte equality observed |
| has_greater_test.test | 10 | 0.000814s | 0.000803s | 0.000785s | byte equality observed |
| has_left_shift_assign_test.test | 10 | 0.000800s | 0.000802s | 0.000779s | byte equality observed |
| has_left_shift_test.test | 10 | 0.000801s | 0.000809s | 0.000792s | byte equality observed |
| has_less_equal_test.test | 10 | 0.000796s | 0.000826s | 0.000795s | byte equality observed |
| has_less_test.test | 10 | 0.000774s | 0.000828s | 0.000836s | byte equality observed |
| has_logical_and_test.test | 10 | 0.000790s | 0.000799s | 0.000816s | byte equality observed |
| has_logical_not_test.test | 10 | 0.000779s | 0.000811s | 0.000819s | byte equality observed |
| has_logical_or_test.test | 10 | 0.000810s | 0.000772s | 0.000812s | byte equality observed |
| has_minus_assign_test.test | 10 | 0.000817s | 0.000790s | 0.000780s | byte equality observed |
| has_minus_test.test | 10 | 0.000811s | 0.000789s | 0.000788s | byte equality observed |
| has_modulus_assign_test.test | 10 | 0.000800s | 0.000776s | 0.000784s | byte equality observed |
| has_modulus_test.test | 10 | 0.000814s | 0.000779s | 0.000799s | byte equality observed |
| has_multiplies_assign_test.test | 10 | 0.000798s | 0.000782s | 0.000776s | byte equality observed |
| has_multiplies_test.test | 10 | 0.000804s | 0.000808s | 0.000773s | byte equality observed |
| has_negate_test.test | 10 | 0.000821s | 0.000845s | 0.000825s | byte equality observed |
| has_not_equal_to_test.test | 10 | 0.000809s | 0.000807s | 0.000803s | byte equality observed |
| has_nothrow_assign_test.test | 10 | 0.000817s | 0.000792s | 0.000826s | byte equality observed |
| has_nothrow_assign_test_no_intrinsics.test | 10 | 0.000808s | 0.000775s | 0.000794s | byte equality observed |
| has_nothrow_constr_test.test | 10 | 0.000803s | 0.000795s | 0.000794s | byte equality observed |
| has_nothrow_constr_test_no_intrinsics.test | 10 | 0.000798s | 0.000810s | 0.000812s | byte equality observed |
| has_nothrow_copy_test.test | 10 | 0.000806s | 0.000801s | 0.000775s | byte equality observed |
| has_nothrow_copy_test_no_intrinsics.test | 10 | 0.000814s | 0.000824s | 0.000805s | byte equality observed |
| has_nothrow_destructor_test.test | 10 | 0.000812s | 0.000828s | 0.000824s | byte equality observed |
| has_operator_new_test.test | 10 | 0.000819s | 0.000814s | 0.000822s | byte equality observed |
| has_plus_assign_test.test | 10 | 0.000820s | 0.000803s | 0.000828s | byte equality observed |
| has_plus_test.test | 10 | 0.000809s | 0.000783s | 0.000805s | byte equality observed |
| has_post_decrement_test.test | 10 | 0.000811s | 0.000783s | 0.000806s | byte equality observed |
| has_post_increment_test.test | 10 | 0.000780s | 0.000787s | 0.000818s | byte equality observed |
| has_postfix_classes0_test.test | 10 | 0.000791s | 0.000787s | 0.000784s | byte equality observed |
| has_postfix_classes1_test.test | 10 | 0.000796s | 0.000809s | 0.000833s | byte equality observed |
| has_postfix_classes2_test.test | 10 | 0.000789s | 0.000805s | 0.000825s | byte equality observed |
| has_postfix_classes3_test.test | 10 | 0.000800s | 0.000808s | 0.000802s | byte equality observed |
| has_pre_decrement_test.test | 10 | 0.000815s | 0.000783s | 0.000813s | byte equality observed |
| has_pre_increment_test.test | 10 | 0.000815s | 0.000782s | 0.000796s | byte equality observed |
| has_prefix_classes0_test.test | 10 | 0.000811s | 0.000790s | 0.000808s | byte equality observed |
| has_prefix_classes1_test.test | 10 | 0.000804s | 0.000795s | 0.000809s | byte equality observed |
| has_prefix_classes2_test.test | 10 | 0.000796s | 0.000809s | 0.000783s | byte equality observed |
| has_prefix_classes3_test.test | 10 | 0.000806s | 0.000792s | 0.000831s | byte equality observed |
| has_right_shift_assign_test.test | 10 | 0.000806s | 0.000788s | 0.000819s | byte equality observed |
| has_right_shift_test.test | 10 | 0.000795s | 0.000803s | 0.000793s | byte equality observed |
| has_trivial_assign_test.test | 10 | 0.000825s | 0.000828s | 0.000810s | byte equality observed |
| has_trivial_constr_test.test | 10 | 0.000846s | 0.000832s | 0.000849s | native test oracle; output varies |
| has_trivial_copy_test.test | 10 | 0.000850s | 0.000821s | 0.000844s | native test oracle; output varies |
| has_trivial_destructor_test.test | 10 | 0.000804s | 0.000803s | 0.000801s | byte equality observed |
| has_trivial_move_assign_test.test | 10 | 0.000785s | 0.000808s | 0.000784s | byte equality observed |
| has_trivial_move_constructor_test.test | 10 | 0.000785s | 0.000827s | 0.000807s | byte equality observed |
| has_unary_minus_test.test | 10 | 0.000804s | 0.000821s | 0.000820s | byte equality observed |
| has_unary_plus_test.test | 10 | 0.000802s | 0.000817s | 0.000833s | byte equality observed |
| has_virtual_destructor_test.test | 10 | 0.000796s | 0.000812s | 0.000815s | byte equality observed |
| integral_constant_test.test | 10 | 0.000371s | 0.000377s | 0.000828s | byte equality observed |
| is_abstract_test.test | 10 | 0.000793s | 0.000778s | 0.000801s | byte equality observed |
| is_arithmetic_test.test | 10 | 0.000809s | 0.000802s | 0.000792s | byte equality observed |
| is_array_test.test | 10 | 0.000804s | 0.000799s | 0.000791s | byte equality observed |
| is_assignable_test.test | 10 | 0.000793s | 0.000803s | 0.000788s | byte equality observed |
| is_base_and_derived_test.test | 10 | 0.000798s | 0.000796s | 0.000784s | byte equality observed |
| is_base_of_test.test | 10 | 0.000811s | 0.000807s | 0.000809s | byte equality observed |
| is_bounded_array_test.test | 10 | 0.000809s | 0.000787s | 0.000780s | byte equality observed |
| is_class_test.test | 10 | 0.000788s | 0.000796s | 0.000789s | byte equality observed |
| is_complete_test.test | 10 | 0.000789s | 0.000791s | 0.000781s | byte equality observed |
| is_complex_test.test | 10 | 0.000814s | 0.000814s | 0.000793s | byte equality observed |
| is_compound_test.test | 10 | 0.000793s | 0.000830s | 0.000786s | byte equality observed |
| is_const_test.test | 10 | 0.000800s | 0.000793s | 0.000813s | byte equality observed |
| is_constructible_test.test | 10 | 0.000794s | 0.000788s | 0.000787s | byte equality observed |
| is_convertible_test.test | 10 | 0.000805s | 0.000806s | 0.000798s | byte equality observed |
| is_copy_assignable_test.test | 10 | 0.000816s | 0.000780s | 0.000794s | byte equality observed |
| is_copy_constructible_test.test | 10 | 0.000800s | 0.000780s | 0.000818s | byte equality observed |
| is_default_constr_test.test | 10 | 0.000804s | 0.000822s | 0.000816s | byte equality observed |
| is_destructible_test.test | 10 | 0.000790s | 0.000801s | 0.000820s | byte equality observed |
| is_detected_exact_test.test | 10 | 0.000806s | 0.000827s | 0.000821s | byte equality observed |
| is_detected_test.test | 10 | 0.000795s | 0.000783s | 0.000802s | byte equality observed |
| is_empty_test.test | 10 | 0.000798s | 0.000781s | 0.000806s | byte equality observed |
| is_enum_test.test | 10 | 0.000788s | 0.000804s | 0.000793s | byte equality observed |
| is_final_test.test | 10 | 0.000805s | 0.000813s | 0.000800s | byte equality observed |
| is_float_test.test | 10 | 0.000800s | 0.000785s | 0.000812s | byte equality observed |
| is_floating_point_test.test | 10 | 0.000806s | 0.000816s | 0.000812s | byte equality observed |
| is_function_test.test | 10 | 0.000819s | 0.000805s | 0.000807s | byte equality observed |
| is_fundamental_test.test | 10 | 0.000791s | 0.000803s | 0.000784s | byte equality observed |
| is_integral_test.test | 10 | 0.000812s | 0.000809s | 0.000785s | byte equality observed |
| is_list_constructible_test.test | 10 | 0.000791s | 0.000813s | 0.000804s | byte equality observed |
| is_lvalue_reference_test.test | 10 | 0.000793s | 0.000819s | 0.000822s | byte equality observed |
| is_member_func_test.test | 10 | 0.000790s | 0.000808s | 0.000794s | byte equality observed |
| is_member_obj_test.test | 10 | 0.000800s | 0.000810s | 0.000784s | byte equality observed |
| is_member_pointer_test.test | 10 | 0.000805s | 0.000827s | 0.000791s | byte equality observed |
| is_noncopyable_test.test | 10 | 0.000809s | 0.000805s | 0.000811s | byte equality observed |
| is_nothrow_move_assignable_test.test | 10 | 0.000797s | 0.000809s | 0.000800s | byte equality observed |
| is_nothrow_move_assignable_test_no_intrinsics.test | 10 | 0.000797s | 0.000799s | 0.000788s | byte equality observed |
| is_nothrow_move_constructible_test.test | 10 | 0.000817s | 0.000813s | 0.000795s | byte equality observed |
| is_nothrow_move_constructible_test_no_intrinsics.test | 10 | 0.000805s | 0.000814s | 0.000813s | byte equality observed |
| is_nothrow_swappable_test.test | 10 | 0.000813s | 0.000812s | 0.000814s | byte equality observed |
| is_object_test.test | 10 | 0.000833s | 0.000825s | 0.000808s | byte equality observed |
| is_pod_test.test | 10 | 0.000817s | 0.000786s | 0.000829s | byte equality observed |
| is_pointer_test.test | 10 | 0.000809s | 0.000777s | 0.000800s | byte equality observed |
| is_polymorphic_test.test | 10 | 0.000819s | 0.000804s | 0.000793s | byte equality observed |
| is_reference_test.test | 10 | 0.000816s | 0.000808s | 0.000788s | byte equality observed |
| is_rvalue_reference_test.test | 10 | 0.000784s | 0.000804s | 0.000776s | byte equality observed |
| is_same_test.test | 10 | 0.000802s | 0.000789s | 0.000809s | byte equality observed |
| is_scalar_test.test | 10 | 0.000781s | 0.000781s | 0.000811s | byte equality observed |
| is_scoped_enum_test.test | 10 | 0.000791s | 0.000786s | 0.000798s | byte equality observed |
| is_signed_test.test | 10 | 0.000787s | 0.000798s | 0.000794s | byte equality observed |
| is_stateless_test.test | 10 | 0.000812s | 0.000786s | 0.000808s | byte equality observed |
| is_swappable_test.test | 10 | 0.000784s | 0.000790s | 0.000772s | byte equality observed |
| is_trivially_copyable_test.test | 10 | 0.000815s | 0.000799s | 0.000808s | byte equality observed |
| is_unbounded_array_test.test | 10 | 0.000797s | 0.000822s | 0.000773s | byte equality observed |
| is_union_test.test | 10 | 0.000798s | 0.000788s | 0.000795s | byte equality observed |
| is_unscoped_enum_test.test | 10 | 0.000805s | 0.000795s | 0.000805s | byte equality observed |
| is_unsigned_test.test | 10 | 0.000800s | 0.000797s | 0.000796s | byte equality observed |
| is_virtual_base_of_test.test | 10 | 0.000788s | 0.000800s | 0.000806s | byte equality observed |
| is_void_test.test | 10 | 0.000817s | 0.000806s | 0.000810s | byte equality observed |
| is_volatile_test.test | 10 | 0.000798s | 0.000788s | 0.000795s | byte equality observed |
| make_signed_test.test | 10 | 0.000807s | 0.000785s | 0.000799s | byte equality observed |
| make_unsigned_test.test | 10 | 0.000809s | 0.000815s | 0.000810s | byte equality observed |
| make_void_test.test | 10 | 0.000788s | 0.000803s | 0.000838s | byte equality observed |
| mpl_interop_test1.test | 10 | 0.000371s | 0.000381s | 0.000803s | byte equality observed |
| mpl_interop_test2.test | 10 | 0.000372s | 0.000375s | 0.000795s | byte equality observed |
| mpl_interop_test3.test | 10 | 0.000379s | 0.000370s | 0.000794s | byte equality observed |
| negation_test.test | 10 | 0.000801s | 0.000796s | 0.000797s | byte equality observed |
| promote_basic_test.test | 10 | 0.000370s | 0.000374s | 0.000786s | byte equality observed |
| promote_enum_msvc_bug_test.test | 10 | 0.000375s | 0.000375s | 0.000803s | byte equality observed |
| promote_enum_test.test | 10 | 0.000369s | 0.000371s | 0.000798s | byte equality observed |
| promote_mpl_test.test | 10 | 0.000372s | 0.000369s | 0.000782s | byte equality observed |
| rank_test.test | 10 | 0.000790s | 0.000786s | 0.000784s | byte equality observed |
| remove_all_extents_test.test | 10 | 0.000804s | 0.000780s | 0.000798s | byte equality observed |
| remove_bounds_test.test | 10 | 0.000812s | 0.000774s | 0.000784s | byte equality observed |
| remove_const_test.test | 10 | 0.000818s | 0.000780s | 0.000829s | byte equality observed |
| remove_cv_ref_test.test | 10 | 0.000789s | 0.000791s | 0.000827s | byte equality observed |
| remove_cv_test.test | 10 | 0.000792s | 0.000832s | 0.000793s | byte equality observed |
| remove_extent_test.test | 10 | 0.000806s | 0.000795s | 0.000787s | byte equality observed |
| remove_pointer_test.test | 10 | 0.000821s | 0.000793s | 0.000804s | byte equality observed |
| remove_reference_test.test | 10 | 0.000809s | 0.000803s | 0.000804s | byte equality observed |
| remove_volatile_test.test | 10 | 0.000800s | 0.000805s | 0.000788s | byte equality observed |
| tricky_abstract_type_test.test | 10 | 0.000801s | 0.000785s | 0.000809s | byte equality observed |
| tricky_add_pointer_test.test | 10 | 0.000805s | 0.000808s | 0.000793s | byte equality observed |
| tricky_function_type_test.test | 10 | 0.000798s | 0.000774s | 0.000806s | byte equality observed |
| tricky_incomplete_type_test.test | 10 | 0.000801s | 0.000780s | 0.000798s | byte equality observed |
| tricky_is_enum_test.test | 10 | 0.000802s | 0.000793s | 0.000795s | byte equality observed |
| tricky_partial_spec_test.test | 10 | 0.000809s | 0.000803s | 0.000802s | byte equality observed |
| tricky_rvalue_test.test | 10 | 0.000765s | 0.000810s | 0.000816s | byte equality observed |
| type_identity_test.test | 10 | 0.000792s | 0.000793s | 0.000808s | byte equality observed |
| type_traits_test.test | 10 | 0.000364s | 0.000376s | 0.000790s | byte equality observed |
| type_with_alignment_test.test | 10 | 0.000840s | 0.000845s | 0.000841s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
