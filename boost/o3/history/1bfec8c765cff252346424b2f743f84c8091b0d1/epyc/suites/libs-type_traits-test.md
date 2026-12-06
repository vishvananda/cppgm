# libs/type_traits/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| type_with_alignment_test.test | RUN | 0.093596 | 0.236304 | 0.366139 | 0.001928 | 0.001460 | 0.001798 |
| type_traits_test.test | RUN | 0.132456 | 0.247235 | 0.383758 | 0.000634 | 0.000544 | 0.001583 |
| type_identity_test.test | RUN | 0.233722 | 0.807213 | 1.830121 | 0.001832 | 0.001660 | 0.001958 |
| tricky_rvalue_test.test | RUN | 0.087615 | 0.190693 | 0.298150 | 0.001361 | 0.001513 | 0.001804 |
| tricky_partial_spec_test.test | RUN | 0.107774 | 0.270163 | 0.477581 | 0.001366 | 0.001668 | 0.001813 |
| tricky_is_enum_test.test | RUN | 0.086779 | 0.181932 | 0.274392 | 0.001725 | 0.001433 | 0.001757 |
| tricky_incomplete_type_test.test | RUN | 0.139188 | 0.281089 | 0.420822 | 0.001399 | 0.001569 | 0.001859 |
| tricky_function_type_test.test | RUN | 0.110819 | 0.305667 | 0.498213 | 0.001772 | 0.001543 | 0.001477 |
| tricky_add_pointer_test.test | RUN | 0.161138 | 0.508516 | 1.067200 | 0.001577 | 0.001794 | 0.001932 |
| tricky_abstract_type_test.test | RUN | 0.090382 | 0.193354 | 0.291443 | 0.001653 | 0.001520 | 0.001780 |
| remove_volatile_test.test | RUN | 0.216077 | 0.737013 | 1.650064 | 0.001672 | 0.001762 | 0.001781 |
| remove_reference_test.test | RUN | 0.216673 | 0.816853 | 1.726043 | 0.001738 | 0.001615 | 0.001802 |
| remove_pointer_test.test | RUN | 0.235641 | 0.856964 | 1.790067 | 0.001715 | 0.001414 | 0.001924 |
| remove_extent_test.test | RUN | 0.226326 | 0.823963 | 1.690165 | 0.001555 | 0.001800 | 0.001930 |
| remove_cv_test.test | RUN | 0.220217 | 0.800571 | 1.801493 | 0.001526 | 0.001746 | 0.001860 |
| remove_cv_ref_test.test | RUN | 0.455434 | 1.880344 | 4.143930 | 0.001318 | 0.001531 | 0.001765 |
| remove_const_test.test | RUN | 0.217959 | 0.745851 | 1.653180 | 0.001693 | 0.001708 | 0.001894 |
| remove_bounds_test.test | RUN | 0.232962 | 0.778078 | 1.797423 | 0.001889 | 0.001784 | 0.001791 |
| remove_all_extents_test.test | RUN | 0.228731 | 0.770690 | 1.755215 | 0.001478 | 0.001609 | 0.001899 |
| rank_test.test | RUN | 0.090084 | 0.206276 | 0.298728 | 0.001378 | 0.001877 | 0.001437 |
| promote_mpl_test.test | RUN | 0.069165 | 0.174500 | 0.200913 | 0.000518 | 0.000549 | 0.001842 |
| promote_enum_test.test | RUN | 0.017796 | 0.049659 | 0.055382 | 0.000545 | 0.000671 | 0.001790 |
| promote_enum_msvc_bug_test.test | RUN | 0.015677 | 0.040451 | 0.048349 | 0.000501 | 0.000599 | 0.001618 |
| promote_basic_test.test | RUN | 0.019818 | 0.052817 | 0.055019 | 0.000531 | 0.000596 | 0.001887 |
| negation_test.test | RUN | 0.081960 | 0.183386 | 0.266818 | 0.001386 | 0.001461 | 0.001474 |
| mpl_interop_test3.test | RUN | 0.062758 | 0.164607 | 0.198917 | 0.000573 | 0.000596 | 0.001742 |
| mpl_interop_test2.test | RUN | 0.025328 | 0.051385 | 0.055601 | 0.000671 | 0.000621 | 0.001586 |
| mpl_interop_test1.test | RUN | 0.015071 | 0.039898 | 0.047027 | 0.000579 | 0.000767 | 0.001666 |
| make_void_test.test | RUN | 0.090766 | 0.204671 | 0.262630 | 0.001572 | 0.001666 | 0.001801 |
| make_unsigned_test.test | RUN | 0.106746 | 0.259568 | 0.407585 | 0.001569 | 0.001448 | 0.001888 |
| make_signed_test.test | RUN | 0.103374 | 0.259283 | 0.400998 | 0.001392 | 0.001428 | 0.001871 |
| is_volatile_test.test | RUN | 0.091001 | 0.220381 | 0.343892 | 0.001492 | 0.001362 | 0.001696 |
| is_void_test.test | RUN | 0.089967 | 0.208022 | 0.347384 | 0.001517 | 0.001569 | 0.001671 |
| is_virtual_base_of_test.test | RUN | 0.104383 | 0.259704 | 0.434961 | 0.001567 | 0.001583 | 0.001603 |
| is_unsigned_test.test | RUN | 0.092709 | 0.213347 | 0.337134 | 0.001180 | 0.001370 | 0.001964 |
| is_unscoped_enum_test.test | RUN | 0.094081 | 0.197328 | 0.282689 | 0.001280 | 0.001449 | 0.001637 |
| is_union_test.test | RUN | 0.093071 | 0.234286 | 0.358050 | 0.001460 | 0.001596 | 0.001862 |
| is_unbounded_array_test.test | RUN | 0.089764 | 0.198586 | 0.289124 | 0.001723 | 0.001564 | 0.001867 |
| is_trivially_copyable_test.test | RUN | 0.141286 | 0.409255 | 0.761447 | 0.001387 | 0.001564 | 0.001915 |
| is_swappable_test.test | RUN | 0.112683 | 0.311173 | 0.592111 | 0.001431 | 0.001462 | 0.001820 |
| is_stateless_test.test | RUN | 0.126240 | 0.354651 | 0.639673 | 0.001459 | 0.001492 | 0.001268 |
| is_signed_test.test | RUN | 0.090083 | 0.213212 | 0.335632 | 0.001457 | 0.001627 | 0.001376 |
| is_scoped_enum_test.test | RUN | 0.088833 | 0.191400 | 0.277991 | 0.001509 | 0.001732 | 0.001875 |
| is_scalar_test.test | RUN | 0.110114 | 0.322182 | 0.548039 | 0.001360 | 0.001644 | 0.001906 |
| is_same_test.test | RUN | 0.091460 | 0.194895 | 0.306950 | 0.001480 | 0.001537 | 0.001509 |
| is_rvalue_reference_test.test | RUN | 0.095109 | 0.227572 | 0.349693 | 0.001613 | 0.001589 | 0.001399 |
| is_reference_test.test | RUN | 0.097128 | 0.284129 | 0.338542 | 0.001714 | 0.001722 | 0.001878 |
| is_polymorphic_test.test | RUN | 0.098552 | 0.236597 | 0.387678 | 0.001559 | 0.001680 | 0.001771 |
| is_pointer_test.test | RUN | 0.098114 | 0.227430 | 0.378360 | 0.001820 | 0.001468 | 0.001494 |
| is_pod_test.test | RUN | 0.125520 | 0.380494 | 0.656178 | 0.001717 | 0.001727 | 0.001676 |
| is_object_test.test | RUN | 0.091545 | 0.189099 | 0.318713 | 0.001464 | 0.001602 | 0.001622 |
| is_nothrow_swappable_test.test | RUN | 0.123298 | 0.351023 | 0.643737 | 0.001508 | 0.001598 | 0.001721 |
| is_nothrow_move_constructible_test.test | RUN | 0.126546 | 0.359047 | 0.640568 | 0.001878 | 0.001456 | 0.001465 |
| is_nothrow_move_assignable_test.test | RUN | 0.123348 | 0.364371 | 0.613883 | 0.001451 | 0.001668 | 0.001860 |
| is_noncopyable_test.test | RUN | 0.093735 | 0.193854 | 0.317513 | 0.001410 | 0.001585 | 0.001482 |
| is_member_pointer_test.test | RUN | 0.098107 | 0.205403 | 0.310081 | 0.001345 | 0.001561 | 0.001670 |
| is_member_obj_test.test | RUN | 0.089818 | 0.204913 | 0.318526 | 0.001759 | 0.001552 | 0.001515 |
| is_member_func_test.test | RUN | 0.091597 | 0.218144 | 0.363577 | 0.001451 | 0.001650 | 0.001698 |
| is_lvalue_reference_test.test | RUN | 0.091587 | 0.229637 | 0.385680 | 0.001413 | 0.001646 | 0.001863 |
| is_list_constructible_test.test | RUN | 0.107332 | 0.257225 | 0.400932 | 0.001189 | 0.001677 | 0.001732 |
| is_integral_test.test | RUN | 0.107695 | 0.304171 | 0.528514 | 0.001572 | 0.001575 | 0.001790 |
| is_fundamental_test.test | RUN | 0.110618 | 0.312909 | 0.536785 | 0.001414 | 0.001379 | 0.001469 |
| is_function_test.test | RUN | 0.091916 | 0.209565 | 0.331381 | 0.001458 | 0.001616 | 0.001528 |
| is_floating_point_test.test | RUN | 0.093866 | 0.222560 | 0.363027 | 0.001361 | 0.001567 | 0.001662 |
| is_float_test.test | RUN | 0.093565 | 0.227060 | 0.343518 | 0.001470 | 0.001590 | 0.001792 |
| is_final_test.test | RUN | 0.094485 | 0.235564 | 0.366987 | 0.001618 | 0.001397 | 0.001419 |
| is_enum_test.test | RUN | 0.089683 | 0.194732 | 0.297090 | 0.001412 | 0.001415 | 0.001434 |
| is_empty_test.test | RUN | 0.094451 | 0.211400 | 0.336242 | 0.001389 | 0.001612 | 0.001724 |
| is_detected_test.test | RUN | 0.083454 | 0.180189 | 0.268042 | 0.001649 | 0.001497 | 0.001307 |
| is_detected_exact_test.test | RUN | 0.083286 | 0.182602 | 0.270629 | 0.001438 | 0.001465 | 0.001462 |
| is_destructible_test.test | RUN | 0.114739 | 0.341559 | 0.598329 | 0.001356 | 0.001781 | 0.001820 |
| is_default_constr_test.test | RUN | 0.116741 | 0.381384 | 0.643843 | 0.001293 | 0.001453 | 0.001817 |
| is_copy_constructible_test.test | RUN | 0.126929 | 0.390315 | 0.673138 | 0.001176 | 0.001538 | 0.001575 |
| is_copy_assignable_test.test | RUN | 0.126325 | 0.382337 | 0.640645 | 0.001443 | 0.001385 | 0.001816 |
| is_convertible_test.test | RUN | 0.122248 | 0.325159 | 0.525007 | 0.001297 | 0.001668 | 0.001792 |
| is_constructible_test.test | RUN | 0.103252 | 0.247722 | 0.406391 | 0.001360 | 0.001381 | 0.001707 |
| is_const_test.test | RUN | 0.086975 | 0.214854 | 0.341518 | 0.001490 | 0.001328 | 0.001572 |
| is_compound_test.test | RUN | 0.083722 | 0.187853 | 0.258731 | 0.001540 | 0.001389 | 0.001831 |
| is_complex_test.test | RUN | 0.110352 | 0.249425 | 0.360023 | 0.001448 | 0.001729 | 0.001822 |
| is_complete_test.test | RUN | 0.097396 | 0.257413 | 0.417982 | 0.001498 | 0.001375 | 0.001279 |
| is_class_test.test | RUN | 0.096794 | 0.229159 | 0.357178 | 0.001308 | 0.001321 | 0.001404 |
| is_bounded_array_test.test | RUN | 0.092047 | 0.202715 | 0.279356 | 0.001332 | 0.001572 | 0.001951 |
| is_base_of_test.test | RUN | 0.097608 | 0.225037 | 0.329574 | 0.001389 | 0.001796 | 0.001771 |
| is_base_and_derived_test.test | RUN | 0.095254 | 0.221914 | 0.337532 | 0.001524 | 0.001584 | 0.001333 |
| is_assignable_test.test | RUN | 0.108494 | 0.312157 | 0.488440 | 0.001430 | 0.001597 | 0.001803 |
| is_array_test.test | RUN | 0.090855 | 0.213897 | 0.301278 | 0.001670 | 0.001408 | 0.001666 |
| is_arithmetic_test.test | RUN | 0.110345 | 0.330033 | 0.486848 | 0.001503 | 0.001723 | 0.001941 |
| is_abstract_test.test | RUN | 0.191806 | 0.883064 | 1.632301 | 0.001683 | 0.001630 | 0.001702 |
| integral_constant_test.test | RUN | 0.015998 | 0.037841 | 0.041262 | 0.000633 | 0.000678 | 0.001841 |
| has_virtual_destructor_test.test | RUN | 0.099398 | 0.249636 | 0.393708 | 0.001700 | 0.001758 | 0.001876 |
| has_unary_plus_test.test | RUN | 0.181434 | 0.977592 | 1.365141 | 0.001439 | 0.001764 | 0.001465 |
| has_unary_minus_test.test | RUN | 0.175040 | 0.940787 | 1.332760 | 0.001691 | 0.001624 | 0.001957 |
| has_trivial_move_constructor_test.test | RUN | 0.122365 | 0.369688 | 0.639755 | 0.001367 | 0.001384 | 0.001763 |
| has_trivial_move_assign_test.test | RUN | 0.115058 | 0.381490 | 0.664703 | 0.001701 | 0.001460 | 0.001617 |
| has_trivial_destructor_test.test | RUN | 0.107733 | 0.394149 | 0.646489 | 0.001491 | 0.001670 | 0.001871 |
| has_trivial_copy_test.test | RUN | 0.124610 | 0.401416 | 0.683459 | 0.001467 | 0.001701 | 0.001748 |
| has_trivial_constr_test.test | RUN | 0.123157 | 0.399288 | 0.675872 | 0.001510 | 0.001733 | 0.001950 |
| has_trivial_assign_test.test | RUN | 0.123488 | 0.385823 | 0.654086 | 0.001704 | 0.001804 | 0.001982 |
| has_right_shift_test.test | RUN | 0.183672 | 0.743479 | 1.407125 | 0.001497 | 0.001665 | 0.001599 |
| has_right_shift_assign_test.test | RUN | 0.170118 | 0.722066 | 1.347553 | 0.001566 | 0.001752 | 0.001464 |
| has_prefix_classes3_test.test | RUN | 0.128526 | 0.434906 | 0.652579 | 0.001648 | 0.001560 | 0.001938 |
| has_prefix_classes2_test.test | RUN | 0.129356 | 0.405735 | 0.713298 | 0.001709 | 0.002941 | 0.002046 |
| has_prefix_classes1_test.test | RUN | 0.140864 | 0.459057 | 0.673777 | 0.001550 | 0.001798 | 0.001877 |
| has_prefix_classes0_test.test | RUN | 0.133822 | 0.445712 | 0.722183 | 0.001625 | 0.001626 | 0.001884 |
| has_pre_increment_test.test | RUN | 0.172953 | 0.999397 | 1.299057 | 0.001393 | 0.001529 | 0.001984 |
| has_pre_decrement_test.test | RUN | 0.164749 | 0.968335 | 1.315486 | 0.001596 | 0.001822 | 0.001838 |
| has_postfix_classes3_test.test | RUN | 0.126696 | 0.426566 | 0.753417 | 0.001527 | 0.001750 | 0.001968 |
| has_postfix_classes2_test.test | RUN | 0.131809 | 0.453259 | 0.646124 | 0.001705 | 0.001495 | 0.001921 |
| has_postfix_classes1_test.test | RUN | 0.134839 | 0.461575 | 0.705960 | 0.001576 | 0.001547 | 0.001904 |
| has_postfix_classes0_test.test | RUN | 0.132091 | 0.434599 | 0.707722 | 0.001628 | 0.001599 | 0.001606 |
| has_post_increment_test.test | RUN | 0.172357 | 0.995919 | 1.311992 | 0.001578 | 0.003622 | 0.001920 |
| has_post_decrement_test.test | RUN | 0.164039 | 0.956680 | 1.374842 | 0.001673 | 0.001736 | 0.002039 |
| has_plus_test.test | RUN | 0.169752 | 0.766783 | 1.331104 | 0.001347 | 0.001618 | 0.001875 |
| has_plus_assign_test.test | RUN | 0.179330 | 0.761142 | 1.255214 | 0.001546 | 0.001638 | 0.001422 |
| has_operator_new_test.test | RUN | 0.117817 | 0.345335 | 0.592738 | 0.001419 | 0.001694 | 0.001788 |
| has_nothrow_destructor_test.test | RUN | 0.123548 | 0.413601 | 0.638625 | 0.001668 | 0.001537 | 0.001971 |
| has_nothrow_copy_test.test | RUN | 0.120345 | 0.409003 | 0.659765 | 0.001450 | 0.001773 | 0.001608 |
| has_nothrow_constr_test.test | RUN | 0.116442 | 0.396645 | 0.654987 | 0.001494 | 0.001509 | 0.001547 |
| has_nothrow_assign_test.test | RUN | 0.118319 | 0.359529 | 0.624854 | 0.001430 | 0.001765 | 0.001826 |
| has_not_equal_to_test.test | RUN | 0.173328 | 0.987469 | 1.315389 | 0.001477 | 0.001585 | 0.001939 |
| has_negate_test.test | RUN | 0.164955 | 0.706259 | 1.279062 | 0.001435 | 0.001772 | 0.001584 |
| has_multiplies_test.test | RUN | 0.168969 | 0.703018 | 1.333437 | 0.001857 | 0.001612 | 0.001498 |
| has_multiplies_assign_test.test | RUN | 0.171140 | 0.708836 | 1.283612 | 0.001808 | 0.001822 | 0.001519 |
| has_modulus_test.test | RUN | 0.219104 | 0.751566 | 1.320597 | 0.001620 | 0.001647 | 0.001885 |
| has_modulus_assign_test.test | RUN | 0.212256 | 0.752585 | 1.286159 | 0.001412 | 0.001439 | 0.001894 |
| has_minus_test.test | RUN | 0.183580 | 0.758163 | 1.346159 | 0.001711 | 0.001563 | 0.001717 |
| has_minus_assign_test.test | RUN | 0.184700 | 0.743605 | 1.359898 | 0.001663 | 0.001851 | 0.001845 |
| has_logical_or_test.test | RUN | 0.173221 | 0.704635 | 1.329463 | 0.001672 | 0.001644 | 0.001818 |
| has_logical_not_test.test | RUN | 0.168271 | 0.700111 | 1.261375 | 0.001352 | 0.003078 | 0.001826 |
| has_logical_and_test.test | RUN | 0.180461 | 0.731507 | 1.365205 | 0.001748 | 0.001724 | 0.001853 |
| has_less_test.test | RUN | 0.175291 | 0.973174 | 1.369632 | 0.001823 | 0.003315 | 0.001573 |
| has_less_equal_test.test | RUN | 0.179679 | 1.104639 | 1.341705 | 0.001440 | 0.001636 | 0.001915 |
| has_left_shift_test.test | RUN | 0.193859 | 1.055469 | 1.738644 | 0.001365 | 0.001552 | 0.001885 |
| has_left_shift_assign_test.test | RUN | 0.178441 | 0.864076 | 1.371663 | 0.001676 | 0.001771 | 0.001606 |
| has_greater_test.test | RUN | 0.175402 | 0.964270 | 1.331936 | 0.001558 | 0.001756 | 0.001413 |
| has_greater_equal_test.test | RUN | 0.173754 | 1.000704 | 1.346515 | 0.001744 | 0.001362 | 0.002079 |
| has_equal_to_test.test | RUN | 0.167746 | 0.990399 | 1.301708 | 0.001473 | 0.001469 | 0.001985 |
| has_divides_test.test | RUN | 0.166978 | 0.703660 | 1.358480 | 0.001699 | 0.001774 | 0.001301 |
| has_divides_assign_test.test | RUN | 0.173593 | 0.697299 | 1.371672 | 0.001549 | 0.001656 | 0.001925 |
| has_dereference_test.test | RUN | 0.164278 | 0.644481 | 1.297684 | 0.001831 | 0.001788 | 0.001730 |
| has_complement_test.test | RUN | 0.165803 | 0.926103 | 1.306358 | 0.001478 | 0.001817 | 0.002038 |
| has_bit_xor_test.test | RUN | 0.167708 | 0.710544 | 1.352548 | 0.001606 | 0.001738 | 0.001595 |
| has_bit_xor_assign_test.test | RUN | 0.171967 | 0.717470 | 1.351634 | 0.001630 | 0.001742 | 0.001962 |
| has_bit_or_test.test | RUN | 0.169148 | 0.725727 | 1.303633 | 0.001651 | 0.001803 | 0.001956 |
| has_bit_or_assign_test.test | RUN | 0.167107 | 0.717302 | 1.275988 | 0.001455 | 0.001686 | 0.001834 |
| has_bit_and_test.test | RUN | 0.168760 | 0.711032 | 1.391967 | 0.001525 | 0.001570 | 0.001864 |
| has_bit_and_assign_test.test | RUN | 0.170605 | 0.731497 | 1.370677 | 0.001477 | 0.001558 | 0.001896 |
| has_binary_classes9_test.test | RUN | 0.185984 | 0.818925 | 1.503948 | 0.001620 | 0.001808 | 0.001876 |
| has_binary_classes8_test.test | RUN | 0.184089 | 0.843853 | 1.438076 | 0.001373 | 0.001835 | 0.001951 |
| has_binary_classes7_test.test | RUN | 0.187653 | 0.847198 | 1.500809 | 0.001638 | 0.001566 | 0.001724 |
| has_binary_classes6_test.test | RUN | 0.190762 | 0.794535 | 1.509705 | 0.001540 | 0.001497 | 0.001880 |
| has_binary_classes5_test.test | RUN | 0.189219 | 0.796213 | 1.519927 | 0.001718 | 0.001840 | 0.001899 |
| has_binary_classes4_test.test | RUN | 0.185541 | 0.815061 | 1.453924 | 0.001486 | 0.001729 | 0.001940 |
| has_binary_classes3_test.test | RUN | 0.183841 | 0.819690 | 1.497709 | 0.001762 | 0.001725 | 0.002046 |
| has_binary_classes2_test.test | RUN | 0.188158 | 0.811719 | 1.487702 | 0.001742 | 0.001347 | 0.001858 |
| has_binary_classes1_test.test | RUN | 0.187770 | 0.826736 | 1.486416 | 0.001496 | 0.001626 | 0.001791 |
| has_binary_classes0_test.test | RUN | 0.191073 | 0.839337 | 1.491117 | 0.001608 | 0.001461 | 0.001888 |
| function_traits_test.test | RUN | 0.090607 | 0.208866 | 0.332839 | 0.001497 | 0.001470 | 0.001707 |
| floating_point_promotion_test.test | RUN | 0.089646 | 0.203530 | 0.305704 | 0.001658 | 0.001517 | 0.001784 |
| extent_test.test | RUN | 0.092512 | 0.213856 | 0.331862 | 0.001628 | 0.001497 | 0.002004 |
| enable_if_test.test | RUN | 0.085479 | 0.186279 | 0.266707 | 0.001393 | 0.001756 | 0.002094 |
| disjunction_test.test | RUN | 0.086934 | 0.199936 | 0.305687 | 0.001456 | 0.001812 | 0.003988 |
| detected_test.test | RUN | 0.086286 | 0.194803 | 0.249543 | 0.001687 | 0.001641 | 0.002080 |
| detected_or_test.test | RUN | 0.088612 | 0.205215 | 0.274703 | 0.001664 | 0.001513 | 0.001698 |
| decay_test.test | RUN | 0.203249 | 0.733379 | 1.541376 | 0.001413 | 0.001822 | 0.001668 |
| cxx14_aliases_test.test | RUN | 0.132571 | 0.297022 | 0.416670 | 0.001655 | 0.001823 | 0.001529 |
| copy_reference_test.test | RUN | 0.083728 | 0.198992 | 0.282350 | 0.001310 | 0.001620 | 0.001692 |
| copy_cv_test.test | RUN | 0.087812 | 0.201196 | 0.288662 | 0.001724 | 0.001403 | 0.001750 |
| copy_cv_ref_test.test | RUN | 0.114826 | 0.337054 | 0.634068 | 0.001170 | 0.001496 | 0.001493 |
| conjunction_test.test | RUN | 0.082262 | 0.204064 | 0.276498 | 0.001554 | 0.001666 | 0.001848 |
| conditional_test.test | RUN | 0.082190 | 0.200509 | 0.266432 | 0.001345 | 0.001465 | 0.001549 |
| common_type_test.test | RUN | 0.109350 | 0.297731 | 0.514271 | 0.001542 | 0.001800 | 0.001888 |
| common_type_sfinae_test.test | RUN | 0.082321 | 0.195104 | 0.281051 | 0.001561 | 0.001437 | 0.001766 |
| common_type_sfinae2_test.test | RUN | 0.080416 | 0.199166 | 0.283757 | 0.001312 | 0.001653 | 0.001922 |
| common_type_6_test.test | RUN | 0.081830 | 0.208667 | 0.296451 | 0.001444 | 0.001592 | 0.001898 |
| common_type_5_test.test | RUN | 0.086609 | 0.203833 | 0.278647 | 0.001457 | 0.001799 | 0.001827 |
| common_type_4_test.test | RUN | 0.089192 | 0.226671 | 0.319046 | 0.001446 | 0.001850 | 0.001688 |
| common_type_3_test.test | RUN | 0.082910 | 0.195301 | 0.239566 | 0.001380 | 0.001514 | 0.001912 |
| common_type_2_test.test | RUN | 0.107044 | 0.292141 | 0.524507 | 0.001334 | 0.001862 | 0.002928 |
| alignment_of_test.test | RUN | 0.089119 | 0.242425 | 0.359559 | 0.001447 | 0.001767 | 0.003070 |
| alignment_of_a2_test.test | RUN | 0.088869 | 0.235468 | 0.348331 | 0.001503 | 0.001686 | 0.001690 |
| aligned_storage_test.test | RUN | 0.091378 | 0.237299 | 0.333214 | 0.001550 | 0.001722 | 0.001961 |
| aligned_storage_empy_test.test | RUN | 0.103331 | 0.261407 | 0.419695 | 0.001396 | 0.001832 | 0.001824 |
| aligned_storage_a2_test.test | RUN | 0.091375 | 0.231522 | 0.320261 | 0.001696 | 0.001958 | 0.002030 |
| add_volatile_test.test | RUN | 0.181994 | 0.655797 | 1.400063 | 0.001508 | 0.001728 | 0.001686 |
| add_rvalue_reference_test.test | RUN | 0.203768 | 0.737349 | 1.579444 | 0.001425 | 0.001342 | 0.001922 |
| add_reference_test.test | RUN | 0.199642 | 0.709195 | 1.533065 | 0.001425 | 0.001810 | 0.001816 |
| add_pointer_test.test | RUN | 0.137674 | 0.410312 | 0.818816 | 0.001345 | 0.001663 | 0.001866 |
| add_lvalue_reference_test.test | RUN | 0.204039 | 0.716889 | 1.607476 | 0.001780 | 0.001527 | 0.001656 |
| add_cv_test.test | RUN | 0.194036 | 0.667967 | 1.467729 | 0.001468 | 0.001456 | 0.002002 |
| add_const_test.test | RUN | 0.193143 | 0.676349 | 1.415061 | 0.001561 | 0.001540 | 0.001883 |
| is_virtual_base_of_fail.test | COMPILE_FAIL | 0.080606 | 0.185421 | 0.260171 | — | — | — |
| is_stateless_fail.test | COMPILE_FAIL | 0.087500 | 0.180759 | 0.276553 | — | — | — |
| is_polymorphic_fail.test | COMPILE_FAIL | 0.080339 | 0.172998 | 0.267373 | — | — | — |
| is_nothrow_move_constructible_fail.test | COMPILE_FAIL | 0.080617 | 0.173132 | 0.236593 | — | — | — |
| is_nothrow_move_assignable_fail.test | COMPILE_FAIL | 0.079227 | 0.165738 | 0.234290 | — | — | — |
| is_list_constructible_fail.test | COMPILE_FAIL | 0.081256 | 0.174808 | 0.248860 | — | — | — |
| is_empty_fail.test | COMPILE_FAIL | 0.083203 | 0.178307 | 0.239815 | — | — | — |
| is_destructible_fail.test | COMPILE_FAIL | 0.080314 | 0.178109 | 0.248292 | — | — | — |
| is_default_constructible_fail.test | COMPILE_FAIL | 0.079787 | 0.175156 | 0.255960 | — | — | — |
| is_copy_constructible_fail.test | COMPILE_FAIL | 0.082692 | 0.179305 | 0.288251 | — | — | — |
| is_copy_assignable_fail.test | COMPILE_FAIL | 0.080038 | 0.176964 | 0.281536 | — | — | — |
| is_convertible_fail.test | COMPILE_FAIL | 0.079927 | 0.168517 | 0.280024 | — | — | — |
| is_convertible2_fail.test | COMPILE_FAIL | 0.079289 | 0.170906 | 0.245808 | — | — | — |
| is_constructible_fail.test | COMPILE_FAIL | 0.082174 | 0.174934 | 0.248336 | — | — | — |
| is_base_of_fail.test | COMPILE_FAIL | 0.080251 | 0.172209 | 0.247514 | — | — | — |
| is_assignable_fail.test | COMPILE_FAIL | 0.080992 | 0.168022 | 0.242348 | — | — | — |
| has_nothrow_destruct_fail.test | COMPILE_FAIL | 0.079237 | 0.160306 | 0.247429 | — | — | — |
| has_nothrow_copy_fail.test | COMPILE_FAIL | 0.082191 | 0.160775 | 0.257703 | — | — | — |
| has_nothrow_cons_fail.test | COMPILE_FAIL | 0.080458 | 0.158266 | 0.247509 | — | — | — |
| has_nothrow_assign_fail.test | COMPILE_FAIL | 0.080168 | 0.172212 | 0.242643 | — | — | — |
| common_type_fail.test | COMPILE_FAIL | 0.079918 | 0.168683 | 0.245204 | — | — | — |
| common_type2_fail.test | COMPILE_FAIL | 0.082449 | 0.166684 | 0.246217 | — | — | — |
| has_nothrow_assign_test_no_intrinsics.test | RUN | 0.120563 | 0.354504 | 0.649227 | 0.001573 | 0.001717 | 0.001783 |
| has_nothrow_constr_test_no_intrinsics.test | RUN | 0.117209 | 0.353431 | 0.639501 | 0.001454 | 0.001278 | 0.001442 |
| has_nothrow_copy_test_no_intrinsics.test | RUN | 0.119428 | 0.351939 | 0.648189 | 0.001326 | 0.001647 | 0.001716 |
| is_nothrow_move_assignable_test_no_intrinsics.test | RUN | 0.125282 | 0.352341 | 0.615173 | 0.001379 | 0.001129 | 0.001490 |
| is_nothrow_move_constructible_test_no_intrinsics.test | RUN | 0.083290 | 0.288516 | 0.384043 | 0.001250 | 0.001121 | 0.001363 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.979× | 0.969×, 0.990× | 0.979× |
| clang | 1.008× | 1.005×, 1.012× | 1.015× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| add_const_test.test | 10 | 0.000945s | 0.000915s | 0.000965s | byte equality observed |
| add_cv_test.test | 10 | 0.000942s | 0.000917s | 0.000955s | byte equality observed |
| add_lvalue_reference_test.test | 10 | 0.000961s | 0.000929s | 0.000969s | byte equality observed |
| add_pointer_test.test | 10 | 0.000944s | 0.000892s | 0.000987s | byte equality observed |
| add_reference_test.test | 10 | 0.000944s | 0.000911s | 0.000967s | byte equality observed |
| add_rvalue_reference_test.test | 10 | 0.000952s | 0.000922s | 0.000954s | byte equality observed |
| add_volatile_test.test | 10 | 0.000931s | 0.000918s | 0.000975s | byte equality observed |
| aligned_storage_a2_test.test | 10 | 0.001034s | 0.001008s | 0.001041s | byte equality observed |
| aligned_storage_empy_test.test | 10 | 0.000946s | 0.000917s | 0.000953s | byte equality observed |
| aligned_storage_test.test | 10 | 0.001041s | 0.001008s | 0.001044s | byte equality observed |
| alignment_of_a2_test.test | 10 | 0.000946s | 0.000940s | 0.000966s | byte equality observed |
| alignment_of_test.test | 10 | 0.000938s | 0.000936s | 0.000956s | byte equality observed |
| common_type_2_test.test | 10 | 0.000938s | 0.000946s | 0.000949s | byte equality observed |
| common_type_3_test.test | 10 | 0.000947s | 0.000960s | 0.000967s | byte equality observed |
| common_type_4_test.test | 10 | 0.000945s | 0.000939s | 0.000974s | byte equality observed |
| common_type_5_test.test | 10 | 0.000939s | 0.000927s | 0.000960s | byte equality observed |
| common_type_6_test.test | 10 | 0.000956s | 0.000932s | 0.000947s | byte equality observed |
| common_type_sfinae2_test.test | 10 | 0.000925s | 0.000942s | 0.000952s | byte equality observed |
| common_type_sfinae_test.test | 10 | 0.000947s | 0.000935s | 0.000958s | byte equality observed |
| common_type_test.test | 10 | 0.000938s | 0.000950s | 0.000981s | byte equality observed |
| conditional_test.test | 10 | 0.000947s | 0.000942s | 0.000949s | byte equality observed |
| conjunction_test.test | 10 | 0.000948s | 0.000949s | 0.000952s | byte equality observed |
| copy_cv_ref_test.test | 10 | 0.000955s | 0.000919s | 0.000953s | byte equality observed |
| copy_cv_test.test | 10 | 0.000959s | 0.000933s | 0.000961s | byte equality observed |
| copy_reference_test.test | 10 | 0.000933s | 0.000967s | 0.000962s | byte equality observed |
| cxx14_aliases_test.test | 10 | 0.000951s | 0.000948s | 0.000944s | byte equality observed |
| decay_test.test | 10 | 0.000956s | 0.000944s | 0.000961s | byte equality observed |
| detected_or_test.test | 10 | 0.000938s | 0.000939s | 0.000962s | byte equality observed |
| detected_test.test | 10 | 0.000942s | 0.000919s | 0.000970s | byte equality observed |
| disjunction_test.test | 10 | 0.000941s | 0.000926s | 0.000978s | byte equality observed |
| enable_if_test.test | 10 | 0.000947s | 0.000920s | 0.000965s | byte equality observed |
| extent_test.test | 10 | 0.000943s | 0.000928s | 0.000972s | byte equality observed |
| floating_point_promotion_test.test | 10 | 0.000955s | 0.000921s | 0.000975s | byte equality observed |
| function_traits_test.test | 10 | 0.000939s | 0.000930s | 0.000971s | byte equality observed |
| has_binary_classes0_test.test | 10 | 0.000933s | 0.000905s | 0.000996s | byte equality observed |
| has_binary_classes1_test.test | 10 | 0.000932s | 0.000941s | 0.000962s | byte equality observed |
| has_binary_classes2_test.test | 10 | 0.000929s | 0.000920s | 0.000973s | byte equality observed |
| has_binary_classes3_test.test | 10 | 0.000948s | 0.000932s | 0.000968s | byte equality observed |
| has_binary_classes4_test.test | 10 | 0.000964s | 0.000925s | 0.000990s | byte equality observed |
| has_binary_classes5_test.test | 10 | 0.000935s | 0.000948s | 0.000973s | byte equality observed |
| has_binary_classes6_test.test | 10 | 0.000951s | 0.000922s | 0.000974s | byte equality observed |
| has_binary_classes7_test.test | 10 | 0.000935s | 0.000934s | 0.000954s | byte equality observed |
| has_binary_classes8_test.test | 10 | 0.000944s | 0.000920s | 0.000971s | byte equality observed |
| has_binary_classes9_test.test | 10 | 0.000949s | 0.000912s | 0.000964s | byte equality observed |
| has_bit_and_assign_test.test | 10 | 0.000950s | 0.000914s | 0.000954s | byte equality observed |
| has_bit_and_test.test | 10 | 0.000935s | 0.000924s | 0.000952s | byte equality observed |
| has_bit_or_assign_test.test | 10 | 0.000968s | 0.000913s | 0.000972s | byte equality observed |
| has_bit_or_test.test | 10 | 0.000950s | 0.000936s | 0.000959s | byte equality observed |
| has_bit_xor_assign_test.test | 10 | 0.000943s | 0.000926s | 0.000967s | byte equality observed |
| has_bit_xor_test.test | 10 | 0.000933s | 0.000928s | 0.000955s | byte equality observed |
| has_complement_test.test | 10 | 0.000949s | 0.000931s | 0.000961s | byte equality observed |
| has_dereference_test.test | 10 | 0.000941s | 0.000909s | 0.000969s | byte equality observed |
| has_divides_assign_test.test | 10 | 0.000945s | 0.000940s | 0.000956s | byte equality observed |
| has_divides_test.test | 10 | 0.000933s | 0.000917s | 0.000951s | byte equality observed |
| has_equal_to_test.test | 10 | 0.000941s | 0.000936s | 0.000984s | byte equality observed |
| has_greater_equal_test.test | 10 | 0.000928s | 0.000938s | 0.000948s | byte equality observed |
| has_greater_test.test | 10 | 0.000944s | 0.000916s | 0.000964s | byte equality observed |
| has_left_shift_assign_test.test | 10 | 0.000941s | 0.000928s | 0.000955s | byte equality observed |
| has_left_shift_test.test | 10 | 0.000942s | 0.000937s | 0.000955s | byte equality observed |
| has_less_equal_test.test | 10 | 0.000919s | 0.000914s | 0.000946s | byte equality observed |
| has_less_test.test | 10 | 0.000936s | 0.000925s | 0.000949s | byte equality observed |
| has_logical_and_test.test | 10 | 0.000935s | 0.000938s | 0.000938s | byte equality observed |
| has_logical_not_test.test | 10 | 0.000939s | 0.000910s | 0.000956s | byte equality observed |
| has_logical_or_test.test | 10 | 0.000942s | 0.000931s | 0.000957s | byte equality observed |
| has_minus_assign_test.test | 10 | 0.000953s | 0.000928s | 0.000960s | byte equality observed |
| has_minus_test.test | 10 | 0.000958s | 0.000921s | 0.000954s | byte equality observed |
| has_modulus_assign_test.test | 10 | 0.000928s | 0.000911s | 0.000952s | byte equality observed |
| has_modulus_test.test | 10 | 0.000921s | 0.000924s | 0.000966s | byte equality observed |
| has_multiplies_assign_test.test | 10 | 0.000938s | 0.000933s | 0.000976s | byte equality observed |
| has_multiplies_test.test | 10 | 0.000932s | 0.000925s | 0.000947s | byte equality observed |
| has_negate_test.test | 10 | 0.000926s | 0.000924s | 0.000974s | byte equality observed |
| has_not_equal_to_test.test | 10 | 0.000927s | 0.000918s | 0.000956s | byte equality observed |
| has_nothrow_assign_test.test | 10 | 0.000942s | 0.000940s | 0.000946s | byte equality observed |
| has_nothrow_assign_test_no_intrinsics.test | 10 | 0.000931s | 0.000919s | 0.000965s | byte equality observed |
| has_nothrow_constr_test.test | 10 | 0.000921s | 0.000937s | 0.000942s | byte equality observed |
| has_nothrow_constr_test_no_intrinsics.test | 10 | 0.000943s | 0.000938s | 0.000977s | byte equality observed |
| has_nothrow_copy_test.test | 10 | 0.000935s | 0.000931s | 0.000960s | byte equality observed |
| has_nothrow_copy_test_no_intrinsics.test | 10 | 0.000923s | 0.000924s | 0.000956s | byte equality observed |
| has_nothrow_destructor_test.test | 10 | 0.000960s | 0.000914s | 0.000941s | byte equality observed |
| has_operator_new_test.test | 10 | 0.000951s | 0.000913s | 0.000965s | byte equality observed |
| has_plus_assign_test.test | 10 | 0.000945s | 0.000924s | 0.000943s | byte equality observed |
| has_plus_test.test | 10 | 0.000932s | 0.000913s | 0.000953s | byte equality observed |
| has_post_decrement_test.test | 10 | 0.000941s | 0.000972s | 0.000956s | byte equality observed |
| has_post_increment_test.test | 10 | 0.000937s | 0.000961s | 0.000958s | byte equality observed |
| has_postfix_classes0_test.test | 10 | 0.000972s | 0.000924s | 0.000952s | byte equality observed |
| has_postfix_classes1_test.test | 10 | 0.000946s | 0.000947s | 0.000960s | byte equality observed |
| has_postfix_classes2_test.test | 10 | 0.000967s | 0.000941s | 0.000951s | byte equality observed |
| has_postfix_classes3_test.test | 10 | 0.000937s | 0.000936s | 0.000956s | byte equality observed |
| has_pre_decrement_test.test | 10 | 0.000946s | 0.000933s | 0.000944s | byte equality observed |
| has_pre_increment_test.test | 10 | 0.000941s | 0.000918s | 0.000960s | byte equality observed |
| has_prefix_classes0_test.test | 10 | 0.000946s | 0.000942s | 0.000938s | byte equality observed |
| has_prefix_classes1_test.test | 10 | 0.000937s | 0.000935s | 0.000939s | byte equality observed |
| has_prefix_classes2_test.test | 10 | 0.000947s | 0.000920s | 0.000983s | byte equality observed |
| has_prefix_classes3_test.test | 10 | 0.000940s | 0.000927s | 0.000950s | byte equality observed |
| has_right_shift_assign_test.test | 10 | 0.000959s | 0.000925s | 0.000957s | byte equality observed |
| has_right_shift_test.test | 10 | 0.000947s | 0.000916s | 0.000965s | byte equality observed |
| has_trivial_assign_test.test | 10 | 0.001009s | 0.000981s | 0.001009s | byte equality observed |
| has_trivial_constr_test.test | 10 | 0.000993s | 0.000962s | 0.001014s | native test oracle; output varies |
| has_trivial_copy_test.test | 10 | 0.001000s | 0.001011s | 0.001046s | native test oracle; output varies |
| has_trivial_destructor_test.test | 10 | 0.000951s | 0.000933s | 0.000967s | byte equality observed |
| has_trivial_move_assign_test.test | 10 | 0.000944s | 0.000920s | 0.000959s | byte equality observed |
| has_trivial_move_constructor_test.test | 10 | 0.000964s | 0.000926s | 0.000983s | byte equality observed |
| has_unary_minus_test.test | 10 | 0.000937s | 0.000912s | 0.000967s | byte equality observed |
| has_unary_plus_test.test | 10 | 0.000965s | 0.000916s | 0.000962s | byte equality observed |
| has_virtual_destructor_test.test | 10 | 0.000955s | 0.000941s | 0.000954s | byte equality observed |
| integral_constant_test.test | 10 | 0.000453s | 0.000442s | 0.000970s | byte equality observed |
| is_abstract_test.test | 10 | 0.000980s | 0.000935s | 0.000947s | byte equality observed |
| is_arithmetic_test.test | 10 | 0.000961s | 0.000916s | 0.000963s | byte equality observed |
| is_array_test.test | 10 | 0.000950s | 0.000919s | 0.000979s | byte equality observed |
| is_assignable_test.test | 10 | 0.000958s | 0.000926s | 0.000969s | byte equality observed |
| is_base_and_derived_test.test | 10 | 0.000949s | 0.000927s | 0.000957s | byte equality observed |
| is_base_of_test.test | 10 | 0.000974s | 0.000937s | 0.000970s | byte equality observed |
| is_bounded_array_test.test | 10 | 0.000963s | 0.000915s | 0.000963s | byte equality observed |
| is_class_test.test | 10 | 0.000941s | 0.000926s | 0.000958s | byte equality observed |
| is_complete_test.test | 10 | 0.000956s | 0.000902s | 0.000975s | byte equality observed |
| is_complex_test.test | 10 | 0.000966s | 0.000930s | 0.000953s | byte equality observed |
| is_compound_test.test | 10 | 0.000948s | 0.000927s | 0.000965s | byte equality observed |
| is_const_test.test | 10 | 0.000946s | 0.000921s | 0.000969s | byte equality observed |
| is_constructible_test.test | 10 | 0.000960s | 0.000937s | 0.000976s | byte equality observed |
| is_convertible_test.test | 10 | 0.000972s | 0.000925s | 0.000960s | byte equality observed |
| is_copy_assignable_test.test | 10 | 0.000966s | 0.000914s | 0.000960s | byte equality observed |
| is_copy_constructible_test.test | 10 | 0.000947s | 0.000915s | 0.000955s | byte equality observed |
| is_default_constr_test.test | 10 | 0.000955s | 0.000911s | 0.000956s | byte equality observed |
| is_destructible_test.test | 10 | 0.000949s | 0.000914s | 0.000943s | byte equality observed |
| is_detected_exact_test.test | 10 | 0.000966s | 0.000915s | 0.000953s | byte equality observed |
| is_detected_test.test | 10 | 0.000927s | 0.000911s | 0.000985s | byte equality observed |
| is_empty_test.test | 10 | 0.000960s | 0.000912s | 0.000956s | byte equality observed |
| is_enum_test.test | 10 | 0.000954s | 0.000911s | 0.000960s | byte equality observed |
| is_final_test.test | 10 | 0.000939s | 0.000915s | 0.000948s | byte equality observed |
| is_float_test.test | 10 | 0.000966s | 0.000935s | 0.000954s | byte equality observed |
| is_floating_point_test.test | 10 | 0.000958s | 0.000904s | 0.000984s | byte equality observed |
| is_function_test.test | 10 | 0.000941s | 0.000930s | 0.000955s | byte equality observed |
| is_fundamental_test.test | 10 | 0.000959s | 0.000905s | 0.000952s | byte equality observed |
| is_integral_test.test | 10 | 0.000945s | 0.000926s | 0.000970s | byte equality observed |
| is_list_constructible_test.test | 10 | 0.000935s | 0.000903s | 0.000968s | byte equality observed |
| is_lvalue_reference_test.test | 10 | 0.000964s | 0.000923s | 0.000963s | byte equality observed |
| is_member_func_test.test | 10 | 0.000954s | 0.000910s | 0.000962s | byte equality observed |
| is_member_obj_test.test | 10 | 0.000962s | 0.000907s | 0.000963s | byte equality observed |
| is_member_pointer_test.test | 10 | 0.000977s | 0.000902s | 0.000948s | byte equality observed |
| is_noncopyable_test.test | 10 | 0.000948s | 0.000916s | 0.000955s | byte equality observed |
| is_nothrow_move_assignable_test.test | 10 | 0.000954s | 0.000915s | 0.000958s | byte equality observed |
| is_nothrow_move_assignable_test_no_intrinsics.test | 10 | 0.000972s | 0.000916s | 0.000949s | byte equality observed |
| is_nothrow_move_constructible_test.test | 10 | 0.000964s | 0.000913s | 0.000960s | byte equality observed |
| is_nothrow_move_constructible_test_no_intrinsics.test | 10 | 0.000963s | 0.000905s | 0.000971s | byte equality observed |
| is_nothrow_swappable_test.test | 10 | 0.000960s | 0.000923s | 0.000973s | byte equality observed |
| is_object_test.test | 10 | 0.000962s | 0.000917s | 0.000996s | byte equality observed |
| is_pod_test.test | 10 | 0.000956s | 0.000924s | 0.001024s | byte equality observed |
| is_pointer_test.test | 10 | 0.000962s | 0.000894s | 0.001001s | byte equality observed |
| is_polymorphic_test.test | 10 | 0.000962s | 0.000906s | 0.001014s | byte equality observed |
| is_reference_test.test | 10 | 0.000949s | 0.000914s | 0.001028s | byte equality observed |
| is_rvalue_reference_test.test | 10 | 0.000956s | 0.000906s | 0.001016s | byte equality observed |
| is_same_test.test | 10 | 0.000983s | 0.000925s | 0.001016s | byte equality observed |
| is_scalar_test.test | 10 | 0.000962s | 0.000918s | 0.001012s | byte equality observed |
| is_scoped_enum_test.test | 10 | 0.000987s | 0.000917s | 0.001018s | byte equality observed |
| is_signed_test.test | 10 | 0.000968s | 0.000931s | 0.001024s | byte equality observed |
| is_stateless_test.test | 10 | 0.000954s | 0.000919s | 0.001038s | byte equality observed |
| is_swappable_test.test | 10 | 0.000964s | 0.000926s | 0.001028s | byte equality observed |
| is_trivially_copyable_test.test | 10 | 0.000993s | 0.000965s | 0.001057s | byte equality observed |
| is_unbounded_array_test.test | 10 | 0.001004s | 0.000950s | 0.001029s | byte equality observed |
| is_union_test.test | 10 | 0.001017s | 0.000923s | 0.001011s | byte equality observed |
| is_unscoped_enum_test.test | 10 | 0.001006s | 0.000912s | 0.001018s | byte equality observed |
| is_unsigned_test.test | 10 | 0.001031s | 0.000916s | 0.001035s | byte equality observed |
| is_virtual_base_of_test.test | 10 | 0.001025s | 0.000900s | 0.001025s | byte equality observed |
| is_void_test.test | 10 | 0.001011s | 0.000938s | 0.001026s | byte equality observed |
| is_volatile_test.test | 10 | 0.001004s | 0.000906s | 0.001025s | byte equality observed |
| make_signed_test.test | 10 | 0.001011s | 0.000920s | 0.001040s | byte equality observed |
| make_unsigned_test.test | 10 | 0.001059s | 0.000899s | 0.001004s | byte equality observed |
| make_void_test.test | 10 | 0.001067s | 0.000907s | 0.001012s | byte equality observed |
| mpl_interop_test1.test | 10 | 0.000484s | 0.000434s | 0.000996s | byte equality observed |
| mpl_interop_test2.test | 10 | 0.000503s | 0.000441s | 0.001028s | byte equality observed |
| mpl_interop_test3.test | 10 | 0.000505s | 0.000424s | 0.001030s | byte equality observed |
| negation_test.test | 10 | 0.001109s | 0.000947s | 0.001027s | byte equality observed |
| promote_basic_test.test | 10 | 0.000493s | 0.000437s | 0.001048s | byte equality observed |
| promote_enum_msvc_bug_test.test | 10 | 0.000492s | 0.000434s | 0.001019s | byte equality observed |
| promote_enum_test.test | 10 | 0.000492s | 0.000441s | 0.001035s | byte equality observed |
| promote_mpl_test.test | 10 | 0.000492s | 0.000428s | 0.001020s | byte equality observed |
| rank_test.test | 10 | 0.001090s | 0.000919s | 0.001020s | byte equality observed |
| remove_all_extents_test.test | 10 | 0.001074s | 0.000897s | 0.001026s | byte equality observed |
| remove_bounds_test.test | 10 | 0.001071s | 0.000912s | 0.001008s | byte equality observed |
| remove_const_test.test | 10 | 0.001083s | 0.000908s | 0.001012s | byte equality observed |
| remove_cv_ref_test.test | 10 | 0.001061s | 0.000922s | 0.001032s | byte equality observed |
| remove_cv_test.test | 10 | 0.001055s | 0.000899s | 0.001008s | byte equality observed |
| remove_extent_test.test | 10 | 0.001093s | 0.000903s | 0.001046s | byte equality observed |
| remove_pointer_test.test | 10 | 0.001058s | 0.000909s | 0.001037s | byte equality observed |
| remove_reference_test.test | 10 | 0.001075s | 0.000913s | 0.001033s | byte equality observed |
| remove_volatile_test.test | 10 | 0.001075s | 0.000908s | 0.001020s | byte equality observed |
| tricky_abstract_type_test.test | 10 | 0.001058s | 0.000933s | 0.001017s | byte equality observed |
| tricky_add_pointer_test.test | 10 | 0.001052s | 0.000882s | 0.001014s | byte equality observed |
| tricky_function_type_test.test | 10 | 0.001050s | 0.000921s | 0.001031s | byte equality observed |
| tricky_incomplete_type_test.test | 10 | 0.001061s | 0.000916s | 0.001008s | byte equality observed |
| tricky_is_enum_test.test | 10 | 0.001066s | 0.000911s | 0.001020s | byte equality observed |
| tricky_partial_spec_test.test | 10 | 0.001055s | 0.000910s | 0.001024s | byte equality observed |
| tricky_rvalue_test.test | 10 | 0.001046s | 0.000920s | 0.001018s | byte equality observed |
| type_identity_test.test | 10 | 0.001059s | 0.000929s | 0.000992s | byte equality observed |
| type_traits_test.test | 10 | 0.000488s | 0.000434s | 0.001018s | byte equality observed |
| type_with_alignment_test.test | 10 | 0.001192s | 0.001043s | 0.001140s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
