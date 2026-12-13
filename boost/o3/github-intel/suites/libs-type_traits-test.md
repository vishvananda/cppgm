# libs/type_traits/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| type_with_alignment_test.test | RUN | 0.090256 | 0.265801 | 0.376222 | 0.001062 | 0.001245 | 0.001125 |
| type_traits_test.test | RUN | 0.123792 | 0.274738 | 0.365402 | 0.000511 | 0.000461 | 0.000794 |
| type_identity_test.test | RUN | 0.240792 | 0.918016 | 1.917154 | 0.001021 | 0.001158 | 0.000935 |
| tricky_rvalue_test.test | RUN | 0.083193 | 0.212868 | 0.287120 | 0.001115 | 0.001386 | 0.001077 |
| tricky_partial_spec_test.test | RUN | 0.095601 | 0.300362 | 0.471214 | 0.001000 | 0.001151 | 0.001013 |
| tricky_is_enum_test.test | RUN | 0.077717 | 0.203270 | 0.260462 | 0.000973 | 0.001345 | 0.001001 |
| tricky_incomplete_type_test.test | RUN | 0.124615 | 0.312510 | 0.420751 | 0.000988 | 0.001202 | 0.000966 |
| tricky_function_type_test.test | RUN | 0.098910 | 0.323578 | 0.497638 | 0.001014 | 0.001105 | 0.000939 |
| tricky_add_pointer_test.test | RUN | 0.152971 | 0.541560 | 1.090929 | 0.001015 | 0.001145 | 0.000998 |
| tricky_abstract_type_test.test | RUN | 0.080059 | 0.209847 | 0.269501 | 0.001059 | 0.001137 | 0.000974 |
| remove_volatile_test.test | RUN | 0.202496 | 0.801527 | 1.713033 | 0.000986 | 0.001223 | 0.001122 |
| remove_reference_test.test | RUN | 0.215757 | 0.829254 | 1.799396 | 0.001035 | 0.001161 | 0.000985 |
| remove_pointer_test.test | RUN | 0.224612 | 0.892640 | 1.864753 | 0.001030 | 0.001214 | 0.000986 |
| remove_extent_test.test | RUN | 0.213469 | 0.848893 | 1.786077 | 0.001056 | 0.001306 | 0.000965 |
| remove_cv_test.test | RUN | 0.217631 | 0.847698 | 1.802494 | 0.001048 | 0.001153 | 0.001051 |
| remove_cv_ref_test.test | RUN | 0.451501 | 2.075478 | 4.475331 | 0.000955 | 0.001081 | 0.000999 |
| remove_const_test.test | RUN | 0.197365 | 0.799548 | 1.676885 | 0.001040 | 0.001164 | 0.001022 |
| remove_bounds_test.test | RUN | 0.215718 | 0.846324 | 1.781792 | 0.000962 | 0.001173 | 0.000948 |
| remove_all_extents_test.test | RUN | 0.222694 | 0.840341 | 1.833980 | 0.000974 | 0.001092 | 0.001021 |
| rank_test.test | RUN | 0.077836 | 0.206759 | 0.272631 | 0.000949 | 0.001193 | 0.000899 |
| promote_mpl_test.test | RUN | 0.074819 | 0.194785 | 0.196450 | 0.000493 | 0.000446 | 0.000951 |
| promote_enum_test.test | RUN | 0.015204 | 0.041491 | 0.043340 | 0.000451 | 0.000443 | 0.001090 |
| promote_enum_msvc_bug_test.test | RUN | 0.013858 | 0.039778 | 0.035691 | 0.000417 | 0.000445 | 0.001013 |
| promote_basic_test.test | RUN | 0.016532 | 0.051874 | 0.043142 | 0.000484 | 0.000448 | 0.000965 |
| negation_test.test | RUN | 0.071751 | 0.190020 | 0.237973 | 0.000977 | 0.001200 | 0.000982 |
| mpl_interop_test3.test | RUN | 0.067332 | 0.183426 | 0.189022 | 0.000509 | 0.000458 | 0.000879 |
| mpl_interop_test2.test | RUN | 0.024060 | 0.050961 | 0.046060 | 0.000466 | 0.000419 | 0.000873 |
| mpl_interop_test1.test | RUN | 0.011923 | 0.035052 | 0.032482 | 0.000392 | 0.000448 | 0.000976 |
| make_void_test.test | RUN | 0.079469 | 0.200305 | 0.292165 | 0.001066 | 0.001170 | 0.000993 |
| make_unsigned_test.test | RUN | 0.093402 | 0.279529 | 0.399423 | 0.001141 | 0.001123 | 0.000897 |
| make_signed_test.test | RUN | 0.091928 | 0.271853 | 0.395746 | 0.000929 | 0.001156 | 0.000873 |
| is_volatile_test.test | RUN | 0.083956 | 0.236968 | 0.320493 | 0.000957 | 0.001166 | 0.000986 |
| is_void_test.test | RUN | 0.078969 | 0.218453 | 0.304489 | 0.001244 | 0.001255 | 0.000958 |
| is_virtual_base_of_test.test | RUN | 0.091366 | 0.275177 | 0.415825 | 0.000956 | 0.001272 | 0.001018 |
| is_unsigned_test.test | RUN | 0.080705 | 0.231216 | 0.316432 | 0.001057 | 0.001159 | 0.000986 |
| is_unscoped_enum_test.test | RUN | 0.079184 | 0.209339 | 0.264731 | 0.001018 | 0.001076 | 0.000952 |
| is_union_test.test | RUN | 0.086047 | 0.254128 | 0.378052 | 0.001104 | 0.001225 | 0.000955 |
| is_unbounded_array_test.test | RUN | 0.082318 | 0.219989 | 0.302018 | 0.001058 | 0.001152 | 0.000888 |
| is_trivially_copyable_test.test | RUN | 0.126910 | 0.457136 | 0.774019 | 0.001051 | 0.001165 | 0.000982 |
| is_swappable_test.test | RUN | 0.107157 | 0.339212 | 0.572898 | 0.001022 | 0.001133 | 0.000999 |
| is_stateless_test.test | RUN | 0.122774 | 0.399557 | 0.633292 | 0.001064 | 0.001142 | 0.000961 |
| is_signed_test.test | RUN | 0.082411 | 0.223765 | 0.312873 | 0.001007 | 0.001239 | 0.000989 |
| is_scoped_enum_test.test | RUN | 0.078806 | 0.208390 | 0.271144 | 0.000953 | 0.001145 | 0.000992 |
| is_scalar_test.test | RUN | 0.106911 | 0.364026 | 0.573168 | 0.000979 | 0.001175 | 0.001037 |
| is_same_test.test | RUN | 0.083152 | 0.211702 | 0.292316 | 0.000902 | 0.001130 | 0.000976 |
| is_rvalue_reference_test.test | RUN | 0.083483 | 0.241236 | 0.349749 | 0.001025 | 0.001102 | 0.000921 |
| is_reference_test.test | RUN | 0.084665 | 0.242535 | 0.356258 | 0.000908 | 0.001091 | 0.000978 |
| is_polymorphic_test.test | RUN | 0.086755 | 0.255876 | 0.368950 | 0.000716 | 0.001184 | 0.000975 |
| is_pointer_test.test | RUN | 0.065390 | 0.247416 | 0.365774 | 0.001116 | 0.001039 | 0.000982 |
| is_pod_test.test | RUN | 0.113571 | 0.407808 | 0.643078 | 0.001004 | 0.001163 | 0.001021 |
| is_object_test.test | RUN | 0.079044 | 0.210232 | 0.277251 | 0.001028 | 0.001107 | 0.000890 |
| is_nothrow_swappable_test.test | RUN | 0.112646 | 0.383446 | 0.633389 | 0.000959 | 0.001189 | 0.000967 |
| is_nothrow_move_constructible_test.test | RUN | 0.111855 | 0.392083 | 0.635753 | 0.001020 | 0.001023 | 0.000946 |
| is_nothrow_move_assignable_test.test | RUN | 0.111715 | 0.391003 | 0.630409 | 0.001022 | 0.000985 | 0.000967 |
| is_noncopyable_test.test | RUN | 0.078436 | 0.214520 | 0.292975 | 0.000999 | 0.001088 | 0.000953 |
| is_member_pointer_test.test | RUN | 0.080803 | 0.219304 | 0.294963 | 0.000970 | 0.001119 | 0.001004 |
| is_member_obj_test.test | RUN | 0.080186 | 0.220725 | 0.301984 | 0.001006 | 0.001111 | 0.001045 |
| is_member_func_test.test | RUN | 0.081107 | 0.235059 | 0.323481 | 0.000977 | 0.001063 | 0.000950 |
| is_lvalue_reference_test.test | RUN | 0.086421 | 0.245455 | 0.340486 | 0.000947 | 0.001149 | 0.001025 |
| is_list_constructible_test.test | RUN | 0.097216 | 0.290330 | 0.389738 | 0.000971 | 0.001170 | 0.001004 |
| is_integral_test.test | RUN | 0.098132 | 0.343160 | 0.539164 | 0.001010 | 0.001101 | 0.000974 |
| is_fundamental_test.test | RUN | 0.101200 | 0.353988 | 0.558758 | 0.001026 | 0.001056 | 0.001004 |
| is_function_test.test | RUN | 0.085750 | 0.232058 | 0.321196 | 0.000929 | 0.001126 | 0.001010 |
| is_floating_point_test.test | RUN | 0.084697 | 0.241753 | 0.356351 | 0.000993 | 0.001207 | 0.000949 |
| is_float_test.test | RUN | 0.084825 | 0.246090 | 0.366197 | 0.000976 | 0.001059 | 0.001008 |
| is_final_test.test | RUN | 0.085196 | 0.257781 | 0.355591 | 0.001095 | 0.001005 | 0.000964 |
| is_enum_test.test | RUN | 0.077475 | 0.213627 | 0.282003 | 0.001015 | 0.001026 | 0.000918 |
| is_empty_test.test | RUN | 0.085446 | 0.226400 | 0.315779 | 0.001000 | 0.001289 | 0.000973 |
| is_detected_test.test | RUN | 0.080205 | 0.196063 | 0.260980 | 0.001051 | 0.001060 | 0.000968 |
| is_detected_exact_test.test | RUN | 0.075469 | 0.195799 | 0.253577 | 0.000941 | 0.001029 | 0.001024 |
| is_destructible_test.test | RUN | 0.107318 | 0.393360 | 0.625187 | 0.001020 | 0.001148 | 0.001041 |
| is_default_constr_test.test | RUN | 0.111890 | 0.393684 | 0.644486 | 0.000997 | 0.001120 | 0.000986 |
| is_copy_constructible_test.test | RUN | 0.116775 | 0.414003 | 0.678950 | 0.001175 | 0.001134 | 0.000990 |
| is_copy_assignable_test.test | RUN | 0.116954 | 0.419417 | 0.677162 | 0.000961 | 0.001071 | 0.000998 |
| is_convertible_test.test | RUN | 0.106772 | 0.372056 | 0.554007 | 0.001021 | 0.001155 | 0.001019 |
| is_constructible_test.test | RUN | 0.093082 | 0.268274 | 0.382994 | 0.000881 | 0.001165 | 0.000982 |
| is_const_test.test | RUN | 0.082923 | 0.232988 | 0.321131 | 0.001183 | 0.001086 | 0.000985 |
| is_compound_test.test | RUN | 0.079219 | 0.205548 | 0.260342 | 0.001058 | 0.000939 | 0.000969 |
| is_complex_test.test | RUN | 0.102875 | 0.266628 | 0.369273 | 0.001032 | 0.001227 | 0.001038 |
| is_complete_test.test | RUN | 0.091563 | 0.275046 | 0.417202 | 0.001005 | 0.001117 | 0.000975 |
| is_class_test.test | RUN | 0.088417 | 0.248662 | 0.346321 | 0.001097 | 0.001155 | 0.000910 |
| is_bounded_array_test.test | RUN | 0.080759 | 0.221206 | 0.298017 | 0.001048 | 0.001093 | 0.000927 |
| is_base_of_test.test | RUN | 0.086916 | 0.240382 | 0.347038 | 0.000985 | 0.001144 | 0.000905 |
| is_base_and_derived_test.test | RUN | 0.084734 | 0.237759 | 0.334141 | 0.000954 | 0.000988 | 0.000921 |
| is_assignable_test.test | RUN | 0.103071 | 0.337192 | 0.523241 | 0.001065 | 0.001134 | 0.000959 |
| is_array_test.test | RUN | 0.082270 | 0.233737 | 0.332400 | 0.000989 | 0.001177 | 0.000970 |
| is_arithmetic_test.test | RUN | 0.102485 | 0.341182 | 0.521292 | 0.001053 | 0.001121 | 0.000974 |
| is_abstract_test.test | RUN | 0.187705 | 0.883904 | 1.993573 | 0.001009 | 0.001120 | 0.001062 |
| integral_constant_test.test | RUN | 0.012764 | 0.035483 | 0.038217 | 0.000523 | 0.000476 | 0.000977 |
| has_virtual_destructor_test.test | RUN | 0.088711 | 0.271378 | 0.403452 | 0.000988 | 0.001141 | 0.001000 |
| has_unary_plus_test.test | RUN | 0.172950 | 0.978422 | 1.430203 | 0.001081 | 0.001198 | 0.000994 |
| has_unary_minus_test.test | RUN | 0.167493 | 0.962068 | 1.407999 | 0.000996 | 0.001135 | 0.000992 |
| has_trivial_move_constructor_test.test | RUN | 0.119215 | 0.405966 | 0.656325 | 0.001016 | 0.001041 | 0.001096 |
| has_trivial_move_assign_test.test | RUN | 0.113350 | 0.402119 | 0.632622 | 0.000946 | 0.001120 | 0.000985 |
| has_trivial_destructor_test.test | RUN | 0.112592 | 0.416242 | 0.659803 | 0.001118 | 0.001125 | 0.001056 |
| has_trivial_copy_test.test | RUN | 0.119619 | 0.434042 | 0.689870 | 0.001079 | 0.001273 | 0.001085 |
| has_trivial_constr_test.test | RUN | 0.118805 | 0.431348 | 0.669059 | 0.001022 | 0.001299 | 0.001034 |
| has_trivial_assign_test.test | RUN | 0.118140 | 0.427788 | 0.666628 | 0.001060 | 0.001184 | 0.001065 |
| has_right_shift_test.test | RUN | 0.179128 | 0.763621 | 1.517051 | 0.001038 | 0.001199 | 0.001047 |
| has_right_shift_assign_test.test | RUN | 0.168173 | 0.735955 | 1.422493 | 0.000942 | 0.001198 | 0.001064 |
| has_prefix_classes3_test.test | RUN | 0.125387 | 0.443318 | 0.724594 | 0.001046 | 0.000817 | 0.001087 |
| has_prefix_classes2_test.test | RUN | 0.128260 | 0.429170 | 0.730473 | 0.000978 | 0.001129 | 0.001010 |
| has_prefix_classes1_test.test | RUN | 0.128306 | 0.439713 | 0.703666 | 0.001028 | 0.001191 | 0.000980 |
| has_prefix_classes0_test.test | RUN | 0.124818 | 0.442725 | 0.702341 | 0.000975 | 0.001177 | 0.001035 |
| has_pre_increment_test.test | RUN | 0.171403 | 0.934966 | 1.453322 | 0.001036 | 0.001085 | 0.001056 |
| has_pre_decrement_test.test | RUN | 0.169953 | 0.928820 | 1.437799 | 0.000959 | 0.000988 | 0.001039 |
| has_postfix_classes3_test.test | RUN | 0.124862 | 0.439970 | 0.705493 | 0.001020 | 0.001288 | 0.001059 |
| has_postfix_classes2_test.test | RUN | 0.126127 | 0.436091 | 0.697919 | 0.000942 | 0.001018 | 0.000976 |
| has_postfix_classes1_test.test | RUN | 0.123486 | 0.434205 | 0.709814 | 0.000974 | 0.001296 | 0.000985 |
| has_postfix_classes0_test.test | RUN | 0.127919 | 0.438925 | 0.729734 | 0.001004 | 0.001034 | 0.000979 |
| has_post_increment_test.test | RUN | 0.169651 | 0.985243 | 1.434515 | 0.000952 | 0.001289 | 0.001107 |
| has_post_decrement_test.test | RUN | 0.166747 | 0.983888 | 1.436601 | 0.001223 | 0.001071 | 0.001028 |
| has_plus_test.test | RUN | 0.174693 | 0.741323 | 1.436781 | 0.000984 | 0.001335 | 0.001330 |
| has_plus_assign_test.test | RUN | 0.173720 | 0.744377 | 1.431940 | 0.001028 | 0.001140 | 0.001130 |
| has_operator_new_test.test | RUN | 0.113899 | 0.387359 | 0.652677 | 0.000958 | 0.001179 | 0.001069 |
| has_nothrow_destructor_test.test | RUN | 0.120174 | 0.427722 | 0.706395 | 0.001043 | 0.001077 | 0.001007 |
| has_nothrow_copy_test.test | RUN | 0.116366 | 0.401834 | 0.657631 | 0.001020 | 0.001184 | 0.001075 |
| has_nothrow_constr_test.test | RUN | 0.111382 | 0.405239 | 0.634726 | 0.001004 | 0.001068 | 0.001109 |
| has_nothrow_assign_test.test | RUN | 0.111173 | 0.388668 | 0.629397 | 0.001024 | 0.001119 | 0.001049 |
| has_not_equal_to_test.test | RUN | 0.173226 | 0.921952 | 1.458863 | 0.001010 | 0.001255 | 0.001187 |
| has_negate_test.test | RUN | 0.167345 | 0.716733 | 1.380690 | 0.000954 | 0.001064 | 0.001112 |
| has_multiplies_test.test | RUN | 0.167661 | 0.719277 | 1.425199 | 0.000971 | 0.001100 | 0.001047 |
| has_multiplies_assign_test.test | RUN | 0.171336 | 0.719710 | 1.414579 | 0.001154 | 0.001117 | 0.001081 |
| has_modulus_test.test | RUN | 0.171340 | 0.735845 | 1.418515 | 0.000971 | 0.001115 | 0.001116 |
| has_modulus_assign_test.test | RUN | 0.172170 | 0.727882 | 1.432709 | 0.000995 | 0.001287 | 0.001077 |
| has_minus_test.test | RUN | 0.172209 | 0.748026 | 1.434361 | 0.001038 | 0.001083 | 0.001116 |
| has_minus_assign_test.test | RUN | 0.176844 | 0.734158 | 1.429701 | 0.001048 | 0.001177 | 0.001106 |
| has_logical_or_test.test | RUN | 0.170639 | 0.743249 | 1.442129 | 0.000962 | 0.001375 | 0.001126 |
| has_logical_not_test.test | RUN | 0.166141 | 0.710848 | 1.379150 | 0.001003 | 0.001070 | 0.001027 |
| has_logical_and_test.test | RUN | 0.180410 | 0.744851 | 1.422883 | 0.000969 | 0.001147 | 0.001167 |
| has_less_test.test | RUN | 0.173129 | 0.920315 | 1.445834 | 0.000923 | 0.001176 | 0.001060 |
| has_less_equal_test.test | RUN | 0.174635 | 0.940309 | 1.465152 | 0.000981 | 0.001091 | 0.001068 |
| has_left_shift_test.test | RUN | 0.189923 | 0.944821 | 1.790730 | 0.001145 | 0.001156 | 0.001116 |
| has_left_shift_assign_test.test | RUN | 0.175575 | 0.715760 | 1.462408 | 0.000990 | 0.001146 | 0.001030 |
| has_greater_test.test | RUN | 0.171600 | 0.914648 | 1.492982 | 0.000940 | 0.001221 | 0.001007 |
| has_greater_equal_test.test | RUN | 0.174055 | 0.928401 | 1.434769 | 0.000972 | 0.001168 | 0.001144 |
| has_equal_to_test.test | RUN | 0.172356 | 0.920621 | 1.473925 | 0.001056 | 0.001194 | 0.001033 |
| has_divides_test.test | RUN | 0.173938 | 0.741136 | 1.393571 | 0.001014 | 0.001324 | 0.001156 |
| has_divides_assign_test.test | RUN | 0.168322 | 0.709837 | 1.445216 | 0.001037 | 0.001241 | 0.001063 |
| has_dereference_test.test | RUN | 0.167912 | 0.716193 | 1.369553 | 0.001013 | 0.001281 | 0.001092 |
| has_complement_test.test | RUN | 0.173650 | 0.936132 | 1.376823 | 0.000958 | 0.001257 | 0.001126 |
| has_bit_xor_test.test | RUN | 0.173207 | 0.731585 | 1.457461 | 0.001018 | 0.001269 | 0.001020 |
| has_bit_xor_assign_test.test | RUN | 0.173692 | 0.723527 | 1.453100 | 0.001031 | 0.001104 | 0.000996 |
| has_bit_or_test.test | RUN | 0.168799 | 0.733614 | 1.399683 | 0.001107 | 0.001279 | 0.001096 |
| has_bit_or_assign_test.test | RUN | 0.170035 | 0.727987 | 1.445840 | 0.001055 | 0.001288 | 0.001110 |
| has_bit_and_test.test | RUN | 0.173760 | 0.720787 | 1.389144 | 0.000953 | 0.001115 | 0.001092 |
| has_bit_and_assign_test.test | RUN | 0.169574 | 0.733426 | 1.433711 | 0.001023 | 0.001222 | 0.000998 |
| has_binary_classes9_test.test | RUN | 0.188810 | 0.885057 | 1.596244 | 0.001065 | 0.001029 | 0.001075 |
| has_binary_classes8_test.test | RUN | 0.185829 | 0.862960 | 1.573575 | 0.001032 | 0.001181 | 0.001094 |
| has_binary_classes7_test.test | RUN | 0.188111 | 0.872061 | 1.659108 | 0.000993 | 0.001152 | 0.001076 |
| has_binary_classes6_test.test | RUN | 0.182751 | 0.839068 | 1.651895 | 0.001049 | 0.001233 | 0.000998 |
| has_binary_classes5_test.test | RUN | 0.191664 | 0.861477 | 1.607286 | 0.001000 | 0.001268 | 0.001166 |
| has_binary_classes4_test.test | RUN | 0.188215 | 0.859905 | 1.590815 | 0.001040 | 0.001113 | 0.001071 |
| has_binary_classes3_test.test | RUN | 0.187575 | 0.877207 | 1.660128 | 0.000966 | 0.001299 | 0.001078 |
| has_binary_classes2_test.test | RUN | 0.187243 | 0.884393 | 1.660209 | 0.001009 | 0.001192 | 0.001002 |
| has_binary_classes1_test.test | RUN | 0.185039 | 0.867531 | 1.613436 | 0.000939 | 0.001297 | 0.000747 |
| has_binary_classes0_test.test | RUN | 0.188659 | 0.870100 | 1.583527 | 0.000938 | 0.000998 | 0.001008 |
| function_traits_test.test | RUN | 0.086973 | 0.236547 | 0.331494 | 0.000994 | 0.001174 | 0.001024 |
| floating_point_promotion_test.test | RUN | 0.083591 | 0.227606 | 0.304451 | 0.000991 | 0.001171 | 0.000955 |
| extent_test.test | RUN | 0.081757 | 0.232242 | 0.326944 | 0.000991 | 0.001093 | 0.000729 |
| enable_if_test.test | RUN | 0.075961 | 0.200271 | 0.254664 | 0.000954 | 0.001055 | 0.001047 |
| disjunction_test.test | RUN | 0.079921 | 0.200772 | 0.271353 | 0.000947 | 0.001128 | 0.000965 |
| detected_test.test | RUN | 0.077335 | 0.192644 | 0.252729 | 0.000998 | 0.001020 | 0.001019 |
| detected_or_test.test | RUN | 0.077060 | 0.209502 | 0.261078 | 0.000962 | 0.001159 | 0.001019 |
| decay_test.test | RUN | 0.203420 | 0.782245 | 1.534395 | 0.001061 | 0.001194 | 0.000991 |
| cxx14_aliases_test.test | RUN | 0.127332 | 0.294054 | 0.421391 | 0.001100 | 0.001196 | 0.000963 |
| copy_reference_test.test | RUN | 0.078593 | 0.201196 | 0.267953 | 0.000902 | 0.001200 | 0.001019 |
| copy_cv_test.test | RUN | 0.082802 | 0.216573 | 0.299328 | 0.000999 | 0.001020 | 0.001000 |
| copy_cv_ref_test.test | RUN | 0.114937 | 0.354052 | 0.654380 | 0.001088 | 0.001124 | 0.000993 |
| conjunction_test.test | RUN | 0.079570 | 0.202588 | 0.273710 | 0.001065 | 0.001252 | 0.000946 |
| conditional_test.test | RUN | 0.077344 | 0.203767 | 0.258446 | 0.001000 | 0.001058 | 0.000947 |
| common_type_test.test | RUN | 0.104884 | 0.309344 | 0.523100 | 0.000957 | 0.001201 | 0.000996 |
| common_type_sfinae_test.test | RUN | 0.076447 | 0.190252 | 0.253509 | 0.001005 | 0.001148 | 0.001006 |
| common_type_sfinae2_test.test | RUN | 0.079062 | 0.205212 | 0.272889 | 0.000923 | 0.001043 | 0.000965 |
| common_type_6_test.test | RUN | 0.083025 | 0.208745 | 0.277280 | 0.001051 | 0.000966 | 0.001007 |
| common_type_5_test.test | RUN | 0.084343 | 0.207664 | 0.284014 | 0.001036 | 0.001241 | 0.001023 |
| common_type_4_test.test | RUN | 0.083989 | 0.226087 | 0.324352 | 0.000995 | 0.001130 | 0.000964 |
| common_type_3_test.test | RUN | 0.076218 | 0.189537 | 0.250587 | 0.000928 | 0.001158 | 0.001005 |
| common_type_2_test.test | RUN | 0.103101 | 0.309799 | 0.508920 | 0.000997 | 0.001082 | 0.001092 |
| alignment_of_test.test | RUN | 0.085497 | 0.244746 | 0.341790 | 0.000979 | 0.001170 | 0.000939 |
| alignment_of_a2_test.test | RUN | 0.084002 | 0.248606 | 0.338712 | 0.000993 | 0.001142 | 0.000955 |
| aligned_storage_test.test | RUN | 0.085610 | 0.241334 | 0.312728 | 0.000983 | 0.001208 | 0.001023 |
| aligned_storage_empy_test.test | RUN | 0.101143 | 0.268647 | 0.417261 | 0.000963 | 0.001278 | 0.000957 |
| aligned_storage_a2_test.test | RUN | 0.087423 | 0.237330 | 0.311670 | 0.001082 | 0.001242 | 0.001148 |
| add_volatile_test.test | RUN | 0.185090 | 0.691073 | 1.431027 | 0.001061 | 0.001172 | 0.001056 |
| add_rvalue_reference_test.test | RUN | 0.211634 | 0.782579 | 1.626250 | 0.001133 | 0.001071 | 0.001020 |
| add_reference_test.test | RUN | 0.210356 | 0.760861 | 1.642547 | 0.000982 | 0.001126 | 0.001057 |
| add_pointer_test.test | RUN | 0.132601 | 0.439158 | 0.848650 | 0.000983 | 0.001124 | 0.001114 |
| add_lvalue_reference_test.test | RUN | 0.203803 | 0.767998 | 1.594964 | 0.001014 | 0.001316 | 0.000978 |
| add_cv_test.test | RUN | 0.193809 | 0.712217 | 1.530535 | 0.001068 | 0.001096 | 0.001001 |
| add_const_test.test | RUN | 0.197465 | 0.725143 | 1.518989 | 0.001011 | 0.001169 | 0.001014 |
| is_virtual_base_of_fail.test | COMPILE_FAIL | 0.072238 | 0.191799 | 0.247400 | — | — | — |
| is_stateless_fail.test | COMPILE_FAIL | 0.077001 | 0.197113 | 0.255107 | — | — | — |
| is_polymorphic_fail.test | COMPILE_FAIL | 0.071532 | 0.176779 | 0.240086 | — | — | — |
| is_nothrow_move_constructible_fail.test | COMPILE_FAIL | 0.075066 | 0.181715 | 0.243986 | — | — | — |
| is_nothrow_move_assignable_fail.test | COMPILE_FAIL | 0.072703 | 0.190851 | 0.235209 | — | — | — |
| is_list_constructible_fail.test | COMPILE_FAIL | 0.070757 | 0.183650 | 0.235632 | — | — | — |
| is_empty_fail.test | COMPILE_FAIL | 0.078431 | 0.183819 | 0.235703 | — | — | — |
| is_destructible_fail.test | COMPILE_FAIL | 0.072173 | 0.184176 | 0.240704 | — | — | — |
| is_default_constructible_fail.test | COMPILE_FAIL | 0.073085 | 0.187254 | 0.240665 | — | — | — |
| is_copy_constructible_fail.test | COMPILE_FAIL | 0.071779 | 0.183712 | 0.237452 | — | — | — |
| is_copy_assignable_fail.test | COMPILE_FAIL | 0.074320 | 0.181796 | 0.237308 | — | — | — |
| is_convertible_fail.test | COMPILE_FAIL | 0.074087 | 0.184917 | 0.238485 | — | — | — |
| is_convertible2_fail.test | COMPILE_FAIL | 0.073097 | 0.187520 | 0.234322 | — | — | — |
| is_constructible_fail.test | COMPILE_FAIL | 0.071584 | 0.186046 | 0.239548 | — | — | — |
| is_base_of_fail.test | COMPILE_FAIL | 0.071797 | 0.180801 | 0.234901 | — | — | — |
| is_assignable_fail.test | COMPILE_FAIL | 0.070738 | 0.182239 | 0.240500 | — | — | — |
| has_nothrow_destruct_fail.test | COMPILE_FAIL | 0.073469 | 0.182499 | 0.236099 | — | — | — |
| has_nothrow_copy_fail.test | COMPILE_FAIL | 0.073457 | 0.186028 | 0.241025 | — | — | — |
| has_nothrow_cons_fail.test | COMPILE_FAIL | 0.071002 | 0.187276 | 0.237873 | — | — | — |
| has_nothrow_assign_fail.test | COMPILE_FAIL | 0.072110 | 0.180314 | 0.241310 | — | — | — |
| common_type_fail.test | COMPILE_FAIL | 0.072552 | 0.183975 | 0.236887 | — | — | — |
| common_type2_fail.test | COMPILE_FAIL | 0.071461 | 0.184566 | 0.239076 | — | — | — |
| has_nothrow_assign_test_no_intrinsics.test | RUN | 0.114218 | 0.390639 | 0.661616 | 0.000998 | 0.001204 | 0.001042 |
| has_nothrow_constr_test_no_intrinsics.test | RUN | 0.109076 | 0.395804 | 0.661204 | 0.001041 | 0.001254 | 0.000881 |
| has_nothrow_copy_test_no_intrinsics.test | RUN | 0.113495 | 0.406327 | 0.651767 | 0.000756 | 0.001124 | 0.000719 |
| is_nothrow_move_assignable_test_no_intrinsics.test | RUN | 0.113791 | 0.401193 | 0.648678 | 0.000726 | 0.000759 | 0.000734 |
| is_nothrow_move_constructible_test_no_intrinsics.test | RUN | 0.072550 | 0.275752 | 0.381394 | 0.000714 | 0.000800 | 0.000757 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.000× | 0.997×, 1.003× | 1.001× |
| clang | 1.028× | 1.028×, 1.028× | 0.998× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| add_const_test.test | 10 | 0.000773s | 0.000769s | 0.000780s | byte equality observed |
| add_cv_test.test | 10 | 0.000785s | 0.000759s | 0.000791s | byte equality observed |
| add_lvalue_reference_test.test | 10 | 0.000759s | 0.000752s | 0.000801s | byte equality observed |
| add_pointer_test.test | 10 | 0.000784s | 0.000769s | 0.000754s | byte equality observed |
| add_reference_test.test | 10 | 0.000781s | 0.000766s | 0.000755s | byte equality observed |
| add_rvalue_reference_test.test | 10 | 0.000782s | 0.000786s | 0.000775s | byte equality observed |
| add_volatile_test.test | 10 | 0.000766s | 0.000788s | 0.000776s | byte equality observed |
| aligned_storage_a2_test.test | 10 | 0.000831s | 0.000818s | 0.000800s | byte equality observed |
| aligned_storage_empy_test.test | 10 | 0.000787s | 0.000780s | 0.000755s | byte equality observed |
| aligned_storage_test.test | 10 | 0.000820s | 0.000837s | 0.000807s | byte equality observed |
| alignment_of_a2_test.test | 10 | 0.000772s | 0.000762s | 0.000773s | byte equality observed |
| alignment_of_test.test | 10 | 0.000765s | 0.000759s | 0.000774s | byte equality observed |
| common_type_2_test.test | 10 | 0.000779s | 0.000744s | 0.000737s | byte equality observed |
| common_type_3_test.test | 10 | 0.000773s | 0.000774s | 0.000760s | byte equality observed |
| common_type_4_test.test | 10 | 0.000768s | 0.000763s | 0.000760s | byte equality observed |
| common_type_5_test.test | 10 | 0.000779s | 0.000774s | 0.000772s | byte equality observed |
| common_type_6_test.test | 10 | 0.000782s | 0.000770s | 0.000775s | byte equality observed |
| common_type_sfinae2_test.test | 10 | 0.000758s | 0.000750s | 0.000802s | byte equality observed |
| common_type_sfinae_test.test | 10 | 0.000772s | 0.000770s | 0.000774s | byte equality observed |
| common_type_test.test | 10 | 0.000746s | 0.000799s | 0.000809s | byte equality observed |
| conditional_test.test | 10 | 0.000780s | 0.000796s | 0.000802s | byte equality observed |
| conjunction_test.test | 10 | 0.000778s | 0.000769s | 0.000795s | byte equality observed |
| copy_cv_ref_test.test | 10 | 0.000790s | 0.000764s | 0.000801s | byte equality observed |
| copy_cv_test.test | 10 | 0.000792s | 0.000757s | 0.000775s | byte equality observed |
| copy_reference_test.test | 10 | 0.000797s | 0.000779s | 0.000777s | byte equality observed |
| cxx14_aliases_test.test | 10 | 0.000764s | 0.000777s | 0.000784s | byte equality observed |
| decay_test.test | 10 | 0.000789s | 0.000776s | 0.000788s | byte equality observed |
| detected_or_test.test | 10 | 0.000767s | 0.000805s | 0.000758s | byte equality observed |
| detected_test.test | 10 | 0.000773s | 0.000782s | 0.000752s | byte equality observed |
| disjunction_test.test | 10 | 0.000774s | 0.000780s | 0.000797s | byte equality observed |
| enable_if_test.test | 10 | 0.000784s | 0.000776s | 0.000754s | byte equality observed |
| extent_test.test | 10 | 0.000794s | 0.000751s | 0.000772s | byte equality observed |
| floating_point_promotion_test.test | 10 | 0.000794s | 0.000786s | 0.000767s | byte equality observed |
| function_traits_test.test | 10 | 0.000776s | 0.000783s | 0.000782s | byte equality observed |
| has_binary_classes0_test.test | 10 | 0.000794s | 0.000799s | 0.000793s | byte equality observed |
| has_binary_classes1_test.test | 10 | 0.000762s | 0.000765s | 0.000750s | byte equality observed |
| has_binary_classes2_test.test | 10 | 0.000768s | 0.000767s | 0.000766s | byte equality observed |
| has_binary_classes3_test.test | 10 | 0.000777s | 0.000746s | 0.000763s | byte equality observed |
| has_binary_classes4_test.test | 10 | 0.000782s | 0.000758s | 0.000769s | byte equality observed |
| has_binary_classes5_test.test | 10 | 0.000777s | 0.000756s | 0.000811s | byte equality observed |
| has_binary_classes6_test.test | 10 | 0.000780s | 0.000758s | 0.000793s | byte equality observed |
| has_binary_classes7_test.test | 10 | 0.000782s | 0.000780s | 0.000775s | byte equality observed |
| has_binary_classes8_test.test | 10 | 0.000779s | 0.000769s | 0.000798s | byte equality observed |
| has_binary_classes9_test.test | 10 | 0.000768s | 0.000768s | 0.000805s | byte equality observed |
| has_bit_and_assign_test.test | 10 | 0.000783s | 0.000779s | 0.000795s | byte equality observed |
| has_bit_and_test.test | 10 | 0.000778s | 0.000798s | 0.000801s | byte equality observed |
| has_bit_or_assign_test.test | 10 | 0.000794s | 0.000796s | 0.000804s | byte equality observed |
| has_bit_or_test.test | 10 | 0.000786s | 0.000796s | 0.000771s | byte equality observed |
| has_bit_xor_assign_test.test | 10 | 0.000786s | 0.000775s | 0.000768s | byte equality observed |
| has_bit_xor_test.test | 10 | 0.000759s | 0.000782s | 0.000767s | byte equality observed |
| has_complement_test.test | 10 | 0.000765s | 0.000783s | 0.000778s | byte equality observed |
| has_dereference_test.test | 10 | 0.000761s | 0.000777s | 0.000780s | byte equality observed |
| has_divides_assign_test.test | 10 | 0.000769s | 0.000786s | 0.000774s | byte equality observed |
| has_divides_test.test | 10 | 0.000779s | 0.000786s | 0.000776s | byte equality observed |
| has_equal_to_test.test | 10 | 0.000786s | 0.000795s | 0.000802s | byte equality observed |
| has_greater_equal_test.test | 10 | 0.000788s | 0.000797s | 0.000785s | byte equality observed |
| has_greater_test.test | 10 | 0.000785s | 0.000793s | 0.000761s | byte equality observed |
| has_left_shift_assign_test.test | 10 | 0.000794s | 0.000777s | 0.000793s | byte equality observed |
| has_left_shift_test.test | 10 | 0.000812s | 0.000766s | 0.000770s | byte equality observed |
| has_less_equal_test.test | 10 | 0.000792s | 0.000809s | 0.000766s | byte equality observed |
| has_less_test.test | 10 | 0.000770s | 0.000780s | 0.000747s | byte equality observed |
| has_logical_and_test.test | 10 | 0.000773s | 0.000773s | 0.000780s | byte equality observed |
| has_logical_not_test.test | 10 | 0.000775s | 0.000768s | 0.000769s | byte equality observed |
| has_logical_or_test.test | 10 | 0.000780s | 0.000784s | 0.000770s | byte equality observed |
| has_minus_assign_test.test | 10 | 0.000804s | 0.000786s | 0.000769s | byte equality observed |
| has_minus_test.test | 10 | 0.000784s | 0.000741s | 0.000767s | byte equality observed |
| has_modulus_assign_test.test | 10 | 0.000782s | 0.000776s | 0.000776s | byte equality observed |
| has_modulus_test.test | 10 | 0.000775s | 0.000762s | 0.000774s | byte equality observed |
| has_multiplies_assign_test.test | 10 | 0.000784s | 0.000747s | 0.000793s | byte equality observed |
| has_multiplies_test.test | 10 | 0.000768s | 0.000757s | 0.000793s | byte equality observed |
| has_negate_test.test | 10 | 0.000761s | 0.000789s | 0.000783s | byte equality observed |
| has_not_equal_to_test.test | 10 | 0.000775s | 0.000781s | 0.000761s | byte equality observed |
| has_nothrow_assign_test.test | 10 | 0.000769s | 0.000769s | 0.000777s | byte equality observed |
| has_nothrow_assign_test_no_intrinsics.test | 10 | 0.000785s | 0.000773s | 0.000766s | byte equality observed |
| has_nothrow_constr_test.test | 10 | 0.000792s | 0.000801s | 0.000773s | byte equality observed |
| has_nothrow_constr_test_no_intrinsics.test | 10 | 0.000769s | 0.000788s | 0.000791s | byte equality observed |
| has_nothrow_copy_test.test | 10 | 0.000778s | 0.000784s | 0.000810s | byte equality observed |
| has_nothrow_copy_test_no_intrinsics.test | 10 | 0.000779s | 0.000791s | 0.000765s | byte equality observed |
| has_nothrow_destructor_test.test | 10 | 0.000770s | 0.000780s | 0.000788s | byte equality observed |
| has_operator_new_test.test | 10 | 0.000776s | 0.000771s | 0.000761s | byte equality observed |
| has_plus_assign_test.test | 10 | 0.000745s | 0.000765s | 0.000775s | byte equality observed |
| has_plus_test.test | 10 | 0.000772s | 0.000774s | 0.000778s | byte equality observed |
| has_post_decrement_test.test | 10 | 0.000773s | 0.000790s | 0.000789s | byte equality observed |
| has_post_increment_test.test | 10 | 0.000786s | 0.000792s | 0.000783s | byte equality observed |
| has_postfix_classes0_test.test | 10 | 0.000805s | 0.000765s | 0.000788s | byte equality observed |
| has_postfix_classes1_test.test | 10 | 0.000788s | 0.000773s | 0.000787s | byte equality observed |
| has_postfix_classes2_test.test | 10 | 0.000783s | 0.000768s | 0.000781s | byte equality observed |
| has_postfix_classes3_test.test | 10 | 0.000788s | 0.000787s | 0.000791s | byte equality observed |
| has_pre_decrement_test.test | 10 | 0.000798s | 0.000783s | 0.000779s | byte equality observed |
| has_pre_increment_test.test | 10 | 0.000774s | 0.000796s | 0.000778s | byte equality observed |
| has_prefix_classes0_test.test | 10 | 0.000798s | 0.000763s | 0.000777s | byte equality observed |
| has_prefix_classes1_test.test | 10 | 0.000778s | 0.000773s | 0.000773s | byte equality observed |
| has_prefix_classes2_test.test | 10 | 0.000774s | 0.000770s | 0.000760s | byte equality observed |
| has_prefix_classes3_test.test | 10 | 0.000773s | 0.000789s | 0.000755s | byte equality observed |
| has_right_shift_assign_test.test | 10 | 0.000770s | 0.000761s | 0.000746s | byte equality observed |
| has_right_shift_test.test | 10 | 0.000752s | 0.000800s | 0.000761s | byte equality observed |
| has_trivial_assign_test.test | 10 | 0.000800s | 0.000807s | 0.000795s | byte equality observed |
| has_trivial_constr_test.test | 10 | 0.000838s | 0.000822s | 0.000798s | native test oracle; output varies |
| has_trivial_copy_test.test | 10 | 0.000827s | 0.000805s | 0.000809s | native test oracle; output varies |
| has_trivial_destructor_test.test | 10 | 0.000785s | 0.000780s | 0.000747s | byte equality observed |
| has_trivial_move_assign_test.test | 10 | 0.000798s | 0.000783s | 0.000771s | byte equality observed |
| has_trivial_move_constructor_test.test | 10 | 0.000789s | 0.000777s | 0.000764s | byte equality observed |
| has_unary_minus_test.test | 10 | 0.000776s | 0.000771s | 0.000781s | byte equality observed |
| has_unary_plus_test.test | 10 | 0.000764s | 0.000786s | 0.000752s | byte equality observed |
| has_virtual_destructor_test.test | 10 | 0.000774s | 0.000761s | 0.000779s | byte equality observed |
| integral_constant_test.test | 10 | 0.000366s | 0.000361s | 0.000789s | byte equality observed |
| is_abstract_test.test | 10 | 0.000768s | 0.000799s | 0.000784s | byte equality observed |
| is_arithmetic_test.test | 10 | 0.000763s | 0.000769s | 0.000800s | byte equality observed |
| is_array_test.test | 10 | 0.000766s | 0.000747s | 0.000800s | byte equality observed |
| is_assignable_test.test | 10 | 0.000753s | 0.000775s | 0.000805s | byte equality observed |
| is_base_and_derived_test.test | 10 | 0.000761s | 0.000764s | 0.000816s | byte equality observed |
| is_base_of_test.test | 10 | 0.000767s | 0.000771s | 0.000787s | byte equality observed |
| is_bounded_array_test.test | 10 | 0.000786s | 0.000764s | 0.000799s | byte equality observed |
| is_class_test.test | 10 | 0.000764s | 0.000759s | 0.000798s | byte equality observed |
| is_complete_test.test | 10 | 0.000768s | 0.000770s | 0.000804s | byte equality observed |
| is_complex_test.test | 10 | 0.000761s | 0.000789s | 0.000781s | byte equality observed |
| is_compound_test.test | 10 | 0.000772s | 0.000782s | 0.000769s | byte equality observed |
| is_const_test.test | 10 | 0.000747s | 0.000785s | 0.000764s | byte equality observed |
| is_constructible_test.test | 10 | 0.000762s | 0.000760s | 0.000754s | byte equality observed |
| is_convertible_test.test | 10 | 0.000768s | 0.000789s | 0.000773s | byte equality observed |
| is_copy_assignable_test.test | 10 | 0.000772s | 0.000809s | 0.000755s | byte equality observed |
| is_copy_constructible_test.test | 10 | 0.000765s | 0.000793s | 0.000785s | byte equality observed |
| is_default_constr_test.test | 10 | 0.000794s | 0.000787s | 0.000769s | byte equality observed |
| is_destructible_test.test | 10 | 0.000754s | 0.000770s | 0.000783s | byte equality observed |
| is_detected_exact_test.test | 10 | 0.000768s | 0.000770s | 0.000778s | byte equality observed |
| is_detected_test.test | 10 | 0.000773s | 0.000774s | 0.000790s | byte equality observed |
| is_empty_test.test | 10 | 0.000786s | 0.000785s | 0.000783s | byte equality observed |
| is_enum_test.test | 10 | 0.000795s | 0.000797s | 0.000781s | byte equality observed |
| is_final_test.test | 10 | 0.000778s | 0.000789s | 0.000771s | byte equality observed |
| is_float_test.test | 10 | 0.000761s | 0.000766s | 0.000777s | byte equality observed |
| is_floating_point_test.test | 10 | 0.000758s | 0.000776s | 0.000784s | byte equality observed |
| is_function_test.test | 10 | 0.000767s | 0.000758s | 0.000770s | byte equality observed |
| is_fundamental_test.test | 10 | 0.000752s | 0.000780s | 0.000776s | byte equality observed |
| is_integral_test.test | 10 | 0.000754s | 0.000791s | 0.000768s | byte equality observed |
| is_list_constructible_test.test | 10 | 0.000764s | 0.000773s | 0.000756s | byte equality observed |
| is_lvalue_reference_test.test | 10 | 0.000774s | 0.000783s | 0.000767s | byte equality observed |
| is_member_func_test.test | 10 | 0.000767s | 0.000761s | 0.000765s | byte equality observed |
| is_member_obj_test.test | 10 | 0.000770s | 0.000753s | 0.000785s | byte equality observed |
| is_member_pointer_test.test | 10 | 0.000787s | 0.000759s | 0.000789s | byte equality observed |
| is_noncopyable_test.test | 10 | 0.000792s | 0.000772s | 0.000777s | byte equality observed |
| is_nothrow_move_assignable_test.test | 10 | 0.000787s | 0.000785s | 0.000788s | byte equality observed |
| is_nothrow_move_assignable_test_no_intrinsics.test | 10 | 0.000790s | 0.000780s | 0.000799s | byte equality observed |
| is_nothrow_move_constructible_test.test | 10 | 0.000798s | 0.000806s | 0.000814s | byte equality observed |
| is_nothrow_move_constructible_test_no_intrinsics.test | 10 | 0.000793s | 0.000779s | 0.000749s | byte equality observed |
| is_nothrow_swappable_test.test | 10 | 0.000779s | 0.000780s | 0.000754s | byte equality observed |
| is_object_test.test | 10 | 0.000763s | 0.000752s | 0.000769s | byte equality observed |
| is_pod_test.test | 10 | 0.000757s | 0.000770s | 0.000777s | byte equality observed |
| is_pointer_test.test | 10 | 0.000753s | 0.000770s | 0.000768s | byte equality observed |
| is_polymorphic_test.test | 10 | 0.000768s | 0.000758s | 0.000775s | byte equality observed |
| is_reference_test.test | 10 | 0.000787s | 0.000760s | 0.000799s | byte equality observed |
| is_rvalue_reference_test.test | 10 | 0.000756s | 0.000771s | 0.000803s | byte equality observed |
| is_same_test.test | 10 | 0.000792s | 0.000738s | 0.000780s | byte equality observed |
| is_scalar_test.test | 10 | 0.000794s | 0.000765s | 0.000778s | byte equality observed |
| is_scoped_enum_test.test | 10 | 0.000761s | 0.000776s | 0.000771s | byte equality observed |
| is_signed_test.test | 10 | 0.000760s | 0.000758s | 0.000783s | byte equality observed |
| is_stateless_test.test | 10 | 0.000774s | 0.000778s | 0.000780s | byte equality observed |
| is_swappable_test.test | 10 | 0.000789s | 0.000769s | 0.000774s | byte equality observed |
| is_trivially_copyable_test.test | 10 | 0.000786s | 0.000780s | 0.000795s | byte equality observed |
| is_unbounded_array_test.test | 10 | 0.000763s | 0.000795s | 0.000808s | byte equality observed |
| is_union_test.test | 10 | 0.000755s | 0.000773s | 0.000772s | byte equality observed |
| is_unscoped_enum_test.test | 10 | 0.000779s | 0.000772s | 0.000785s | byte equality observed |
| is_unsigned_test.test | 10 | 0.000768s | 0.000758s | 0.000798s | byte equality observed |
| is_virtual_base_of_test.test | 10 | 0.000767s | 0.000772s | 0.000788s | byte equality observed |
| is_void_test.test | 10 | 0.000768s | 0.000774s | 0.000776s | byte equality observed |
| is_volatile_test.test | 10 | 0.000769s | 0.000765s | 0.000782s | byte equality observed |
| make_signed_test.test | 10 | 0.000772s | 0.000764s | 0.000779s | byte equality observed |
| make_unsigned_test.test | 10 | 0.000771s | 0.000776s | 0.000773s | byte equality observed |
| make_void_test.test | 10 | 0.000783s | 0.000787s | 0.000807s | byte equality observed |
| mpl_interop_test1.test | 10 | 0.000362s | 0.000362s | 0.000804s | byte equality observed |
| mpl_interop_test2.test | 10 | 0.000360s | 0.000353s | 0.000787s | byte equality observed |
| mpl_interop_test3.test | 10 | 0.000358s | 0.000363s | 0.000797s | byte equality observed |
| negation_test.test | 10 | 0.000786s | 0.000773s | 0.000784s | byte equality observed |
| promote_basic_test.test | 10 | 0.000362s | 0.000357s | 0.000776s | byte equality observed |
| promote_enum_msvc_bug_test.test | 10 | 0.000365s | 0.000358s | 0.000757s | byte equality observed |
| promote_enum_test.test | 10 | 0.000364s | 0.000365s | 0.000761s | byte equality observed |
| promote_mpl_test.test | 10 | 0.000359s | 0.000356s | 0.000782s | byte equality observed |
| rank_test.test | 10 | 0.000767s | 0.000767s | 0.000776s | byte equality observed |
| remove_all_extents_test.test | 10 | 0.000765s | 0.000786s | 0.000802s | byte equality observed |
| remove_bounds_test.test | 10 | 0.000763s | 0.000768s | 0.000789s | byte equality observed |
| remove_const_test.test | 10 | 0.000783s | 0.000768s | 0.000759s | byte equality observed |
| remove_cv_ref_test.test | 10 | 0.000756s | 0.000754s | 0.000744s | byte equality observed |
| remove_cv_test.test | 10 | 0.000754s | 0.000768s | 0.000767s | byte equality observed |
| remove_extent_test.test | 10 | 0.000768s | 0.000750s | 0.000758s | byte equality observed |
| remove_pointer_test.test | 10 | 0.000774s | 0.000737s | 0.000766s | byte equality observed |
| remove_reference_test.test | 10 | 0.000755s | 0.000756s | 0.000784s | byte equality observed |
| remove_volatile_test.test | 10 | 0.000776s | 0.000770s | 0.000785s | byte equality observed |
| tricky_abstract_type_test.test | 10 | 0.000758s | 0.000776s | 0.000769s | byte equality observed |
| tricky_add_pointer_test.test | 10 | 0.000772s | 0.000779s | 0.000787s | byte equality observed |
| tricky_function_type_test.test | 10 | 0.000779s | 0.000763s | 0.000787s | byte equality observed |
| tricky_incomplete_type_test.test | 10 | 0.000766s | 0.000768s | 0.000774s | byte equality observed |
| tricky_is_enum_test.test | 10 | 0.000754s | 0.000785s | 0.000776s | byte equality observed |
| tricky_partial_spec_test.test | 10 | 0.000787s | 0.000783s | 0.000778s | byte equality observed |
| tricky_rvalue_test.test | 10 | 0.000770s | 0.000776s | 0.000776s | byte equality observed |
| type_identity_test.test | 10 | 0.000776s | 0.000774s | 0.000788s | byte equality observed |
| type_traits_test.test | 10 | 0.000360s | 0.000365s | 0.000796s | byte equality observed |
| type_with_alignment_test.test | 10 | 0.000809s | 0.000827s | 0.000835s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
