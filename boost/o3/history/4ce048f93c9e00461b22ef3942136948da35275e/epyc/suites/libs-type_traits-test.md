# libs/type_traits/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| type_with_alignment_test.test | RUN | 0.113702 | 0.304992 | 0.341481 | 0.001802 | 0.001718 | 0.001523 |
| type_traits_test.test | RUN | 0.160289 | 0.328803 | 0.337112 | 0.000682 | 0.000726 | 0.001553 |
| type_identity_test.test | RUN | 0.270942 | 0.998809 | 1.736184 | 0.001965 | 0.001982 | 0.001630 |
| tricky_rvalue_test.test | RUN | 0.105748 | 0.249267 | 0.272803 | 0.002002 | 0.001488 | 0.001564 |
| tricky_partial_spec_test.test | RUN | 0.126016 | 0.354035 | 0.439513 | 0.001603 | 0.001638 | 0.001600 |
| tricky_is_enum_test.test | RUN | 0.102841 | 0.228764 | 0.255298 | 0.001850 | 0.001842 | 0.001553 |
| tricky_incomplete_type_test.test | RUN | 0.170491 | 0.357432 | 0.399686 | 0.001604 | 0.001605 | 0.001421 |
| tricky_function_type_test.test | RUN | 0.136007 | 0.370944 | 0.462514 | 0.001996 | 0.001936 | 0.001209 |
| tricky_add_pointer_test.test | RUN | 0.192533 | 0.610384 | 0.982461 | 0.001963 | 0.001974 | 0.001673 |
| tricky_abstract_type_test.test | RUN | 0.106611 | 0.240831 | 0.260659 | 0.001996 | 0.001734 | 0.001523 |
| remove_volatile_test.test | RUN | 0.246456 | 0.876716 | 1.547737 | 0.001746 | 0.001922 | 0.001434 |
| remove_reference_test.test | RUN | 0.256979 | 0.932182 | 1.646930 | 0.001987 | 0.001875 | 0.001641 |
| remove_pointer_test.test | RUN | 0.272962 | 0.949921 | 1.662205 | 0.002278 | 0.001698 | 0.001642 |
| remove_extent_test.test | RUN | 0.264262 | 0.917706 | 1.668011 | 0.001732 | 0.002178 | 0.001583 |
| remove_cv_test.test | RUN | 0.264671 | 0.915987 | 1.663456 | 0.002017 | 0.001898 | 0.001693 |
| remove_cv_ref_test.test | RUN | 0.532712 | 2.215845 | 4.007960 | 0.001551 | 0.001319 | 0.001627 |
| remove_const_test.test | RUN | 0.250879 | 0.871991 | 1.542888 | 0.002080 | 0.001937 | 0.001568 |
| remove_bounds_test.test | RUN | 0.259276 | 0.943206 | 1.603451 | 0.001984 | 0.001823 | 0.001507 |
| remove_all_extents_test.test | RUN | 0.262045 | 0.915681 | 1.601516 | 0.001700 | 0.001892 | 0.001317 |
| rank_test.test | RUN | 0.108416 | 0.246671 | 0.271311 | 0.001602 | 0.001639 | 0.001444 |
| promote_mpl_test.test | RUN | 0.084650 | 0.214827 | 0.190268 | 0.000608 | 0.000805 | 0.001288 |
| promote_enum_test.test | RUN | 0.021817 | 0.055228 | 0.050527 | 0.000768 | 0.000605 | 0.001578 |
| promote_enum_msvc_bug_test.test | RUN | 0.019706 | 0.048422 | 0.047554 | 0.000648 | 0.000804 | 0.001684 |
| promote_basic_test.test | RUN | 0.025868 | 0.062232 | 0.051167 | 0.000727 | 0.000669 | 0.001426 |
| negation_test.test | RUN | 0.104803 | 0.231068 | 0.256790 | 0.001543 | 0.001612 | 0.001236 |
| mpl_interop_test3.test | RUN | 0.077434 | 0.200259 | 0.181510 | 0.000723 | 0.000675 | 0.001308 |
| mpl_interop_test2.test | RUN | 0.031966 | 0.060206 | 0.051597 | 0.000612 | 0.000624 | 0.001117 |
| mpl_interop_test1.test | RUN | 0.018912 | 0.045701 | 0.037068 | 0.000883 | 0.000945 | 0.001550 |
| make_void_test.test | RUN | 0.107912 | 0.237065 | 0.291225 | 0.001954 | 0.001692 | 0.001314 |
| make_unsigned_test.test | RUN | 0.125123 | 0.300058 | 0.375110 | 0.001632 | 0.001972 | 0.001553 |
| make_signed_test.test | RUN | 0.129477 | 0.307437 | 0.371674 | 0.001770 | 0.001948 | 0.001407 |
| is_volatile_test.test | RUN | 0.118350 | 0.266504 | 0.291168 | 0.001876 | 0.002026 | 0.001318 |
| is_void_test.test | RUN | 0.111640 | 0.250920 | 0.279020 | 0.001784 | 0.001842 | 0.001564 |
| is_virtual_base_of_test.test | RUN | 0.127508 | 0.315867 | 0.393943 | 0.001629 | 0.001720 | 0.001486 |
| is_unsigned_test.test | RUN | 0.115670 | 0.253152 | 0.298188 | 0.001642 | 0.001782 | 0.001311 |
| is_unscoped_enum_test.test | RUN | 0.111321 | 0.236383 | 0.249333 | 0.001946 | 0.001712 | 0.001395 |
| is_union_test.test | RUN | 0.120328 | 0.296734 | 0.340661 | 0.001858 | 0.002072 | 0.001592 |
| is_unbounded_array_test.test | RUN | 0.112231 | 0.254544 | 0.292779 | 0.001706 | 0.001826 | 0.001618 |
| is_trivially_copyable_test.test | RUN | 0.175691 | 0.521086 | 0.718753 | 0.001898 | 0.001594 | 0.001323 |
| is_swappable_test.test | RUN | 0.140515 | 0.396197 | 0.495919 | 0.001775 | 0.001826 | 0.001581 |
| is_stateless_test.test | RUN | 0.163209 | 0.449598 | 0.607497 | 0.001725 | 0.001811 | 0.001560 |
| is_signed_test.test | RUN | 0.117260 | 0.260731 | 0.281019 | 0.001706 | 0.001643 | 0.001488 |
| is_scoped_enum_test.test | RUN | 0.115422 | 0.242258 | 0.242975 | 0.001986 | 0.002062 | 0.001594 |
| is_scalar_test.test | RUN | 0.143243 | 0.442346 | 0.536564 | 0.001750 | 0.001569 | 0.001358 |
| is_same_test.test | RUN | 0.113280 | 0.261602 | 0.261134 | 0.001634 | 0.001736 | 0.001650 |
| is_rvalue_reference_test.test | RUN | 0.118629 | 0.289580 | 0.333084 | 0.001518 | 0.001950 | 0.001697 |
| is_reference_test.test | RUN | 0.117761 | 0.296863 | 0.325676 | 0.001796 | 0.002077 | 0.001466 |
| is_polymorphic_test.test | RUN | 0.115864 | 0.309359 | 0.336263 | 0.001707 | 0.001534 | 0.001538 |
| is_pointer_test.test | RUN | 0.115001 | 0.296911 | 0.336067 | 0.001596 | 0.001926 | 0.001587 |
| is_pod_test.test | RUN | 0.145339 | 0.496320 | 0.576565 | 0.001718 | 0.001615 | 0.001608 |
| is_object_test.test | RUN | 0.110125 | 0.262178 | 0.249002 | 0.001701 | 0.001848 | 0.001382 |
| is_nothrow_swappable_test.test | RUN | 0.153171 | 0.441770 | 0.572096 | 0.001669 | 0.001858 | 0.001610 |
| is_nothrow_move_constructible_test.test | RUN | 0.144386 | 0.456247 | 0.553986 | 0.001724 | 0.001560 | 0.001530 |
| is_nothrow_move_assignable_test.test | RUN | 0.142185 | 0.469075 | 0.592528 | 0.001652 | 0.001611 | 0.001393 |
| is_noncopyable_test.test | RUN | 0.110299 | 0.261146 | 0.273903 | 0.001691 | 0.002024 | 0.001394 |
| is_member_pointer_test.test | RUN | 0.110437 | 0.251231 | 0.276018 | 0.001911 | 0.001958 | 0.001644 |
| is_member_obj_test.test | RUN | 0.110097 | 0.247214 | 0.296471 | 0.002092 | 0.001806 | 0.001498 |
| is_member_func_test.test | RUN | 0.114699 | 0.276501 | 0.289565 | 0.001663 | 0.001964 | 0.001325 |
| is_lvalue_reference_test.test | RUN | 0.115776 | 0.286767 | 0.321238 | 0.001710 | 0.001812 | 0.001533 |
| is_list_constructible_test.test | RUN | 0.134109 | 0.330783 | 0.365668 | 0.001853 | 0.002086 | 0.001623 |
| is_integral_test.test | RUN | 0.132794 | 0.407982 | 0.497185 | 0.001882 | 0.001751 | 0.001462 |
| is_fundamental_test.test | RUN | 0.134402 | 0.409227 | 0.502362 | 0.001589 | 0.001942 | 0.001240 |
| is_function_test.test | RUN | 0.111516 | 0.269725 | 0.309263 | 0.001572 | 0.001485 | 0.001473 |
| is_floating_point_test.test | RUN | 0.114601 | 0.290627 | 0.320074 | 0.001888 | 0.001880 | 0.001683 |
| is_float_test.test | RUN | 0.116388 | 0.287832 | 0.345776 | 0.001584 | 0.001655 | 0.001482 |
| is_final_test.test | RUN | 0.114501 | 0.289564 | 0.336584 | 0.001678 | 0.001644 | 0.002217 |
| is_enum_test.test | RUN | 0.106741 | 0.245014 | 0.281719 | 0.001640 | 0.001771 | 0.001074 |
| is_empty_test.test | RUN | 0.117208 | 0.278057 | 0.339605 | 0.001924 | 0.001750 | 0.001689 |
| is_detected_test.test | RUN | 0.104996 | 0.243179 | 0.234576 | 0.001667 | 0.001694 | 0.001540 |
| is_detected_exact_test.test | RUN | 0.106209 | 0.234758 | 0.254292 | 0.001638 | 0.001954 | 0.001410 |
| is_destructible_test.test | RUN | 0.149365 | 0.466390 | 0.558373 | 0.001744 | 0.001932 | 0.001633 |
| is_default_constr_test.test | RUN | 0.149811 | 0.475095 | 0.596930 | 0.001830 | 0.001671 | 0.001626 |
| is_copy_constructible_test.test | RUN | 0.157244 | 0.476628 | 0.617116 | 0.001780 | 0.001607 | 0.001515 |
| is_copy_assignable_test.test | RUN | 0.152710 | 0.483634 | 0.613657 | 0.001720 | 0.001969 | 0.001514 |
| is_convertible_test.test | RUN | 0.152987 | 0.427899 | 0.500440 | 0.001717 | 0.002042 | 0.001684 |
| is_constructible_test.test | RUN | 0.122913 | 0.318814 | 0.360733 | 0.001964 | 0.001652 | 0.001558 |
| is_const_test.test | RUN | 0.113518 | 0.283661 | 0.296036 | 0.001870 | 0.001967 | 0.001372 |
| is_compound_test.test | RUN | 0.108000 | 0.246920 | 0.239532 | 0.001728 | 0.001988 | 0.001609 |
| is_complex_test.test | RUN | 0.142552 | 0.327899 | 0.335213 | 0.001958 | 0.001789 | 0.001617 |
| is_complete_test.test | RUN | 0.124752 | 0.326330 | 0.382764 | 0.001709 | 0.001725 | 0.001346 |
| is_class_test.test | RUN | 0.117223 | 0.291560 | 0.325749 | 0.001554 | 0.001976 | 0.001349 |
| is_bounded_array_test.test | RUN | 0.108598 | 0.258399 | 0.275962 | 0.001703 | 0.001928 | 0.001418 |
| is_base_of_test.test | RUN | 0.119115 | 0.288791 | 0.330257 | 0.001905 | 0.001892 | 0.001414 |
| is_base_and_derived_test.test | RUN | 0.119119 | 0.284323 | 0.313174 | 0.001658 | 0.001922 | 0.001190 |
| is_assignable_test.test | RUN | 0.135094 | 0.405386 | 0.468404 | 0.001761 | 0.001728 | 0.001416 |
| is_array_test.test | RUN | 0.111131 | 0.272240 | 0.301287 | 0.001765 | 0.001798 | 0.001553 |
| is_arithmetic_test.test | RUN | 0.134827 | 0.428948 | 0.525752 | 0.001726 | 0.002007 | 0.001638 |
| is_abstract_test.test | RUN | 0.229868 | 1.151275 | 1.623142 | 0.001705 | 0.002119 | 0.001232 |
| integral_constant_test.test | RUN | 0.017556 | 0.047028 | 0.039974 | 0.000672 | 0.000907 | 0.001566 |
| has_virtual_destructor_test.test | RUN | 0.117238 | 0.314561 | 0.382537 | 0.001951 | 0.002005 | 0.001689 |
| has_unary_plus_test.test | RUN | 0.219216 | 1.201845 | 1.261626 | 0.001902 | 0.002135 | 0.001182 |
| has_unary_minus_test.test | RUN | 0.213056 | 1.165978 | 1.235939 | 0.001612 | 0.001897 | 0.001621 |
| has_trivial_move_constructor_test.test | RUN | 0.147915 | 0.484469 | 0.642381 | 0.001578 | 0.001736 | 0.001499 |
| has_trivial_move_assign_test.test | RUN | 0.150737 | 0.455445 | 0.568549 | 0.002014 | 0.002024 | 0.001480 |
| has_trivial_destructor_test.test | RUN | 0.151340 | 0.470939 | 0.624565 | 0.001876 | 0.001716 | 0.001409 |
| has_trivial_copy_test.test | RUN | 0.154017 | 0.505537 | 0.641099 | 0.001793 | 0.002028 | 0.001533 |
| has_trivial_constr_test.test | RUN | 0.158204 | 0.497458 | 0.592735 | 0.001831 | 0.002160 | 0.001751 |
| has_trivial_assign_test.test | RUN | 0.155086 | 0.472788 | 0.634045 | 0.002010 | 0.002211 | 0.001825 |
| has_right_shift_test.test | RUN | 0.224712 | 0.956941 | 1.352070 | 0.001930 | 0.001926 | 0.001213 |
| has_right_shift_assign_test.test | RUN | 0.218458 | 0.937990 | 1.241935 | 0.001624 | 0.002085 | 0.001271 |
| has_prefix_classes3_test.test | RUN | 0.162628 | 0.534559 | 0.630765 | 0.001735 | 0.001946 | 0.001719 |
| has_prefix_classes2_test.test | RUN | 0.164180 | 0.520923 | 0.617935 | 0.001490 | 0.001890 | 0.001240 |
| has_prefix_classes1_test.test | RUN | 0.164704 | 0.553515 | 0.648640 | 0.001726 | 0.001986 | 0.001630 |
| has_prefix_classes0_test.test | RUN | 0.164401 | 0.560365 | 0.645141 | 0.001756 | 0.001902 | 0.001550 |
| has_pre_increment_test.test | RUN | 0.214929 | 1.232058 | 1.187612 | 0.001574 | 0.001720 | 0.001272 |
| has_pre_decrement_test.test | RUN | 0.219404 | 1.235987 | 1.187944 | 0.001594 | 0.002016 | 0.001338 |
| has_postfix_classes3_test.test | RUN | 0.160823 | 0.536006 | 0.642285 | 0.001937 | 0.002134 | 0.001319 |
| has_postfix_classes2_test.test | RUN | 0.158436 | 0.552984 | 0.586022 | 0.001745 | 0.001900 | 0.001624 |
| has_postfix_classes1_test.test | RUN | 0.161864 | 0.532439 | 0.664492 | 0.001833 | 0.001948 | 0.001439 |
| has_postfix_classes0_test.test | RUN | 0.163750 | 0.521499 | 0.660778 | 0.001678 | 0.001754 | 0.001341 |
| has_post_increment_test.test | RUN | 0.211609 | 1.293815 | 1.249377 | 0.001872 | 0.001901 | 0.001658 |
| has_post_decrement_test.test | RUN | 0.210465 | 1.263321 | 1.225419 | 0.001466 | 0.001690 | 0.001670 |
| has_plus_test.test | RUN | 0.214346 | 0.924461 | 1.243638 | 0.001598 | 0.001859 | 0.001409 |
| has_plus_assign_test.test | RUN | 0.218948 | 0.932132 | 1.265233 | 0.001567 | 0.001880 | 0.001511 |
| has_operator_new_test.test | RUN | 0.145396 | 0.481560 | 0.569520 | 0.001730 | 0.002018 | 0.001288 |
| has_nothrow_destructor_test.test | RUN | 0.148776 | 0.526808 | 0.602799 | 0.001702 | 0.002045 | 0.001589 |
| has_nothrow_copy_test.test | RUN | 0.151067 | 0.498083 | 0.625727 | 0.001857 | 0.002050 | 0.001409 |
| has_nothrow_constr_test.test | RUN | 0.143037 | 0.489694 | 0.603248 | 0.001659 | 0.002122 | 0.001298 |
| has_nothrow_assign_test.test | RUN | 0.146395 | 0.490443 | 0.607878 | 0.001822 | 0.002165 | 0.001564 |
| has_not_equal_to_test.test | RUN | 0.215249 | 1.238236 | 1.247337 | 0.001983 | 0.001617 | 0.001663 |
| has_negate_test.test | RUN | 0.204994 | 0.950400 | 1.202005 | 0.001767 | 0.001782 | 0.001427 |
| has_multiplies_test.test | RUN | 0.212139 | 0.909974 | 1.257733 | 0.001695 | 0.002032 | 0.001244 |
| has_multiplies_assign_test.test | RUN | 0.219246 | 0.926039 | 1.202987 | 0.001811 | 0.002088 | 0.001379 |
| has_modulus_test.test | RUN | 0.215401 | 0.954131 | 1.193522 | 0.001990 | 0.002030 | 0.001586 |
| has_modulus_assign_test.test | RUN | 0.215384 | 0.938692 | 1.218876 | 0.001582 | 0.001876 | 0.001652 |
| has_minus_test.test | RUN | 0.218113 | 0.983825 | 1.195312 | 0.001499 | 0.001766 | 0.001598 |
| has_minus_assign_test.test | RUN | 0.219522 | 0.935574 | 1.272585 | 0.001817 | 0.002192 | 0.001580 |
| has_logical_or_test.test | RUN | 0.209503 | 0.969444 | 1.191297 | 0.001850 | 0.001758 | 0.001626 |
| has_logical_not_test.test | RUN | 0.199721 | 0.930052 | 1.205490 | 0.001648 | 0.002002 | 0.001508 |
| has_logical_and_test.test | RUN | 0.203782 | 1.020074 | 1.248346 | 0.001718 | 0.001876 | 0.001534 |
| has_less_test.test | RUN | 0.217153 | 1.238388 | 1.203532 | 0.001653 | 0.002148 | 0.001310 |
| has_less_equal_test.test | RUN | 0.213441 | 1.204234 | 1.231968 | 0.001610 | 0.001924 | 0.001556 |
| has_left_shift_test.test | RUN | 0.231926 | 1.167044 | 1.514406 | 0.001712 | 0.001718 | 0.001567 |
| has_left_shift_assign_test.test | RUN | 0.212525 | 0.956330 | 1.215959 | 0.001600 | 0.002046 | 0.001625 |
| has_greater_test.test | RUN | 0.214175 | 1.203484 | 1.232815 | 0.001712 | 0.001946 | 0.001348 |
| has_greater_equal_test.test | RUN | 0.219232 | 1.238879 | 1.187626 | 0.001659 | 0.001742 | 0.001535 |
| has_equal_to_test.test | RUN | 0.210399 | 1.186344 | 1.252213 | 0.001550 | 0.001708 | 0.001390 |
| has_divides_test.test | RUN | 0.213617 | 0.925646 | 1.225820 | 0.001500 | 0.002008 | 0.001149 |
| has_divides_assign_test.test | RUN | 0.213923 | 0.877900 | 1.179975 | 0.001791 | 0.002074 | 0.001542 |
| has_dereference_test.test | RUN | 0.205626 | 0.916132 | 1.113520 | 0.001722 | 0.001980 | 0.001540 |
| has_complement_test.test | RUN | 0.204743 | 1.198334 | 1.200939 | 0.001650 | 0.001768 | 0.001247 |
| has_bit_xor_test.test | RUN | 0.207868 | 0.906843 | 1.206219 | 0.001606 | 0.001993 | 0.001137 |
| has_bit_xor_assign_test.test | RUN | 0.218196 | 0.873202 | 1.187709 | 0.002046 | 0.001982 | 0.001495 |
| has_bit_or_test.test | RUN | 0.215203 | 0.896584 | 1.158306 | 0.001654 | 0.002096 | 0.001554 |
| has_bit_or_assign_test.test | RUN | 0.214277 | 0.907884 | 1.218726 | 0.001466 | 0.002044 | 0.001286 |
| has_bit_and_test.test | RUN | 0.210629 | 0.870312 | 1.215135 | 0.001641 | 0.001870 | 0.001321 |
| has_bit_and_assign_test.test | RUN | 0.211045 | 0.862675 | 1.211907 | 0.002051 | 0.001774 | 0.001531 |
| has_binary_classes9_test.test | RUN | 0.230334 | 1.066447 | 1.330008 | 0.001857 | 0.002024 | 0.001555 |
| has_binary_classes8_test.test | RUN | 0.226841 | 1.054166 | 1.362790 | 0.001784 | 0.002160 | 0.001272 |
| has_binary_classes7_test.test | RUN | 0.225663 | 1.081318 | 1.373371 | 0.001555 | 0.001689 | 0.001295 |
| has_binary_classes6_test.test | RUN | 0.230630 | 1.021793 | 1.331702 | 0.001832 | 0.001830 | 0.001405 |
| has_binary_classes5_test.test | RUN | 0.216390 | 1.034031 | 1.317275 | 0.001487 | 0.001998 | 0.001564 |
| has_binary_classes4_test.test | RUN | 0.224794 | 1.033533 | 1.345717 | 0.001720 | 0.001882 | 0.001416 |
| has_binary_classes3_test.test | RUN | 0.226896 | 1.056147 | 1.354590 | 0.001615 | 0.002042 | 0.001324 |
| has_binary_classes2_test.test | RUN | 0.234840 | 1.045211 | 1.313328 | 0.001958 | 0.001990 | 0.001352 |
| has_binary_classes1_test.test | RUN | 0.229737 | 1.037265 | 1.314966 | 0.001593 | 0.002041 | 0.001143 |
| has_binary_classes0_test.test | RUN | 0.231544 | 1.050233 | 1.294381 | 0.001649 | 0.001392 | 0.001350 |
| function_traits_test.test | RUN | 0.113660 | 0.271354 | 0.283811 | 0.002026 | 0.001932 | 0.001541 |
| floating_point_promotion_test.test | RUN | 0.116810 | 0.269769 | 0.290573 | 0.002053 | 0.002011 | 0.001275 |
| extent_test.test | RUN | 0.116147 | 0.271590 | 0.296289 | 0.002070 | 0.001632 | 0.001186 |
| enable_if_test.test | RUN | 0.107088 | 0.234648 | 0.233300 | 0.001914 | 0.001634 | 0.001480 |
| disjunction_test.test | RUN | 0.109862 | 0.241906 | 0.251352 | 0.001692 | 0.002038 | 0.001204 |
| detected_test.test | RUN | 0.115347 | 0.233791 | 0.216852 | 0.002096 | 0.002076 | 0.001506 |
| detected_or_test.test | RUN | 0.110679 | 0.244743 | 0.247253 | 0.002047 | 0.001774 | 0.001248 |
| decay_test.test | RUN | 0.258212 | 0.883416 | 1.357221 | 0.001808 | 0.001974 | 0.001504 |
| cxx14_aliases_test.test | RUN | 0.176120 | 0.365731 | 0.364603 | 0.001635 | 0.002060 | 0.001247 |
| copy_reference_test.test | RUN | 0.109681 | 0.245819 | 0.247541 | 0.002060 | 0.001867 | 0.001510 |
| copy_cv_test.test | RUN | 0.117787 | 0.251880 | 0.269255 | 0.001731 | 0.001836 | 0.001282 |
| copy_cv_ref_test.test | RUN | 0.157197 | 0.423007 | 0.561361 | 0.001898 | 0.001994 | 0.001240 |
| conjunction_test.test | RUN | 0.113523 | 0.245712 | 0.244092 | 0.001692 | 0.001508 | 0.001356 |
| conditional_test.test | RUN | 0.108633 | 0.244208 | 0.236041 | 0.001782 | 0.001662 | 0.001223 |
| common_type_test.test | RUN | 0.147683 | 0.370678 | 0.457242 | 0.001974 | 0.002010 | 0.001269 |
| common_type_sfinae_test.test | RUN | 0.110144 | 0.231069 | 0.219504 | 0.001644 | 0.002018 | 0.001560 |
| common_type_sfinae2_test.test | RUN | 0.109729 | 0.235896 | 0.256471 | 0.001622 | 0.001790 | 0.001275 |
| common_type_6_test.test | RUN | 0.113976 | 0.242396 | 0.258593 | 0.001878 | 0.001718 | 0.001305 |
| common_type_5_test.test | RUN | 0.116847 | 0.254496 | 0.251567 | 0.001974 | 0.002134 | 0.001569 |
| common_type_4_test.test | RUN | 0.121658 | 0.264610 | 0.289241 | 0.001748 | 0.001667 | 0.001470 |
| common_type_3_test.test | RUN | 0.109401 | 0.222963 | 0.224557 | 0.001460 | 0.001713 | 0.001573 |
| common_type_2_test.test | RUN | 0.143280 | 0.354431 | 0.446616 | 0.001820 | 0.001918 | 0.001307 |
| alignment_of_test.test | RUN | 0.120274 | 0.288340 | 0.295383 | 0.001752 | 0.002118 | 0.001502 |
| alignment_of_a2_test.test | RUN | 0.119843 | 0.289264 | 0.287978 | 0.001794 | 0.001737 | 0.001524 |
| aligned_storage_test.test | RUN | 0.119303 | 0.283942 | 0.262569 | 0.001808 | 0.001894 | 0.001481 |
| aligned_storage_empy_test.test | RUN | 0.139972 | 0.321363 | 0.349894 | 0.001911 | 0.001908 | 0.001460 |
| aligned_storage_a2_test.test | RUN | 0.121302 | 0.289752 | 0.266001 | 0.002200 | 0.002376 | 0.001578 |
| add_volatile_test.test | RUN | 0.229798 | 0.776317 | 1.254275 | 0.001998 | 0.002107 | 0.001451 |
| add_rvalue_reference_test.test | RUN | 0.260163 | 0.859103 | 1.418013 | 0.001922 | 0.001740 | 0.001543 |
| add_reference_test.test | RUN | 0.251566 | 0.855877 | 1.396134 | 0.001763 | 0.002154 | 0.001522 |
| add_pointer_test.test | RUN | 0.173441 | 0.490418 | 0.760696 | 0.001674 | 0.001690 | 0.001430 |
| add_lvalue_reference_test.test | RUN | 0.244579 | 0.874313 | 1.441197 | 0.001602 | 0.001644 | 0.001397 |
| add_cv_test.test | RUN | 0.238141 | 0.823021 | 1.342491 | 0.001684 | 0.001965 | 0.001221 |
| add_const_test.test | RUN | 0.238178 | 0.828891 | 1.335089 | 0.001697 | 0.001919 | 0.001534 |
| is_virtual_base_of_fail.test | COMPILE_FAIL | 0.100094 | 0.231013 | 0.226578 | — | — | — |
| is_stateless_fail.test | COMPILE_FAIL | 0.100361 | 0.232769 | 0.240022 | — | — | — |
| is_polymorphic_fail.test | COMPILE_FAIL | 0.102521 | 0.223089 | 0.226189 | — | — | — |
| is_nothrow_move_constructible_fail.test | COMPILE_FAIL | 0.106704 | 0.220873 | 0.222392 | — | — | — |
| is_nothrow_move_assignable_fail.test | COMPILE_FAIL | 0.099768 | 0.219974 | 0.220849 | — | — | — |
| is_list_constructible_fail.test | COMPILE_FAIL | 0.099962 | 0.223442 | 0.213683 | — | — | — |
| is_empty_fail.test | COMPILE_FAIL | 0.099938 | 0.225250 | 0.209220 | — | — | — |
| is_destructible_fail.test | COMPILE_FAIL | 0.099670 | 0.221311 | 0.217469 | — | — | — |
| is_default_constructible_fail.test | COMPILE_FAIL | 0.098537 | 0.220071 | 0.211040 | — | — | — |
| is_copy_constructible_fail.test | COMPILE_FAIL | 0.096961 | 0.223616 | 0.218128 | — | — | — |
| is_copy_assignable_fail.test | COMPILE_FAIL | 0.096798 | 0.219031 | 0.212787 | — | — | — |
| is_convertible_fail.test | COMPILE_FAIL | 0.096972 | 0.210119 | 0.220433 | — | — | — |
| is_convertible2_fail.test | COMPILE_FAIL | 0.096748 | 0.207940 | 0.214831 | — | — | — |
| is_constructible_fail.test | COMPILE_FAIL | 0.094635 | 0.212476 | 0.211980 | — | — | — |
| is_base_of_fail.test | COMPILE_FAIL | 0.093712 | 0.211232 | 0.214056 | — | — | — |
| is_assignable_fail.test | COMPILE_FAIL | 0.095264 | 0.212354 | 0.216543 | — | — | — |
| has_nothrow_destruct_fail.test | COMPILE_FAIL | 0.100753 | 0.212003 | 0.209560 | — | — | — |
| has_nothrow_copy_fail.test | COMPILE_FAIL | 0.099803 | 0.218875 | 0.215466 | — | — | — |
| has_nothrow_cons_fail.test | COMPILE_FAIL | 0.098957 | 0.218882 | 0.214587 | — | — | — |
| has_nothrow_assign_fail.test | COMPILE_FAIL | 0.101066 | 0.210632 | 0.220836 | — | — | — |
| common_type_fail.test | COMPILE_FAIL | 0.106849 | 0.211408 | 0.212407 | — | — | — |
| common_type2_fail.test | COMPILE_FAIL | 0.102979 | 0.224701 | 0.214352 | — | — | — |
| has_nothrow_assign_test_no_intrinsics.test | RUN | 0.149863 | 0.487633 | 0.588134 | 0.001822 | 0.001810 | 0.001265 |
| has_nothrow_constr_test_no_intrinsics.test | RUN | 0.141747 | 0.456563 | 0.587751 | 0.001701 | 0.001890 | 0.001474 |
| has_nothrow_copy_test_no_intrinsics.test | RUN | 0.145648 | 0.487966 | 0.588213 | 0.001950 | 0.001512 | 0.001194 |
| is_nothrow_move_assignable_test_no_intrinsics.test | RUN | 0.151646 | 0.481178 | 0.564615 | 0.001559 | 0.001540 | 0.001061 |
| is_nothrow_move_constructible_test_no_intrinsics.test | RUN | 0.109163 | 0.339952 | 0.339588 | 0.001456 | 0.001394 | 0.001069 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.990× | 0.980×, 1.001× | 0.966× |
| clang | 1.017× | 1.008×, 1.026× | 1.021× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| add_const_test.test | 10 | 0.000900s | 0.000878s | 0.000850s | byte equality observed |
| add_cv_test.test | 10 | 0.000894s | 0.000865s | 0.000878s | byte equality observed |
| add_lvalue_reference_test.test | 10 | 0.000889s | 0.000876s | 0.000880s | byte equality observed |
| add_pointer_test.test | 10 | 0.000875s | 0.000910s | 0.000868s | byte equality observed |
| add_reference_test.test | 10 | 0.000891s | 0.000867s | 0.000876s | byte equality observed |
| add_rvalue_reference_test.test | 10 | 0.000888s | 0.000883s | 0.000881s | byte equality observed |
| add_volatile_test.test | 10 | 0.000877s | 0.000866s | 0.000869s | byte equality observed |
| aligned_storage_a2_test.test | 10 | 0.000965s | 0.000972s | 0.000972s | byte equality observed |
| aligned_storage_empy_test.test | 10 | 0.000871s | 0.000884s | 0.000861s | byte equality observed |
| aligned_storage_test.test | 10 | 0.000968s | 0.000958s | 0.000945s | byte equality observed |
| alignment_of_a2_test.test | 10 | 0.000880s | 0.000882s | 0.000869s | byte equality observed |
| alignment_of_test.test | 10 | 0.000871s | 0.000884s | 0.000884s | byte equality observed |
| common_type_2_test.test | 10 | 0.000870s | 0.000892s | 0.000859s | byte equality observed |
| common_type_3_test.test | 10 | 0.000882s | 0.000855s | 0.000863s | byte equality observed |
| common_type_4_test.test | 10 | 0.000859s | 0.000878s | 0.000870s | byte equality observed |
| common_type_5_test.test | 10 | 0.000873s | 0.000865s | 0.000871s | byte equality observed |
| common_type_6_test.test | 10 | 0.000870s | 0.000873s | 0.000883s | byte equality observed |
| common_type_sfinae2_test.test | 10 | 0.000888s | 0.000894s | 0.000861s | byte equality observed |
| common_type_sfinae_test.test | 10 | 0.000873s | 0.000874s | 0.000856s | byte equality observed |
| common_type_test.test | 10 | 0.000872s | 0.000872s | 0.000883s | byte equality observed |
| conditional_test.test | 10 | 0.000886s | 0.000873s | 0.000865s | byte equality observed |
| conjunction_test.test | 10 | 0.000879s | 0.000884s | 0.000875s | byte equality observed |
| copy_cv_ref_test.test | 10 | 0.000864s | 0.000858s | 0.000858s | byte equality observed |
| copy_cv_test.test | 10 | 0.000856s | 0.000861s | 0.000870s | byte equality observed |
| copy_reference_test.test | 10 | 0.000901s | 0.000864s | 0.000869s | byte equality observed |
| cxx14_aliases_test.test | 10 | 0.000876s | 0.000861s | 0.000873s | byte equality observed |
| decay_test.test | 10 | 0.000882s | 0.000876s | 0.000880s | byte equality observed |
| detected_or_test.test | 10 | 0.000864s | 0.000886s | 0.000877s | byte equality observed |
| detected_test.test | 10 | 0.000883s | 0.000863s | 0.000889s | byte equality observed |
| disjunction_test.test | 10 | 0.000883s | 0.000868s | 0.000885s | byte equality observed |
| enable_if_test.test | 10 | 0.000870s | 0.000864s | 0.000864s | byte equality observed |
| extent_test.test | 10 | 0.000877s | 0.000868s | 0.000883s | byte equality observed |
| floating_point_promotion_test.test | 10 | 0.000871s | 0.000857s | 0.000857s | byte equality observed |
| function_traits_test.test | 10 | 0.000869s | 0.000881s | 0.000878s | byte equality observed |
| has_binary_classes0_test.test | 10 | 0.000867s | 0.000864s | 0.000855s | byte equality observed |
| has_binary_classes1_test.test | 10 | 0.000867s | 0.000870s | 0.000888s | byte equality observed |
| has_binary_classes2_test.test | 10 | 0.000892s | 0.000860s | 0.000887s | byte equality observed |
| has_binary_classes3_test.test | 10 | 0.000865s | 0.000872s | 0.000873s | byte equality observed |
| has_binary_classes4_test.test | 10 | 0.000880s | 0.000882s | 0.000866s | byte equality observed |
| has_binary_classes5_test.test | 10 | 0.000890s | 0.000872s | 0.000860s | byte equality observed |
| has_binary_classes6_test.test | 10 | 0.000873s | 0.000860s | 0.000885s | byte equality observed |
| has_binary_classes7_test.test | 10 | 0.000881s | 0.000875s | 0.000886s | byte equality observed |
| has_binary_classes8_test.test | 10 | 0.000871s | 0.000871s | 0.000871s | byte equality observed |
| has_binary_classes9_test.test | 10 | 0.000867s | 0.000890s | 0.000887s | byte equality observed |
| has_bit_and_assign_test.test | 10 | 0.000882s | 0.000863s | 0.000863s | byte equality observed |
| has_bit_and_test.test | 10 | 0.000875s | 0.000901s | 0.000871s | byte equality observed |
| has_bit_or_assign_test.test | 10 | 0.000874s | 0.000870s | 0.000869s | byte equality observed |
| has_bit_or_test.test | 10 | 0.000874s | 0.000870s | 0.000866s | byte equality observed |
| has_bit_xor_assign_test.test | 10 | 0.000879s | 0.000903s | 0.000879s | byte equality observed |
| has_bit_xor_test.test | 10 | 0.000895s | 0.000855s | 0.000878s | byte equality observed |
| has_complement_test.test | 10 | 0.000884s | 0.000871s | 0.000878s | byte equality observed |
| has_dereference_test.test | 10 | 0.000878s | 0.000865s | 0.000860s | byte equality observed |
| has_divides_assign_test.test | 10 | 0.000878s | 0.000870s | 0.000872s | byte equality observed |
| has_divides_test.test | 10 | 0.000880s | 0.000877s | 0.000907s | byte equality observed |
| has_equal_to_test.test | 10 | 0.000891s | 0.000883s | 0.000885s | byte equality observed |
| has_greater_equal_test.test | 10 | 0.000887s | 0.000859s | 0.000883s | byte equality observed |
| has_greater_test.test | 10 | 0.000884s | 0.000873s | 0.000871s | byte equality observed |
| has_left_shift_assign_test.test | 10 | 0.000872s | 0.000857s | 0.000863s | byte equality observed |
| has_left_shift_test.test | 10 | 0.000883s | 0.000883s | 0.000898s | byte equality observed |
| has_less_equal_test.test | 10 | 0.000872s | 0.000894s | 0.000872s | byte equality observed |
| has_less_test.test | 10 | 0.000896s | 0.000859s | 0.000893s | byte equality observed |
| has_logical_and_test.test | 10 | 0.000879s | 0.000864s | 0.000852s | byte equality observed |
| has_logical_not_test.test | 10 | 0.000875s | 0.000860s | 0.000872s | byte equality observed |
| has_logical_or_test.test | 10 | 0.000878s | 0.000882s | 0.000857s | byte equality observed |
| has_minus_assign_test.test | 10 | 0.000859s | 0.000862s | 0.000890s | byte equality observed |
| has_minus_test.test | 10 | 0.000866s | 0.000866s | 0.000864s | byte equality observed |
| has_modulus_assign_test.test | 10 | 0.000871s | 0.000846s | 0.000868s | byte equality observed |
| has_modulus_test.test | 10 | 0.000890s | 0.000881s | 0.000870s | byte equality observed |
| has_multiplies_assign_test.test | 10 | 0.000871s | 0.000862s | 0.000876s | byte equality observed |
| has_multiplies_test.test | 10 | 0.000878s | 0.000883s | 0.000871s | byte equality observed |
| has_negate_test.test | 10 | 0.000871s | 0.000866s | 0.000865s | byte equality observed |
| has_not_equal_to_test.test | 10 | 0.000873s | 0.000869s | 0.000864s | byte equality observed |
| has_nothrow_assign_test.test | 10 | 0.000880s | 0.000894s | 0.000867s | byte equality observed |
| has_nothrow_assign_test_no_intrinsics.test | 10 | 0.000879s | 0.000862s | 0.000858s | byte equality observed |
| has_nothrow_constr_test.test | 10 | 0.000870s | 0.000887s | 0.000877s | byte equality observed |
| has_nothrow_constr_test_no_intrinsics.test | 10 | 0.000872s | 0.000858s | 0.000876s | byte equality observed |
| has_nothrow_copy_test.test | 10 | 0.000892s | 0.000872s | 0.000887s | byte equality observed |
| has_nothrow_copy_test_no_intrinsics.test | 10 | 0.000874s | 0.000870s | 0.000888s | byte equality observed |
| has_nothrow_destructor_test.test | 10 | 0.000892s | 0.000889s | 0.000875s | byte equality observed |
| has_operator_new_test.test | 10 | 0.000891s | 0.000862s | 0.000890s | byte equality observed |
| has_plus_assign_test.test | 10 | 0.000900s | 0.000874s | 0.000895s | byte equality observed |
| has_plus_test.test | 10 | 0.000879s | 0.000881s | 0.000889s | byte equality observed |
| has_post_decrement_test.test | 10 | 0.000889s | 0.000884s | 0.000874s | byte equality observed |
| has_post_increment_test.test | 10 | 0.000872s | 0.000875s | 0.000866s | byte equality observed |
| has_postfix_classes0_test.test | 10 | 0.000893s | 0.000886s | 0.000875s | byte equality observed |
| has_postfix_classes1_test.test | 10 | 0.000870s | 0.000863s | 0.000865s | byte equality observed |
| has_postfix_classes2_test.test | 10 | 0.000892s | 0.000884s | 0.000877s | byte equality observed |
| has_postfix_classes3_test.test | 10 | 0.000873s | 0.000865s | 0.000855s | byte equality observed |
| has_pre_decrement_test.test | 10 | 0.000891s | 0.000874s | 0.000870s | byte equality observed |
| has_pre_increment_test.test | 10 | 0.000900s | 0.000852s | 0.000858s | byte equality observed |
| has_prefix_classes0_test.test | 10 | 0.000879s | 0.000876s | 0.000870s | byte equality observed |
| has_prefix_classes1_test.test | 10 | 0.000894s | 0.000843s | 0.000850s | byte equality observed |
| has_prefix_classes2_test.test | 10 | 0.000883s | 0.000870s | 0.000858s | byte equality observed |
| has_prefix_classes3_test.test | 10 | 0.000895s | 0.000854s | 0.000874s | byte equality observed |
| has_right_shift_assign_test.test | 10 | 0.000881s | 0.000863s | 0.000873s | byte equality observed |
| has_right_shift_test.test | 10 | 0.000886s | 0.000857s | 0.000876s | byte equality observed |
| has_trivial_assign_test.test | 10 | 0.000935s | 0.000919s | 0.000916s | byte equality observed |
| has_trivial_constr_test.test | 10 | 0.000919s | 0.000915s | 0.000905s | native test oracle; output varies |
| has_trivial_copy_test.test | 10 | 0.000958s | 0.000913s | 0.000924s | native test oracle; output varies |
| has_trivial_destructor_test.test | 10 | 0.000883s | 0.000879s | 0.000859s | byte equality observed |
| has_trivial_move_assign_test.test | 10 | 0.000890s | 0.000854s | 0.000855s | byte equality observed |
| has_trivial_move_constructor_test.test | 10 | 0.000887s | 0.000873s | 0.000859s | byte equality observed |
| has_unary_minus_test.test | 10 | 0.000869s | 0.000870s | 0.000861s | byte equality observed |
| has_unary_plus_test.test | 10 | 0.000872s | 0.000858s | 0.000863s | byte equality observed |
| has_virtual_destructor_test.test | 10 | 0.000884s | 0.000894s | 0.000872s | byte equality observed |
| integral_constant_test.test | 10 | 0.000429s | 0.000424s | 0.000876s | byte equality observed |
| is_abstract_test.test | 10 | 0.000889s | 0.000865s | 0.000882s | byte equality observed |
| is_arithmetic_test.test | 10 | 0.000894s | 0.000866s | 0.000855s | byte equality observed |
| is_array_test.test | 10 | 0.000862s | 0.000853s | 0.000892s | byte equality observed |
| is_assignable_test.test | 10 | 0.000870s | 0.000876s | 0.000859s | byte equality observed |
| is_base_and_derived_test.test | 10 | 0.000864s | 0.000866s | 0.000850s | byte equality observed |
| is_base_of_test.test | 10 | 0.000861s | 0.000873s | 0.000885s | byte equality observed |
| is_bounded_array_test.test | 10 | 0.000859s | 0.000859s | 0.000857s | byte equality observed |
| is_class_test.test | 10 | 0.000872s | 0.000882s | 0.000838s | byte equality observed |
| is_complete_test.test | 10 | 0.000880s | 0.000858s | 0.000856s | byte equality observed |
| is_complex_test.test | 10 | 0.000863s | 0.000884s | 0.000859s | byte equality observed |
| is_compound_test.test | 10 | 0.000873s | 0.000863s | 0.000870s | byte equality observed |
| is_const_test.test | 10 | 0.000876s | 0.000864s | 0.000868s | byte equality observed |
| is_constructible_test.test | 10 | 0.000881s | 0.000860s | 0.000869s | byte equality observed |
| is_convertible_test.test | 10 | 0.000873s | 0.000882s | 0.000836s | byte equality observed |
| is_copy_assignable_test.test | 10 | 0.000878s | 0.000892s | 0.000864s | byte equality observed |
| is_copy_constructible_test.test | 10 | 0.000875s | 0.000884s | 0.000893s | byte equality observed |
| is_default_constr_test.test | 10 | 0.000881s | 0.000866s | 0.000879s | byte equality observed |
| is_destructible_test.test | 10 | 0.000875s | 0.000871s | 0.000861s | byte equality observed |
| is_detected_exact_test.test | 10 | 0.000875s | 0.000853s | 0.000854s | byte equality observed |
| is_detected_test.test | 10 | 0.000874s | 0.000864s | 0.000874s | byte equality observed |
| is_empty_test.test | 10 | 0.000876s | 0.000863s | 0.000853s | byte equality observed |
| is_enum_test.test | 10 | 0.000882s | 0.000870s | 0.000854s | byte equality observed |
| is_final_test.test | 10 | 0.000880s | 0.000852s | 0.000861s | byte equality observed |
| is_float_test.test | 10 | 0.000875s | 0.000868s | 0.000869s | byte equality observed |
| is_floating_point_test.test | 10 | 0.000874s | 0.000870s | 0.000876s | byte equality observed |
| is_function_test.test | 10 | 0.000880s | 0.000863s | 0.000844s | byte equality observed |
| is_fundamental_test.test | 10 | 0.000855s | 0.000869s | 0.000857s | byte equality observed |
| is_integral_test.test | 10 | 0.000882s | 0.000864s | 0.000873s | byte equality observed |
| is_list_constructible_test.test | 10 | 0.000858s | 0.000851s | 0.000880s | byte equality observed |
| is_lvalue_reference_test.test | 10 | 0.000868s | 0.000891s | 0.000849s | byte equality observed |
| is_member_func_test.test | 10 | 0.000859s | 0.000853s | 0.000860s | byte equality observed |
| is_member_obj_test.test | 10 | 0.000861s | 0.000856s | 0.000857s | byte equality observed |
| is_member_pointer_test.test | 10 | 0.000876s | 0.000875s | 0.000859s | byte equality observed |
| is_noncopyable_test.test | 10 | 0.000851s | 0.000867s | 0.000855s | byte equality observed |
| is_nothrow_move_assignable_test.test | 10 | 0.000870s | 0.000875s | 0.000854s | byte equality observed |
| is_nothrow_move_assignable_test_no_intrinsics.test | 10 | 0.000869s | 0.000879s | 0.000893s | byte equality observed |
| is_nothrow_move_constructible_test.test | 10 | 0.000871s | 0.000863s | 0.000864s | byte equality observed |
| is_nothrow_move_constructible_test_no_intrinsics.test | 10 | 0.000868s | 0.000911s | 0.000876s | byte equality observed |
| is_nothrow_swappable_test.test | 10 | 0.000878s | 0.000850s | 0.000856s | byte equality observed |
| is_object_test.test | 10 | 0.000891s | 0.000885s | 0.000861s | byte equality observed |
| is_pod_test.test | 10 | 0.000870s | 0.000881s | 0.000873s | byte equality observed |
| is_pointer_test.test | 10 | 0.000870s | 0.000877s | 0.000850s | byte equality observed |
| is_polymorphic_test.test | 10 | 0.000863s | 0.000882s | 0.000868s | byte equality observed |
| is_reference_test.test | 10 | 0.000887s | 0.000877s | 0.000900s | byte equality observed |
| is_rvalue_reference_test.test | 10 | 0.000873s | 0.000851s | 0.000869s | byte equality observed |
| is_same_test.test | 10 | 0.000883s | 0.000863s | 0.000867s | byte equality observed |
| is_scalar_test.test | 10 | 0.000862s | 0.000863s | 0.000868s | byte equality observed |
| is_scoped_enum_test.test | 10 | 0.000872s | 0.000875s | 0.000848s | byte equality observed |
| is_signed_test.test | 10 | 0.000871s | 0.000859s | 0.000889s | byte equality observed |
| is_stateless_test.test | 10 | 0.000858s | 0.000862s | 0.000866s | byte equality observed |
| is_swappable_test.test | 10 | 0.000867s | 0.000864s | 0.000853s | byte equality observed |
| is_trivially_copyable_test.test | 10 | 0.000914s | 0.000890s | 0.000900s | byte equality observed |
| is_unbounded_array_test.test | 10 | 0.000869s | 0.000881s | 0.000870s | byte equality observed |
| is_union_test.test | 10 | 0.000865s | 0.000873s | 0.000892s | byte equality observed |
| is_unscoped_enum_test.test | 10 | 0.000876s | 0.000878s | 0.000874s | byte equality observed |
| is_unsigned_test.test | 10 | 0.000881s | 0.000880s | 0.000868s | byte equality observed |
| is_virtual_base_of_test.test | 10 | 0.000876s | 0.000856s | 0.000886s | byte equality observed |
| is_void_test.test | 10 | 0.000870s | 0.000867s | 0.000865s | byte equality observed |
| is_volatile_test.test | 10 | 0.000871s | 0.000874s | 0.000876s | byte equality observed |
| make_signed_test.test | 10 | 0.000879s | 0.000865s | 0.000884s | byte equality observed |
| make_unsigned_test.test | 10 | 0.000865s | 0.000878s | 0.000876s | byte equality observed |
| make_void_test.test | 10 | 0.000893s | 0.000884s | 0.000870s | byte equality observed |
| mpl_interop_test1.test | 10 | 0.000432s | 0.000421s | 0.000873s | byte equality observed |
| mpl_interop_test2.test | 10 | 0.000427s | 0.000430s | 0.000864s | byte equality observed |
| mpl_interop_test3.test | 10 | 0.000432s | 0.000414s | 0.000859s | byte equality observed |
| negation_test.test | 10 | 0.000968s | 0.000955s | 0.000868s | byte equality observed |
| promote_basic_test.test | 10 | 0.000427s | 0.000419s | 0.000892s | byte equality observed |
| promote_enum_msvc_bug_test.test | 10 | 0.000427s | 0.000419s | 0.000861s | byte equality observed |
| promote_enum_test.test | 10 | 0.000425s | 0.000426s | 0.000862s | byte equality observed |
| promote_mpl_test.test | 10 | 0.000422s | 0.000413s | 0.000843s | byte equality observed |
| rank_test.test | 10 | 0.000921s | 0.000926s | 0.000861s | byte equality observed |
| remove_all_extents_test.test | 10 | 0.000904s | 0.000881s | 0.000863s | byte equality observed |
| remove_bounds_test.test | 10 | 0.000885s | 0.000853s | 0.000864s | byte equality observed |
| remove_const_test.test | 10 | 0.000881s | 0.000860s | 0.000866s | byte equality observed |
| remove_cv_ref_test.test | 10 | 0.000876s | 0.000873s | 0.000868s | byte equality observed |
| remove_cv_test.test | 10 | 0.000878s | 0.000869s | 0.000870s | byte equality observed |
| remove_extent_test.test | 10 | 0.000881s | 0.000869s | 0.000864s | byte equality observed |
| remove_pointer_test.test | 10 | 0.000886s | 0.000873s | 0.000861s | byte equality observed |
| remove_reference_test.test | 10 | 0.000879s | 0.000882s | 0.000875s | byte equality observed |
| remove_volatile_test.test | 10 | 0.000871s | 0.000866s | 0.000860s | byte equality observed |
| tricky_abstract_type_test.test | 10 | 0.000871s | 0.000867s | 0.000858s | byte equality observed |
| tricky_add_pointer_test.test | 10 | 0.000873s | 0.000877s | 0.000870s | byte equality observed |
| tricky_function_type_test.test | 10 | 0.000875s | 0.000861s | 0.000858s | byte equality observed |
| tricky_incomplete_type_test.test | 10 | 0.000863s | 0.000868s | 0.000877s | byte equality observed |
| tricky_is_enum_test.test | 10 | 0.000873s | 0.000850s | 0.000859s | byte equality observed |
| tricky_partial_spec_test.test | 10 | 0.000864s | 0.000875s | 0.000855s | byte equality observed |
| tricky_rvalue_test.test | 10 | 0.000881s | 0.000848s | 0.000868s | byte equality observed |
| type_identity_test.test | 10 | 0.000886s | 0.000888s | 0.000870s | byte equality observed |
| type_traits_test.test | 10 | 0.000425s | 0.000420s | 0.000872s | byte equality observed |
| type_with_alignment_test.test | 10 | 0.000993s | 0.000977s | 0.000960s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
