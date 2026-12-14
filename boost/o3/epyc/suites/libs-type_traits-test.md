# libs/type_traits/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| type_with_alignment_test.test | RUN | 0.162905 | 0.448069 | 0.779447 | 0.002082 | 0.001814 | 0.002056 |
| type_traits_test.test | RUN | 0.226348 | 0.465194 | 0.781813 | 0.000687 | 0.000765 | 0.001997 |
| type_identity_test.test | RUN | 0.454722 | 1.735341 | 4.544074 | 0.001793 | 0.002079 | 0.001928 |
| tricky_rvalue_test.test | RUN | 0.150664 | 0.360831 | 0.611981 | 0.001761 | 0.001854 | 0.001812 |
| tricky_partial_spec_test.test | RUN | 0.188755 | 0.525193 | 0.957868 | 0.001692 | 0.002027 | 0.002037 |
| tricky_is_enum_test.test | RUN | 0.143131 | 0.330293 | 0.555926 | 0.001865 | 0.001756 | 0.002008 |
| tricky_incomplete_type_test.test | RUN | 0.248350 | 0.525493 | 0.969467 | 0.001628 | 0.001707 | 0.002018 |
| tricky_function_type_test.test | RUN | 0.200899 | 0.573919 | 1.075423 | 0.001928 | 0.001686 | 0.001846 |
| tricky_add_pointer_test.test | RUN | 0.300754 | 1.037269 | 2.529947 | 0.001803 | 0.002013 | 0.001978 |
| tricky_abstract_type_test.test | RUN | 0.155887 | 0.359981 | 0.581182 | 0.001727 | 0.001810 | 0.001945 |
| remove_volatile_test.test | RUN | 0.412287 | 1.498366 | 3.886229 | 0.001915 | 0.001723 | 0.002006 |
| remove_reference_test.test | RUN | 0.426624 | 1.492055 | 4.114766 | 0.001808 | 0.001653 | 0.001924 |
| remove_pointer_test.test | RUN | 0.440066 | 1.547580 | 4.322336 | 0.001728 | 0.001912 | 0.001801 |
| remove_extent_test.test | RUN | 0.438118 | 1.563298 | 4.168016 | 0.001576 | 0.002026 | 0.002028 |
| remove_cv_test.test | RUN | 0.430796 | 1.573010 | 4.160267 | 0.001952 | 0.001764 | 0.002012 |
| remove_cv_ref_test.test | RUN | 0.903247 | 3.613305 | 10.072652 | 0.001649 | 0.001802 | 0.001856 |
| remove_const_test.test | RUN | 0.406054 | 1.410605 | 3.961744 | 0.001726 | 0.001928 | 0.001964 |
| remove_bounds_test.test | RUN | 0.420246 | 1.589210 | 4.169915 | 0.001690 | 0.001963 | 0.002042 |
| remove_all_extents_test.test | RUN | 0.426862 | 1.546333 | 4.054402 | 0.001786 | 0.001863 | 0.001882 |
| rank_test.test | RUN | 0.156369 | 0.365688 | 0.619599 | 0.001745 | 0.002036 | 0.001801 |
| promote_mpl_test.test | RUN | 0.129546 | 0.328506 | 0.405642 | 0.000752 | 0.000707 | 0.001971 |
| promote_enum_test.test | RUN | 0.031350 | 0.082127 | 0.101340 | 0.000851 | 0.000824 | 0.001678 |
| promote_enum_msvc_bug_test.test | RUN | 0.026490 | 0.066282 | 0.081499 | 0.000741 | 0.000677 | 0.001633 |
| promote_basic_test.test | RUN | 0.035929 | 0.089401 | 0.096531 | 0.000702 | 0.000786 | 0.002095 |
| negation_test.test | RUN | 0.143518 | 0.327289 | 0.492692 | 0.001733 | 0.001709 | 0.001954 |
| mpl_interop_test3.test | RUN | 0.120559 | 0.311360 | 0.347957 | 0.000725 | 0.000734 | 0.001657 |
| mpl_interop_test2.test | RUN | 0.045242 | 0.087911 | 0.081515 | 0.000702 | 0.000699 | 0.001658 |
| mpl_interop_test1.test | RUN | 0.024125 | 0.061724 | 0.064289 | 0.000746 | 0.000801 | 0.002006 |
| make_void_test.test | RUN | 0.156164 | 0.356344 | 0.604110 | 0.001738 | 0.001989 | 0.001976 |
| make_unsigned_test.test | RUN | 0.183853 | 0.477211 | 0.860645 | 0.001838 | 0.001827 | 0.001980 |
| make_signed_test.test | RUN | 0.182238 | 0.470789 | 0.841750 | 0.001764 | 0.001620 | 0.001967 |
| is_volatile_test.test | RUN | 0.157883 | 0.408153 | 0.675324 | 0.001564 | 0.002006 | 0.001637 |
| is_void_test.test | RUN | 0.155110 | 0.370905 | 0.669770 | 0.001894 | 0.002031 | 0.002008 |
| is_virtual_base_of_test.test | RUN | 0.179841 | 0.477044 | 0.903219 | 0.001884 | 0.001764 | 0.001972 |
| is_unsigned_test.test | RUN | 0.159636 | 0.385971 | 0.657085 | 0.001706 | 0.001694 | 0.001847 |
| is_unscoped_enum_test.test | RUN | 0.155640 | 0.347083 | 0.586566 | 0.001564 | 0.001604 | 0.001916 |
| is_union_test.test | RUN | 0.171406 | 0.451041 | 0.814695 | 0.001674 | 0.001990 | 0.002040 |
| is_unbounded_array_test.test | RUN | 0.152297 | 0.370197 | 0.628339 | 0.001696 | 0.001854 | 0.001946 |
| is_trivially_copyable_test.test | RUN | 0.258803 | 0.805318 | 1.652101 | 0.001643 | 0.002101 | 0.002038 |
| is_swappable_test.test | RUN | 0.205541 | 0.607768 | 1.204822 | 0.001619 | 0.001966 | 0.001797 |
| is_stateless_test.test | RUN | 0.234044 | 0.679574 | 1.396520 | 0.001678 | 0.001873 | 0.001900 |
| is_signed_test.test | RUN | 0.159857 | 0.385470 | 0.657743 | 0.001774 | 0.002083 | 0.001890 |
| is_scoped_enum_test.test | RUN | 0.158761 | 0.343421 | 0.560557 | 0.001680 | 0.001807 | 0.001982 |
| is_scalar_test.test | RUN | 0.202846 | 0.627111 | 1.242394 | 0.001840 | 0.001928 | 0.001742 |
| is_same_test.test | RUN | 0.153274 | 0.364548 | 0.609083 | 0.001666 | 0.001956 | 0.001952 |
| is_rvalue_reference_test.test | RUN | 0.161197 | 0.418866 | 0.687159 | 0.001840 | 0.001843 | 0.002074 |
| is_reference_test.test | RUN | 0.165866 | 0.420867 | 0.747052 | 0.001686 | 0.001864 | 0.001938 |
| is_polymorphic_test.test | RUN | 0.165484 | 0.442852 | 0.776274 | 0.001850 | 0.002096 | 0.001910 |
| is_pointer_test.test | RUN | 0.166843 | 0.432492 | 0.751242 | 0.001896 | 0.001948 | 0.002044 |
| is_pod_test.test | RUN | 0.223435 | 0.718438 | 1.470354 | 0.001673 | 0.001978 | 0.002008 |
| is_object_test.test | RUN | 0.155242 | 0.357701 | 0.606390 | 0.001671 | 0.002012 | 0.001884 |
| is_nothrow_swappable_test.test | RUN | 0.228727 | 0.666826 | 1.305699 | 0.001899 | 0.001891 | 0.001954 |
| is_nothrow_move_constructible_test.test | RUN | 0.223113 | 0.690551 | 1.361207 | 0.001492 | 0.001761 | 0.001874 |
| is_nothrow_move_assignable_test.test | RUN | 0.212540 | 0.692986 | 1.390219 | 0.001655 | 0.001921 | 0.001768 |
| is_noncopyable_test.test | RUN | 0.158763 | 0.360300 | 0.625997 | 0.001544 | 0.001529 | 0.001730 |
| is_member_pointer_test.test | RUN | 0.155670 | 0.373489 | 0.621636 | 0.001792 | 0.001715 | 0.002024 |
| is_member_obj_test.test | RUN | 0.157561 | 0.386600 | 0.654662 | 0.001825 | 0.001780 | 0.001704 |
| is_member_func_test.test | RUN | 0.158982 | 0.400284 | 0.676723 | 0.001734 | 0.001803 | 0.001665 |
| is_lvalue_reference_test.test | RUN | 0.160627 | 0.419398 | 0.783111 | 0.001780 | 0.001638 | 0.002106 |
| is_list_constructible_test.test | RUN | 0.191379 | 0.504402 | 0.865207 | 0.001883 | 0.001960 | 0.001991 |
| is_integral_test.test | RUN | 0.194082 | 0.631866 | 1.143317 | 0.001732 | 0.001821 | 0.002044 |
| is_fundamental_test.test | RUN | 0.196226 | 0.623035 | 1.221865 | 0.001726 | 0.001946 | 0.002072 |
| is_function_test.test | RUN | 0.159529 | 0.398336 | 0.688518 | 0.001830 | 0.001460 | 0.001996 |
| is_floating_point_test.test | RUN | 0.164702 | 0.435879 | 0.763637 | 0.001894 | 0.001954 | 0.002007 |
| is_float_test.test | RUN | 0.165380 | 0.428620 | 0.733132 | 0.001603 | 0.002015 | 0.001888 |
| is_final_test.test | RUN | 0.162297 | 0.460069 | 0.755564 | 0.001327 | 0.002047 | 0.001770 |
| is_enum_test.test | RUN | 0.149814 | 0.378894 | 0.584642 | 0.001830 | 0.001846 | 0.001728 |
| is_empty_test.test | RUN | 0.160444 | 0.398623 | 0.716561 | 0.001846 | 0.001928 | 0.001866 |
| is_detected_test.test | RUN | 0.147702 | 0.338508 | 0.549915 | 0.001268 | 0.001863 | 0.002020 |
| is_detected_exact_test.test | RUN | 0.146021 | 0.358717 | 0.500020 | 0.001934 | 0.001987 | 0.002048 |
| is_destructible_test.test | RUN | 0.215471 | 0.700071 | 1.366114 | 0.001758 | 0.002114 | 0.002021 |
| is_default_constr_test.test | RUN | 0.215461 | 0.709236 | 1.351883 | 0.002006 | 0.001938 | 0.002076 |
| is_copy_constructible_test.test | RUN | 0.226236 | 0.746286 | 1.515476 | 0.001512 | 0.001976 | 0.002032 |
| is_copy_assignable_test.test | RUN | 0.230220 | 0.723229 | 1.491311 | 0.001726 | 0.001866 | 0.002018 |
| is_convertible_test.test | RUN | 0.223733 | 0.646090 | 1.158334 | 0.001706 | 0.002148 | 0.001759 |
| is_constructible_test.test | RUN | 0.173672 | 0.480999 | 0.866546 | 0.001872 | 0.001722 | 0.001676 |
| is_const_test.test | RUN | 0.157322 | 0.419914 | 0.699425 | 0.001585 | 0.001678 | 0.001588 |
| is_compound_test.test | RUN | 0.146961 | 0.343482 | 0.550177 | 0.001844 | 0.001729 | 0.001932 |
| is_complex_test.test | RUN | 0.200466 | 0.452638 | 0.784670 | 0.001704 | 0.002112 | 0.001742 |
| is_complete_test.test | RUN | 0.176532 | 0.485647 | 0.885014 | 0.001737 | 0.001822 | 0.001833 |
| is_class_test.test | RUN | 0.163094 | 0.420017 | 0.766277 | 0.001807 | 0.001675 | 0.001634 |
| is_bounded_array_test.test | RUN | 0.153060 | 0.378791 | 0.629976 | 0.001702 | 0.001803 | 0.001772 |
| is_base_of_test.test | RUN | 0.165275 | 0.416840 | 0.748440 | 0.001718 | 0.001774 | 0.001582 |
| is_base_and_derived_test.test | RUN | 0.160454 | 0.406333 | 0.738700 | 0.001727 | 0.001967 | 0.001860 |
| is_assignable_test.test | RUN | 0.194124 | 0.580685 | 1.121170 | 0.001352 | 0.002008 | 0.001771 |
| is_array_test.test | RUN | 0.155131 | 0.405010 | 0.684350 | 0.001824 | 0.001776 | 0.001813 |
| is_arithmetic_test.test | RUN | 0.200062 | 0.618118 | 1.173409 | 0.001680 | 0.002022 | 0.002023 |
| is_abstract_test.test | RUN | 0.375317 | 1.659854 | 3.868677 | 0.001871 | 0.001838 | 0.001977 |
| integral_constant_test.test | RUN | 0.027127 | 0.061687 | 0.070142 | 0.000835 | 0.000828 | 0.001604 |
| has_virtual_destructor_test.test | RUN | 0.172285 | 0.471902 | 0.870654 | 0.001904 | 0.001982 | 0.002036 |
| has_unary_plus_test.test | RUN | 0.335016 | 1.879698 | 2.910600 | 0.001849 | 0.002050 | 0.002094 |
| has_unary_minus_test.test | RUN | 0.341582 | 1.821946 | 2.900609 | 0.001799 | 0.001718 | 0.001998 |
| has_trivial_move_constructor_test.test | RUN | 0.231638 | 0.717441 | 1.446733 | 0.001772 | 0.001682 | 0.001895 |
| has_trivial_move_assign_test.test | RUN | 0.221361 | 0.660287 | 1.355228 | 0.001735 | 0.001572 | 0.002045 |
| has_trivial_destructor_test.test | RUN | 0.223704 | 0.634544 | 1.409979 | 0.001838 | 0.001642 | 0.002106 |
| has_trivial_copy_test.test | RUN | 0.228511 | 0.755114 | 1.564613 | 0.002106 | 0.002198 | 0.002167 |
| has_trivial_constr_test.test | RUN | 0.227228 | 0.736976 | 1.488375 | 0.001694 | 0.002076 | 0.002142 |
| has_trivial_assign_test.test | RUN | 0.225413 | 0.733153 | 1.481631 | 0.001931 | 0.001956 | 0.002102 |
| has_right_shift_test.test | RUN | 0.349402 | 1.384006 | 3.182068 | 0.002012 | 0.002041 | 0.001964 |
| has_right_shift_assign_test.test | RUN | 0.328931 | 1.296636 | 2.981298 | 0.001852 | 0.001963 | 0.002093 |
| has_prefix_classes3_test.test | RUN | 0.239548 | 0.739012 | 1.581514 | 0.001820 | 0.002077 | 0.001972 |
| has_prefix_classes2_test.test | RUN | 0.245194 | 0.755994 | 1.512153 | 0.001803 | 0.002086 | 0.001932 |
| has_prefix_classes1_test.test | RUN | 0.244197 | 0.743389 | 1.487044 | 0.001462 | 0.002080 | 0.001939 |
| has_prefix_classes0_test.test | RUN | 0.242231 | 0.755981 | 1.541016 | 0.001786 | 0.002026 | 0.002032 |
| has_pre_increment_test.test | RUN | 0.332757 | 1.861580 | 2.915795 | 0.001904 | 0.001907 | 0.001761 |
| has_pre_decrement_test.test | RUN | 0.335205 | 1.814933 | 2.975819 | 0.001589 | 0.002068 | 0.001994 |
| has_postfix_classes3_test.test | RUN | 0.242049 | 0.756460 | 1.566879 | 0.001839 | 0.001718 | 0.001648 |
| has_postfix_classes2_test.test | RUN | 0.239388 | 0.714231 | 1.580512 | 0.001807 | 0.001898 | 0.001869 |
| has_postfix_classes1_test.test | RUN | 0.236532 | 0.707595 | 1.547764 | 0.001787 | 0.002226 | 0.001576 |
| has_postfix_classes0_test.test | RUN | 0.243177 | 0.785405 | 1.519477 | 0.001710 | 0.002038 | 0.001690 |
| has_post_increment_test.test | RUN | 0.326703 | 1.896637 | 3.005777 | 0.001822 | 0.001878 | 0.001799 |
| has_post_decrement_test.test | RUN | 0.324414 | 1.844839 | 2.976268 | 0.001718 | 0.002078 | 0.002053 |
| has_plus_test.test | RUN | 0.332925 | 1.257827 | 2.997812 | 0.001840 | 0.001764 | 0.001815 |
| has_plus_assign_test.test | RUN | 0.341360 | 1.274901 | 3.025802 | 0.001671 | 0.001768 | 0.002088 |
| has_operator_new_test.test | RUN | 0.218788 | 0.685128 | 1.367232 | 0.001818 | 0.001817 | 0.002030 |
| has_nothrow_destructor_test.test | RUN | 0.230186 | 0.738382 | 1.517485 | 0.001587 | 0.001988 | 0.001970 |
| has_nothrow_copy_test.test | RUN | 0.224823 | 0.720166 | 1.453050 | 0.001919 | 0.001709 | 0.001610 |
| has_nothrow_constr_test.test | RUN | 0.219127 | 0.700880 | 1.390692 | 0.001733 | 0.001792 | 0.001698 |
| has_nothrow_assign_test.test | RUN | 0.219538 | 0.707454 | 1.396885 | 0.001884 | 0.002026 | 0.001842 |
| has_not_equal_to_test.test | RUN | 0.341342 | 1.818926 | 3.039665 | 0.001371 | 0.001714 | 0.001980 |
| has_negate_test.test | RUN | 0.326271 | 1.292973 | 2.907845 | 0.001636 | 0.001775 | 0.001871 |
| has_multiplies_test.test | RUN | 0.331704 | 1.257383 | 2.909928 | 0.001563 | 0.001361 | 0.001834 |
| has_multiplies_assign_test.test | RUN | 0.340687 | 1.247676 | 3.002356 | 0.001892 | 0.001988 | 0.002072 |
| has_modulus_test.test | RUN | 0.331366 | 1.243570 | 3.015321 | 0.001900 | 0.001906 | 0.001994 |
| has_modulus_assign_test.test | RUN | 0.336459 | 1.243585 | 2.972961 | 0.001921 | 0.001634 | 0.002005 |
| has_minus_test.test | RUN | 0.342577 | 1.316651 | 3.025865 | 0.001788 | 0.001822 | 0.001908 |
| has_minus_assign_test.test | RUN | 0.347395 | 1.271281 | 2.975274 | 0.001940 | 0.001877 | 0.002001 |
| has_logical_or_test.test | RUN | 0.340300 | 1.244255 | 2.994952 | 0.001897 | 0.001746 | 0.001971 |
| has_logical_not_test.test | RUN | 0.333870 | 1.215254 | 2.867848 | 0.001822 | 0.001934 | 0.002028 |
| has_logical_and_test.test | RUN | 0.329059 | 1.301250 | 3.019368 | 0.001624 | 0.001841 | 0.001971 |
| has_less_test.test | RUN | 0.338487 | 1.770302 | 2.999901 | 0.001689 | 0.001944 | 0.001941 |
| has_less_equal_test.test | RUN | 0.338072 | 1.806316 | 2.946229 | 0.001802 | 0.001806 | 0.002025 |
| has_left_shift_test.test | RUN | 0.367793 | 1.609214 | 3.699254 | 0.001798 | 0.001948 | 0.001861 |
| has_left_shift_assign_test.test | RUN | 0.331819 | 1.234790 | 2.990552 | 0.001692 | 0.001591 | 0.001798 |
| has_greater_test.test | RUN | 0.345673 | 1.773006 | 2.986177 | 0.001688 | 0.001982 | 0.001880 |
| has_greater_equal_test.test | RUN | 0.346609 | 1.809030 | 2.985103 | 0.001714 | 0.001770 | 0.001963 |
| has_equal_to_test.test | RUN | 0.326195 | 1.785125 | 3.011485 | 0.001700 | 0.001758 | 0.001876 |
| has_divides_test.test | RUN | 0.323538 | 1.234503 | 2.982581 | 0.001963 | 0.001982 | 0.001976 |
| has_divides_assign_test.test | RUN | 0.339084 | 1.320168 | 2.987903 | 0.002000 | 0.001948 | 0.001970 |
| has_dereference_test.test | RUN | 0.335131 | 1.242533 | 2.887591 | 0.001714 | 0.002160 | 0.002032 |
| has_complement_test.test | RUN | 0.322942 | 1.805465 | 2.978827 | 0.001950 | 0.001907 | 0.001839 |
| has_bit_xor_test.test | RUN | 0.331720 | 1.268269 | 3.031710 | 0.001755 | 0.001775 | 0.001852 |
| has_bit_xor_assign_test.test | RUN | 0.340660 | 1.299105 | 2.899895 | 0.001980 | 0.001976 | 0.002009 |
| has_bit_or_test.test | RUN | 0.338856 | 1.301867 | 2.993346 | 0.001482 | 0.002012 | 0.002028 |
| has_bit_or_assign_test.test | RUN | 0.338581 | 1.276098 | 2.976533 | 0.001604 | 0.001970 | 0.001832 |
| has_bit_and_test.test | RUN | 0.330465 | 1.300624 | 2.979220 | 0.001878 | 0.001978 | 0.001774 |
| has_bit_and_assign_test.test | RUN | 0.337701 | 1.295561 | 2.944147 | 0.001966 | 0.001948 | 0.001606 |
| has_binary_classes9_test.test | RUN | 0.372304 | 1.484868 | 3.311537 | 0.001926 | 0.001827 | 0.002032 |
| has_binary_classes8_test.test | RUN | 0.370182 | 1.496435 | 3.248701 | 0.001934 | 0.001906 | 0.001965 |
| has_binary_classes7_test.test | RUN | 0.365047 | 1.489444 | 3.281957 | 0.001683 | 0.001754 | 0.002052 |
| has_binary_classes6_test.test | RUN | 0.361092 | 1.395028 | 3.262918 | 0.001940 | 0.001784 | 0.001822 |
| has_binary_classes5_test.test | RUN | 0.371622 | 1.488111 | 3.226110 | 0.002012 | 0.002105 | 0.002042 |
| has_binary_classes4_test.test | RUN | 0.374249 | 1.480234 | 3.304698 | 0.001876 | 0.001946 | 0.001890 |
| has_binary_classes3_test.test | RUN | 0.365579 | 1.474808 | 3.238008 | 0.001992 | 0.001712 | 0.002066 |
| has_binary_classes2_test.test | RUN | 0.370235 | 1.474668 | 3.253655 | 0.002072 | 0.001789 | 0.001995 |
| has_binary_classes1_test.test | RUN | 0.368677 | 1.520696 | 3.234039 | 0.001665 | 0.001714 | 0.001993 |
| has_binary_classes0_test.test | RUN | 0.370309 | 1.519619 | 3.236942 | 0.001900 | 0.001813 | 0.002032 |
| function_traits_test.test | RUN | 0.169910 | 0.395885 | 0.723023 | 0.001812 | 0.001734 | 0.001910 |
| floating_point_promotion_test.test | RUN | 0.155457 | 0.386433 | 0.672600 | 0.002050 | 0.001829 | 0.001782 |
| extent_test.test | RUN | 0.166235 | 0.401623 | 0.722061 | 0.001870 | 0.001777 | 0.001675 |
| enable_if_test.test | RUN | 0.151157 | 0.327246 | 0.529543 | 0.001732 | 0.001713 | 0.001844 |
| disjunction_test.test | RUN | 0.152896 | 0.363290 | 0.594106 | 0.001754 | 0.001670 | 0.001923 |
| detected_test.test | RUN | 0.147402 | 0.324983 | 0.530543 | 0.001819 | 0.001852 | 0.001886 |
| detected_or_test.test | RUN | 0.150910 | 0.338140 | 0.569482 | 0.001919 | 0.001864 | 0.001846 |
| decay_test.test | RUN | 0.402583 | 1.464237 | 3.499876 | 0.001695 | 0.001813 | 0.001755 |
| cxx14_aliases_test.test | RUN | 0.248163 | 0.517858 | 0.883827 | 0.001788 | 0.002026 | 0.001664 |
| copy_reference_test.test | RUN | 0.152891 | 0.357987 | 0.585993 | 0.001854 | 0.001848 | 0.001904 |
| copy_cv_test.test | RUN | 0.161283 | 0.356591 | 0.615076 | 0.001876 | 0.001869 | 0.001890 |
| copy_cv_ref_test.test | RUN | 0.222218 | 0.655578 | 1.479126 | 0.001678 | 0.001541 | 0.002016 |
| conjunction_test.test | RUN | 0.151868 | 0.360226 | 0.567905 | 0.001932 | 0.001718 | 0.001727 |
| conditional_test.test | RUN | 0.152053 | 0.336804 | 0.535812 | 0.001672 | 0.001508 | 0.001793 |
| common_type_test.test | RUN | 0.199690 | 0.545923 | 1.102248 | 0.001862 | 0.001779 | 0.002028 |
| common_type_sfinae_test.test | RUN | 0.150845 | 0.323920 | 0.546282 | 0.002037 | 0.001716 | 0.001999 |
| common_type_sfinae2_test.test | RUN | 0.154729 | 0.337337 | 0.581037 | 0.001462 | 0.001640 | 0.001819 |
| common_type_6_test.test | RUN | 0.159454 | 0.356486 | 0.570233 | 0.001850 | 0.001632 | 0.001996 |
| common_type_5_test.test | RUN | 0.156726 | 0.356924 | 0.611957 | 0.001981 | 0.001955 | 0.001873 |
| common_type_4_test.test | RUN | 0.169530 | 0.395980 | 0.700025 | 0.001815 | 0.001654 | 0.001909 |
| common_type_3_test.test | RUN | 0.145879 | 0.321651 | 0.507997 | 0.001654 | 0.001883 | 0.002108 |
| common_type_2_test.test | RUN | 0.199269 | 0.552869 | 1.118750 | 0.001591 | 0.002014 | 0.001754 |
| alignment_of_test.test | RUN | 0.163973 | 0.416103 | 0.697543 | 0.001856 | 0.001864 | 0.001658 |
| alignment_of_a2_test.test | RUN | 0.162491 | 0.421517 | 0.692744 | 0.001996 | 0.001806 | 0.001878 |
| aligned_storage_test.test | RUN | 0.173044 | 0.411443 | 0.625086 | 0.001953 | 0.001660 | 0.002033 |
| aligned_storage_empy_test.test | RUN | 0.193263 | 0.465304 | 0.855251 | 0.001834 | 0.002000 | 0.002028 |
| aligned_storage_a2_test.test | RUN | 0.163764 | 0.397935 | 0.625188 | 0.001958 | 0.002234 | 0.002245 |
| add_volatile_test.test | RUN | 0.371550 | 1.229832 | 3.341949 | 0.002061 | 0.001677 | 0.001976 |
| add_rvalue_reference_test.test | RUN | 0.409376 | 1.389383 | 3.819779 | 0.001888 | 0.001946 | 0.002040 |
| add_reference_test.test | RUN | 0.396337 | 1.419015 | 3.760241 | 0.001632 | 0.002040 | 0.001962 |
| add_pointer_test.test | RUN | 0.255105 | 0.782839 | 1.949783 | 0.001612 | 0.001693 | 0.001949 |
| add_lvalue_reference_test.test | RUN | 0.398651 | 1.449360 | 3.807639 | 0.001756 | 0.002001 | 0.002036 |
| add_cv_test.test | RUN | 0.367980 | 1.280609 | 3.580855 | 0.001845 | 0.001771 | 0.002038 |
| add_const_test.test | RUN | 0.367529 | 1.289916 | 3.537507 | 0.001572 | 0.001728 | 0.001632 |
| is_virtual_base_of_fail.test | COMPILE_FAIL | 0.147227 | 0.320261 | 0.524274 | — | — | — |
| is_stateless_fail.test | COMPILE_FAIL | 0.142743 | 0.333098 | 0.543046 | — | — | — |
| is_polymorphic_fail.test | COMPILE_FAIL | 0.139026 | 0.310913 | 0.518948 | — | — | — |
| is_nothrow_move_constructible_fail.test | COMPILE_FAIL | 0.143524 | 0.309279 | 0.539377 | — | — | — |
| is_nothrow_move_assignable_fail.test | COMPILE_FAIL | 0.141586 | 0.312006 | 0.505786 | — | — | — |
| is_list_constructible_fail.test | COMPILE_FAIL | 0.140461 | 0.310292 | 0.488528 | — | — | — |
| is_empty_fail.test | COMPILE_FAIL | 0.142334 | 0.324616 | 0.494887 | — | — | — |
| is_destructible_fail.test | COMPILE_FAIL | 0.141908 | 0.314089 | 0.504801 | — | — | — |
| is_default_constructible_fail.test | COMPILE_FAIL | 0.143123 | 0.306994 | 0.509899 | — | — | — |
| is_copy_constructible_fail.test | COMPILE_FAIL | 0.141983 | 0.316520 | 0.514162 | — | — | — |
| is_copy_assignable_fail.test | COMPILE_FAIL | 0.142685 | 0.326505 | 0.488697 | — | — | — |
| is_convertible_fail.test | COMPILE_FAIL | 0.143865 | 0.315500 | 0.514132 | — | — | — |
| is_convertible2_fail.test | COMPILE_FAIL | 0.140534 | 0.317820 | 0.520121 | — | — | — |
| is_constructible_fail.test | COMPILE_FAIL | 0.139557 | 0.314050 | 0.514963 | — | — | — |
| is_base_of_fail.test | COMPILE_FAIL | 0.140480 | 0.321289 | 0.507629 | — | — | — |
| is_assignable_fail.test | COMPILE_FAIL | 0.141130 | 0.310879 | 0.503334 | — | — | — |
| has_nothrow_destruct_fail.test | COMPILE_FAIL | 0.144390 | 0.309751 | 0.518273 | — | — | — |
| has_nothrow_copy_fail.test | COMPILE_FAIL | 0.142433 | 0.308103 | 0.518494 | — | — | — |
| has_nothrow_cons_fail.test | COMPILE_FAIL | 0.144868 | 0.325431 | 0.504090 | — | — | — |
| has_nothrow_assign_fail.test | COMPILE_FAIL | 0.139294 | 0.309624 | 0.524577 | — | — | — |
| common_type_fail.test | COMPILE_FAIL | 0.140011 | 0.312780 | 0.528871 | — | — | — |
| common_type2_fail.test | COMPILE_FAIL | 0.143957 | 0.309733 | 0.515868 | — | — | — |
| has_nothrow_assign_test_no_intrinsics.test | RUN | 0.227828 | 0.716757 | 1.431114 | 0.001866 | 0.001948 | 0.002075 |
| has_nothrow_constr_test_no_intrinsics.test | RUN | 0.215543 | 0.673008 | 1.430303 | 0.001784 | 0.001775 | 0.001966 |
| has_nothrow_copy_test_no_intrinsics.test | RUN | 0.219845 | 0.710325 | 1.413976 | 0.001615 | 0.001462 | 0.002152 |
| is_nothrow_move_assignable_test_no_intrinsics.test | RUN | 0.226650 | 0.670772 | 1.341560 | 0.001360 | 0.001630 | 0.001354 |
| is_nothrow_move_constructible_test_no_intrinsics.test | RUN | 0.128059 | 0.430483 | 0.804330 | 0.001510 | 0.001470 | 0.001499 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.998× | 0.999×, 0.997× | 0.999× |
| clang | 1.019× | 1.012×, 1.026× | 1.001× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1359 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| add_const_test.test | 10 | 0.001426s | 0.001410s | 0.001387s | byte equality observed |
| add_cv_test.test | 9 | 0.001459s | 0.001396s | 0.001415s | byte equality observed |
| add_lvalue_reference_test.test | 10 | 0.001426s | 0.001415s | 0.001421s | byte equality observed |
| add_pointer_test.test | 10 | 0.001429s | 0.001396s | 0.001387s | byte equality observed |
| add_reference_test.test | 10 | 0.001403s | 0.001448s | 0.001422s | byte equality observed |
| add_rvalue_reference_test.test | 10 | 0.001417s | 0.001390s | 0.001423s | byte equality observed |
| add_volatile_test.test | 10 | 0.001399s | 0.001384s | 0.001429s | byte equality observed |
| aligned_storage_a2_test.test | 10 | 0.001569s | 0.001578s | 0.001511s | byte equality observed |
| aligned_storage_empy_test.test | 10 | 0.001449s | 0.001430s | 0.001439s | byte equality observed |
| aligned_storage_test.test | 10 | 0.001563s | 0.001571s | 0.001563s | byte equality observed |
| alignment_of_a2_test.test | 10 | 0.001406s | 0.001422s | 0.001391s | byte equality observed |
| alignment_of_test.test | 10 | 0.001420s | 0.001383s | 0.001382s | byte equality observed |
| common_type_2_test.test | 10 | 0.001423s | 0.001414s | 0.001426s | byte equality observed |
| common_type_3_test.test | 10 | 0.001412s | 0.001418s | 0.001440s | byte equality observed |
| common_type_4_test.test | 10 | 0.001422s | 0.001428s | 0.001421s | byte equality observed |
| common_type_5_test.test | 10 | 0.001384s | 0.001412s | 0.001409s | byte equality observed |
| common_type_6_test.test | 10 | 0.001417s | 0.001409s | 0.001417s | byte equality observed |
| common_type_sfinae2_test.test | 10 | 0.001398s | 0.001402s | 0.001436s | byte equality observed |
| common_type_sfinae_test.test | 10 | 0.001407s | 0.001424s | 0.001411s | byte equality observed |
| common_type_test.test | 10 | 0.001401s | 0.001400s | 0.001369s | byte equality observed |
| conditional_test.test | 10 | 0.001408s | 0.001407s | 0.001404s | byte equality observed |
| conjunction_test.test | 10 | 0.001401s | 0.001403s | 0.001431s | byte equality observed |
| copy_cv_ref_test.test | 10 | 0.001420s | 0.001417s | 0.001400s | byte equality observed |
| copy_cv_test.test | 10 | 0.001390s | 0.001385s | 0.001416s | byte equality observed |
| copy_reference_test.test | 10 | 0.001411s | 0.001410s | 0.001416s | byte equality observed |
| cxx14_aliases_test.test | 10 | 0.001414s | 0.001408s | 0.001442s | byte equality observed |
| decay_test.test | 10 | 0.001413s | 0.001435s | 0.001412s | byte equality observed |
| detected_or_test.test | 10 | 0.001379s | 0.001407s | 0.001418s | byte equality observed |
| detected_test.test | 10 | 0.001396s | 0.001400s | 0.001404s | byte equality observed |
| disjunction_test.test | 10 | 0.001413s | 0.001395s | 0.001427s | byte equality observed |
| enable_if_test.test | 10 | 0.001416s | 0.001436s | 0.001412s | byte equality observed |
| extent_test.test | 10 | 0.001400s | 0.001396s | 0.001415s | byte equality observed |
| floating_point_promotion_test.test | 10 | 0.001424s | 0.001405s | 0.001392s | byte equality observed |
| function_traits_test.test | 10 | 0.001410s | 0.001427s | 0.001386s | byte equality observed |
| has_binary_classes0_test.test | 10 | 0.001399s | 0.001406s | 0.001412s | byte equality observed |
| has_binary_classes1_test.test | 10 | 0.001408s | 0.001387s | 0.001384s | byte equality observed |
| has_binary_classes2_test.test | 10 | 0.001410s | 0.001435s | 0.001430s | byte equality observed |
| has_binary_classes3_test.test | 10 | 0.001416s | 0.001401s | 0.001430s | byte equality observed |
| has_binary_classes4_test.test | 10 | 0.001399s | 0.001432s | 0.001400s | byte equality observed |
| has_binary_classes5_test.test | 10 | 0.001442s | 0.001396s | 0.001418s | byte equality observed |
| has_binary_classes6_test.test | 10 | 0.001414s | 0.001378s | 0.001389s | byte equality observed |
| has_binary_classes7_test.test | 10 | 0.001388s | 0.001407s | 0.001430s | byte equality observed |
| has_binary_classes8_test.test | 10 | 0.001404s | 0.001418s | 0.001371s | byte equality observed |
| has_binary_classes9_test.test | 10 | 0.001410s | 0.001393s | 0.001411s | byte equality observed |
| has_bit_and_assign_test.test | 10 | 0.001404s | 0.001421s | 0.001413s | byte equality observed |
| has_bit_and_test.test | 10 | 0.001401s | 0.001412s | 0.001403s | byte equality observed |
| has_bit_or_assign_test.test | 10 | 0.001409s | 0.001417s | 0.001428s | byte equality observed |
| has_bit_or_test.test | 10 | 0.001426s | 0.001436s | 0.001411s | byte equality observed |
| has_bit_xor_assign_test.test | 9 | 0.001409s | 0.001385s | 0.001414s | byte equality observed |
| has_bit_xor_test.test | 10 | 0.001403s | 0.001380s | 0.001405s | byte equality observed |
| has_complement_test.test | 10 | 0.001415s | 0.001395s | 0.001406s | byte equality observed |
| has_dereference_test.test | 10 | 0.001407s | 0.001409s | 0.001408s | byte equality observed |
| has_divides_assign_test.test | 10 | 0.001407s | 0.001416s | 0.001426s | byte equality observed |
| has_divides_test.test | 10 | 0.001411s | 0.001399s | 0.001375s | byte equality observed |
| has_equal_to_test.test | 10 | 0.001408s | 0.001370s | 0.001389s | byte equality observed |
| has_greater_equal_test.test | 10 | 0.001402s | 0.001450s | 0.001412s | byte equality observed |
| has_greater_test.test | 10 | 0.001431s | 0.001412s | 0.001395s | byte equality observed |
| has_left_shift_assign_test.test | 10 | 0.001403s | 0.001413s | 0.001426s | byte equality observed |
| has_left_shift_test.test | 10 | 0.001384s | 0.001436s | 0.001397s | byte equality observed |
| has_less_equal_test.test | 10 | 0.001403s | 0.001404s | 0.001425s | byte equality observed |
| has_less_test.test | 10 | 0.001420s | 0.001402s | 0.001403s | byte equality observed |
| has_logical_and_test.test | 10 | 0.001408s | 0.001411s | 0.001401s | byte equality observed |
| has_logical_not_test.test | 10 | 0.001410s | 0.001419s | 0.001399s | byte equality observed |
| has_logical_or_test.test | 10 | 0.001404s | 0.001431s | 0.001410s | byte equality observed |
| has_minus_assign_test.test | 10 | 0.001402s | 0.001402s | 0.001402s | byte equality observed |
| has_minus_test.test | 10 | 0.001405s | 0.001398s | 0.001417s | byte equality observed |
| has_modulus_assign_test.test | 10 | 0.001450s | 0.001421s | 0.001411s | byte equality observed |
| has_modulus_test.test | 10 | 0.001400s | 0.001439s | 0.001408s | byte equality observed |
| has_multiplies_assign_test.test | 10 | 0.001399s | 0.001417s | 0.001402s | byte equality observed |
| has_multiplies_test.test | 10 | 0.001421s | 0.001408s | 0.001373s | byte equality observed |
| has_negate_test.test | 10 | 0.001413s | 0.001417s | 0.001406s | byte equality observed |
| has_not_equal_to_test.test | 10 | 0.001421s | 0.001395s | 0.001389s | byte equality observed |
| has_nothrow_assign_test.test | 10 | 0.001405s | 0.001395s | 0.001438s | byte equality observed |
| has_nothrow_assign_test_no_intrinsics.test | 10 | 0.001411s | 0.001406s | 0.001425s | byte equality observed |
| has_nothrow_constr_test.test | 10 | 0.001404s | 0.001419s | 0.001378s | byte equality observed |
| has_nothrow_constr_test_no_intrinsics.test | 10 | 0.001417s | 0.001407s | 0.001410s | byte equality observed |
| has_nothrow_copy_test.test | 10 | 0.001416s | 0.001426s | 0.001387s | byte equality observed |
| has_nothrow_copy_test_no_intrinsics.test | 10 | 0.001413s | 0.001399s | 0.001407s | byte equality observed |
| has_nothrow_destructor_test.test | 10 | 0.001395s | 0.001395s | 0.001408s | byte equality observed |
| has_operator_new_test.test | 10 | 0.001410s | 0.001415s | 0.001402s | byte equality observed |
| has_plus_assign_test.test | 10 | 0.001395s | 0.001416s | 0.001384s | byte equality observed |
| has_plus_test.test | 10 | 0.001439s | 0.001423s | 0.001433s | byte equality observed |
| has_post_decrement_test.test | 10 | 0.001386s | 0.001408s | 0.001408s | byte equality observed |
| has_post_increment_test.test | 10 | 0.001410s | 0.001405s | 0.001420s | byte equality observed |
| has_postfix_classes0_test.test | 10 | 0.001427s | 0.001411s | 0.001388s | byte equality observed |
| has_postfix_classes1_test.test | 10 | 0.001399s | 0.001412s | 0.001402s | byte equality observed |
| has_postfix_classes2_test.test | 10 | 0.001398s | 0.001413s | 0.001419s | byte equality observed |
| has_postfix_classes3_test.test | 10 | 0.001410s | 0.001392s | 0.001393s | byte equality observed |
| has_pre_decrement_test.test | 10 | 0.001406s | 0.001418s | 0.001381s | byte equality observed |
| has_pre_increment_test.test | 10 | 0.001366s | 0.001421s | 0.001414s | byte equality observed |
| has_prefix_classes0_test.test | 10 | 0.001385s | 0.001413s | 0.001387s | byte equality observed |
| has_prefix_classes1_test.test | 10 | 0.001408s | 0.001408s | 0.001399s | byte equality observed |
| has_prefix_classes2_test.test | 10 | 0.001397s | 0.001408s | 0.001378s | byte equality observed |
| has_prefix_classes3_test.test | 10 | 0.001418s | 0.001396s | 0.001423s | byte equality observed |
| has_right_shift_assign_test.test | 10 | 0.001414s | 0.001406s | 0.001391s | byte equality observed |
| has_right_shift_test.test | 8 | 0.001389s | 0.001433s | 0.001410s | byte equality observed |
| has_trivial_assign_test.test | 10 | 0.001508s | 0.001518s | 0.001483s | byte equality observed |
| has_trivial_constr_test.test | 10 | 0.001454s | 0.001442s | 0.001491s | native test oracle; output varies |
| has_trivial_copy_test.test | 10 | 0.001502s | 0.001504s | 0.001542s | native test oracle; output varies |
| has_trivial_destructor_test.test | 10 | 0.001410s | 0.001420s | 0.001420s | byte equality observed |
| has_trivial_move_assign_test.test | 10 | 0.001410s | 0.001419s | 0.001409s | byte equality observed |
| has_trivial_move_constructor_test.test | 10 | 0.001412s | 0.001411s | 0.001372s | byte equality observed |
| has_unary_minus_test.test | 10 | 0.001433s | 0.001400s | 0.001393s | byte equality observed |
| has_unary_plus_test.test | 10 | 0.001425s | 0.001402s | 0.001369s | byte equality observed |
| has_virtual_destructor_test.test | 10 | 0.001398s | 0.001420s | 0.001391s | byte equality observed |
| integral_constant_test.test | 10 | 0.000655s | 0.000669s | 0.001385s | byte equality observed |
| is_abstract_test.test | 10 | 0.001426s | 0.001438s | 0.001402s | byte equality observed |
| is_arithmetic_test.test | 10 | 0.001422s | 0.001428s | 0.001409s | byte equality observed |
| is_array_test.test | 10 | 0.001406s | 0.001413s | 0.001364s | byte equality observed |
| is_assignable_test.test | 10 | 0.001408s | 0.001424s | 0.001412s | byte equality observed |
| is_base_and_derived_test.test | 10 | 0.001389s | 0.001406s | 0.001381s | byte equality observed |
| is_base_of_test.test | 10 | 0.001405s | 0.001422s | 0.001381s | byte equality observed |
| is_bounded_array_test.test | 10 | 0.001398s | 0.001400s | 0.001434s | byte equality observed |
| is_class_test.test | 10 | 0.001405s | 0.001399s | 0.001398s | byte equality observed |
| is_complete_test.test | 10 | 0.001425s | 0.001409s | 0.001393s | byte equality observed |
| is_complex_test.test | 10 | 0.001412s | 0.001426s | 0.001402s | byte equality observed |
| is_compound_test.test | 10 | 0.001385s | 0.001377s | 0.001388s | byte equality observed |
| is_const_test.test | 10 | 0.001422s | 0.001418s | 0.001406s | byte equality observed |
| is_constructible_test.test | 10 | 0.001414s | 0.001373s | 0.001412s | byte equality observed |
| is_convertible_test.test | 10 | 0.001406s | 0.001365s | 0.001416s | byte equality observed |
| is_copy_assignable_test.test | 10 | 0.001435s | 0.001392s | 0.001404s | byte equality observed |
| is_copy_constructible_test.test | 10 | 0.001413s | 0.001389s | 0.001373s | byte equality observed |
| is_default_constr_test.test | 10 | 0.001420s | 0.001383s | 0.001416s | byte equality observed |
| is_destructible_test.test | 10 | 0.001407s | 0.001438s | 0.001386s | byte equality observed |
| is_detected_exact_test.test | 10 | 0.001420s | 0.001387s | 0.001405s | byte equality observed |
| is_detected_test.test | 10 | 0.001407s | 0.001412s | 0.001367s | byte equality observed |
| is_empty_test.test | 10 | 0.001415s | 0.001425s | 0.001405s | byte equality observed |
| is_enum_test.test | 10 | 0.001415s | 0.001399s | 0.001405s | byte equality observed |
| is_final_test.test | 10 | 0.001420s | 0.001405s | 0.001368s | byte equality observed |
| is_float_test.test | 10 | 0.001401s | 0.001416s | 0.001405s | byte equality observed |
| is_floating_point_test.test | 10 | 0.001429s | 0.001400s | 0.001416s | byte equality observed |
| is_function_test.test | 10 | 0.001406s | 0.001422s | 0.001415s | byte equality observed |
| is_fundamental_test.test | 10 | 0.001392s | 0.001374s | 0.001374s | byte equality observed |
| is_integral_test.test | 10 | 0.001412s | 0.001435s | 0.001397s | byte equality observed |
| is_list_constructible_test.test | 10 | 0.001437s | 0.001406s | 0.001422s | byte equality observed |
| is_lvalue_reference_test.test | 10 | 0.001422s | 0.001420s | 0.001402s | byte equality observed |
| is_member_func_test.test | 10 | 0.001432s | 0.001397s | 0.001423s | byte equality observed |
| is_member_obj_test.test | 10 | 0.001406s | 0.001409s | 0.001395s | byte equality observed |
| is_member_pointer_test.test | 10 | 0.001408s | 0.001404s | 0.001438s | byte equality observed |
| is_noncopyable_test.test | 10 | 0.001419s | 0.001412s | 0.001393s | byte equality observed |
| is_nothrow_move_assignable_test.test | 10 | 0.001429s | 0.001412s | 0.001388s | byte equality observed |
| is_nothrow_move_assignable_test_no_intrinsics.test | 10 | 0.001420s | 0.001401s | 0.001376s | byte equality observed |
| is_nothrow_move_constructible_test.test | 10 | 0.001402s | 0.001421s | 0.001392s | byte equality observed |
| is_nothrow_move_constructible_test_no_intrinsics.test | 10 | 0.001425s | 0.001406s | 0.001406s | byte equality observed |
| is_nothrow_swappable_test.test | 10 | 0.001409s | 0.001375s | 0.001411s | byte equality observed |
| is_object_test.test | 10 | 0.001409s | 0.001388s | 0.001408s | byte equality observed |
| is_pod_test.test | 10 | 0.001408s | 0.001422s | 0.001396s | byte equality observed |
| is_pointer_test.test | 10 | 0.001401s | 0.001393s | 0.001394s | byte equality observed |
| is_polymorphic_test.test | 10 | 0.001394s | 0.001413s | 0.001373s | byte equality observed |
| is_reference_test.test | 10 | 0.001388s | 0.001425s | 0.001384s | byte equality observed |
| is_rvalue_reference_test.test | 10 | 0.001419s | 0.001405s | 0.001406s | byte equality observed |
| is_same_test.test | 10 | 0.001414s | 0.001402s | 0.001396s | byte equality observed |
| is_scalar_test.test | 10 | 0.001427s | 0.001428s | 0.001393s | byte equality observed |
| is_scoped_enum_test.test | 10 | 0.001412s | 0.001393s | 0.001413s | byte equality observed |
| is_signed_test.test | 10 | 0.001410s | 0.001423s | 0.001401s | byte equality observed |
| is_stateless_test.test | 10 | 0.001406s | 0.001380s | 0.001404s | byte equality observed |
| is_swappable_test.test | 10 | 0.001421s | 0.001400s | 0.001413s | byte equality observed |
| is_trivially_copyable_test.test | 10 | 0.001473s | 0.001420s | 0.001437s | byte equality observed |
| is_unbounded_array_test.test | 10 | 0.001401s | 0.001414s | 0.001415s | byte equality observed |
| is_union_test.test | 10 | 0.001422s | 0.001428s | 0.001391s | byte equality observed |
| is_unscoped_enum_test.test | 9 | 0.001421s | 0.001415s | 0.001433s | byte equality observed |
| is_unsigned_test.test | 10 | 0.001419s | 0.001398s | 0.001425s | byte equality observed |
| is_virtual_base_of_test.test | 10 | 0.001404s | 0.001379s | 0.001395s | byte equality observed |
| is_void_test.test | 10 | 0.001414s | 0.001419s | 0.001379s | byte equality observed |
| is_volatile_test.test | 10 | 0.001423s | 0.001374s | 0.001418s | byte equality observed |
| make_signed_test.test | 10 | 0.001434s | 0.001428s | 0.001412s | byte equality observed |
| make_unsigned_test.test | 10 | 0.001423s | 0.001411s | 0.001385s | byte equality observed |
| make_void_test.test | 10 | 0.001424s | 0.001439s | 0.001389s | byte equality observed |
| mpl_interop_test1.test | 10 | 0.000659s | 0.000629s | 0.001397s | byte equality observed |
| mpl_interop_test2.test | 10 | 0.000658s | 0.000648s | 0.001416s | byte equality observed |
| mpl_interop_test3.test | 10 | 0.000655s | 0.000652s | 0.001406s | byte equality observed |
| negation_test.test | 10 | 0.001465s | 0.001465s | 0.001394s | byte equality observed |
| promote_basic_test.test | 10 | 0.000656s | 0.000655s | 0.001420s | byte equality observed |
| promote_enum_msvc_bug_test.test | 10 | 0.000659s | 0.000665s | 0.001401s | byte equality observed |
| promote_enum_test.test | 10 | 0.000656s | 0.000652s | 0.001370s | byte equality observed |
| promote_mpl_test.test | 10 | 0.000649s | 0.000656s | 0.001396s | byte equality observed |
| rank_test.test | 10 | 0.001428s | 0.001401s | 0.001402s | byte equality observed |
| remove_all_extents_test.test | 10 | 0.001417s | 0.001422s | 0.001438s | byte equality observed |
| remove_bounds_test.test | 10 | 0.001455s | 0.001419s | 0.001423s | byte equality observed |
| remove_const_test.test | 10 | 0.001407s | 0.001416s | 0.001428s | byte equality observed |
| remove_cv_ref_test.test | 10 | 0.001400s | 0.001407s | 0.001405s | byte equality observed |
| remove_cv_test.test | 10 | 0.001419s | 0.001395s | 0.001389s | byte equality observed |
| remove_extent_test.test | 10 | 0.001416s | 0.001401s | 0.001413s | byte equality observed |
| remove_pointer_test.test | 9 | 0.001415s | 0.001385s | 0.001395s | byte equality observed |
| remove_reference_test.test | 10 | 0.001430s | 0.001434s | 0.001422s | byte equality observed |
| remove_volatile_test.test | 10 | 0.001438s | 0.001397s | 0.001379s | byte equality observed |
| tricky_abstract_type_test.test | 10 | 0.001410s | 0.001409s | 0.001391s | byte equality observed |
| tricky_add_pointer_test.test | 10 | 0.001410s | 0.001392s | 0.001402s | byte equality observed |
| tricky_function_type_test.test | 10 | 0.001415s | 0.001399s | 0.001377s | byte equality observed |
| tricky_incomplete_type_test.test | 10 | 0.001414s | 0.001417s | 0.001388s | byte equality observed |
| tricky_is_enum_test.test | 10 | 0.001408s | 0.001394s | 0.001428s | byte equality observed |
| tricky_partial_spec_test.test | 10 | 0.001422s | 0.001423s | 0.001392s | byte equality observed |
| tricky_rvalue_test.test | 10 | 0.001416s | 0.001410s | 0.001434s | byte equality observed |
| type_identity_test.test | 10 | 0.001443s | 0.001418s | 0.001450s | byte equality observed |
| type_traits_test.test | 10 | 0.000641s | 0.000643s | 0.001446s | byte equality observed |
| type_with_alignment_test.test | 10 | 0.001601s | 0.001554s | 0.001538s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
