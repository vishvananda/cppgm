# libs/type_traits/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| type_with_alignment_test.test | RUN | 0.163895 | 0.447329 | 0.776016 | 0.001944 | 0.001899 | 0.001806 |
| type_traits_test.test | RUN | 0.226929 | 0.464671 | 0.795655 | 0.000712 | 0.000734 | 0.001818 |
| type_identity_test.test | RUN | 0.448826 | 1.736434 | 4.377161 | 0.001685 | 0.001643 | 0.002037 |
| tricky_rvalue_test.test | RUN | 0.150611 | 0.356343 | 0.611396 | 0.001886 | 0.002023 | 0.002012 |
| tricky_partial_spec_test.test | RUN | 0.185002 | 0.512777 | 0.946081 | 0.001551 | 0.001990 | 0.002068 |
| tricky_is_enum_test.test | RUN | 0.145142 | 0.336825 | 0.552087 | 0.001798 | 0.001600 | 0.001803 |
| tricky_incomplete_type_test.test | RUN | 0.238125 | 0.531409 | 0.993782 | 0.001784 | 0.001897 | 0.001998 |
| tricky_function_type_test.test | RUN | 0.196220 | 0.551386 | 1.045200 | 0.001716 | 0.001734 | 0.001969 |
| tricky_add_pointer_test.test | RUN | 0.303558 | 1.043363 | 2.493947 | 0.001745 | 0.001830 | 0.002087 |
| tricky_abstract_type_test.test | RUN | 0.152991 | 0.332909 | 0.590705 | 0.001886 | 0.001719 | 0.001836 |
| remove_volatile_test.test | RUN | 0.403987 | 1.411961 | 3.850866 | 0.001940 | 0.001956 | 0.002165 |
| remove_reference_test.test | RUN | 0.422820 | 1.534994 | 4.107139 | 0.001806 | 0.001603 | 0.002037 |
| remove_pointer_test.test | RUN | 0.434238 | 1.547040 | 4.240001 | 0.001781 | 0.001592 | 0.001656 |
| remove_extent_test.test | RUN | 0.421787 | 1.536053 | 4.110309 | 0.001720 | 0.002006 | 0.001764 |
| remove_cv_test.test | RUN | 0.423536 | 1.555410 | 4.112139 | 0.001894 | 0.002001 | 0.002105 |
| remove_cv_ref_test.test | RUN | 0.883757 | 3.548216 | 10.040380 | 0.001982 | 0.001686 | 0.001802 |
| remove_const_test.test | RUN | 0.408862 | 1.379838 | 3.906920 | 0.001972 | 0.001894 | 0.002014 |
| remove_bounds_test.test | RUN | 0.424497 | 1.568893 | 4.022480 | 0.001786 | 0.001810 | 0.001965 |
| remove_all_extents_test.test | RUN | 0.420537 | 1.483695 | 3.990548 | 0.001671 | 0.001834 | 0.001677 |
| rank_test.test | RUN | 0.151905 | 0.358991 | 0.611404 | 0.001420 | 0.001698 | 0.002004 |
| promote_mpl_test.test | RUN | 0.126154 | 0.310770 | 0.413634 | 0.000730 | 0.000836 | 0.001866 |
| promote_enum_test.test | RUN | 0.029291 | 0.073322 | 0.098082 | 0.000689 | 0.000826 | 0.001943 |
| promote_enum_msvc_bug_test.test | RUN | 0.026786 | 0.065813 | 0.082167 | 0.000838 | 0.000802 | 0.001886 |
| promote_basic_test.test | RUN | 0.032854 | 0.087806 | 0.108800 | 0.000812 | 0.000800 | 0.001952 |
| negation_test.test | RUN | 0.142984 | 0.331098 | 0.566456 | 0.001657 | 0.001774 | 0.001991 |
| mpl_interop_test3.test | RUN | 0.121160 | 0.312215 | 0.382618 | 0.000746 | 0.000702 | 0.001877 |
| mpl_interop_test2.test | RUN | 0.046329 | 0.080690 | 0.101765 | 0.000792 | 0.000979 | 0.001768 |
| mpl_interop_test1.test | RUN | 0.022949 | 0.061508 | 0.058002 | 0.000718 | 0.000919 | 0.001866 |
| make_void_test.test | RUN | 0.153521 | 0.361741 | 0.613435 | 0.001802 | 0.002080 | 0.002214 |
| make_unsigned_test.test | RUN | 0.176484 | 0.487797 | 0.876348 | 0.001694 | 0.001710 | 0.001567 |
| make_signed_test.test | RUN | 0.175919 | 0.476713 | 0.848206 | 0.001840 | 0.001694 | 0.001854 |
| is_volatile_test.test | RUN | 0.159322 | 0.413411 | 0.697727 | 0.001583 | 0.001730 | 0.001698 |
| is_void_test.test | RUN | 0.153436 | 0.380573 | 0.661178 | 0.001834 | 0.001851 | 0.002145 |
| is_virtual_base_of_test.test | RUN | 0.172961 | 0.488751 | 0.924429 | 0.001498 | 0.001740 | 0.001924 |
| is_unsigned_test.test | RUN | 0.152014 | 0.391644 | 0.657297 | 0.001946 | 0.001806 | 0.001828 |
| is_unscoped_enum_test.test | RUN | 0.151722 | 0.360772 | 0.525768 | 0.001762 | 0.001698 | 0.001984 |
| is_union_test.test | RUN | 0.167593 | 0.450325 | 0.808260 | 0.001892 | 0.001786 | 0.002081 |
| is_unbounded_array_test.test | RUN | 0.150626 | 0.383482 | 0.594302 | 0.001656 | 0.001650 | 0.002012 |
| is_trivially_copyable_test.test | RUN | 0.248749 | 0.798919 | 1.583063 | 0.001818 | 0.001883 | 0.002148 |
| is_swappable_test.test | RUN | 0.202884 | 0.613209 | 1.223582 | 0.001565 | 0.001922 | 0.002014 |
| is_stateless_test.test | RUN | 0.233265 | 0.700034 | 1.438434 | 0.001856 | 0.002137 | 0.001938 |
| is_signed_test.test | RUN | 0.158624 | 0.400665 | 0.693051 | 0.001686 | 0.002092 | 0.001779 |
| is_scoped_enum_test.test | RUN | 0.149406 | 0.341826 | 0.535804 | 0.001656 | 0.001624 | 0.002104 |
| is_scalar_test.test | RUN | 0.200813 | 0.665287 | 1.255976 | 0.001699 | 0.001814 | 0.001814 |
| is_same_test.test | RUN | 0.150472 | 0.388778 | 0.674922 | 0.001902 | 0.001885 | 0.002138 |
| is_rvalue_reference_test.test | RUN | 0.156442 | 0.407810 | 0.707581 | 0.001701 | 0.002062 | 0.001842 |
| is_reference_test.test | RUN | 0.163080 | 0.411710 | 0.750055 | 0.001634 | 0.001835 | 0.002067 |
| is_polymorphic_test.test | RUN | 0.169790 | 0.442999 | 0.790807 | 0.001920 | 0.002060 | 0.002010 |
| is_pointer_test.test | RUN | 0.164174 | 0.436206 | 0.788775 | 0.001731 | 0.001792 | 0.002096 |
| is_pod_test.test | RUN | 0.217119 | 0.726692 | 1.478755 | 0.001558 | 0.002098 | 0.002149 |
| is_object_test.test | RUN | 0.150342 | 0.360238 | 0.534175 | 0.001698 | 0.001848 | 0.002142 |
| is_nothrow_swappable_test.test | RUN | 0.220235 | 0.675639 | 1.339414 | 0.001971 | 0.001811 | 0.001770 |
| is_nothrow_move_constructible_test.test | RUN | 0.212953 | 0.686345 | 1.335916 | 0.001183 | 0.001635 | 0.001742 |
| is_nothrow_move_assignable_test.test | RUN | 0.217273 | 0.708455 | 1.440849 | 0.001656 | 0.001686 | 0.001992 |
| is_noncopyable_test.test | RUN | 0.154354 | 0.355776 | 0.630028 | 0.001863 | 0.001653 | 0.001738 |
| is_member_pointer_test.test | RUN | 0.146591 | 0.374766 | 0.580300 | 0.001643 | 0.001720 | 0.002188 |
| is_member_obj_test.test | RUN | 0.153941 | 0.382414 | 0.654255 | 0.001410 | 0.001769 | 0.001976 |
| is_member_func_test.test | RUN | 0.157091 | 0.406271 | 0.703718 | 0.001718 | 0.001881 | 0.001864 |
| is_lvalue_reference_test.test | RUN | 0.162316 | 0.431922 | 0.696743 | 0.001642 | 0.001833 | 0.002080 |
| is_list_constructible_test.test | RUN | 0.187780 | 0.501825 | 0.842452 | 0.001886 | 0.001934 | 0.002042 |
| is_integral_test.test | RUN | 0.193117 | 0.620433 | 1.111934 | 0.001584 | 0.001848 | 0.001600 |
| is_fundamental_test.test | RUN | 0.195077 | 0.635775 | 1.210512 | 0.001721 | 0.002020 | 0.001980 |
| is_function_test.test | RUN | 0.156906 | 0.409252 | 0.696026 | 0.001861 | 0.001734 | 0.001718 |
| is_floating_point_test.test | RUN | 0.161712 | 0.421877 | 0.703953 | 0.001750 | 0.001876 | 0.002030 |
| is_float_test.test | RUN | 0.162356 | 0.424661 | 0.784049 | 0.001584 | 0.001494 | 0.001553 |
| is_final_test.test | RUN | 0.166463 | 0.427883 | 0.779602 | 0.001617 | 0.001853 | 0.002029 |
| is_enum_test.test | RUN | 0.148972 | 0.357725 | 0.594703 | 0.001726 | 0.001882 | 0.001808 |
| is_empty_test.test | RUN | 0.160899 | 0.395872 | 0.657868 | 0.001667 | 0.002076 | 0.002040 |
| is_detected_test.test | RUN | 0.140953 | 0.336495 | 0.548185 | 0.001593 | 0.001774 | 0.001970 |
| is_detected_exact_test.test | RUN | 0.140309 | 0.334484 | 0.498777 | 0.001696 | 0.001631 | 0.001813 |
| is_destructible_test.test | RUN | 0.214606 | 0.691561 | 1.407469 | 0.001631 | 0.002046 | 0.002126 |
| is_default_constr_test.test | RUN | 0.219807 | 0.687008 | 1.413759 | 0.001758 | 0.001901 | 0.002042 |
| is_copy_constructible_test.test | RUN | 0.221203 | 0.689728 | 1.503298 | 0.001409 | 0.001745 | 0.002084 |
| is_copy_assignable_test.test | RUN | 0.222292 | 0.678085 | 1.463403 | 0.001577 | 0.001542 | 0.001860 |
| is_convertible_test.test | RUN | 0.217199 | 0.632061 | 1.201881 | 0.001668 | 0.001756 | 0.001773 |
| is_constructible_test.test | RUN | 0.179834 | 0.459942 | 0.823684 | 0.001767 | 0.001798 | 0.001726 |
| is_const_test.test | RUN | 0.152610 | 0.400386 | 0.678015 | 0.001778 | 0.001825 | 0.002134 |
| is_compound_test.test | RUN | 0.144259 | 0.335866 | 0.548885 | 0.001921 | 0.001848 | 0.001976 |
| is_complex_test.test | RUN | 0.201478 | 0.461568 | 0.775295 | 0.001854 | 0.001848 | 0.001543 |
| is_complete_test.test | RUN | 0.181472 | 0.492808 | 0.887482 | 0.001747 | 0.001626 | 0.001471 |
| is_class_test.test | RUN | 0.164331 | 0.424121 | 0.751380 | 0.001711 | 0.001502 | 0.001728 |
| is_bounded_array_test.test | RUN | 0.148667 | 0.394619 | 0.635054 | 0.001741 | 0.001801 | 0.001527 |
| is_base_of_test.test | RUN | 0.158969 | 0.418530 | 0.738243 | 0.001978 | 0.001988 | 0.002152 |
| is_base_and_derived_test.test | RUN | 0.157532 | 0.396718 | 0.729858 | 0.001807 | 0.001819 | 0.002002 |
| is_assignable_test.test | RUN | 0.196058 | 0.591766 | 1.116226 | 0.001839 | 0.001759 | 0.001864 |
| is_array_test.test | RUN | 0.161358 | 0.390308 | 0.714546 | 0.001904 | 0.001717 | 0.001845 |
| is_arithmetic_test.test | RUN | 0.192913 | 0.602946 | 1.141850 | 0.001792 | 0.001974 | 0.001828 |
| is_abstract_test.test | RUN | 0.369112 | 1.663629 | 3.772717 | 0.001935 | 0.001909 | 0.002016 |
| integral_constant_test.test | RUN | 0.022960 | 0.064520 | 0.072345 | 0.000713 | 0.000938 | 0.002043 |
| has_virtual_destructor_test.test | RUN | 0.174026 | 0.476110 | 0.839606 | 0.001798 | 0.002058 | 0.002092 |
| has_unary_plus_test.test | RUN | 0.329276 | 1.871933 | 3.003804 | 0.001934 | 0.002067 | 0.002044 |
| has_unary_minus_test.test | RUN | 0.326605 | 1.834888 | 2.896868 | 0.001661 | 0.001797 | 0.002055 |
| has_trivial_move_constructor_test.test | RUN | 0.220150 | 0.715222 | 1.431313 | 0.001678 | 0.001608 | 0.002088 |
| has_trivial_move_assign_test.test | RUN | 0.224247 | 0.648138 | 1.274819 | 0.001592 | 0.001638 | 0.002111 |
| has_trivial_destructor_test.test | RUN | 0.222914 | 0.639219 | 1.383422 | 0.001659 | 0.001748 | 0.001990 |
| has_trivial_copy_test.test | RUN | 0.227749 | 0.747202 | 1.503288 | 0.001786 | 0.002198 | 0.002217 |
| has_trivial_constr_test.test | RUN | 0.229884 | 0.754921 | 1.512778 | 0.001772 | 0.002060 | 0.002162 |
| has_trivial_assign_test.test | RUN | 0.225121 | 0.736069 | 1.483861 | 0.001819 | 0.002038 | 0.002112 |
| has_right_shift_test.test | RUN | 0.350250 | 1.388315 | 3.071506 | 0.001724 | 0.002051 | 0.002104 |
| has_right_shift_assign_test.test | RUN | 0.331280 | 1.317404 | 2.899509 | 0.001756 | 0.002144 | 0.001990 |
| has_prefix_classes3_test.test | RUN | 0.243409 | 0.743253 | 1.549756 | 0.001627 | 0.001896 | 0.001950 |
| has_prefix_classes2_test.test | RUN | 0.252392 | 0.763209 | 1.556110 | 0.001672 | 0.001614 | 0.001991 |
| has_prefix_classes1_test.test | RUN | 0.240205 | 0.773662 | 1.471932 | 0.001973 | 0.002076 | 0.001869 |
| has_prefix_classes0_test.test | RUN | 0.237721 | 0.790143 | 1.488787 | 0.001715 | 0.002088 | 0.002032 |
| has_pre_increment_test.test | RUN | 0.327072 | 1.917015 | 2.941012 | 0.001938 | 0.002101 | 0.001806 |
| has_pre_decrement_test.test | RUN | 0.326219 | 1.911054 | 2.889577 | 0.001670 | 0.002119 | 0.002068 |
| has_postfix_classes3_test.test | RUN | 0.240168 | 0.778560 | 1.580427 | 0.001820 | 0.001757 | 0.001798 |
| has_postfix_classes2_test.test | RUN | 0.236944 | 0.737011 | 1.532090 | 0.001710 | 0.001743 | 0.001839 |
| has_postfix_classes1_test.test | RUN | 0.243913 | 0.750895 | 1.517754 | 0.001950 | 0.002126 | 0.001774 |
| has_postfix_classes0_test.test | RUN | 0.240622 | 0.782978 | 1.523129 | 0.001684 | 0.002092 | 0.001713 |
| has_post_increment_test.test | RUN | 0.336861 | 1.906498 | 2.922750 | 0.001746 | 0.001978 | 0.001712 |
| has_post_decrement_test.test | RUN | 0.340686 | 1.911353 | 2.909762 | 0.001739 | 0.001953 | 0.001996 |
| has_plus_test.test | RUN | 0.343000 | 1.269465 | 2.903128 | 0.001845 | 0.001882 | 0.001685 |
| has_plus_assign_test.test | RUN | 0.345840 | 1.302426 | 2.970522 | 0.001852 | 0.001976 | 0.001950 |
| has_operator_new_test.test | RUN | 0.223682 | 0.683245 | 1.352680 | 0.001754 | 0.001865 | 0.001614 |
| has_nothrow_destructor_test.test | RUN | 0.230263 | 0.759464 | 1.489454 | 0.001707 | 0.001660 | 0.001824 |
| has_nothrow_copy_test.test | RUN | 0.227711 | 0.717010 | 1.434964 | 0.001931 | 0.001829 | 0.001491 |
| has_nothrow_constr_test.test | RUN | 0.214886 | 0.692188 | 1.371025 | 0.001896 | 0.002124 | 0.001796 |
| has_nothrow_assign_test.test | RUN | 0.223414 | 0.692742 | 1.369307 | 0.001898 | 0.001989 | 0.001748 |
| has_not_equal_to_test.test | RUN | 0.336544 | 1.815343 | 3.023382 | 0.001793 | 0.002032 | 0.002002 |
| has_negate_test.test | RUN | 0.322421 | 1.297764 | 2.861783 | 0.001976 | 0.002044 | 0.001684 |
| has_multiplies_test.test | RUN | 0.335256 | 1.273586 | 2.932824 | 0.001778 | 0.001642 | 0.001798 |
| has_multiplies_assign_test.test | RUN | 0.331777 | 1.314659 | 2.950678 | 0.001923 | 0.002097 | 0.001864 |
| has_modulus_test.test | RUN | 0.333776 | 1.324087 | 2.926159 | 0.001828 | 0.001968 | 0.001976 |
| has_modulus_assign_test.test | RUN | 0.332603 | 1.353698 | 2.930631 | 0.001916 | 0.001696 | 0.001663 |
| has_minus_test.test | RUN | 0.333831 | 1.302870 | 2.971503 | 0.001811 | 0.001990 | 0.001986 |
| has_minus_assign_test.test | RUN | 0.345511 | 1.312953 | 2.956184 | 0.001977 | 0.002048 | 0.001598 |
| has_logical_or_test.test | RUN | 0.334102 | 1.302840 | 2.934092 | 0.001745 | 0.001844 | 0.002022 |
| has_logical_not_test.test | RUN | 0.323906 | 1.258742 | 2.893272 | 0.001789 | 0.001906 | 0.001800 |
| has_logical_and_test.test | RUN | 0.330403 | 1.366966 | 3.015347 | 0.001710 | 0.002078 | 0.001865 |
| has_less_test.test | RUN | 0.338548 | 1.873645 | 2.900231 | 0.001870 | 0.002057 | 0.002026 |
| has_less_equal_test.test | RUN | 0.343513 | 1.761091 | 2.991731 | 0.001957 | 0.001917 | 0.002008 |
| has_left_shift_test.test | RUN | 0.364711 | 1.640675 | 3.534669 | 0.001932 | 0.002194 | 0.001907 |
| has_left_shift_assign_test.test | RUN | 0.334557 | 1.333535 | 2.902031 | 0.001606 | 0.002283 | 0.001679 |
| has_greater_test.test | RUN | 0.334048 | 1.837943 | 3.027769 | 0.001906 | 0.001843 | 0.001872 |
| has_greater_equal_test.test | RUN | 0.337202 | 1.787727 | 2.937526 | 0.001918 | 0.001897 | 0.001916 |
| has_equal_to_test.test | RUN | 0.336390 | 1.755690 | 2.940111 | 0.001644 | 0.001975 | 0.001775 |
| has_divides_test.test | RUN | 0.329521 | 1.243254 | 2.901415 | 0.001774 | 0.001779 | 0.001857 |
| has_divides_assign_test.test | RUN | 0.333518 | 1.299957 | 2.979153 | 0.001757 | 0.001820 | 0.002051 |
| has_dereference_test.test | RUN | 0.325752 | 1.308035 | 2.784013 | 0.001884 | 0.001899 | 0.001967 |
| has_complement_test.test | RUN | 0.323709 | 1.865064 | 2.899965 | 0.001768 | 0.001931 | 0.001910 |
| has_bit_xor_test.test | RUN | 0.325349 | 1.337839 | 2.943581 | 0.001694 | 0.002070 | 0.002136 |
| has_bit_xor_assign_test.test | RUN | 0.332716 | 1.278805 | 2.962740 | 0.001730 | 0.001833 | 0.002095 |
| has_bit_or_test.test | RUN | 0.331092 | 1.258942 | 2.963654 | 0.001940 | 0.002040 | 0.002030 |
| has_bit_or_assign_test.test | RUN | 0.326354 | 1.343907 | 2.982973 | 0.001799 | 0.002016 | 0.001853 |
| has_bit_and_test.test | RUN | 0.328697 | 1.339629 | 2.943291 | 0.001570 | 0.002020 | 0.001750 |
| has_bit_and_assign_test.test | RUN | 0.332106 | 1.298913 | 2.963339 | 0.001960 | 0.002069 | 0.002010 |
| has_binary_classes9_test.test | RUN | 0.363815 | 1.535586 | 3.220316 | 0.001846 | 0.002146 | 0.002088 |
| has_binary_classes8_test.test | RUN | 0.360387 | 1.597267 | 3.274895 | 0.001609 | 0.001893 | 0.001982 |
| has_binary_classes7_test.test | RUN | 0.360478 | 1.568100 | 3.258525 | 0.001841 | 0.002102 | 0.002059 |
| has_binary_classes6_test.test | RUN | 0.356794 | 1.491459 | 3.296180 | 0.002227 | 0.002066 | 0.002013 |
| has_binary_classes5_test.test | RUN | 0.358341 | 1.509837 | 3.221631 | 0.001948 | 0.002080 | 0.002015 |
| has_binary_classes4_test.test | RUN | 0.364699 | 1.580978 | 3.285709 | 0.001765 | 0.001830 | 0.001795 |
| has_binary_classes3_test.test | RUN | 0.360738 | 1.600205 | 3.342892 | 0.001732 | 0.001866 | 0.002032 |
| has_binary_classes2_test.test | RUN | 0.373951 | 1.564239 | 3.132899 | 0.002048 | 0.001797 | 0.002014 |
| has_binary_classes1_test.test | RUN | 0.361712 | 1.550494 | 3.176584 | 0.001780 | 0.001772 | 0.002062 |
| has_binary_classes0_test.test | RUN | 0.362203 | 1.582042 | 3.220669 | 0.001741 | 0.001692 | 0.002116 |
| function_traits_test.test | RUN | 0.162838 | 0.385345 | 0.718407 | 0.001770 | 0.001676 | 0.002014 |
| floating_point_promotion_test.test | RUN | 0.153613 | 0.401801 | 0.667324 | 0.001948 | 0.001990 | 0.001779 |
| extent_test.test | RUN | 0.164197 | 0.405581 | 0.631259 | 0.001964 | 0.001713 | 0.001811 |
| enable_if_test.test | RUN | 0.144612 | 0.345155 | 0.497835 | 0.001746 | 0.002004 | 0.001980 |
| disjunction_test.test | RUN | 0.147743 | 0.340616 | 0.541467 | 0.001748 | 0.001901 | 0.001888 |
| detected_test.test | RUN | 0.149677 | 0.339444 | 0.509735 | 0.001928 | 0.002040 | 0.002044 |
| detected_or_test.test | RUN | 0.155764 | 0.360129 | 0.592981 | 0.002034 | 0.002148 | 0.001804 |
| decay_test.test | RUN | 0.399521 | 1.481373 | 3.493788 | 0.001558 | 0.001977 | 0.001586 |
| cxx14_aliases_test.test | RUN | 0.239757 | 0.523625 | 0.968122 | 0.001842 | 0.002078 | 0.001650 |
| copy_reference_test.test | RUN | 0.149221 | 0.364966 | 0.517565 | 0.001799 | 0.001848 | 0.001978 |
| copy_cv_test.test | RUN | 0.155201 | 0.368006 | 0.575648 | 0.001614 | 0.001675 | 0.001621 |
| copy_cv_ref_test.test | RUN | 0.224170 | 0.671047 | 1.425506 | 0.001849 | 0.001806 | 0.002034 |
| conjunction_test.test | RUN | 0.153678 | 0.356593 | 0.567613 | 0.001599 | 0.001667 | 0.001804 |
| conditional_test.test | RUN | 0.146832 | 0.358437 | 0.556549 | 0.001750 | 0.001761 | 0.001844 |
| common_type_test.test | RUN | 0.200042 | 0.555548 | 1.100401 | 0.002005 | 0.001650 | 0.002076 |
| common_type_sfinae_test.test | RUN | 0.148920 | 0.327946 | 0.545689 | 0.001774 | 0.001800 | 0.002016 |
| common_type_sfinae2_test.test | RUN | 0.151296 | 0.360361 | 0.590053 | 0.001702 | 0.001974 | 0.001689 |
| common_type_6_test.test | RUN | 0.157800 | 0.370153 | 0.570197 | 0.001439 | 0.001814 | 0.002010 |
| common_type_5_test.test | RUN | 0.154687 | 0.362943 | 0.572534 | 0.001890 | 0.001802 | 0.001696 |
| common_type_4_test.test | RUN | 0.168992 | 0.408041 | 0.697825 | 0.001775 | 0.001810 | 0.001916 |
| common_type_3_test.test | RUN | 0.147717 | 0.329790 | 0.532755 | 0.001582 | 0.001630 | 0.001805 |
| common_type_2_test.test | RUN | 0.203904 | 0.548341 | 1.111522 | 0.001685 | 0.002150 | 0.001473 |
| alignment_of_test.test | RUN | 0.155590 | 0.433380 | 0.719492 | 0.001814 | 0.001816 | 0.001417 |
| alignment_of_a2_test.test | RUN | 0.162103 | 0.423003 | 0.703204 | 0.001517 | 0.001932 | 0.001709 |
| aligned_storage_test.test | RUN | 0.166817 | 0.423530 | 0.648043 | 0.001751 | 0.001878 | 0.002017 |
| aligned_storage_empy_test.test | RUN | 0.196748 | 0.482924 | 0.870223 | 0.001909 | 0.002049 | 0.001993 |
| aligned_storage_a2_test.test | RUN | 0.161834 | 0.410926 | 0.637927 | 0.001974 | 0.002280 | 0.002101 |
| add_volatile_test.test | RUN | 0.360537 | 1.278953 | 3.201625 | 0.001742 | 0.002182 | 0.001581 |
| add_rvalue_reference_test.test | RUN | 0.413714 | 1.442391 | 3.810693 | 0.001702 | 0.001750 | 0.001940 |
| add_reference_test.test | RUN | 0.395186 | 1.441960 | 3.734500 | 0.001674 | 0.002120 | 0.001970 |
| add_pointer_test.test | RUN | 0.256727 | 0.797081 | 1.943700 | 0.001408 | 0.001919 | 0.001642 |
| add_lvalue_reference_test.test | RUN | 0.388032 | 1.479292 | 3.689291 | 0.001950 | 0.001670 | 0.001698 |
| add_cv_test.test | RUN | 0.382851 | 1.289513 | 3.510538 | 0.001643 | 0.001940 | 0.001764 |
| add_const_test.test | RUN | 0.363964 | 1.306231 | 3.458753 | 0.001664 | 0.001791 | 0.002074 |
| is_virtual_base_of_fail.test | COMPILE_FAIL | 0.146342 | 0.332115 | 0.526286 | — | — | — |
| is_stateless_fail.test | COMPILE_FAIL | 0.144592 | 0.344380 | 0.548596 | — | — | — |
| is_polymorphic_fail.test | COMPILE_FAIL | 0.139564 | 0.315272 | 0.512133 | — | — | — |
| is_nothrow_move_constructible_fail.test | COMPILE_FAIL | 0.142016 | 0.319415 | 0.530193 | — | — | — |
| is_nothrow_move_assignable_fail.test | COMPILE_FAIL | 0.140302 | 0.319280 | 0.490849 | — | — | — |
| is_list_constructible_fail.test | COMPILE_FAIL | 0.138750 | 0.319757 | 0.505499 | — | — | — |
| is_empty_fail.test | COMPILE_FAIL | 0.145800 | 0.327536 | 0.458726 | — | — | — |
| is_destructible_fail.test | COMPILE_FAIL | 0.136338 | 0.315268 | 0.500377 | — | — | — |
| is_default_constructible_fail.test | COMPILE_FAIL | 0.136229 | 0.316606 | 0.500140 | — | — | — |
| is_copy_constructible_fail.test | COMPILE_FAIL | 0.146745 | 0.320226 | 0.498930 | — | — | — |
| is_copy_assignable_fail.test | COMPILE_FAIL | 0.140590 | 0.324238 | 0.504789 | — | — | — |
| is_convertible_fail.test | COMPILE_FAIL | 0.143123 | 0.314675 | 0.499755 | — | — | — |
| is_convertible2_fail.test | COMPILE_FAIL | 0.141347 | 0.317158 | 0.496910 | — | — | — |
| is_constructible_fail.test | COMPILE_FAIL | 0.139734 | 0.318388 | 0.494109 | — | — | — |
| is_base_of_fail.test | COMPILE_FAIL | 0.139005 | 0.320711 | 0.503456 | — | — | — |
| is_assignable_fail.test | COMPILE_FAIL | 0.139432 | 0.313843 | 0.510007 | — | — | — |
| has_nothrow_destruct_fail.test | COMPILE_FAIL | 0.139686 | 0.311048 | 0.502357 | — | — | — |
| has_nothrow_copy_fail.test | COMPILE_FAIL | 0.141594 | 0.315221 | 0.515783 | — | — | — |
| has_nothrow_cons_fail.test | COMPILE_FAIL | 0.143025 | 0.315509 | 0.496737 | — | — | — |
| has_nothrow_assign_fail.test | COMPILE_FAIL | 0.141744 | 0.315015 | 0.499647 | — | — | — |
| common_type_fail.test | COMPILE_FAIL | 0.140588 | 0.316309 | 0.506691 | — | — | — |
| common_type2_fail.test | COMPILE_FAIL | 0.138539 | 0.322236 | 0.505222 | — | — | — |
| has_nothrow_assign_test_no_intrinsics.test | RUN | 0.229404 | 0.722706 | 1.441232 | 0.001878 | 0.002096 | 0.001962 |
| has_nothrow_constr_test_no_intrinsics.test | RUN | 0.219283 | 0.695891 | 1.408764 | 0.001527 | 0.002080 | 0.001740 |
| has_nothrow_copy_test_no_intrinsics.test | RUN | 0.221721 | 0.715051 | 1.444639 | 0.001814 | 0.001368 | 0.001703 |
| is_nothrow_move_assignable_test_no_intrinsics.test | RUN | 0.219173 | 0.682222 | 1.373328 | 0.001586 | 0.001688 | 0.001368 |
| is_nothrow_move_constructible_test_no_intrinsics.test | RUN | 0.123775 | 0.493213 | 0.878816 | 0.001502 | 0.001510 | 0.001508 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.997× | 1.000×, 0.993× | 1.008× |
| clang | 1.025× | 1.026×, 1.024× | 0.993× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| add_const_test.test | 10 | 0.001428s | 0.001351s | 0.001398s | byte equality observed |
| add_cv_test.test | 10 | 0.001397s | 0.001389s | 0.001413s | byte equality observed |
| add_lvalue_reference_test.test | 10 | 0.001418s | 0.001394s | 0.001397s | byte equality observed |
| add_pointer_test.test | 10 | 0.001413s | 0.001430s | 0.001364s | byte equality observed |
| add_reference_test.test | 10 | 0.001405s | 0.001383s | 0.001396s | byte equality observed |
| add_rvalue_reference_test.test | 10 | 0.001422s | 0.001384s | 0.001403s | byte equality observed |
| add_volatile_test.test | 10 | 0.001392s | 0.001388s | 0.001382s | byte equality observed |
| aligned_storage_a2_test.test | 10 | 0.001550s | 0.001556s | 0.001526s | byte equality observed |
| aligned_storage_empy_test.test | 10 | 0.001378s | 0.001403s | 0.001393s | byte equality observed |
| aligned_storage_test.test | 10 | 0.001526s | 0.001562s | 0.001535s | byte equality observed |
| alignment_of_a2_test.test | 10 | 0.001397s | 0.001402s | 0.001391s | byte equality observed |
| alignment_of_test.test | 10 | 0.001423s | 0.001414s | 0.001396s | byte equality observed |
| common_type_2_test.test | 10 | 0.001373s | 0.001392s | 0.001386s | byte equality observed |
| common_type_3_test.test | 10 | 0.001399s | 0.001407s | 0.001389s | byte equality observed |
| common_type_4_test.test | 10 | 0.001372s | 0.001394s | 0.001418s | byte equality observed |
| common_type_5_test.test | 10 | 0.001409s | 0.001382s | 0.001430s | byte equality observed |
| common_type_6_test.test | 10 | 0.001380s | 0.001364s | 0.001391s | byte equality observed |
| common_type_sfinae2_test.test | 10 | 0.001373s | 0.001396s | 0.001400s | byte equality observed |
| common_type_sfinae_test.test | 10 | 0.001366s | 0.001405s | 0.001382s | byte equality observed |
| common_type_test.test | 10 | 0.001392s | 0.001398s | 0.001402s | byte equality observed |
| conditional_test.test | 10 | 0.001389s | 0.001381s | 0.001390s | byte equality observed |
| conjunction_test.test | 10 | 0.001398s | 0.001399s | 0.001411s | byte equality observed |
| copy_cv_ref_test.test | 10 | 0.001403s | 0.001389s | 0.001406s | byte equality observed |
| copy_cv_test.test | 10 | 0.001402s | 0.001391s | 0.001353s | byte equality observed |
| copy_reference_test.test | 10 | 0.001395s | 0.001408s | 0.001390s | byte equality observed |
| cxx14_aliases_test.test | 10 | 0.001398s | 0.001396s | 0.001393s | byte equality observed |
| decay_test.test | 10 | 0.001426s | 0.001434s | 0.001384s | byte equality observed |
| detected_or_test.test | 10 | 0.001417s | 0.001374s | 0.001387s | byte equality observed |
| detected_test.test | 10 | 0.001385s | 0.001386s | 0.001397s | byte equality observed |
| disjunction_test.test | 10 | 0.001373s | 0.001388s | 0.001412s | byte equality observed |
| enable_if_test.test | 10 | 0.001411s | 0.001392s | 0.001387s | byte equality observed |
| extent_test.test | 10 | 0.001399s | 0.001418s | 0.001403s | byte equality observed |
| floating_point_promotion_test.test | 10 | 0.001414s | 0.001401s | 0.001382s | byte equality observed |
| function_traits_test.test | 10 | 0.001377s | 0.001392s | 0.001369s | byte equality observed |
| has_binary_classes0_test.test | 10 | 0.001380s | 0.001404s | 0.001410s | byte equality observed |
| has_binary_classes1_test.test | 10 | 0.001380s | 0.001396s | 0.001384s | byte equality observed |
| has_binary_classes2_test.test | 10 | 0.001402s | 0.001406s | 0.001386s | byte equality observed |
| has_binary_classes3_test.test | 10 | 0.001388s | 0.001370s | 0.001395s | byte equality observed |
| has_binary_classes4_test.test | 10 | 0.001384s | 0.001389s | 0.001419s | byte equality observed |
| has_binary_classes5_test.test | 10 | 0.001388s | 0.001419s | 0.001396s | byte equality observed |
| has_binary_classes6_test.test | 10 | 0.001390s | 0.001375s | 0.001389s | byte equality observed |
| has_binary_classes7_test.test | 10 | 0.001392s | 0.001378s | 0.001382s | byte equality observed |
| has_binary_classes8_test.test | 10 | 0.001405s | 0.001400s | 0.001401s | byte equality observed |
| has_binary_classes9_test.test | 10 | 0.001393s | 0.001424s | 0.001407s | byte equality observed |
| has_bit_and_assign_test.test | 10 | 0.001388s | 0.001398s | 0.001433s | byte equality observed |
| has_bit_and_test.test | 10 | 0.001392s | 0.001376s | 0.001418s | byte equality observed |
| has_bit_or_assign_test.test | 10 | 0.001378s | 0.001393s | 0.001406s | byte equality observed |
| has_bit_or_test.test | 10 | 0.001382s | 0.001395s | 0.001385s | byte equality observed |
| has_bit_xor_assign_test.test | 10 | 0.001376s | 0.001380s | 0.001390s | byte equality observed |
| has_bit_xor_test.test | 10 | 0.001394s | 0.001395s | 0.001392s | byte equality observed |
| has_complement_test.test | 10 | 0.001401s | 0.001418s | 0.001390s | byte equality observed |
| has_dereference_test.test | 10 | 0.001400s | 0.001442s | 0.001396s | byte equality observed |
| has_divides_assign_test.test | 10 | 0.001396s | 0.001390s | 0.001387s | byte equality observed |
| has_divides_test.test | 10 | 0.001384s | 0.001378s | 0.001379s | byte equality observed |
| has_equal_to_test.test | 10 | 0.001405s | 0.001375s | 0.001383s | byte equality observed |
| has_greater_equal_test.test | 10 | 0.001403s | 0.001398s | 0.001401s | byte equality observed |
| has_greater_test.test | 10 | 0.001382s | 0.001404s | 0.001411s | byte equality observed |
| has_left_shift_assign_test.test | 10 | 0.001413s | 0.001371s | 0.001395s | byte equality observed |
| has_left_shift_test.test | 10 | 0.001368s | 0.001406s | 0.001409s | byte equality observed |
| has_less_equal_test.test | 10 | 0.001398s | 0.001414s | 0.001336s | byte equality observed |
| has_less_test.test | 10 | 0.001398s | 0.001403s | 0.001402s | byte equality observed |
| has_logical_and_test.test | 10 | 0.001402s | 0.001348s | 0.001393s | byte equality observed |
| has_logical_not_test.test | 10 | 0.001388s | 0.001377s | 0.001380s | byte equality observed |
| has_logical_or_test.test | 10 | 0.001373s | 0.001390s | 0.001401s | byte equality observed |
| has_minus_assign_test.test | 10 | 0.001418s | 0.001348s | 0.001391s | byte equality observed |
| has_minus_test.test | 9 | 0.001417s | 0.001386s | 0.001372s | byte equality observed |
| has_modulus_assign_test.test | 9 | 0.001387s | 0.001414s | 0.001371s | byte equality observed |
| has_modulus_test.test | 10 | 0.001387s | 0.001381s | 0.001404s | byte equality observed |
| has_multiplies_assign_test.test | 10 | 0.001398s | 0.001381s | 0.001359s | byte equality observed |
| has_multiplies_test.test | 10 | 0.001400s | 0.001393s | 0.001365s | byte equality observed |
| has_negate_test.test | 10 | 0.001383s | 0.001343s | 0.001397s | byte equality observed |
| has_not_equal_to_test.test | 10 | 0.001384s | 0.001388s | 0.001403s | byte equality observed |
| has_nothrow_assign_test.test | 10 | 0.001406s | 0.001420s | 0.001392s | byte equality observed |
| has_nothrow_assign_test_no_intrinsics.test | 10 | 0.001422s | 0.001375s | 0.001394s | byte equality observed |
| has_nothrow_constr_test.test | 10 | 0.001401s | 0.001400s | 0.001373s | byte equality observed |
| has_nothrow_constr_test_no_intrinsics.test | 10 | 0.001400s | 0.001397s | 0.001378s | byte equality observed |
| has_nothrow_copy_test.test | 10 | 0.001425s | 0.001403s | 0.001400s | byte equality observed |
| has_nothrow_copy_test_no_intrinsics.test | 10 | 0.001399s | 0.001382s | 0.001415s | byte equality observed |
| has_nothrow_destructor_test.test | 10 | 0.001397s | 0.001380s | 0.001399s | byte equality observed |
| has_operator_new_test.test | 10 | 0.001402s | 0.001411s | 0.001379s | byte equality observed |
| has_plus_assign_test.test | 10 | 0.001387s | 0.001439s | 0.001384s | byte equality observed |
| has_plus_test.test | 10 | 0.001393s | 0.001396s | 0.001391s | byte equality observed |
| has_post_decrement_test.test | 10 | 0.001394s | 0.001406s | 0.001419s | byte equality observed |
| has_post_increment_test.test | 10 | 0.001401s | 0.001409s | 0.001376s | byte equality observed |
| has_postfix_classes0_test.test | 10 | 0.001388s | 0.001392s | 0.001377s | byte equality observed |
| has_postfix_classes1_test.test | 10 | 0.001392s | 0.001407s | 0.001392s | byte equality observed |
| has_postfix_classes2_test.test | 10 | 0.001392s | 0.001389s | 0.001397s | byte equality observed |
| has_postfix_classes3_test.test | 10 | 0.001413s | 0.001393s | 0.001416s | byte equality observed |
| has_pre_decrement_test.test | 10 | 0.001411s | 0.001427s | 0.001385s | byte equality observed |
| has_pre_increment_test.test | 10 | 0.001396s | 0.001391s | 0.001401s | byte equality observed |
| has_prefix_classes0_test.test | 10 | 0.001385s | 0.001372s | 0.001399s | byte equality observed |
| has_prefix_classes1_test.test | 10 | 0.001420s | 0.001398s | 0.001393s | byte equality observed |
| has_prefix_classes2_test.test | 10 | 0.001400s | 0.001379s | 0.001386s | byte equality observed |
| has_prefix_classes3_test.test | 10 | 0.001384s | 0.001374s | 0.001379s | byte equality observed |
| has_right_shift_assign_test.test | 10 | 0.001390s | 0.001412s | 0.001392s | byte equality observed |
| has_right_shift_test.test | 10 | 0.001389s | 0.001380s | 0.001391s | byte equality observed |
| has_trivial_assign_test.test | 10 | 0.001466s | 0.001490s | 0.001472s | byte equality observed |
| has_trivial_constr_test.test | 10 | 0.001470s | 0.001469s | 0.001467s | native test oracle; output varies |
| has_trivial_copy_test.test | 10 | 0.001481s | 0.001493s | 0.001559s | native test oracle; output varies |
| has_trivial_destructor_test.test | 10 | 0.001410s | 0.001391s | 0.001409s | byte equality observed |
| has_trivial_move_assign_test.test | 10 | 0.001392s | 0.001395s | 0.001390s | byte equality observed |
| has_trivial_move_constructor_test.test | 10 | 0.001390s | 0.001413s | 0.001388s | byte equality observed |
| has_unary_minus_test.test | 10 | 0.001381s | 0.001400s | 0.001396s | byte equality observed |
| has_unary_plus_test.test | 10 | 0.001410s | 0.001411s | 0.001379s | byte equality observed |
| has_virtual_destructor_test.test | 10 | 0.001395s | 0.001407s | 0.001377s | byte equality observed |
| integral_constant_test.test | 10 | 0.000645s | 0.000639s | 0.001360s | byte equality observed |
| is_abstract_test.test | 10 | 0.001394s | 0.001378s | 0.001367s | byte equality observed |
| is_arithmetic_test.test | 10 | 0.001404s | 0.001415s | 0.001389s | byte equality observed |
| is_array_test.test | 10 | 0.001383s | 0.001400s | 0.001388s | byte equality observed |
| is_assignable_test.test | 10 | 0.001421s | 0.001407s | 0.001402s | byte equality observed |
| is_base_and_derived_test.test | 10 | 0.001390s | 0.001403s | 0.001373s | byte equality observed |
| is_base_of_test.test | 10 | 0.001399s | 0.001351s | 0.001406s | byte equality observed |
| is_bounded_array_test.test | 10 | 0.001386s | 0.001406s | 0.001397s | byte equality observed |
| is_class_test.test | 10 | 0.001395s | 0.001419s | 0.001402s | byte equality observed |
| is_complete_test.test | 10 | 0.001391s | 0.001400s | 0.001367s | byte equality observed |
| is_complex_test.test | 10 | 0.001392s | 0.001366s | 0.001393s | byte equality observed |
| is_compound_test.test | 10 | 0.001368s | 0.001373s | 0.001392s | byte equality observed |
| is_const_test.test | 10 | 0.001390s | 0.001385s | 0.001383s | byte equality observed |
| is_constructible_test.test | 10 | 0.001396s | 0.001385s | 0.001394s | byte equality observed |
| is_convertible_test.test | 10 | 0.001383s | 0.001421s | 0.001410s | byte equality observed |
| is_copy_assignable_test.test | 10 | 0.001379s | 0.001385s | 0.001388s | byte equality observed |
| is_copy_constructible_test.test | 10 | 0.001405s | 0.001389s | 0.001397s | byte equality observed |
| is_default_constr_test.test | 10 | 0.001399s | 0.001414s | 0.001420s | byte equality observed |
| is_destructible_test.test | 10 | 0.001386s | 0.001398s | 0.001398s | byte equality observed |
| is_detected_exact_test.test | 10 | 0.001399s | 0.001409s | 0.001349s | byte equality observed |
| is_detected_test.test | 9 | 0.001393s | 0.001366s | 0.001387s | byte equality observed |
| is_empty_test.test | 10 | 0.001372s | 0.001383s | 0.001392s | byte equality observed |
| is_enum_test.test | 10 | 0.001373s | 0.001406s | 0.001379s | byte equality observed |
| is_final_test.test | 10 | 0.001401s | 0.001418s | 0.001375s | byte equality observed |
| is_float_test.test | 10 | 0.001396s | 0.001420s | 0.001373s | byte equality observed |
| is_floating_point_test.test | 10 | 0.001393s | 0.001386s | 0.001407s | byte equality observed |
| is_function_test.test | 10 | 0.001377s | 0.001393s | 0.001386s | byte equality observed |
| is_fundamental_test.test | 10 | 0.001407s | 0.001397s | 0.001407s | byte equality observed |
| is_integral_test.test | 10 | 0.001398s | 0.001410s | 0.001388s | byte equality observed |
| is_list_constructible_test.test | 10 | 0.001398s | 0.001411s | 0.001377s | byte equality observed |
| is_lvalue_reference_test.test | 10 | 0.001395s | 0.001404s | 0.001404s | byte equality observed |
| is_member_func_test.test | 10 | 0.001381s | 0.001402s | 0.001387s | byte equality observed |
| is_member_obj_test.test | 10 | 0.001377s | 0.001422s | 0.001398s | byte equality observed |
| is_member_pointer_test.test | 10 | 0.001401s | 0.001409s | 0.001387s | byte equality observed |
| is_noncopyable_test.test | 10 | 0.001404s | 0.001396s | 0.001401s | byte equality observed |
| is_nothrow_move_assignable_test.test | 10 | 0.001406s | 0.001380s | 0.001397s | byte equality observed |
| is_nothrow_move_assignable_test_no_intrinsics.test | 10 | 0.001385s | 0.001403s | 0.001372s | byte equality observed |
| is_nothrow_move_constructible_test.test | 10 | 0.001395s | 0.001403s | 0.001369s | byte equality observed |
| is_nothrow_move_constructible_test_no_intrinsics.test | 10 | 0.001409s | 0.001390s | 0.001372s | byte equality observed |
| is_nothrow_swappable_test.test | 10 | 0.001408s | 0.001414s | 0.001382s | byte equality observed |
| is_object_test.test | 10 | 0.001380s | 0.001394s | 0.001361s | byte equality observed |
| is_pod_test.test | 10 | 0.001407s | 0.001410s | 0.001366s | byte equality observed |
| is_pointer_test.test | 10 | 0.001371s | 0.001408s | 0.001390s | byte equality observed |
| is_polymorphic_test.test | 10 | 0.001377s | 0.001391s | 0.001406s | byte equality observed |
| is_reference_test.test | 10 | 0.001424s | 0.001412s | 0.001394s | byte equality observed |
| is_rvalue_reference_test.test | 10 | 0.001425s | 0.001380s | 0.001415s | byte equality observed |
| is_same_test.test | 10 | 0.001434s | 0.001422s | 0.001372s | byte equality observed |
| is_scalar_test.test | 10 | 0.001394s | 0.001406s | 0.001387s | byte equality observed |
| is_scoped_enum_test.test | 10 | 0.001403s | 0.001407s | 0.001387s | byte equality observed |
| is_signed_test.test | 10 | 0.001403s | 0.001400s | 0.001399s | byte equality observed |
| is_stateless_test.test | 10 | 0.001408s | 0.001388s | 0.001391s | byte equality observed |
| is_swappable_test.test | 10 | 0.001396s | 0.001415s | 0.001425s | byte equality observed |
| is_trivially_copyable_test.test | 10 | 0.001435s | 0.001420s | 0.001421s | byte equality observed |
| is_unbounded_array_test.test | 10 | 0.001407s | 0.001399s | 0.001401s | byte equality observed |
| is_union_test.test | 10 | 0.001394s | 0.001426s | 0.001407s | byte equality observed |
| is_unscoped_enum_test.test | 10 | 0.001392s | 0.001372s | 0.001407s | byte equality observed |
| is_unsigned_test.test | 8 | 0.001390s | 0.001410s | 0.001400s | byte equality observed |
| is_virtual_base_of_test.test | 10 | 0.001408s | 0.001386s | 0.001420s | byte equality observed |
| is_void_test.test | 10 | 0.001401s | 0.001421s | 0.001379s | byte equality observed |
| is_volatile_test.test | 10 | 0.001405s | 0.001422s | 0.001404s | byte equality observed |
| make_signed_test.test | 9 | 0.001407s | 0.001409s | 0.001426s | byte equality observed |
| make_unsigned_test.test | 10 | 0.001433s | 0.001396s | 0.001371s | byte equality observed |
| make_void_test.test | 10 | 0.001449s | 0.001428s | 0.001390s | byte equality observed |
| mpl_interop_test1.test | 10 | 0.000644s | 0.000651s | 0.001388s | byte equality observed |
| mpl_interop_test2.test | 10 | 0.000644s | 0.000653s | 0.001384s | byte equality observed |
| mpl_interop_test3.test | 10 | 0.000654s | 0.000651s | 0.001422s | byte equality observed |
| negation_test.test | 10 | 0.001460s | 0.001470s | 0.001381s | byte equality observed |
| promote_basic_test.test | 9 | 0.000637s | 0.000656s | 0.001389s | byte equality observed |
| promote_enum_msvc_bug_test.test | 10 | 0.000650s | 0.000649s | 0.001389s | byte equality observed |
| promote_enum_test.test | 10 | 0.000639s | 0.000660s | 0.001403s | byte equality observed |
| promote_mpl_test.test | 10 | 0.000659s | 0.000646s | 0.001390s | byte equality observed |
| rank_test.test | 10 | 0.001439s | 0.001411s | 0.001381s | byte equality observed |
| remove_all_extents_test.test | 10 | 0.001432s | 0.001380s | 0.001363s | byte equality observed |
| remove_bounds_test.test | 10 | 0.001401s | 0.001398s | 0.001381s | byte equality observed |
| remove_const_test.test | 10 | 0.001408s | 0.001392s | 0.001384s | byte equality observed |
| remove_cv_ref_test.test | 10 | 0.001403s | 0.001446s | 0.001379s | byte equality observed |
| remove_cv_test.test | 10 | 0.001400s | 0.001395s | 0.001392s | byte equality observed |
| remove_extent_test.test | 10 | 0.001400s | 0.001366s | 0.001374s | byte equality observed |
| remove_pointer_test.test | 10 | 0.001402s | 0.001437s | 0.001382s | byte equality observed |
| remove_reference_test.test | 10 | 0.001385s | 0.001393s | 0.001391s | byte equality observed |
| remove_volatile_test.test | 10 | 0.001389s | 0.001398s | 0.001416s | byte equality observed |
| tricky_abstract_type_test.test | 10 | 0.001413s | 0.001392s | 0.001412s | byte equality observed |
| tricky_add_pointer_test.test | 10 | 0.001404s | 0.001391s | 0.001407s | byte equality observed |
| tricky_function_type_test.test | 10 | 0.001404s | 0.001388s | 0.001416s | byte equality observed |
| tricky_incomplete_type_test.test | 10 | 0.001377s | 0.001356s | 0.001392s | byte equality observed |
| tricky_is_enum_test.test | 10 | 0.001399s | 0.001379s | 0.001414s | byte equality observed |
| tricky_partial_spec_test.test | 10 | 0.001414s | 0.001404s | 0.001429s | byte equality observed |
| tricky_rvalue_test.test | 10 | 0.001377s | 0.001378s | 0.001392s | byte equality observed |
| type_identity_test.test | 9 | 0.001437s | 0.001428s | 0.001403s | byte equality observed |
| type_traits_test.test | 10 | 0.000656s | 0.000638s | 0.001396s | byte equality observed |
| type_with_alignment_test.test | 10 | 0.001583s | 0.001571s | 0.001560s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
