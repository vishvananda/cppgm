# libs/type_traits/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| type_with_alignment_test.test | RUN | 0.097385 | 0.325614 | 0.417481 | 0.001291 | 0.001877 | 0.001742 |
| type_traits_test.test | RUN | 0.136774 | 0.342264 | 0.433413 | 0.000448 | 0.000488 | 0.001970 |
| type_identity_test.test | RUN | 0.258241 | 1.192976 | 2.163624 | 0.001461 | 0.002313 | 0.001930 |
| tricky_rvalue_test.test | RUN | 0.091888 | 0.266025 | 0.329767 | 0.001320 | 0.002098 | 0.002750 |
| tricky_partial_spec_test.test | RUN | 0.115467 | 0.370083 | 0.514260 | 0.001094 | 0.002425 | 0.002063 |
| tricky_is_enum_test.test | RUN | 0.090538 | 0.246141 | 0.287801 | 0.001264 | 0.002217 | 0.001713 |
| tricky_incomplete_type_test.test | RUN | 0.141738 | 0.389040 | 0.484480 | 0.001239 | 0.002064 | 0.002190 |
| tricky_function_type_test.test | RUN | 0.119189 | 0.428440 | 0.611137 | 0.001322 | 0.001160 | 0.001294 |
| tricky_add_pointer_test.test | RUN | 0.166940 | 0.712481 | 1.294074 | 0.001337 | 0.002344 | 0.001822 |
| tricky_abstract_type_test.test | RUN | 0.091009 | 0.262024 | 0.330191 | 0.001250 | 0.001728 | 0.001607 |
| remove_volatile_test.test | RUN | 0.231983 | 1.100092 | 1.878419 | 0.001249 | 0.002365 | 0.001932 |
| remove_reference_test.test | RUN | 0.236777 | 1.157329 | 1.997313 | 0.001454 | 0.002287 | 0.001456 |
| remove_pointer_test.test | RUN | 0.251777 | 1.198240 | 2.087172 | 0.001294 | 0.001941 | 0.002617 |
| remove_extent_test.test | RUN | 0.243695 | 1.175300 | 2.058917 | 0.001345 | 0.002066 | 0.002330 |
| remove_cv_test.test | RUN | 0.247841 | 1.156440 | 2.603590 | 0.001521 | 0.002320 | 0.002302 |
| remove_cv_ref_test.test | RUN | 0.526250 | 2.856061 | 5.630107 | 0.001337 | 0.001674 | 0.001274 |
| remove_const_test.test | RUN | 0.240778 | 1.022382 | 2.539338 | 0.002004 | 0.002124 | 0.001752 |
| remove_bounds_test.test | RUN | 0.244292 | 1.158749 | 2.559605 | 0.001501 | 0.002552 | 0.001641 |
| remove_all_extents_test.test | RUN | 0.261497 | 1.144416 | 1.985118 | 0.001403 | 0.001872 | 0.001896 |
| rank_test.test | RUN | 0.096292 | 0.273871 | 0.348720 | 0.001284 | 0.002218 | 0.001401 |
| promote_mpl_test.test | RUN | 0.080244 | 0.240571 | 0.232832 | 0.000456 | 0.000613 | 0.001928 |
| promote_enum_test.test | RUN | 0.020839 | 0.062686 | 0.058953 | 0.000521 | 0.000664 | 0.002435 |
| promote_enum_msvc_bug_test.test | RUN | 0.016871 | 0.051252 | 0.057991 | 0.000529 | 0.000518 | 0.002525 |
| promote_basic_test.test | RUN | 0.019388 | 0.063610 | 0.064671 | 0.000513 | 0.000811 | 0.001267 |
| negation_test.test | RUN | 0.085342 | 0.251172 | 0.310129 | 0.001384 | 0.002053 | 0.001306 |
| mpl_interop_test3.test | RUN | 0.073801 | 0.221583 | 0.236283 | 0.000497 | 0.000617 | 0.002114 |
| mpl_interop_test2.test | RUN | 0.025768 | 0.069837 | 0.074598 | 0.000502 | 0.000730 | 0.001379 |
| mpl_interop_test1.test | RUN | 0.014414 | 0.043319 | 0.059064 | 0.000531 | 0.000732 | 0.002199 |
| make_void_test.test | RUN | 0.091853 | 0.273562 | 0.339263 | 0.001420 | 0.003267 | 0.001830 |
| make_unsigned_test.test | RUN | 0.106679 | 0.357104 | 0.454532 | 0.001306 | 0.002200 | 0.001582 |
| make_signed_test.test | RUN | 0.105352 | 0.358661 | 0.448687 | 0.001489 | 0.002258 | 0.002326 |
| is_volatile_test.test | RUN | 0.094416 | 0.311295 | 0.380484 | 0.001146 | 0.001696 | 0.001794 |
| is_void_test.test | RUN | 0.093540 | 0.313281 | 0.363511 | 0.001242 | 0.001852 | 0.001422 |
| is_virtual_base_of_test.test | RUN | 0.102308 | 0.373380 | 0.497802 | 0.001245 | 0.002312 | 0.001898 |
| is_unsigned_test.test | RUN | 0.091691 | 0.298617 | 0.371830 | 0.001282 | 0.002444 | 0.001468 |
| is_unscoped_enum_test.test | RUN | 0.093589 | 0.266811 | 0.309059 | 0.001348 | 0.001881 | 0.002860 |
| is_union_test.test | RUN | 0.101113 | 0.350969 | 0.421307 | 0.001241 | 0.002286 | 0.001934 |
| is_unbounded_array_test.test | RUN | 0.091385 | 0.298260 | 0.349989 | 0.001151 | 0.002539 | 0.001588 |
| is_trivially_copyable_test.test | RUN | 0.145273 | 0.650736 | 0.862075 | 0.001286 | 0.002617 | 0.001137 |
| is_swappable_test.test | RUN | 0.121348 | 0.468606 | 0.629823 | 0.001186 | 0.001907 | 0.001193 |
| is_stateless_test.test | RUN | 0.136355 | 0.574925 | 0.691202 | 0.001395 | 0.002092 | 0.001225 |
| is_signed_test.test | RUN | 0.094283 | 0.322678 | 0.343044 | 0.001181 | 0.002455 | 0.001233 |
| is_scoped_enum_test.test | RUN | 0.090945 | 0.297027 | 0.288820 | 0.001175 | 0.002060 | 0.001832 |
| is_scalar_test.test | RUN | 0.121822 | 0.521170 | 0.618062 | 0.001269 | 0.001666 | 0.001292 |
| is_same_test.test | RUN | 0.087296 | 0.297552 | 0.319155 | 0.001298 | 0.001767 | 0.002270 |
| is_rvalue_reference_test.test | RUN | 0.090867 | 0.319001 | 0.397385 | 0.001180 | 0.002470 | 0.001416 |
| is_reference_test.test | RUN | 0.094682 | 0.322446 | 0.399478 | 0.001374 | 0.001837 | 0.001852 |
| is_polymorphic_test.test | RUN | 0.101971 | 0.357919 | 0.414771 | 0.001179 | 0.001958 | 0.001334 |
| is_pointer_test.test | RUN | 0.095362 | 0.352557 | 0.400412 | 0.002036 | 0.001694 | 0.001393 |
| is_pod_test.test | RUN | 0.125488 | 0.594556 | 0.707702 | 0.001190 | 0.002202 | 0.001496 |
| is_object_test.test | RUN | 0.091751 | 0.294346 | 0.308867 | 0.001284 | 0.002532 | 0.001282 |
| is_nothrow_swappable_test.test | RUN | 0.148825 | 0.525020 | 0.689356 | 0.001268 | 0.002306 | 0.001410 |
| is_nothrow_move_constructible_test.test | RUN | 0.135032 | 0.540416 | 0.745541 | 0.001458 | 0.001786 | 0.001516 |
| is_nothrow_move_assignable_test.test | RUN | 0.138243 | 0.560971 | 0.730295 | 0.001269 | 0.002108 | 0.002053 |
| is_noncopyable_test.test | RUN | 0.099319 | 0.298449 | 0.347504 | 0.001283 | 0.002214 | 0.001618 |
| is_member_pointer_test.test | RUN | 0.107645 | 0.306690 | 0.334558 | 0.001260 | 0.002566 | 0.002488 |
| is_member_obj_test.test | RUN | 0.096764 | 0.310151 | 0.380168 | 0.001377 | 0.002560 | 0.001329 |
| is_member_func_test.test | RUN | 0.094192 | 0.333770 | 0.400006 | 0.001071 | 0.003053 | 0.001458 |
| is_lvalue_reference_test.test | RUN | 0.098830 | 0.345105 | 0.425901 | 0.001133 | 0.002284 | 0.001244 |
| is_list_constructible_test.test | RUN | 0.120376 | 0.389633 | 0.433387 | 0.001298 | 0.002192 | 0.001380 |
| is_integral_test.test | RUN | 0.115914 | 0.465226 | 0.592314 | 0.001178 | 0.002419 | 0.001287 |
| is_fundamental_test.test | RUN | 0.118724 | 0.480694 | 0.610015 | 0.001055 | 0.002276 | 0.001470 |
| is_function_test.test | RUN | 0.094123 | 0.301355 | 0.352974 | 0.001217 | 0.001969 | 0.001124 |
| is_floating_point_test.test | RUN | 0.107343 | 0.330026 | 0.392144 | 0.001552 | 0.002077 | 0.001332 |
| is_float_test.test | RUN | 0.099809 | 0.323495 | 0.396313 | 0.001198 | 0.001956 | 0.001557 |
| is_final_test.test | RUN | 0.099541 | 0.333673 | 0.393101 | 0.001240 | 0.002177 | 0.001134 |
| is_enum_test.test | RUN | 0.090289 | 0.296268 | 0.316807 | 0.001240 | 0.002833 | 0.001646 |
| is_empty_test.test | RUN | 0.098050 | 0.312494 | 0.372802 | 0.001244 | 0.001671 | 0.001552 |
| is_detected_test.test | RUN | 0.087016 | 0.272380 | 0.313925 | 0.001380 | 0.001291 | 0.001364 |
| is_detected_exact_test.test | RUN | 0.088222 | 0.268485 | 0.313976 | 0.001152 | 0.002440 | 0.001193 |
| is_destructible_test.test | RUN | 0.124440 | 0.494971 | 0.683830 | 0.001260 | 0.002125 | 0.001237 |
| is_default_constr_test.test | RUN | 0.130086 | 0.499806 | 0.691790 | 0.001262 | 0.002076 | 0.001554 |
| is_copy_constructible_test.test | RUN | 0.130299 | 0.536238 | 0.729266 | 0.001360 | 0.001916 | 0.001271 |
| is_copy_assignable_test.test | RUN | 0.130855 | 0.505831 | 0.732688 | 0.001528 | 0.001898 | 0.001412 |
| is_convertible_test.test | RUN | 0.127083 | 0.474021 | 0.601729 | 0.001188 | 0.002133 | 0.002076 |
| is_constructible_test.test | RUN | 0.111481 | 0.342532 | 0.437855 | 0.001319 | 0.001216 | 0.001374 |
| is_const_test.test | RUN | 0.093115 | 0.302007 | 0.377328 | 0.001231 | 0.002150 | 0.001900 |
| is_compound_test.test | RUN | 0.088640 | 0.268764 | 0.310031 | 0.001860 | 0.001868 | 0.001425 |
| is_complex_test.test | RUN | 0.122627 | 0.370530 | 0.404046 | 0.001317 | 0.001928 | 0.001260 |
| is_complete_test.test | RUN | 0.109409 | 0.369276 | 0.467158 | 0.001300 | 0.001282 | 0.001853 |
| is_class_test.test | RUN | 0.104651 | 0.302900 | 0.393883 | 0.001476 | 0.001949 | 0.001765 |
| is_bounded_array_test.test | RUN | 0.098891 | 0.268718 | 0.339423 | 0.001499 | 0.002716 | 0.001888 |
| is_base_of_test.test | RUN | 0.104247 | 0.303196 | 0.409427 | 0.001580 | 0.001880 | 0.001264 |
| is_base_and_derived_test.test | RUN | 0.104496 | 0.295515 | 0.379391 | 0.001190 | 0.001960 | 0.001266 |
| is_assignable_test.test | RUN | 0.116704 | 0.425920 | 0.573061 | 0.001472 | 0.002256 | 0.001994 |
| is_array_test.test | RUN | 0.096547 | 0.296784 | 0.371590 | 0.001337 | 0.001609 | 0.002319 |
| is_arithmetic_test.test | RUN | 0.118726 | 0.433701 | 0.578025 | 0.001316 | 0.001607 | 0.001244 |
| is_abstract_test.test | RUN | 0.209621 | 1.326945 | 2.092283 | 0.001566 | 0.002103 | 0.002337 |
| integral_constant_test.test | RUN | 0.014442 | 0.045176 | 0.065045 | 0.000522 | 0.000862 | 0.002146 |
| has_virtual_destructor_test.test | RUN | 0.101638 | 0.331592 | 0.443286 | 0.001220 | 0.002694 | 0.001269 |
| has_unary_plus_test.test | RUN | 0.198219 | 1.306660 | 1.533281 | 0.001563 | 0.002527 | 0.001494 |
| has_unary_minus_test.test | RUN | 0.198155 | 1.356114 | 1.528811 | 0.001440 | 0.002391 | 0.001961 |
| has_trivial_move_constructor_test.test | RUN | 0.141782 | 0.540309 | 0.721076 | 0.001331 | 0.002636 | 0.001606 |
| has_trivial_move_assign_test.test | RUN | 0.134379 | 0.539449 | 0.755898 | 0.001279 | 0.002218 | 0.001577 |
| has_trivial_destructor_test.test | RUN | 0.135335 | 0.557961 | 0.801373 | 0.001503 | 0.002839 | 0.001356 |
| has_trivial_copy_test.test | RUN | 0.138952 | 0.621678 | 0.784288 | 0.001398 | 0.002931 | 0.001946 |
| has_trivial_constr_test.test | RUN | 0.138350 | 0.605351 | 0.787494 | 0.001176 | 0.002488 | 0.001722 |
| has_trivial_assign_test.test | RUN | 0.132305 | 0.574146 | 0.744360 | 0.001260 | 0.002286 | 0.001695 |
| has_right_shift_test.test | RUN | 0.205343 | 1.084487 | 1.729455 | 0.001470 | 0.002610 | 0.001204 |
| has_right_shift_assign_test.test | RUN | 0.194509 | 1.041999 | 1.624211 | 0.001063 | 0.001838 | 0.001236 |
| has_prefix_classes3_test.test | RUN | 0.143011 | 0.579023 | 0.763249 | 0.001222 | 0.002308 | 0.001877 |
| has_prefix_classes2_test.test | RUN | 0.142734 | 0.566831 | 0.780267 | 0.001254 | 0.002020 | 0.002696 |
| has_prefix_classes1_test.test | RUN | 0.143239 | 0.574669 | 0.780650 | 0.001600 | 0.001850 | 0.001612 |
| has_prefix_classes0_test.test | RUN | 0.147617 | 0.556833 | 0.765436 | 0.001385 | 0.002220 | 0.001270 |
| has_pre_increment_test.test | RUN | 0.195188 | 1.273611 | 1.641133 | 0.001729 | 0.001676 | 0.001691 |
| has_pre_decrement_test.test | RUN | 0.196119 | 1.256733 | 1.643047 | 0.001508 | 0.001745 | 0.001919 |
| has_postfix_classes3_test.test | RUN | 0.154190 | 0.549502 | 0.812509 | 0.001345 | 0.002608 | 0.002578 |
| has_postfix_classes2_test.test | RUN | 0.144072 | 0.547994 | 0.832503 | 0.001943 | 0.001664 | 0.001988 |
| has_postfix_classes1_test.test | RUN | 0.142006 | 0.551678 | 0.830861 | 0.001452 | 0.001667 | 0.001636 |
| has_postfix_classes0_test.test | RUN | 0.142526 | 0.554155 | 0.796193 | 0.001230 | 0.002233 | 0.002368 |
| has_post_increment_test.test | RUN | 0.192776 | 1.281390 | 1.536946 | 0.001367 | 0.002752 | 0.001579 |
| has_post_decrement_test.test | RUN | 0.193719 | 1.280896 | 1.559050 | 0.001942 | 0.002416 | 0.001316 |
| has_plus_test.test | RUN | 0.195680 | 1.045297 | 1.499174 | 0.001461 | 0.002230 | 0.001550 |
| has_plus_assign_test.test | RUN | 0.195645 | 1.071179 | 1.524071 | 0.001492 | 0.002110 | 0.001839 |
| has_operator_new_test.test | RUN | 0.150396 | 0.503528 | 0.686782 | 0.002052 | 0.002152 | 0.002298 |
| has_nothrow_destructor_test.test | RUN | 0.162697 | 0.558489 | 0.744694 | 0.001690 | 0.001560 | 0.001332 |
| has_nothrow_copy_test.test | RUN | 0.164701 | 0.548639 | 0.746923 | 0.001422 | 0.002333 | 0.001414 |
| has_nothrow_constr_test.test | RUN | 0.153111 | 0.545636 | 0.721944 | 0.001596 | 0.002023 | 0.001292 |
| has_nothrow_assign_test.test | RUN | 0.157727 | 0.544310 | 0.701064 | 0.001716 | 0.002395 | 0.001257 |
| has_not_equal_to_test.test | RUN | 0.227275 | 1.304273 | 1.583775 | 0.002223 | 0.001996 | 0.002533 |
| has_negate_test.test | RUN | 0.211802 | 1.024765 | 1.600169 | 0.001015 | 0.002661 | 0.003063 |
| has_multiplies_test.test | RUN | 0.226279 | 1.076958 | 1.703649 | 0.001358 | 0.002168 | 0.002173 |
| has_multiplies_assign_test.test | RUN | 0.228110 | 1.082549 | 1.675485 | 0.001902 | 0.002638 | 0.001573 |
| has_modulus_test.test | RUN | 0.232101 | 1.070903 | 1.748229 | 0.001956 | 0.002763 | 0.002365 |
| has_modulus_assign_test.test | RUN | 0.241127 | 1.090346 | 1.728850 | 0.001667 | 0.002176 | 0.001805 |
| has_minus_test.test | RUN | 0.234679 | 1.125833 | 1.800733 | 0.001532 | 0.002537 | 0.001429 |
| has_minus_assign_test.test | RUN | 0.233943 | 1.111309 | 1.820752 | 0.001784 | 0.002192 | 0.001497 |
| has_logical_or_test.test | RUN | 0.225120 | 1.164121 | 1.655868 | 0.001470 | 0.003123 | 0.001537 |
| has_logical_not_test.test | RUN | 0.225492 | 1.179085 | 1.515048 | 0.001332 | 0.002576 | 0.001440 |
| has_logical_and_test.test | RUN | 0.226348 | 1.209406 | 1.568034 | 0.001482 | 0.002458 | 0.002818 |
| has_less_test.test | RUN | 0.223814 | 1.414837 | 1.586210 | 0.002268 | 0.002533 | 0.002586 |
| has_less_equal_test.test | RUN | 0.228449 | 1.406822 | 1.631950 | 0.001349 | 0.002416 | 0.002808 |
| has_left_shift_test.test | RUN | 0.249920 | 1.358001 | 2.059255 | 0.001452 | 0.002622 | 0.001807 |
| has_left_shift_assign_test.test | RUN | 0.228560 | 1.145606 | 1.691838 | 0.001362 | 0.002124 | 0.001079 |
| has_greater_test.test | RUN | 0.214231 | 1.428147 | 1.693174 | 0.002651 | 0.003411 | 0.001953 |
| has_greater_equal_test.test | RUN | 0.221401 | 1.422018 | 1.676947 | 0.001784 | 0.002374 | 0.001489 |
| has_equal_to_test.test | RUN | 0.219588 | 1.420864 | 1.617935 | 0.001794 | 0.003489 | 0.001706 |
| has_divides_test.test | RUN | 0.219047 | 1.157634 | 1.638981 | 0.001282 | 0.002002 | 0.002062 |
| has_divides_assign_test.test | RUN | 0.230825 | 1.110626 | 1.621675 | 0.002260 | 0.002724 | 0.001744 |
| has_dereference_test.test | RUN | 0.232935 | 1.109153 | 1.514089 | 0.001734 | 0.003163 | 0.001644 |
| has_complement_test.test | RUN | 0.232842 | 1.423211 | 1.605714 | 0.001669 | 0.002269 | 0.001865 |
| has_bit_xor_test.test | RUN | 0.234437 | 1.101219 | 1.656968 | 0.001442 | 0.002981 | 0.002044 |
| has_bit_xor_assign_test.test | RUN | 0.218615 | 1.135583 | 1.673930 | 0.002136 | 0.002112 | 0.001625 |
| has_bit_or_test.test | RUN | 0.221739 | 1.050927 | 1.661421 | 0.004768 | 0.002588 | 0.002100 |
| has_bit_or_assign_test.test | RUN | 0.221584 | 1.041734 | 1.663535 | 0.005098 | 0.001882 | 0.002104 |
| has_bit_and_test.test | RUN | 0.218702 | 1.063377 | 1.703524 | 0.004917 | 0.002318 | 0.001502 |
| has_bit_and_assign_test.test | RUN | 0.760951 | 1.052509 | 1.737317 | 0.001784 | 0.003558 | 0.001970 |
| has_binary_classes9_test.test | RUN | 0.720227 | 1.297311 | 1.926320 | 0.001310 | 0.002696 | 0.001908 |
| has_binary_classes8_test.test | RUN | 0.708516 | 1.279147 | 1.872452 | 0.001740 | 0.001762 | 0.001984 |
| has_binary_classes7_test.test | RUN | 0.683507 | 1.254102 | 1.871685 | 0.001234 | 0.001869 | 0.002184 |
| has_binary_classes6_test.test | RUN | 0.241217 | 1.217747 | 1.888701 | 0.001504 | 0.001819 | 0.002548 |
| has_binary_classes5_test.test | RUN | 0.242307 | 1.207643 | 1.830693 | 0.001486 | 0.002618 | 0.003222 |
| has_binary_classes4_test.test | RUN | 0.247211 | 1.223672 | 1.869594 | 0.001053 | 0.002265 | 0.001431 |
| has_binary_classes3_test.test | RUN | 0.247239 | 1.356289 | 1.912354 | 0.001329 | 0.002241 | 0.001910 |
| has_binary_classes2_test.test | RUN | 0.244439 | 1.345840 | 1.919770 | 0.001166 | 0.002721 | 0.001385 |
| has_binary_classes1_test.test | RUN | 0.239729 | 1.268882 | 1.821956 | 0.001996 | 0.002348 | 0.003019 |
| has_binary_classes0_test.test | RUN | 0.245655 | 1.277501 | 1.809957 | 0.001474 | 0.002414 | 0.001660 |
| function_traits_test.test | RUN | 0.110541 | 0.321496 | 0.369699 | 0.001613 | 0.002338 | 0.002136 |
| floating_point_promotion_test.test | RUN | 0.111028 | 0.301621 | 0.337175 | 0.001791 | 0.002586 | 0.001996 |
| extent_test.test | RUN | 0.101931 | 0.300576 | 0.389629 | 0.001326 | 0.001750 | 0.002138 |
| enable_if_test.test | RUN | 0.095746 | 0.278945 | 0.305917 | 0.001547 | 0.002326 | 0.002216 |
| disjunction_test.test | RUN | 0.104214 | 0.268864 | 0.345450 | 0.001200 | 0.002476 | 0.001740 |
| detected_test.test | RUN | 0.096288 | 0.252988 | 0.313015 | 0.001532 | 0.002326 | 0.002156 |
| detected_or_test.test | RUN | 0.102498 | 0.282123 | 0.349094 | 0.001719 | 0.001564 | 0.002360 |
| decay_test.test | RUN | 0.245418 | 1.046469 | 1.766794 | 0.001707 | 0.001742 | 0.001904 |
| cxx14_aliases_test.test | RUN | 0.149797 | 0.401785 | 0.495640 | 0.001339 | 0.002224 | 0.001312 |
| copy_reference_test.test | RUN | 0.101387 | 0.260184 | 0.309360 | 0.001440 | 0.002649 | 0.001270 |
| copy_cv_test.test | RUN | 0.103820 | 0.275410 | 0.320173 | 0.001802 | 0.001779 | 0.001748 |
| copy_cv_ref_test.test | RUN | 0.140025 | 0.484728 | 0.748179 | 0.001615 | 0.001962 | 0.001736 |
| conjunction_test.test | RUN | 0.101409 | 0.282785 | 0.300232 | 0.001820 | 0.001990 | 0.002461 |
| conditional_test.test | RUN | 0.107258 | 0.286269 | 0.292159 | 0.001506 | 0.001687 | 0.002482 |
| common_type_test.test | RUN | 0.136798 | 0.394045 | 0.630913 | 0.001738 | 0.001566 | 0.001453 |
| common_type_sfinae_test.test | RUN | 0.106739 | 0.245061 | 0.312414 | 0.002002 | 0.001929 | 0.002331 |
| common_type_sfinae2_test.test | RUN | 0.114928 | 0.251242 | 0.352312 | 0.001874 | 0.002056 | 0.001618 |
| common_type_6_test.test | RUN | 0.125148 | 0.279111 | 0.348146 | 0.001577 | 0.002383 | 0.001592 |
| common_type_5_test.test | RUN | 0.116028 | 0.279196 | 0.346496 | 0.001736 | 0.002901 | 0.001305 |
| common_type_4_test.test | RUN | 0.122301 | 0.304630 | 0.387798 | 0.001633 | 0.002118 | 0.001445 |
| common_type_3_test.test | RUN | 0.111621 | 0.257387 | 0.293160 | 0.001769 | 0.002136 | 0.001450 |
| common_type_2_test.test | RUN | 0.145109 | 0.415581 | 0.582145 | 0.001834 | 0.002658 | 0.001374 |
| alignment_of_test.test | RUN | 0.118071 | 0.336933 | 0.388413 | 0.001895 | 0.001361 | 0.001282 |
| alignment_of_a2_test.test | RUN | 0.122216 | 0.316405 | 0.371673 | 0.001804 | 0.001588 | 0.001521 |
| aligned_storage_test.test | RUN | 0.127066 | 0.312278 | 0.357130 | 0.001634 | 0.001784 | 0.002196 |
| aligned_storage_empy_test.test | RUN | 0.134386 | 0.376607 | 0.475785 | 0.001431 | 0.002010 | 0.002174 |
| aligned_storage_a2_test.test | RUN | 0.122220 | 0.326865 | 0.378295 | 0.001922 | 0.002680 | 0.001406 |
| add_volatile_test.test | RUN | 0.233013 | 0.923690 | 2.146393 | 0.001830 | 0.002457 | 0.001671 |
| add_rvalue_reference_test.test | RUN | 0.261303 | 1.054713 | 2.343821 | 0.001770 | 0.002097 | 0.001444 |
| add_reference_test.test | RUN | 0.264335 | 1.047908 | 2.354666 | 0.001506 | 0.002896 | 0.001394 |
| add_pointer_test.test | RUN | 0.172959 | 0.583503 | 1.471186 | 0.001357 | 0.002695 | 0.001379 |
| add_lvalue_reference_test.test | RUN | 0.251187 | 1.025413 | 1.780707 | 0.002376 | 0.003087 | 0.002116 |
| add_cv_test.test | RUN | 0.233989 | 0.975113 | 1.633770 | 0.001655 | 0.001866 | 0.001745 |
| add_const_test.test | RUN | 0.241612 | 1.011917 | 1.653276 | 0.001346 | 0.002216 | 0.001676 |
| is_virtual_base_of_fail.test | COMPILE_FAIL | 0.095361 | 0.256803 | 0.270432 | — | — | — |
| is_stateless_fail.test | COMPILE_FAIL | 0.102425 | 0.263188 | 0.287184 | — | — | — |
| is_polymorphic_fail.test | COMPILE_FAIL | 0.094650 | 0.258593 | 0.270067 | — | — | — |
| is_nothrow_move_constructible_fail.test | COMPILE_FAIL | 0.092783 | 0.250449 | 0.306388 | — | — | — |
| is_nothrow_move_assignable_fail.test | COMPILE_FAIL | 0.091840 | 0.248269 | 0.309785 | — | — | — |
| is_list_constructible_fail.test | COMPILE_FAIL | 0.089411 | 0.248650 | 0.308873 | — | — | — |
| is_empty_fail.test | COMPILE_FAIL | 0.091227 | 0.246434 | 0.285156 | — | — | — |
| is_destructible_fail.test | COMPILE_FAIL | 0.091513 | 0.251856 | 0.296819 | — | — | — |
| is_default_constructible_fail.test | COMPILE_FAIL | 0.091042 | 0.246291 | 0.311762 | — | — | — |
| is_copy_constructible_fail.test | COMPILE_FAIL | 0.096810 | 0.251404 | 0.304271 | — | — | — |
| is_copy_assignable_fail.test | COMPILE_FAIL | 0.094873 | 0.244703 | 0.316054 | — | — | — |
| is_convertible_fail.test | COMPILE_FAIL | 0.101404 | 0.255768 | 0.311284 | — | — | — |
| is_convertible2_fail.test | COMPILE_FAIL | 0.100383 | 0.250579 | 0.289241 | — | — | — |
| is_constructible_fail.test | COMPILE_FAIL | 0.104035 | 0.248383 | 0.279448 | — | — | — |
| is_base_of_fail.test | COMPILE_FAIL | 0.100046 | 0.237693 | 0.272133 | — | — | — |
| is_assignable_fail.test | COMPILE_FAIL | 0.102709 | 0.243668 | 0.283464 | — | — | — |
| has_nothrow_destruct_fail.test | COMPILE_FAIL | 0.104060 | 0.236967 | 0.285539 | — | — | — |
| has_nothrow_copy_fail.test | COMPILE_FAIL | 0.094506 | 0.231201 | 0.291276 | — | — | — |
| has_nothrow_cons_fail.test | COMPILE_FAIL | 0.093837 | 0.226174 | 0.285043 | — | — | — |
| has_nothrow_assign_fail.test | COMPILE_FAIL | 0.091444 | 0.228525 | 0.294725 | — | — | — |
| common_type_fail.test | COMPILE_FAIL | 0.092554 | 0.229798 | 0.314669 | — | — | — |
| common_type2_fail.test | COMPILE_FAIL | 0.090083 | 0.233545 | 0.313539 | — | — | — |
| has_nothrow_assign_test_no_intrinsics.test | RUN | 0.140769 | 0.504746 | 0.772836 | 0.001672 | 0.002045 | 0.002490 |
| has_nothrow_constr_test_no_intrinsics.test | RUN | 0.138774 | 0.521446 | 0.787348 | 0.001199 | 0.001916 | 0.001454 |
| has_nothrow_copy_test_no_intrinsics.test | RUN | 0.140463 | 0.555352 | 0.790241 | 0.001296 | 0.002098 | 0.001675 |
| is_nothrow_move_assignable_test_no_intrinsics.test | RUN | 0.146881 | 0.543189 | 0.773590 | 0.001232 | 0.001714 | 0.001590 |
| is_nothrow_move_constructible_test_no_intrinsics.test | RUN | 0.094645 | 0.324849 | 0.474297 | 0.001286 | 0.000975 | 0.000959 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.034×† | 1.027×, 1.042× | 1.111× |
| clang | 0.966×† | 0.904×, 1.029× | 1.021× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| add_const_test.test | 10 | 0.000865s | 0.000920s | 0.000811s | byte equality observed |
| add_cv_test.test | 10 | 0.000826s | 0.000900s | 0.000820s | byte equality observed |
| add_lvalue_reference_test.test | 10 | 0.000813s | 0.000925s | 0.000795s | byte equality observed |
| add_pointer_test.test | 10 | 0.000827s | 0.000886s | 0.000800s | byte equality observed |
| add_reference_test.test | 10 | 0.000840s | 0.000898s | 0.000786s | byte equality observed |
| add_rvalue_reference_test.test | 10 | 0.000857s | 0.000882s | 0.000825s | byte equality observed |
| add_volatile_test.test | 10 | 0.000864s | 0.000910s | 0.000820s | byte equality observed |
| aligned_storage_a2_test.test | 10 | 0.000910s | 0.000987s | 0.000846s | byte equality observed |
| aligned_storage_empy_test.test | 10 | 0.000834s | 0.000903s | 0.000815s | byte equality observed |
| aligned_storage_test.test | 10 | 0.000870s | 0.000963s | 0.000839s | byte equality observed |
| alignment_of_a2_test.test | 10 | 0.000845s | 0.000898s | 0.000783s | byte equality observed |
| alignment_of_test.test | 10 | 0.000859s | 0.000896s | 0.000786s | byte equality observed |
| common_type_2_test.test | 10 | 0.000856s | 0.000890s | 0.000778s | byte equality observed |
| common_type_3_test.test | 10 | 0.000827s | 0.000892s | 0.000776s | byte equality observed |
| common_type_4_test.test | 10 | 0.000836s | 0.000900s | 0.000781s | byte equality observed |
| common_type_5_test.test | 10 | 0.000823s | 0.000936s | 0.000790s | byte equality observed |
| common_type_6_test.test | 10 | 0.000843s | 0.000895s | 0.000791s | byte equality observed |
| common_type_sfinae2_test.test | 10 | 0.000855s | 0.000853s | 0.000780s | byte equality observed |
| common_type_sfinae_test.test | 10 | 0.000865s | 0.000850s | 0.000797s | byte equality observed |
| common_type_test.test | 10 | 0.000828s | 0.000870s | 0.000785s | byte equality observed |
| conditional_test.test | 10 | 0.000823s | 0.000862s | 0.000791s | byte equality observed |
| conjunction_test.test | 10 | 0.000816s | 0.000883s | 0.000781s | byte equality observed |
| copy_cv_ref_test.test | 10 | 0.000814s | 0.000882s | 0.000785s | byte equality observed |
| copy_cv_test.test | 10 | 0.000827s | 0.000918s | 0.000810s | byte equality observed |
| copy_reference_test.test | 10 | 0.000819s | 0.000953s | 0.000783s | byte equality observed |
| cxx14_aliases_test.test | 10 | 0.000826s | 0.000881s | 0.000825s | byte equality observed |
| decay_test.test | 10 | 0.000840s | 0.000891s | 0.000832s | byte equality observed |
| detected_or_test.test | 10 | 0.000843s | 0.000897s | 0.000807s | byte equality observed |
| detected_test.test | 10 | 0.000834s | 0.000876s | 0.000819s | byte equality observed |
| disjunction_test.test | 10 | 0.000808s | 0.000867s | 0.000795s | byte equality observed |
| enable_if_test.test | 10 | 0.000837s | 0.000890s | 0.000817s | byte equality observed |
| extent_test.test | 10 | 0.000828s | 0.000877s | 0.000816s | byte equality observed |
| floating_point_promotion_test.test | 10 | 0.000817s | 0.000892s | 0.000809s | byte equality observed |
| function_traits_test.test | 10 | 0.000809s | 0.000880s | 0.000809s | byte equality observed |
| has_binary_classes0_test.test | 10 | 0.000834s | 0.000897s | 0.000808s | byte equality observed |
| has_binary_classes1_test.test | 10 | 0.000840s | 0.000898s | 0.000785s | byte equality observed |
| has_binary_classes2_test.test | 10 | 0.000856s | 0.000910s | 0.000800s | byte equality observed |
| has_binary_classes3_test.test | 10 | 0.000845s | 0.000875s | 0.000813s | byte equality observed |
| has_binary_classes4_test.test | 10 | 0.000837s | 0.000865s | 0.000834s | byte equality observed |
| has_binary_classes5_test.test | 10 | 0.000817s | 0.000857s | 0.000774s | byte equality observed |
| has_binary_classes6_test.test | 10 | 0.000840s | 0.000865s | 0.000773s | byte equality observed |
| has_binary_classes7_test.test | 10 | 0.000825s | 0.000874s | 0.000789s | byte equality observed |
| has_binary_classes8_test.test | 10 | 0.000822s | 0.000877s | 0.000792s | byte equality observed |
| has_binary_classes9_test.test | 10 | 0.000842s | 0.000869s | 0.000788s | byte equality observed |
| has_bit_and_assign_test.test | 10 | 0.000848s | 0.000872s | 0.000782s | byte equality observed |
| has_bit_and_test.test | 10 | 0.000831s | 0.000868s | 0.000792s | byte equality observed |
| has_bit_or_assign_test.test | 10 | 0.000814s | 0.000906s | 0.000793s | byte equality observed |
| has_bit_or_test.test | 10 | 0.000808s | 0.000890s | 0.000828s | byte equality observed |
| has_bit_xor_assign_test.test | 10 | 0.000816s | 0.000885s | 0.000811s | byte equality observed |
| has_bit_xor_test.test | 10 | 0.000813s | 0.000893s | 0.000810s | byte equality observed |
| has_complement_test.test | 10 | 0.000816s | 0.000877s | 0.000817s | byte equality observed |
| has_dereference_test.test | 10 | 0.000823s | 0.000872s | 0.000832s | byte equality observed |
| has_divides_assign_test.test | 10 | 0.000798s | 0.000881s | 0.000831s | byte equality observed |
| has_divides_test.test | 10 | 0.000821s | 0.000881s | 0.000796s | byte equality observed |
| has_equal_to_test.test | 10 | 0.000834s | 0.000886s | 0.000815s | byte equality observed |
| has_greater_equal_test.test | 10 | 0.000821s | 0.000866s | 0.000778s | byte equality observed |
| has_greater_test.test | 10 | 0.000817s | 0.000873s | 0.000791s | byte equality observed |
| has_left_shift_assign_test.test | 10 | 0.000819s | 0.000846s | 0.000829s | byte equality observed |
| has_left_shift_test.test | 10 | 0.000841s | 0.000876s | 0.000816s | byte equality observed |
| has_less_equal_test.test | 10 | 0.000829s | 0.000879s | 0.000796s | byte equality observed |
| has_less_test.test | 10 | 0.000870s | 0.000895s | 0.000787s | byte equality observed |
| has_logical_and_test.test | 10 | 0.000803s | 0.000862s | 0.000805s | byte equality observed |
| has_logical_not_test.test | 10 | 0.000820s | 0.000862s | 0.000821s | byte equality observed |
| has_logical_or_test.test | 10 | 0.000819s | 0.000873s | 0.000811s | byte equality observed |
| has_minus_assign_test.test | 10 | 0.000812s | 0.000845s | 0.000808s | byte equality observed |
| has_minus_test.test | 10 | 0.000829s | 0.000910s | 0.000791s | byte equality observed |
| has_modulus_assign_test.test | 10 | 0.000818s | 0.000942s | 0.000805s | byte equality observed |
| has_modulus_test.test | 10 | 0.000823s | 0.000882s | 0.000801s | byte equality observed |
| has_multiplies_assign_test.test | 10 | 0.000828s | 0.000896s | 0.000776s | byte equality observed |
| has_multiplies_test.test | 10 | 0.000837s | 0.000865s | 0.000789s | byte equality observed |
| has_negate_test.test | 10 | 0.000830s | 0.000849s | 0.000791s | byte equality observed |
| has_not_equal_to_test.test | 10 | 0.000804s | 0.000880s | 0.000789s | byte equality observed |
| has_nothrow_assign_test.test | 10 | 0.000797s | 0.000869s | 0.000802s | byte equality observed |
| has_nothrow_assign_test_no_intrinsics.test | 10 | 0.000820s | 0.000877s | 0.000794s | byte equality observed |
| has_nothrow_constr_test.test | 10 | 0.000832s | 0.000900s | 0.000809s | byte equality observed |
| has_nothrow_constr_test_no_intrinsics.test | 10 | 0.000834s | 0.000900s | 0.000802s | byte equality observed |
| has_nothrow_copy_test.test | 10 | 0.000845s | 0.000888s | 0.000785s | byte equality observed |
| has_nothrow_copy_test_no_intrinsics.test | 10 | 0.000804s | 0.000871s | 0.000784s | byte equality observed |
| has_nothrow_destructor_test.test | 10 | 0.000834s | 0.000878s | 0.000815s | byte equality observed |
| has_operator_new_test.test | 10 | 0.000810s | 0.000853s | 0.000785s | byte equality observed |
| has_plus_assign_test.test | 10 | 0.000821s | 0.000872s | 0.000817s | byte equality observed |
| has_plus_test.test | 10 | 0.000842s | 0.000899s | 0.000773s | byte equality observed |
| has_post_decrement_test.test | 10 | 0.000841s | 0.000883s | 0.000776s | byte equality observed |
| has_post_increment_test.test | 10 | 0.000851s | 0.000915s | 0.000830s | byte equality observed |
| has_postfix_classes0_test.test | 10 | 0.000841s | 0.000878s | 0.000830s | byte equality observed |
| has_postfix_classes1_test.test | 10 | 0.000818s | 0.000891s | 0.000802s | byte equality observed |
| has_postfix_classes2_test.test | 10 | 0.000857s | 0.000869s | 0.000809s | byte equality observed |
| has_postfix_classes3_test.test | 10 | 0.000819s | 0.000917s | 0.000823s | byte equality observed |
| has_pre_decrement_test.test | 10 | 0.000844s | 0.000922s | 0.000791s | byte equality observed |
| has_pre_increment_test.test | 10 | 0.000834s | 0.000883s | 0.000811s | byte equality observed |
| has_prefix_classes0_test.test | 10 | 0.000838s | 0.000891s | 0.000816s | byte equality observed |
| has_prefix_classes1_test.test | 10 | 0.000811s | 0.000899s | 0.000827s | byte equality observed |
| has_prefix_classes2_test.test | 10 | 0.000826s | 0.000912s | 0.000832s | byte equality observed |
| has_prefix_classes3_test.test | 10 | 0.000832s | 0.000913s | 0.000811s | byte equality observed |
| has_right_shift_assign_test.test | 10 | 0.000836s | 0.000910s | 0.000821s | byte equality observed |
| has_right_shift_test.test | 10 | 0.000840s | 0.000937s | 0.000821s | byte equality observed |
| has_trivial_assign_test.test | 10 | 0.000874s | 0.000961s | 0.000858s | byte equality observed |
| has_trivial_constr_test.test | 10 | 0.000864s | 0.000966s | 0.000862s | native test oracle; output varies |
| has_trivial_copy_test.test | 10 | 0.000851s | 0.000973s | 0.000864s | native test oracle; output varies |
| has_trivial_destructor_test.test | 10 | 0.000839s | 0.000930s | 0.000818s | byte equality observed |
| has_trivial_move_assign_test.test | 10 | 0.000840s | 0.000884s | 0.000789s | byte equality observed |
| has_trivial_move_constructor_test.test | 10 | 0.000835s | 0.000893s | 0.000783s | byte equality observed |
| has_unary_minus_test.test | 10 | 0.000831s | 0.000919s | 0.000788s | byte equality observed |
| has_unary_plus_test.test | 10 | 0.000807s | 0.000904s | 0.000783s | byte equality observed |
| has_virtual_destructor_test.test | 10 | 0.000831s | 0.000907s | 0.000779s | byte equality observed |
| integral_constant_test.test | 10 | 0.000395s | 0.000451s | 0.000774s | byte equality observed |
| is_abstract_test.test | 10 | 0.000832s | 0.000902s | 0.000794s | byte equality observed |
| is_arithmetic_test.test | 10 | 0.000829s | 0.000890s | 0.000810s | byte equality observed |
| is_array_test.test | 10 | 0.000847s | 0.000875s | 0.000811s | byte equality observed |
| is_assignable_test.test | 10 | 0.000843s | 0.000929s | 0.000816s | byte equality observed |
| is_base_and_derived_test.test | 10 | 0.000850s | 0.000923s | 0.000816s | byte equality observed |
| is_base_of_test.test | 10 | 0.000835s | 0.000904s | 0.000788s | byte equality observed |
| is_bounded_array_test.test | 10 | 0.000813s | 0.000903s | 0.000792s | byte equality observed |
| is_class_test.test | 10 | 0.000822s | 0.000910s | 0.000796s | byte equality observed |
| is_complete_test.test | 10 | 0.000829s | 0.000874s | 0.000817s | byte equality observed |
| is_complex_test.test | 10 | 0.000838s | 0.000861s | 0.000798s | byte equality observed |
| is_compound_test.test | 10 | 0.000818s | 0.000874s | 0.000805s | byte equality observed |
| is_const_test.test | 10 | 0.000823s | 0.000873s | 0.000798s | byte equality observed |
| is_constructible_test.test | 10 | 0.000804s | 0.000876s | 0.000800s | byte equality observed |
| is_convertible_test.test | 10 | 0.000837s | 0.000895s | 0.000791s | byte equality observed |
| is_copy_assignable_test.test | 10 | 0.000828s | 0.000861s | 0.000778s | byte equality observed |
| is_copy_constructible_test.test | 10 | 0.000823s | 0.000852s | 0.000794s | byte equality observed |
| is_default_constr_test.test | 10 | 0.000848s | 0.000877s | 0.000787s | byte equality observed |
| is_destructible_test.test | 10 | 0.000832s | 0.000881s | 0.000799s | byte equality observed |
| is_detected_exact_test.test | 10 | 0.000809s | 0.000897s | 0.000779s | byte equality observed |
| is_detected_test.test | 10 | 0.000823s | 0.000927s | 0.000799s | byte equality observed |
| is_empty_test.test | 10 | 0.000824s | 0.000904s | 0.000791s | byte equality observed |
| is_enum_test.test | 10 | 0.000848s | 0.000914s | 0.000786s | byte equality observed |
| is_final_test.test | 10 | 0.000850s | 0.000887s | 0.000798s | byte equality observed |
| is_float_test.test | 10 | 0.000824s | 0.000912s | 0.000814s | byte equality observed |
| is_floating_point_test.test | 10 | 0.000834s | 0.000890s | 0.000822s | byte equality observed |
| is_function_test.test | 10 | 0.000857s | 0.000866s | 0.000809s | byte equality observed |
| is_fundamental_test.test | 10 | 0.000839s | 0.000904s | 0.000811s | byte equality observed |
| is_integral_test.test | 10 | 0.000829s | 0.000893s | 0.000789s | byte equality observed |
| is_list_constructible_test.test | 9 | 0.000845s | 0.000902s | 0.000806s | byte equality observed |
| is_lvalue_reference_test.test | 10 | 0.000830s | 0.000905s | 0.000801s | byte equality observed |
| is_member_func_test.test | 10 | 0.000847s | 0.000923s | 0.000790s | byte equality observed |
| is_member_obj_test.test | 10 | 0.000841s | 0.000927s | 0.000773s | byte equality observed |
| is_member_pointer_test.test | 10 | 0.000823s | 0.000886s | 0.000802s | byte equality observed |
| is_noncopyable_test.test | 10 | 0.000834s | 0.000896s | 0.000812s | byte equality observed |
| is_nothrow_move_assignable_test.test | 10 | 0.000838s | 0.000898s | 0.000824s | byte equality observed |
| is_nothrow_move_assignable_test_no_intrinsics.test | 10 | 0.000817s | 0.000889s | 0.000788s | byte equality observed |
| is_nothrow_move_constructible_test.test | 10 | 0.000816s | 0.000904s | 0.000789s | byte equality observed |
| is_nothrow_move_constructible_test_no_intrinsics.test | 10 | 0.000834s | 0.000875s | 0.000821s | byte equality observed |
| is_nothrow_swappable_test.test | 10 | 0.000856s | 0.000878s | 0.000805s | byte equality observed |
| is_object_test.test | 10 | 0.000807s | 0.000862s | 0.000828s | byte equality observed |
| is_pod_test.test | 10 | 0.000826s | 0.000881s | 0.000832s | byte equality observed |
| is_pointer_test.test | 10 | 0.000825s | 0.000880s | 0.000789s | byte equality observed |
| is_polymorphic_test.test | 10 | 0.000848s | 0.000874s | 0.000795s | byte equality observed |
| is_reference_test.test | 10 | 0.000878s | 0.000864s | 0.000803s | byte equality observed |
| is_rvalue_reference_test.test | 10 | 0.000869s | 0.000859s | 0.000786s | byte equality observed |
| is_same_test.test | 10 | 0.000836s | 0.000879s | 0.000775s | byte equality observed |
| is_scalar_test.test | 10 | 0.000860s | 0.000878s | 0.000782s | byte equality observed |
| is_scoped_enum_test.test | 10 | 0.000828s | 0.000866s | 0.000780s | byte equality observed |
| is_signed_test.test | 10 | 0.000841s | 0.000877s | 0.000776s | byte equality observed |
| is_stateless_test.test | 10 | 0.000849s | 0.000876s | 0.000773s | byte equality observed |
| is_swappable_test.test | 10 | 0.000847s | 0.000894s | 0.000791s | byte equality observed |
| is_trivially_copyable_test.test | 10 | 0.000862s | 0.000930s | 0.000814s | byte equality observed |
| is_unbounded_array_test.test | 10 | 0.000835s | 0.000870s | 0.000833s | byte equality observed |
| is_union_test.test | 10 | 0.000831s | 0.000869s | 0.000815s | byte equality observed |
| is_unscoped_enum_test.test | 10 | 0.000830s | 0.000896s | 0.000819s | byte equality observed |
| is_unsigned_test.test | 10 | 0.000851s | 0.000884s | 0.000805s | byte equality observed |
| is_virtual_base_of_test.test | 10 | 0.000867s | 0.000887s | 0.000794s | byte equality observed |
| is_void_test.test | 10 | 0.000850s | 0.000912s | 0.000796s | byte equality observed |
| is_volatile_test.test | 10 | 0.000847s | 0.000934s | 0.000811s | byte equality observed |
| make_signed_test.test | 10 | 0.000842s | 0.000897s | 0.000796s | byte equality observed |
| make_unsigned_test.test | 10 | 0.000832s | 0.000919s | 0.000791s | byte equality observed |
| make_void_test.test | 10 | 0.000834s | 0.000916s | 0.000824s | byte equality observed |
| mpl_interop_test1.test | 10 | 0.000392s | 0.000433s | 0.000795s | byte equality observed |
| mpl_interop_test2.test | 10 | 0.000398s | 0.000439s | 0.000805s | byte equality observed |
| mpl_interop_test3.test | 10 | 0.000390s | 0.000434s | 0.000807s | byte equality observed |
| negation_test.test | 10 | 0.000813s | 0.000954s | 0.000808s | byte equality observed |
| promote_basic_test.test | 10 | 0.000399s | 0.000437s | 0.000785s | byte equality observed |
| promote_enum_msvc_bug_test.test | 10 | 0.000397s | 0.000442s | 0.000801s | byte equality observed |
| promote_enum_test.test | 10 | 0.000401s | 0.000435s | 0.000790s | byte equality observed |
| promote_mpl_test.test | 10 | 0.000417s | 0.000437s | 0.000783s | byte equality observed |
| rank_test.test | 10 | 0.000868s | 0.000910s | 0.000776s | byte equality observed |
| remove_all_extents_test.test | 10 | 0.000892s | 0.000889s | 0.000800s | byte equality observed |
| remove_bounds_test.test | 10 | 0.000872s | 0.000874s | 0.000814s | byte equality observed |
| remove_const_test.test | 10 | 0.000851s | 0.000890s | 0.000808s | byte equality observed |
| remove_cv_ref_test.test | 10 | 0.000834s | 0.000915s | 0.000805s | byte equality observed |
| remove_cv_test.test | 10 | 0.000859s | 0.000911s | 0.000805s | byte equality observed |
| remove_extent_test.test | 10 | 0.000837s | 0.000901s | 0.000812s | byte equality observed |
| remove_pointer_test.test | 10 | 0.000842s | 0.000868s | 0.000806s | byte equality observed |
| remove_reference_test.test | 10 | 0.000844s | 0.000912s | 0.000784s | byte equality observed |
| remove_volatile_test.test | 10 | 0.000837s | 0.000922s | 0.000805s | byte equality observed |
| tricky_abstract_type_test.test | 10 | 0.000814s | 0.000913s | 0.000808s | byte equality observed |
| tricky_add_pointer_test.test | 10 | 0.000848s | 0.000888s | 0.000820s | byte equality observed |
| tricky_function_type_test.test | 10 | 0.000832s | 0.000904s | 0.000836s | byte equality observed |
| tricky_incomplete_type_test.test | 10 | 0.000827s | 0.000904s | 0.000832s | byte equality observed |
| tricky_is_enum_test.test | 10 | 0.000808s | 0.000878s | 0.000826s | byte equality observed |
| tricky_partial_spec_test.test | 10 | 0.000820s | 0.000886s | 0.000812s | byte equality observed |
| tricky_rvalue_test.test | 10 | 0.000824s | 0.000891s | 0.000822s | byte equality observed |
| type_identity_test.test | 10 | 0.000827s | 0.000862s | 0.000820s | byte equality observed |
| type_traits_test.test | 10 | 0.000404s | 0.000424s | 0.000816s | byte equality observed |
| type_with_alignment_test.test | 10 | 0.000902s | 0.000987s | 0.000872s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
