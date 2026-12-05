# libs/type_traits/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| type_with_alignment_test.test | RUN | 0.092102 | 0.272841 | 0.377179 | 0.001148 | 0.001302 | 0.001135 |
| type_traits_test.test | RUN | 0.127028 | 0.273581 | 0.353206 | 0.000435 | 0.000441 | 0.001030 |
| type_identity_test.test | RUN | 0.244807 | 0.912138 | 1.946825 | 0.001118 | 0.001153 | 0.001053 |
| tricky_rvalue_test.test | RUN | 0.083370 | 0.213726 | 0.284423 | 0.001200 | 0.001226 | 0.001019 |
| tricky_partial_spec_test.test | RUN | 0.103961 | 0.300593 | 0.456970 | 0.001137 | 0.001299 | 0.001043 |
| tricky_is_enum_test.test | RUN | 0.081001 | 0.200650 | 0.271501 | 0.001148 | 0.001165 | 0.001028 |
| tricky_incomplete_type_test.test | RUN | 0.127376 | 0.308763 | 0.425379 | 0.001164 | 0.001211 | 0.001020 |
| tricky_function_type_test.test | RUN | 0.104869 | 0.315549 | 0.492644 | 0.001138 | 0.001214 | 0.000970 |
| tricky_add_pointer_test.test | RUN | 0.158012 | 0.548386 | 1.103485 | 0.001111 | 0.001158 | 0.000986 |
| tricky_abstract_type_test.test | RUN | 0.084815 | 0.205988 | 0.273833 | 0.001094 | 0.001215 | 0.001044 |
| remove_volatile_test.test | RUN | 0.216821 | 0.789055 | 1.708053 | 0.001078 | 0.001214 | 0.001040 |
| remove_reference_test.test | RUN | 0.225167 | 0.830070 | 1.783156 | 0.001182 | 0.001340 | 0.001018 |
| remove_pointer_test.test | RUN | 0.237601 | 0.883571 | 1.888584 | 0.001150 | 0.001152 | 0.001082 |
| remove_extent_test.test | RUN | 0.223246 | 0.835743 | 1.810306 | 0.001254 | 0.001195 | 0.001014 |
| remove_cv_test.test | RUN | 0.221680 | 0.836526 | 1.867229 | 0.001114 | 0.001224 | 0.001089 |
| remove_cv_ref_test.test | RUN | 0.472396 | 2.069991 | 4.478863 | 0.001087 | 0.001074 | 0.001017 |
| remove_const_test.test | RUN | 0.208675 | 0.790366 | 1.773814 | 0.001107 | 0.001282 | 0.001062 |
| remove_bounds_test.test | RUN | 0.224915 | 0.852608 | 1.901279 | 0.001219 | 0.001296 | 0.001010 |
| remove_all_extents_test.test | RUN | 0.227009 | 0.836650 | 1.816823 | 0.001096 | 0.001232 | 0.001067 |
| rank_test.test | RUN | 0.086392 | 0.213704 | 0.274187 | 0.001070 | 0.001127 | 0.001008 |
| promote_mpl_test.test | RUN | 0.073458 | 0.192489 | 0.200739 | 0.000443 | 0.000521 | 0.000952 |
| promote_enum_test.test | RUN | 0.015453 | 0.044203 | 0.045554 | 0.000479 | 0.000404 | 0.001009 |
| promote_enum_msvc_bug_test.test | RUN | 0.014604 | 0.038811 | 0.036796 | 0.000465 | 0.000486 | 0.001006 |
| promote_basic_test.test | RUN | 0.017696 | 0.048862 | 0.045705 | 0.000485 | 0.000499 | 0.000930 |
| negation_test.test | RUN | 0.080535 | 0.189898 | 0.243378 | 0.001045 | 0.001356 | 0.001004 |
| mpl_interop_test3.test | RUN | 0.070578 | 0.181989 | 0.187455 | 0.000483 | 0.000427 | 0.001037 |
| mpl_interop_test2.test | RUN | 0.025350 | 0.051949 | 0.049035 | 0.000520 | 0.000445 | 0.001002 |
| mpl_interop_test1.test | RUN | 0.011212 | 0.034077 | 0.033719 | 0.000411 | 0.000490 | 0.001031 |
| make_void_test.test | RUN | 0.084591 | 0.205794 | 0.288102 | 0.001088 | 0.001214 | 0.001009 |
| make_unsigned_test.test | RUN | 0.099481 | 0.273068 | 0.386622 | 0.001176 | 0.001236 | 0.001058 |
| make_signed_test.test | RUN | 0.096354 | 0.279531 | 0.400901 | 0.001237 | 0.001059 | 0.001033 |
| is_volatile_test.test | RUN | 0.086975 | 0.233477 | 0.322740 | 0.001017 | 0.001066 | 0.001040 |
| is_void_test.test | RUN | 0.082329 | 0.216861 | 0.303918 | 0.000907 | 0.001098 | 0.001044 |
| is_virtual_base_of_test.test | RUN | 0.095206 | 0.280929 | 0.413584 | 0.000974 | 0.001099 | 0.000992 |
| is_unsigned_test.test | RUN | 0.085549 | 0.223854 | 0.310551 | 0.001099 | 0.001105 | 0.000981 |
| is_unscoped_enum_test.test | RUN | 0.085630 | 0.208085 | 0.264436 | 0.001050 | 0.001028 | 0.001031 |
| is_union_test.test | RUN | 0.091294 | 0.249777 | 0.374542 | 0.001277 | 0.001180 | 0.001014 |
| is_unbounded_array_test.test | RUN | 0.082593 | 0.219672 | 0.294200 | 0.001263 | 0.001116 | 0.001034 |
| is_trivially_copyable_test.test | RUN | 0.137580 | 0.455555 | 0.754113 | 0.001062 | 0.001191 | 0.000948 |
| is_swappable_test.test | RUN | 0.114344 | 0.350852 | 0.558103 | 0.001080 | 0.001236 | 0.001116 |
| is_stateless_test.test | RUN | 0.121358 | 0.393873 | 0.638813 | 0.001124 | 0.001108 | 0.001046 |
| is_signed_test.test | RUN | 0.087792 | 0.221433 | 0.318582 | 0.001043 | 0.001231 | 0.000991 |
| is_scoped_enum_test.test | RUN | 0.082201 | 0.207237 | 0.264488 | 0.001155 | 0.001195 | 0.000972 |
| is_scalar_test.test | RUN | 0.111041 | 0.361102 | 0.558315 | 0.001056 | 0.001152 | 0.001023 |
| is_same_test.test | RUN | 0.081970 | 0.210186 | 0.296210 | 0.001092 | 0.001193 | 0.000967 |
| is_rvalue_reference_test.test | RUN | 0.087899 | 0.242056 | 0.347927 | 0.001096 | 0.001067 | 0.000961 |
| is_reference_test.test | RUN | 0.086965 | 0.243609 | 0.341809 | 0.001135 | 0.001064 | 0.001013 |
| is_polymorphic_test.test | RUN | 0.091543 | 0.250574 | 0.360012 | 0.001026 | 0.001106 | 0.001019 |
| is_pointer_test.test | RUN | 0.087586 | 0.244856 | 0.352166 | 0.001113 | 0.001166 | 0.001077 |
| is_pod_test.test | RUN | 0.115124 | 0.401310 | 0.646629 | 0.001187 | 0.001030 | 0.001006 |
| is_object_test.test | RUN | 0.084411 | 0.214138 | 0.282518 | 0.001030 | 0.001093 | 0.001038 |
| is_nothrow_swappable_test.test | RUN | 0.120248 | 0.379310 | 0.612349 | 0.001041 | 0.001230 | 0.001057 |
| is_nothrow_move_constructible_test.test | RUN | 0.113199 | 0.386287 | 0.652814 | 0.001049 | 0.001106 | 0.001038 |
| is_nothrow_move_assignable_test.test | RUN | 0.116000 | 0.392307 | 0.627191 | 0.001136 | 0.001103 | 0.001044 |
| is_noncopyable_test.test | RUN | 0.085959 | 0.215337 | 0.280126 | 0.001202 | 0.001028 | 0.000962 |
| is_member_pointer_test.test | RUN | 0.085473 | 0.211522 | 0.289122 | 0.001097 | 0.001198 | 0.001011 |
| is_member_obj_test.test | RUN | 0.085235 | 0.218610 | 0.293662 | 0.001250 | 0.001287 | 0.001022 |
| is_member_func_test.test | RUN | 0.083075 | 0.236830 | 0.325463 | 0.001098 | 0.001072 | 0.001004 |
| is_lvalue_reference_test.test | RUN | 0.087880 | 0.241948 | 0.348159 | 0.001162 | 0.001107 | 0.001205 |
| is_list_constructible_test.test | RUN | 0.101335 | 0.283799 | 0.377654 | 0.001025 | 0.001276 | 0.001015 |
| is_integral_test.test | RUN | 0.106296 | 0.338686 | 0.547436 | 0.001286 | 0.001211 | 0.000970 |
| is_fundamental_test.test | RUN | 0.108313 | 0.354072 | 0.556848 | 0.000998 | 0.001172 | 0.001005 |
| is_function_test.test | RUN | 0.087250 | 0.227337 | 0.306532 | 0.000972 | 0.001011 | 0.001034 |
| is_floating_point_test.test | RUN | 0.090463 | 0.251489 | 0.344520 | 0.001043 | 0.001217 | 0.001016 |
| is_float_test.test | RUN | 0.090141 | 0.248364 | 0.353427 | 0.001218 | 0.001178 | 0.001122 |
| is_final_test.test | RUN | 0.088870 | 0.249595 | 0.363879 | 0.001044 | 0.001030 | 0.001028 |
| is_enum_test.test | RUN | 0.082203 | 0.211435 | 0.284377 | 0.001133 | 0.001080 | 0.000964 |
| is_empty_test.test | RUN | 0.089547 | 0.232054 | 0.316640 | 0.001129 | 0.001187 | 0.000924 |
| is_detected_test.test | RUN | 0.082785 | 0.197049 | 0.254756 | 0.001267 | 0.001176 | 0.001042 |
| is_detected_exact_test.test | RUN | 0.083801 | 0.198123 | 0.259802 | 0.001088 | 0.001082 | 0.001015 |
| is_destructible_test.test | RUN | 0.113767 | 0.384206 | 0.612219 | 0.001248 | 0.001122 | 0.001078 |
| is_default_constr_test.test | RUN | 0.119845 | 0.393143 | 0.633744 | 0.000988 | 0.001433 | 0.001048 |
| is_copy_constructible_test.test | RUN | 0.120612 | 0.417695 | 0.688080 | 0.001315 | 0.001112 | 0.001043 |
| is_copy_assignable_test.test | RUN | 0.123411 | 0.405825 | 0.662550 | 0.001163 | 0.001251 | 0.000966 |
| is_convertible_test.test | RUN | 0.115401 | 0.370065 | 0.551547 | 0.000912 | 0.001243 | 0.001064 |
| is_constructible_test.test | RUN | 0.096120 | 0.266470 | 0.381440 | 0.001066 | 0.001039 | 0.000971 |
| is_const_test.test | RUN | 0.087158 | 0.232605 | 0.312839 | 0.001142 | 0.001161 | 0.001060 |
| is_compound_test.test | RUN | 0.082021 | 0.203010 | 0.258752 | 0.001159 | 0.001208 | 0.000987 |
| is_complex_test.test | RUN | 0.108826 | 0.265809 | 0.354771 | 0.001091 | 0.001210 | 0.000974 |
| is_complete_test.test | RUN | 0.099259 | 0.277695 | 0.419715 | 0.001065 | 0.001064 | 0.001018 |
| is_class_test.test | RUN | 0.091799 | 0.238224 | 0.343973 | 0.001078 | 0.001112 | 0.001031 |
| is_bounded_array_test.test | RUN | 0.082839 | 0.217843 | 0.300354 | 0.001119 | 0.001184 | 0.000972 |
| is_base_of_test.test | RUN | 0.090314 | 0.236717 | 0.330734 | 0.001098 | 0.001154 | 0.000990 |
| is_base_and_derived_test.test | RUN | 0.090120 | 0.231594 | 0.334983 | 0.001008 | 0.001179 | 0.000971 |
| is_assignable_test.test | RUN | 0.108041 | 0.333818 | 0.513020 | 0.001156 | 0.001065 | 0.001015 |
| is_array_test.test | RUN | 0.083803 | 0.232715 | 0.314899 | 0.001056 | 0.001030 | 0.001026 |
| is_arithmetic_test.test | RUN | 0.107368 | 0.342229 | 0.513155 | 0.001115 | 0.001193 | 0.001021 |
| is_abstract_test.test | RUN | 0.195135 | 0.881127 | 1.972576 | 0.001079 | 0.001198 | 0.001023 |
| integral_constant_test.test | RUN | 0.012661 | 0.037099 | 0.034990 | 0.000459 | 0.000446 | 0.000997 |
| has_virtual_destructor_test.test | RUN | 0.091613 | 0.267484 | 0.406222 | 0.001076 | 0.001189 | 0.001045 |
| has_unary_plus_test.test | RUN | 0.176400 | 0.929301 | 1.428768 | 0.001185 | 0.001148 | 0.001045 |
| has_unary_minus_test.test | RUN | 0.174618 | 0.920976 | 1.411412 | 0.000950 | 0.001154 | 0.000981 |
| has_trivial_move_constructor_test.test | RUN | 0.116714 | 0.397957 | 0.660853 | 0.001063 | 0.001370 | 0.001080 |
| has_trivial_move_assign_test.test | RUN | 0.118013 | 0.398817 | 0.642982 | 0.001074 | 0.001178 | 0.001062 |
| has_trivial_destructor_test.test | RUN | 0.123323 | 0.397120 | 0.659018 | 0.001155 | 0.001180 | 0.001023 |
| has_trivial_copy_test.test | RUN | 0.118987 | 0.418496 | 0.683194 | 0.001177 | 0.001342 | 0.001067 |
| has_trivial_constr_test.test | RUN | 0.123955 | 0.434970 | 0.671392 | 0.001086 | 0.001240 | 0.001035 |
| has_trivial_assign_test.test | RUN | 0.118966 | 0.422594 | 0.692304 | 0.001140 | 0.001255 | 0.001077 |
| has_right_shift_test.test | RUN | 0.179765 | 0.763392 | 1.527329 | 0.001035 | 0.001366 | 0.001049 |
| has_right_shift_assign_test.test | RUN | 0.177748 | 0.738391 | 1.402539 | 0.001170 | 0.001295 | 0.000996 |
| has_prefix_classes3_test.test | RUN | 0.131607 | 0.432216 | 0.717036 | 0.001131 | 0.001067 | 0.001126 |
| has_prefix_classes2_test.test | RUN | 0.130715 | 0.440864 | 0.717086 | 0.001048 | 0.001268 | 0.001008 |
| has_prefix_classes1_test.test | RUN | 0.129385 | 0.429421 | 0.679688 | 0.001144 | 0.001322 | 0.001055 |
| has_prefix_classes0_test.test | RUN | 0.127625 | 0.436705 | 0.687120 | 0.000933 | 0.001121 | 0.001059 |
| has_pre_increment_test.test | RUN | 0.175179 | 0.976878 | 1.452561 | 0.001074 | 0.001248 | 0.001057 |
| has_pre_decrement_test.test | RUN | 0.177106 | 1.000381 | 1.455804 | 0.001046 | 0.001060 | 0.000999 |
| has_postfix_classes3_test.test | RUN | 0.120399 | 0.427636 | 0.693499 | 0.001089 | 0.001403 | 0.001068 |
| has_postfix_classes2_test.test | RUN | 0.127544 | 0.431993 | 0.682571 | 0.001026 | 0.001209 | 0.001062 |
| has_postfix_classes1_test.test | RUN | 0.130822 | 0.431259 | 0.704249 | 0.001243 | 0.001323 | 0.001030 |
| has_postfix_classes0_test.test | RUN | 0.125129 | 0.434871 | 0.693027 | 0.001060 | 0.001180 | 0.001030 |
| has_post_increment_test.test | RUN | 0.177354 | 0.931761 | 1.460655 | 0.001214 | 0.001460 | 0.001112 |
| has_post_decrement_test.test | RUN | 0.172435 | 0.928606 | 1.460548 | 0.001104 | 0.001215 | 0.000990 |
| has_plus_test.test | RUN | 0.180020 | 0.706968 | 1.410260 | 0.001160 | 0.001162 | 0.001012 |
| has_plus_assign_test.test | RUN | 0.184720 | 0.737406 | 1.414673 | 0.001090 | 0.001136 | 0.001035 |
| has_operator_new_test.test | RUN | 0.117180 | 0.383069 | 0.642809 | 0.001065 | 0.001222 | 0.000999 |
| has_nothrow_destructor_test.test | RUN | 0.122629 | 0.424737 | 0.705559 | 0.001018 | 0.001134 | 0.000991 |
| has_nothrow_copy_test.test | RUN | 0.117711 | 0.395977 | 0.644113 | 0.001029 | 0.001258 | 0.001016 |
| has_nothrow_constr_test.test | RUN | 0.117176 | 0.397885 | 0.627142 | 0.001098 | 0.001295 | 0.001027 |
| has_nothrow_assign_test.test | RUN | 0.120620 | 0.389021 | 0.653611 | 0.001047 | 0.001207 | 0.001149 |
| has_not_equal_to_test.test | RUN | 0.179609 | 0.937204 | 1.433921 | 0.001047 | 0.001121 | 0.001137 |
| has_negate_test.test | RUN | 0.174861 | 0.703126 | 1.318960 | 0.001029 | 0.001394 | 0.001025 |
| has_multiplies_test.test | RUN | 0.178117 | 0.728654 | 1.438359 | 0.001060 | 0.001175 | 0.001090 |
| has_multiplies_assign_test.test | RUN | 0.179241 | 0.717753 | 1.404400 | 0.001137 | 0.001288 | 0.001014 |
| has_modulus_test.test | RUN | 0.177790 | 0.728117 | 1.399256 | 0.001048 | 0.001342 | 0.001086 |
| has_modulus_assign_test.test | RUN | 0.178735 | 0.730028 | 1.385418 | 0.001084 | 0.001124 | 0.001016 |
| has_minus_test.test | RUN | 0.180704 | 0.717698 | 1.393911 | 0.001095 | 0.001170 | 0.001023 |
| has_minus_assign_test.test | RUN | 0.184457 | 0.734771 | 1.432394 | 0.001100 | 0.001183 | 0.001027 |
| has_logical_or_test.test | RUN | 0.177577 | 0.738263 | 1.391817 | 0.001042 | 0.001157 | 0.000995 |
| has_logical_not_test.test | RUN | 0.172683 | 0.716629 | 1.377670 | 0.000829 | 0.001114 | 0.001036 |
| has_logical_and_test.test | RUN | 0.176640 | 0.731440 | 1.406728 | 0.001054 | 0.001146 | 0.001020 |
| has_less_test.test | RUN | 0.177510 | 0.920251 | 1.394369 | 0.001082 | 0.001251 | 0.000991 |
| has_less_equal_test.test | RUN | 0.177319 | 0.912605 | 1.392420 | 0.001189 | 0.001229 | 0.001062 |
| has_left_shift_test.test | RUN | 0.193621 | 0.928287 | 1.781534 | 0.001108 | 0.001221 | 0.001093 |
| has_left_shift_assign_test.test | RUN | 0.177964 | 0.703682 | 1.416393 | 0.001096 | 0.001304 | 0.001016 |
| has_greater_test.test | RUN | 0.182288 | 0.900866 | 1.396854 | 0.001086 | 0.001250 | 0.001011 |
| has_greater_equal_test.test | RUN | 0.180820 | 0.954304 | 1.401610 | 0.001041 | 0.001059 | 0.001044 |
| has_equal_to_test.test | RUN | 0.178451 | 0.954000 | 1.454693 | 0.001104 | 0.001166 | 0.001080 |
| has_divides_test.test | RUN | 0.167338 | 0.708371 | 1.444927 | 0.001085 | 0.001196 | 0.001036 |
| has_divides_assign_test.test | RUN | 0.174067 | 0.718552 | 1.375653 | 0.001083 | 0.001232 | 0.000803 |
| has_dereference_test.test | RUN | 0.177242 | 0.703520 | 1.351612 | 0.001084 | 0.001236 | 0.001061 |
| has_complement_test.test | RUN | 0.175199 | 0.947286 | 1.433149 | 0.001176 | 0.001186 | 0.001004 |
| has_bit_xor_test.test | RUN | 0.178812 | 0.730037 | 1.415053 | 0.001010 | 0.001262 | 0.000978 |
| has_bit_xor_assign_test.test | RUN | 0.175840 | 0.717172 | 1.390408 | 0.001066 | 0.001158 | 0.001066 |
| has_bit_or_test.test | RUN | 0.176977 | 0.712541 | 1.376058 | 0.001038 | 0.001188 | 0.001057 |
| has_bit_or_assign_test.test | RUN | 0.175020 | 0.726058 | 1.473950 | 0.001098 | 0.001288 | 0.001137 |
| has_bit_and_test.test | RUN | 0.177448 | 0.731694 | 1.463551 | 0.001082 | 0.001115 | 0.001012 |
| has_bit_and_assign_test.test | RUN | 0.177476 | 0.718959 | 1.374924 | 0.001062 | 0.001369 | 0.001043 |
| has_binary_classes9_test.test | RUN | 0.194638 | 0.861775 | 1.567502 | 0.001039 | 0.001264 | 0.001093 |
| has_binary_classes8_test.test | RUN | 0.195024 | 0.879230 | 1.658087 | 0.001080 | 0.001243 | 0.001119 |
| has_binary_classes7_test.test | RUN | 0.193074 | 0.861819 | 1.652936 | 0.001065 | 0.001094 | 0.000946 |
| has_binary_classes6_test.test | RUN | 0.197089 | 0.824066 | 1.574518 | 0.001172 | 0.001159 | 0.001000 |
| has_binary_classes5_test.test | RUN | 0.189818 | 0.847427 | 1.581841 | 0.001147 | 0.001283 | 0.001084 |
| has_binary_classes4_test.test | RUN | 0.193783 | 0.880736 | 1.668134 | 0.001204 | 0.001319 | 0.001067 |
| has_binary_classes3_test.test | RUN | 0.197860 | 0.867229 | 1.574098 | 0.001114 | 0.001214 | 0.001049 |
| has_binary_classes2_test.test | RUN | 0.198404 | 0.877167 | 1.653016 | 0.001073 | 0.001254 | 0.000967 |
| has_binary_classes1_test.test | RUN | 0.194164 | 0.862321 | 1.590787 | 0.001130 | 0.001299 | 0.001021 |
| has_binary_classes0_test.test | RUN | 0.193259 | 0.892256 | 1.571469 | 0.001030 | 0.001127 | 0.001009 |
| function_traits_test.test | RUN | 0.087450 | 0.232066 | 0.328800 | 0.001038 | 0.001275 | 0.001010 |
| floating_point_promotion_test.test | RUN | 0.083359 | 0.226914 | 0.310093 | 0.001103 | 0.001245 | 0.000953 |
| extent_test.test | RUN | 0.085784 | 0.225442 | 0.324439 | 0.001164 | 0.001080 | 0.001035 |
| enable_if_test.test | RUN | 0.079285 | 0.199318 | 0.254940 | 0.001006 | 0.001281 | 0.001058 |
| disjunction_test.test | RUN | 0.078234 | 0.202159 | 0.272792 | 0.001053 | 0.001084 | 0.000996 |
| detected_test.test | RUN | 0.083712 | 0.195214 | 0.254347 | 0.001004 | 0.001047 | 0.001082 |
| detected_or_test.test | RUN | 0.080878 | 0.202804 | 0.276976 | 0.001014 | 0.001189 | 0.001015 |
| decay_test.test | RUN | 0.215832 | 0.781547 | 1.526057 | 0.001120 | 0.000948 | 0.001031 |
| cxx14_aliases_test.test | RUN | 0.133453 | 0.289749 | 0.411824 | 0.001275 | 0.001225 | 0.001034 |
| copy_reference_test.test | RUN | 0.082645 | 0.202499 | 0.267526 | 0.001075 | 0.001271 | 0.001027 |
| copy_cv_test.test | RUN | 0.084870 | 0.208023 | 0.296994 | 0.001008 | 0.001265 | 0.001005 |
| copy_cv_ref_test.test | RUN | 0.119459 | 0.349789 | 0.618085 | 0.000995 | 0.001159 | 0.001012 |
| conjunction_test.test | RUN | 0.082389 | 0.201986 | 0.276452 | 0.001175 | 0.001169 | 0.001018 |
| conditional_test.test | RUN | 0.083166 | 0.198771 | 0.261119 | 0.001083 | 0.001146 | 0.001005 |
| common_type_test.test | RUN | 0.113447 | 0.306665 | 0.505134 | 0.001032 | 0.001184 | 0.001044 |
| common_type_sfinae_test.test | RUN | 0.082257 | 0.193990 | 0.247305 | 0.001183 | 0.001258 | 0.001084 |
| common_type_sfinae2_test.test | RUN | 0.086766 | 0.207036 | 0.267232 | 0.001095 | 0.001168 | 0.001019 |
| common_type_6_test.test | RUN | 0.085095 | 0.205430 | 0.280647 | 0.001185 | 0.001056 | 0.001047 |
| common_type_5_test.test | RUN | 0.089001 | 0.200311 | 0.277694 | 0.001131 | 0.001002 | 0.001018 |
| common_type_4_test.test | RUN | 0.094652 | 0.227787 | 0.324641 | 0.001211 | 0.001111 | 0.001027 |
| common_type_3_test.test | RUN | 0.079004 | 0.185575 | 0.241551 | 0.001649 | 0.001091 | 0.000963 |
| common_type_2_test.test | RUN | 0.108869 | 0.309859 | 0.505406 | 0.001013 | 0.001125 | 0.000990 |
| alignment_of_test.test | RUN | 0.088494 | 0.243339 | 0.331663 | 0.001093 | 0.001159 | 0.001055 |
| alignment_of_a2_test.test | RUN | 0.087848 | 0.243574 | 0.335625 | 0.001130 | 0.001025 | 0.000998 |
| aligned_storage_test.test | RUN | 0.091322 | 0.243269 | 0.306906 | 0.001175 | 0.001190 | 0.001080 |
| aligned_storage_empy_test.test | RUN | 0.102353 | 0.267616 | 0.411026 | 0.001018 | 0.001199 | 0.001057 |
| aligned_storage_a2_test.test | RUN | 0.094723 | 0.232344 | 0.308040 | 0.001156 | 0.001225 | 0.001127 |
| add_volatile_test.test | RUN | 0.194607 | 0.687329 | 1.421616 | 0.001404 | 0.001214 | 0.000990 |
| add_rvalue_reference_test.test | RUN | 0.219107 | 0.772124 | 1.649234 | 0.001228 | 0.001120 | 0.001039 |
| add_reference_test.test | RUN | 0.207431 | 0.767711 | 1.623423 | 0.001221 | 0.001190 | 0.001026 |
| add_pointer_test.test | RUN | 0.134552 | 0.436478 | 0.853661 | 0.001018 | 0.001222 | 0.001147 |
| add_lvalue_reference_test.test | RUN | 0.212722 | 0.756892 | 1.643761 | 0.001226 | 0.001218 | 0.001033 |
| add_cv_test.test | RUN | 0.202011 | 0.711181 | 1.549129 | 0.001031 | 0.001119 | 0.000969 |
| add_const_test.test | RUN | 0.199318 | 0.725895 | 1.464625 | 0.001017 | 0.001175 | 0.001008 |
| is_virtual_base_of_fail.test | COMPILE_FAIL | 0.075717 | 0.190139 | 0.241557 | — | — | — |
| is_stateless_fail.test | COMPILE_FAIL | 0.080397 | 0.193287 | 0.249932 | — | — | — |
| is_polymorphic_fail.test | COMPILE_FAIL | 0.076756 | 0.183204 | 0.240477 | — | — | — |
| is_nothrow_move_constructible_fail.test | COMPILE_FAIL | 0.077484 | 0.181640 | 0.235356 | — | — | — |
| is_nothrow_move_assignable_fail.test | COMPILE_FAIL | 0.077412 | 0.187119 | 0.239302 | — | — | — |
| is_list_constructible_fail.test | COMPILE_FAIL | 0.078689 | 0.181691 | 0.229801 | — | — | — |
| is_empty_fail.test | COMPILE_FAIL | 0.078529 | 0.186265 | 0.236889 | — | — | — |
| is_destructible_fail.test | COMPILE_FAIL | 0.076249 | 0.176810 | 0.232124 | — | — | — |
| is_default_constructible_fail.test | COMPILE_FAIL | 0.076248 | 0.181079 | 0.235909 | — | — | — |
| is_copy_constructible_fail.test | COMPILE_FAIL | 0.076688 | 0.184947 | 0.240381 | — | — | — |
| is_copy_assignable_fail.test | COMPILE_FAIL | 0.074349 | 0.182154 | 0.231258 | — | — | — |
| is_convertible_fail.test | COMPILE_FAIL | 0.074510 | 0.181570 | 0.236394 | — | — | — |
| is_convertible2_fail.test | COMPILE_FAIL | 0.077312 | 0.183580 | 0.234254 | — | — | — |
| is_constructible_fail.test | COMPILE_FAIL | 0.073957 | 0.184628 | 0.238544 | — | — | — |
| is_base_of_fail.test | COMPILE_FAIL | 0.074515 | 0.179927 | 0.230701 | — | — | — |
| is_assignable_fail.test | COMPILE_FAIL | 0.078181 | 0.180158 | 0.236020 | — | — | — |
| has_nothrow_destruct_fail.test | COMPILE_FAIL | 0.075936 | 0.181713 | 0.239042 | — | — | — |
| has_nothrow_copy_fail.test | COMPILE_FAIL | 0.076802 | 0.183469 | 0.237861 | — | — | — |
| has_nothrow_cons_fail.test | COMPILE_FAIL | 0.075020 | 0.184138 | 0.236101 | — | — | — |
| has_nothrow_assign_fail.test | COMPILE_FAIL | 0.077377 | 0.183566 | 0.233183 | — | — | — |
| common_type_fail.test | COMPILE_FAIL | 0.076909 | 0.184502 | 0.238226 | — | — | — |
| common_type2_fail.test | COMPILE_FAIL | 0.077984 | 0.186664 | 0.236088 | — | — | — |
| has_nothrow_assign_test_no_intrinsics.test | RUN | 0.119108 | 0.394562 | 0.662558 | 0.001110 | 0.001351 | 0.001041 |
| has_nothrow_constr_test_no_intrinsics.test | RUN | 0.116203 | 0.399799 | 0.648139 | 0.001255 | 0.001239 | 0.001074 |
| has_nothrow_copy_test_no_intrinsics.test | RUN | 0.119232 | 0.398318 | 0.639909 | 0.001089 | 0.000926 | 0.000737 |
| is_nothrow_move_assignable_test_no_intrinsics.test | RUN | 0.119971 | 0.407012 | 0.637905 | 0.000760 | 0.000819 | 0.000773 |
| is_nothrow_move_constructible_test_no_intrinsics.test | RUN | 0.077456 | 0.286062 | 0.391995 | 0.000842 | 0.000801 | 0.000748 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.998× | 0.998×, 0.998× | 1.001× |
| clang | 1.026× | 1.025×, 1.027× | 1.001× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1363 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| add_const_test.test | 10 | 0.000802s | 0.000774s | 0.000788s | byte equality observed |
| add_cv_test.test | 10 | 0.000816s | 0.000766s | 0.000778s | byte equality observed |
| add_lvalue_reference_test.test | 10 | 0.000812s | 0.000759s | 0.000797s | byte equality observed |
| add_pointer_test.test | 10 | 0.000778s | 0.000782s | 0.000808s | byte equality observed |
| add_reference_test.test | 10 | 0.000791s | 0.000783s | 0.000784s | byte equality observed |
| add_rvalue_reference_test.test | 10 | 0.000798s | 0.000814s | 0.000791s | byte equality observed |
| add_volatile_test.test | 10 | 0.000825s | 0.000814s | 0.000819s | byte equality observed |
| aligned_storage_a2_test.test | 10 | 0.000827s | 0.000837s | 0.000855s | byte equality observed |
| aligned_storage_empy_test.test | 10 | 0.000815s | 0.000795s | 0.000791s | byte equality observed |
| aligned_storage_test.test | 10 | 0.000836s | 0.000823s | 0.000839s | byte equality observed |
| alignment_of_a2_test.test | 10 | 0.000807s | 0.000791s | 0.000792s | byte equality observed |
| alignment_of_test.test | 10 | 0.000800s | 0.000791s | 0.000777s | byte equality observed |
| common_type_2_test.test | 10 | 0.000785s | 0.000771s | 0.000776s | byte equality observed |
| common_type_3_test.test | 10 | 0.000800s | 0.000802s | 0.000771s | byte equality observed |
| common_type_4_test.test | 10 | 0.000803s | 0.000819s | 0.000772s | byte equality observed |
| common_type_5_test.test | 10 | 0.000797s | 0.000827s | 0.000785s | byte equality observed |
| common_type_6_test.test | 10 | 0.000789s | 0.000820s | 0.000790s | byte equality observed |
| common_type_sfinae2_test.test | 10 | 0.000807s | 0.000787s | 0.000769s | byte equality observed |
| common_type_sfinae_test.test | 10 | 0.000799s | 0.000790s | 0.000787s | byte equality observed |
| common_type_test.test | 10 | 0.000798s | 0.000789s | 0.000801s | byte equality observed |
| conditional_test.test | 10 | 0.000801s | 0.000772s | 0.000770s | byte equality observed |
| conjunction_test.test | 10 | 0.000796s | 0.000792s | 0.000795s | byte equality observed |
| copy_cv_ref_test.test | 10 | 0.000790s | 0.000800s | 0.000793s | byte equality observed |
| copy_cv_test.test | 10 | 0.000795s | 0.000774s | 0.000816s | byte equality observed |
| copy_reference_test.test | 10 | 0.000776s | 0.000814s | 0.000830s | byte equality observed |
| cxx14_aliases_test.test | 10 | 0.000813s | 0.000773s | 0.000804s | byte equality observed |
| decay_test.test | 10 | 0.000829s | 0.000786s | 0.000799s | byte equality observed |
| detected_or_test.test | 10 | 0.000804s | 0.000773s | 0.000817s | byte equality observed |
| detected_test.test | 10 | 0.000782s | 0.000792s | 0.000805s | byte equality observed |
| disjunction_test.test | 10 | 0.000785s | 0.000786s | 0.000785s | byte equality observed |
| enable_if_test.test | 10 | 0.000767s | 0.000794s | 0.000782s | byte equality observed |
| extent_test.test | 10 | 0.000782s | 0.000822s | 0.000797s | byte equality observed |
| floating_point_promotion_test.test | 10 | 0.000780s | 0.000799s | 0.000794s | byte equality observed |
| function_traits_test.test | 10 | 0.000804s | 0.000784s | 0.000782s | byte equality observed |
| has_binary_classes0_test.test | 10 | 0.000793s | 0.000805s | 0.000819s | byte equality observed |
| has_binary_classes1_test.test | 10 | 0.000784s | 0.000785s | 0.000783s | byte equality observed |
| has_binary_classes2_test.test | 10 | 0.000807s | 0.000790s | 0.000806s | byte equality observed |
| has_binary_classes3_test.test | 10 | 0.000785s | 0.000789s | 0.000770s | byte equality observed |
| has_binary_classes4_test.test | 10 | 0.000783s | 0.000788s | 0.000797s | byte equality observed |
| has_binary_classes5_test.test | 10 | 0.000775s | 0.000786s | 0.000763s | byte equality observed |
| has_binary_classes6_test.test | 10 | 0.000776s | 0.000790s | 0.000775s | byte equality observed |
| has_binary_classes7_test.test | 10 | 0.000796s | 0.000807s | 0.000766s | byte equality observed |
| has_binary_classes8_test.test | 10 | 0.000807s | 0.000805s | 0.000775s | byte equality observed |
| has_binary_classes9_test.test | 10 | 0.000779s | 0.000795s | 0.000773s | byte equality observed |
| has_bit_and_assign_test.test | 10 | 0.000783s | 0.000795s | 0.000802s | byte equality observed |
| has_bit_and_test.test | 10 | 0.000770s | 0.000802s | 0.000797s | byte equality observed |
| has_bit_or_assign_test.test | 10 | 0.000793s | 0.000778s | 0.000773s | byte equality observed |
| has_bit_or_test.test | 10 | 0.000798s | 0.000768s | 0.000798s | byte equality observed |
| has_bit_xor_assign_test.test | 10 | 0.000793s | 0.000807s | 0.000771s | byte equality observed |
| has_bit_xor_test.test | 10 | 0.000791s | 0.000798s | 0.000796s | byte equality observed |
| has_complement_test.test | 10 | 0.000785s | 0.000815s | 0.000767s | byte equality observed |
| has_dereference_test.test | 10 | 0.000763s | 0.000764s | 0.000812s | byte equality observed |
| has_divides_assign_test.test | 10 | 0.000778s | 0.000785s | 0.000799s | byte equality observed |
| has_divides_test.test | 10 | 0.000785s | 0.000780s | 0.000792s | byte equality observed |
| has_equal_to_test.test | 10 | 0.000799s | 0.000799s | 0.000796s | byte equality observed |
| has_greater_equal_test.test | 10 | 0.000797s | 0.000787s | 0.000757s | byte equality observed |
| has_greater_test.test | 10 | 0.000797s | 0.000800s | 0.000766s | byte equality observed |
| has_left_shift_assign_test.test | 10 | 0.000804s | 0.000766s | 0.000767s | byte equality observed |
| has_left_shift_test.test | 10 | 0.000766s | 0.000768s | 0.000780s | byte equality observed |
| has_less_equal_test.test | 8 | 0.000781s | 0.000778s | 0.000785s | byte equality observed |
| has_less_test.test | 10 | 0.000767s | 0.000778s | 0.000825s | byte equality observed |
| has_logical_and_test.test | 10 | 0.000791s | 0.000781s | 0.000793s | byte equality observed |
| has_logical_not_test.test | 10 | 0.000784s | 0.000781s | 0.000805s | byte equality observed |
| has_logical_or_test.test | 10 | 0.000778s | 0.000797s | 0.000768s | byte equality observed |
| has_minus_assign_test.test | 10 | 0.000797s | 0.000771s | 0.000768s | byte equality observed |
| has_minus_test.test | 10 | 0.000807s | 0.000802s | 0.000795s | byte equality observed |
| has_modulus_assign_test.test | 10 | 0.000803s | 0.000818s | 0.000800s | byte equality observed |
| has_modulus_test.test | 10 | 0.000792s | 0.000805s | 0.000788s | byte equality observed |
| has_multiplies_assign_test.test | 10 | 0.000800s | 0.000803s | 0.000800s | byte equality observed |
| has_multiplies_test.test | 10 | 0.000796s | 0.000797s | 0.000815s | byte equality observed |
| has_negate_test.test | 10 | 0.000793s | 0.000791s | 0.000797s | byte equality observed |
| has_not_equal_to_test.test | 10 | 0.000795s | 0.000779s | 0.000804s | byte equality observed |
| has_nothrow_assign_test.test | 10 | 0.000808s | 0.000769s | 0.000795s | byte equality observed |
| has_nothrow_assign_test_no_intrinsics.test | 10 | 0.000786s | 0.000808s | 0.000813s | byte equality observed |
| has_nothrow_constr_test.test | 10 | 0.000781s | 0.000767s | 0.000782s | byte equality observed |
| has_nothrow_constr_test_no_intrinsics.test | 10 | 0.000790s | 0.000771s | 0.000790s | byte equality observed |
| has_nothrow_copy_test.test | 10 | 0.000784s | 0.000788s | 0.000771s | byte equality observed |
| has_nothrow_copy_test_no_intrinsics.test | 10 | 0.000794s | 0.000791s | 0.000777s | byte equality observed |
| has_nothrow_destructor_test.test | 10 | 0.000786s | 0.000787s | 0.000809s | byte equality observed |
| has_operator_new_test.test | 10 | 0.000786s | 0.000775s | 0.000799s | byte equality observed |
| has_plus_assign_test.test | 10 | 0.000796s | 0.000779s | 0.000833s | byte equality observed |
| has_plus_test.test | 10 | 0.000796s | 0.000807s | 0.000808s | byte equality observed |
| has_post_decrement_test.test | 10 | 0.000785s | 0.000807s | 0.000802s | byte equality observed |
| has_post_increment_test.test | 10 | 0.000798s | 0.000801s | 0.000819s | byte equality observed |
| has_postfix_classes0_test.test | 10 | 0.000790s | 0.000786s | 0.000781s | byte equality observed |
| has_postfix_classes1_test.test | 10 | 0.000785s | 0.000779s | 0.000795s | byte equality observed |
| has_postfix_classes2_test.test | 10 | 0.000782s | 0.000792s | 0.000813s | byte equality observed |
| has_postfix_classes3_test.test | 10 | 0.000793s | 0.000791s | 0.000800s | byte equality observed |
| has_pre_decrement_test.test | 10 | 0.000786s | 0.000771s | 0.000819s | byte equality observed |
| has_pre_increment_test.test | 10 | 0.000803s | 0.000808s | 0.000823s | byte equality observed |
| has_prefix_classes0_test.test | 10 | 0.000784s | 0.000785s | 0.000805s | byte equality observed |
| has_prefix_classes1_test.test | 10 | 0.000778s | 0.000825s | 0.000806s | byte equality observed |
| has_prefix_classes2_test.test | 10 | 0.000794s | 0.000775s | 0.000801s | byte equality observed |
| has_prefix_classes3_test.test | 10 | 0.000795s | 0.000789s | 0.000813s | byte equality observed |
| has_right_shift_assign_test.test | 10 | 0.000786s | 0.000798s | 0.000802s | byte equality observed |
| has_right_shift_test.test | 10 | 0.000807s | 0.000804s | 0.000792s | byte equality observed |
| has_trivial_assign_test.test | 10 | 0.000821s | 0.000814s | 0.000821s | byte equality observed |
| has_trivial_constr_test.test | 10 | 0.000826s | 0.000807s | 0.000856s | native test oracle; output varies |
| has_trivial_copy_test.test | 10 | 0.000818s | 0.000813s | 0.000842s | native test oracle; output varies |
| has_trivial_destructor_test.test | 10 | 0.000806s | 0.000773s | 0.000827s | byte equality observed |
| has_trivial_move_assign_test.test | 10 | 0.000790s | 0.000777s | 0.000781s | byte equality observed |
| has_trivial_move_constructor_test.test | 10 | 0.000783s | 0.000787s | 0.000786s | byte equality observed |
| has_unary_minus_test.test | 10 | 0.000781s | 0.000817s | 0.000796s | byte equality observed |
| has_unary_plus_test.test | 10 | 0.000821s | 0.000809s | 0.000795s | byte equality observed |
| has_virtual_destructor_test.test | 10 | 0.000795s | 0.000782s | 0.000780s | byte equality observed |
| integral_constant_test.test | 10 | 0.000371s | 0.000365s | 0.000776s | byte equality observed |
| is_abstract_test.test | 10 | 0.000818s | 0.000773s | 0.000770s | byte equality observed |
| is_arithmetic_test.test | 10 | 0.000801s | 0.000774s | 0.000771s | byte equality observed |
| is_array_test.test | 10 | 0.000781s | 0.000786s | 0.000819s | byte equality observed |
| is_assignable_test.test | 10 | 0.000778s | 0.000785s | 0.000813s | byte equality observed |
| is_base_and_derived_test.test | 10 | 0.000786s | 0.000801s | 0.000790s | byte equality observed |
| is_base_of_test.test | 10 | 0.000769s | 0.000787s | 0.000769s | byte equality observed |
| is_bounded_array_test.test | 10 | 0.000784s | 0.000798s | 0.000780s | byte equality observed |
| is_class_test.test | 10 | 0.000797s | 0.000796s | 0.000782s | byte equality observed |
| is_complete_test.test | 10 | 0.000787s | 0.000784s | 0.000802s | byte equality observed |
| is_complex_test.test | 10 | 0.000769s | 0.000771s | 0.000758s | byte equality observed |
| is_compound_test.test | 10 | 0.000797s | 0.000788s | 0.000788s | byte equality observed |
| is_const_test.test | 10 | 0.000767s | 0.000797s | 0.000785s | byte equality observed |
| is_constructible_test.test | 10 | 0.000768s | 0.000790s | 0.000801s | byte equality observed |
| is_convertible_test.test | 10 | 0.000794s | 0.000781s | 0.000795s | byte equality observed |
| is_copy_assignable_test.test | 10 | 0.000797s | 0.000776s | 0.000776s | byte equality observed |
| is_copy_constructible_test.test | 10 | 0.000769s | 0.000790s | 0.000779s | byte equality observed |
| is_default_constr_test.test | 10 | 0.000810s | 0.000793s | 0.000775s | byte equality observed |
| is_destructible_test.test | 10 | 0.000796s | 0.000786s | 0.000780s | byte equality observed |
| is_detected_exact_test.test | 10 | 0.000774s | 0.000798s | 0.000781s | byte equality observed |
| is_detected_test.test | 10 | 0.000802s | 0.000802s | 0.000794s | byte equality observed |
| is_empty_test.test | 10 | 0.000780s | 0.000836s | 0.000769s | byte equality observed |
| is_enum_test.test | 10 | 0.000793s | 0.000808s | 0.000776s | byte equality observed |
| is_final_test.test | 10 | 0.000785s | 0.000822s | 0.000803s | byte equality observed |
| is_float_test.test | 10 | 0.000791s | 0.000776s | 0.000799s | byte equality observed |
| is_floating_point_test.test | 10 | 0.000800s | 0.000805s | 0.000788s | byte equality observed |
| is_function_test.test | 10 | 0.000792s | 0.000816s | 0.000808s | byte equality observed |
| is_fundamental_test.test | 10 | 0.000797s | 0.000798s | 0.000806s | byte equality observed |
| is_integral_test.test | 10 | 0.000782s | 0.000803s | 0.000780s | byte equality observed |
| is_list_constructible_test.test | 10 | 0.000801s | 0.000795s | 0.000807s | byte equality observed |
| is_lvalue_reference_test.test | 10 | 0.000805s | 0.000789s | 0.000788s | byte equality observed |
| is_member_func_test.test | 10 | 0.000793s | 0.000780s | 0.000778s | byte equality observed |
| is_member_obj_test.test | 10 | 0.000781s | 0.000812s | 0.000819s | byte equality observed |
| is_member_pointer_test.test | 10 | 0.000794s | 0.000801s | 0.000786s | byte equality observed |
| is_noncopyable_test.test | 10 | 0.000775s | 0.000835s | 0.000789s | byte equality observed |
| is_nothrow_move_assignable_test.test | 10 | 0.000785s | 0.000777s | 0.000782s | byte equality observed |
| is_nothrow_move_assignable_test_no_intrinsics.test | 10 | 0.000784s | 0.000796s | 0.000792s | byte equality observed |
| is_nothrow_move_constructible_test.test | 10 | 0.000782s | 0.000781s | 0.000791s | byte equality observed |
| is_nothrow_move_constructible_test_no_intrinsics.test | 10 | 0.000786s | 0.000789s | 0.000808s | byte equality observed |
| is_nothrow_swappable_test.test | 10 | 0.000785s | 0.000766s | 0.000811s | byte equality observed |
| is_object_test.test | 10 | 0.000776s | 0.000802s | 0.000808s | byte equality observed |
| is_pod_test.test | 10 | 0.000789s | 0.000805s | 0.000793s | byte equality observed |
| is_pointer_test.test | 10 | 0.000795s | 0.000794s | 0.000793s | byte equality observed |
| is_polymorphic_test.test | 10 | 0.000796s | 0.000792s | 0.000797s | byte equality observed |
| is_reference_test.test | 10 | 0.000783s | 0.000756s | 0.000770s | byte equality observed |
| is_rvalue_reference_test.test | 10 | 0.000790s | 0.000772s | 0.000798s | byte equality observed |
| is_same_test.test | 10 | 0.000783s | 0.000788s | 0.000815s | byte equality observed |
| is_scalar_test.test | 10 | 0.000772s | 0.000789s | 0.000804s | byte equality observed |
| is_scoped_enum_test.test | 10 | 0.000787s | 0.000766s | 0.000809s | byte equality observed |
| is_signed_test.test | 10 | 0.000789s | 0.000793s | 0.000803s | byte equality observed |
| is_stateless_test.test | 10 | 0.000805s | 0.000780s | 0.000818s | byte equality observed |
| is_swappable_test.test | 10 | 0.000778s | 0.000785s | 0.000788s | byte equality observed |
| is_trivially_copyable_test.test | 10 | 0.000795s | 0.000814s | 0.000793s | byte equality observed |
| is_unbounded_array_test.test | 10 | 0.000815s | 0.000787s | 0.000796s | byte equality observed |
| is_union_test.test | 10 | 0.000804s | 0.000791s | 0.000774s | byte equality observed |
| is_unscoped_enum_test.test | 10 | 0.000798s | 0.000779s | 0.000785s | byte equality observed |
| is_unsigned_test.test | 10 | 0.000807s | 0.000794s | 0.000789s | byte equality observed |
| is_virtual_base_of_test.test | 10 | 0.000779s | 0.000779s | 0.000786s | byte equality observed |
| is_void_test.test | 10 | 0.000774s | 0.000784s | 0.000799s | byte equality observed |
| is_volatile_test.test | 10 | 0.000790s | 0.000770s | 0.000775s | byte equality observed |
| make_signed_test.test | 10 | 0.000776s | 0.000794s | 0.000776s | byte equality observed |
| make_unsigned_test.test | 10 | 0.000773s | 0.000774s | 0.000795s | byte equality observed |
| make_void_test.test | 10 | 0.000803s | 0.000783s | 0.000804s | byte equality observed |
| mpl_interop_test1.test | 10 | 0.000364s | 0.000377s | 0.000837s | byte equality observed |
| mpl_interop_test2.test | 10 | 0.000369s | 0.000361s | 0.000796s | byte equality observed |
| mpl_interop_test3.test | 10 | 0.000362s | 0.000365s | 0.000781s | byte equality observed |
| negation_test.test | 10 | 0.000780s | 0.000786s | 0.000790s | byte equality observed |
| promote_basic_test.test | 10 | 0.000369s | 0.000367s | 0.000797s | byte equality observed |
| promote_enum_msvc_bug_test.test | 10 | 0.000369s | 0.000357s | 0.000795s | byte equality observed |
| promote_enum_test.test | 10 | 0.000369s | 0.000368s | 0.000780s | byte equality observed |
| promote_mpl_test.test | 10 | 0.000362s | 0.000368s | 0.000765s | byte equality observed |
| rank_test.test | 10 | 0.000788s | 0.000772s | 0.000776s | byte equality observed |
| remove_all_extents_test.test | 10 | 0.000794s | 0.000780s | 0.000784s | byte equality observed |
| remove_bounds_test.test | 10 | 0.000785s | 0.000776s | 0.000800s | byte equality observed |
| remove_const_test.test | 10 | 0.000795s | 0.000794s | 0.000810s | byte equality observed |
| remove_cv_ref_test.test | 10 | 0.000781s | 0.000786s | 0.000799s | byte equality observed |
| remove_cv_test.test | 10 | 0.000800s | 0.000813s | 0.000801s | byte equality observed |
| remove_extent_test.test | 10 | 0.000780s | 0.000783s | 0.000773s | byte equality observed |
| remove_pointer_test.test | 10 | 0.000793s | 0.000777s | 0.000784s | byte equality observed |
| remove_reference_test.test | 10 | 0.000790s | 0.000800s | 0.000788s | byte equality observed |
| remove_volatile_test.test | 10 | 0.000803s | 0.000768s | 0.000761s | byte equality observed |
| tricky_abstract_type_test.test | 10 | 0.000817s | 0.000808s | 0.000792s | byte equality observed |
| tricky_add_pointer_test.test | 10 | 0.000798s | 0.000781s | 0.000786s | byte equality observed |
| tricky_function_type_test.test | 10 | 0.000795s | 0.000787s | 0.000780s | byte equality observed |
| tricky_incomplete_type_test.test | 10 | 0.000790s | 0.000766s | 0.000781s | byte equality observed |
| tricky_is_enum_test.test | 10 | 0.000790s | 0.000803s | 0.000777s | byte equality observed |
| tricky_partial_spec_test.test | 10 | 0.000813s | 0.000786s | 0.000795s | byte equality observed |
| tricky_rvalue_test.test | 10 | 0.000813s | 0.000771s | 0.000750s | byte equality observed |
| type_identity_test.test | 10 | 0.000795s | 0.000788s | 0.000792s | byte equality observed |
| type_traits_test.test | 10 | 0.000361s | 0.000362s | 0.000776s | byte equality observed |
| type_with_alignment_test.test | 10 | 0.000836s | 0.000833s | 0.000825s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
