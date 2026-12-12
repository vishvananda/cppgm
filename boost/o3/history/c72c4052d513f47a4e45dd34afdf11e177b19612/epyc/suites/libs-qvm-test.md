# libs/qvm/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| math_test.test | RUN | 0.331213 | 0.876069 | 1.190111 | 0.002492 | 0.002185 | 0.002526 |
| mat_traits_array_test.test | RUN | 0.261741 | 0.871834 | 0.951213 | 0.001839 | 0.001766 | 0.001656 |
| mat_traits_std_array_test.test | RUN | 0.263795 | 0.693733 | 0.976533 | 0.001774 | 0.001840 | 0.001580 |
| vec_traits_array_test.test | RUN | 0.228499 | 0.679194 | 0.814628 | 0.001802 | 0.001852 | 0.001722 |
| vec_traits_gnuc_test.test | RUN | 0.419163 | 0.862713 | 1.664261 | 0.001762 | 0.001574 | 0.002083 |
| vec_traits_std_array_test.test | RUN | 0.226267 | 0.541151 | 0.824083 | 0.001979 | 0.001880 | 0.001607 |
| quat_traits_array_test.test | RUN | 0.224833 | 0.694377 | 0.776628 | 0.001648 | 0.001844 | 0.002064 |
| quat_traits_std_array_test.test | RUN | 0.223514 | 0.532726 | 0.783073 | 0.002021 | 0.001690 | 0.002126 |
| access_m_test.test | RUN | 0.357037 | 1.318808 | 1.780812 | 0.001688 | 0.002038 | 0.002046 |
| access_m_fail1.test | COMPILE_FAIL | 0.037695 | 0.059908 | 0.112557 | — | — | — |
| access_m_fail2.test | COMPILE_FAIL | 0.035567 | 0.056242 | 0.123988 | — | — | — |
| access_q_test.test | RUN | 0.303422 | 0.646838 | 1.059204 | 0.001928 | 0.001772 | 0.002048 |
| access_q_fail.test | COMPILE_FAIL | 0.029148 | 0.047771 | 0.094971 | — | — | — |
| access_v_test.test | RUN | 0.306703 | 0.696927 | 1.026951 | 0.001812 | 0.001853 | 0.002068 |
| access_v_fail1.test | COMPILE_FAIL | 0.024536 | 0.042885 | 0.084457 | — | — | — |
| access_v_fail2.test | COMPILE_FAIL | 0.026715 | 0.043204 | 0.078564 | — | — | — |
| assign_test.test | RUN | 0.460645 | 1.076227 | 1.822622 | 0.001877 | 0.002026 | 0.002086 |
| to_string_test.test | RUN | 0.533900 | 1.733523 | 10.135715 | 0.001832 | 0.001747 | 0.001955 |
| cmp_vv_test.test | RUN | 0.375659 | 0.897629 | 1.283264 | 0.001628 | 0.001949 | 0.001927 |
| cross_test.test | RUN | 0.372486 | 0.816805 | 1.304104 | 0.001736 | 0.001915 | 0.002160 |
| div_eq_vs_test.test | RUN | 0.347606 | 0.751033 | 1.239311 | 0.001716 | 0.002044 | 0.002134 |
| div_vs_test.test | RUN | 0.360044 | 0.937037 | 1.257782 | 0.001872 | 0.001880 | 0.001872 |
| dot_vv_test.test | RUN | 0.342547 | 0.815475 | 1.237458 | 0.001783 | 0.001948 | 0.002092 |
| eq_vv_test.test | RUN | 0.378207 | 0.920948 | 1.319822 | 0.001563 | 0.001647 | 0.001670 |
| mag_v_test.test | RUN | 0.345431 | 0.779026 | 1.128401 | 0.001915 | 0.001821 | 0.001540 |
| mag_sqr_v_test.test | RUN | 0.343908 | 0.750002 | 1.208317 | 0.001955 | 0.001944 | 0.001946 |
| minus_v_test.test | RUN | 0.351728 | 0.869472 | 1.313062 | 0.001678 | 0.001823 | 0.001471 |
| minus_eq_vv_test.test | RUN | 0.352047 | 0.851982 | 1.288946 | 0.001755 | 0.001888 | 0.001526 |
| minus_vv_test.test | RUN | 0.361884 | 0.925072 | 1.236299 | 0.001970 | 0.001971 | 0.001972 |
| mul_eq_vs_test.test | RUN | 0.348179 | 0.738521 | 1.236946 | 0.001956 | 0.001856 | 0.001756 |
| mul_vs_test.test | RUN | 0.363285 | 0.931497 | 1.313817 | 0.001716 | 0.002044 | 0.001712 |
| mul_sv_test.test | RUN | 0.367511 | 0.900195 | 1.261469 | 0.001576 | 0.002086 | 0.001451 |
| mul_vm_test.test | RUN | 0.500805 | 1.645341 | 1.874749 | 0.001702 | 0.001800 | 0.002029 |
| normalize_v_test.test | RUN | 0.376212 | 1.160941 | 1.371398 | 0.001822 | 0.002004 | 0.001415 |
| plus_eq_vv_test.test | RUN | 0.357715 | 0.834803 | 1.271438 | 0.001825 | 0.001715 | 0.001829 |
| plus_vv_test.test | RUN | 0.371424 | 0.909484 | 1.307233 | 0.001714 | 0.002089 | 0.001835 |
| scalar_cast_v_test.test | RUN | 0.335980 | 0.696330 | 1.139768 | 0.001668 | 0.001668 | 0.001752 |
| vec_index_test.test | RUN | 0.292799 | 0.699001 | 1.018322 | 0.001950 | 0.001784 | 0.002154 |
| vec_register_test.test | RUN | 0.194788 | 0.618052 | 0.733364 | 0.002012 | 0.002022 | 0.001656 |
| cmp_mm_test.test | RUN | 0.576596 | 2.003572 | 2.595196 | 0.002014 | 0.001810 | 0.002189 |
| determinant_test.test | RUN | 0.399806 | 1.008853 | 1.426276 | 0.001803 | 0.001654 | 0.002214 |
| div_eq_ms_test.test | RUN | 0.417881 | 0.949901 | 1.684341 | 0.002072 | 0.001890 | 0.001924 |
| div_ms_test.test | RUN | 0.471478 | 1.499062 | 1.995805 | 0.001838 | 0.001872 | 0.001930 |
| eq_mm_test.test | RUN | 0.561570 | 1.852745 | 2.450037 | 0.001521 | 0.001982 | 0.001900 |
| minus_m_test.test | RUN | 0.473435 | 1.473994 | 1.893093 | 0.001872 | 0.002012 | 0.002072 |
| minus_eq_mm_test.test | RUN | 0.455219 | 1.386750 | 1.754272 | 0.002058 | 0.002088 | 0.002058 |
| minus_mm_test.test | RUN | 0.491447 | 1.762794 | 2.112664 | 0.002010 | 0.001987 | 0.001895 |
| mul_eq_mm_test.test | RUN | 0.414355 | 1.279456 | 1.636958 | 0.001482 | 0.002128 | 0.001933 |
| mul_eq_ms_test.test | RUN | 0.410310 | 0.978915 | 1.619261 | 0.001950 | 0.001925 | 0.001973 |
| mul_mm_test.test | RUN | 0.559955 | 2.897148 | 2.562838 | 0.001897 | 0.001946 | 0.002029 |
| mul_ms_test.test | RUN | 0.475121 | 1.541640 | 2.096828 | 0.001648 | 0.002026 | 0.001834 |
| mul_sm_test.test | RUN | 0.487258 | 1.518237 | 2.093437 | 0.001508 | 0.001992 | 0.001926 |
| mul_mv_test.test | RUN | 0.506799 | 1.659064 | 2.060256 | 0.002012 | 0.001935 | 0.001900 |
| inverse_m_test.test | RUN | 0.638624 | 2.944892 | 2.815456 | 0.002076 | 0.001976 | 0.002214 |
| plus_eq_mm_test.test | RUN | 0.446469 | 1.412664 | 1.794525 | 0.001976 | 0.002026 | 0.002148 |
| plus_mm_test.test | RUN | 0.496121 | 1.723508 | 2.138101 | 0.001934 | 0.002036 | 0.001862 |
| scalar_cast_m_test.test | RUN | 0.380648 | 0.805869 | 1.322850 | 0.001936 | 0.001966 | 0.002266 |
| mat_index_test.test | RUN | 0.298802 | 0.771414 | 1.095508 | 0.002002 | 0.001890 | 0.001980 |
| cmp_qq_test.test | RUN | 0.336073 | 0.704251 | 1.118176 | 0.001772 | 0.001958 | 0.002140 |
| conjugate_test.test | RUN | 0.337922 | 0.734876 | 1.144589 | 0.001828 | 0.002052 | 0.002060 |
| normalize_q_test.test | RUN | 0.343963 | 0.805500 | 1.204225 | 0.001980 | 0.001812 | 0.002065 |
| div_eq_qs_test.test | RUN | 0.333537 | 0.706331 | 1.171703 | 0.001937 | 0.001870 | 0.001750 |
| div_qs_test.test | RUN | 0.339949 | 0.728341 | 1.182438 | 0.001818 | 0.001785 | 0.002032 |
| dot_qq_test.test | RUN | 0.342991 | 0.707900 | 1.167344 | 0.001862 | 0.001998 | 0.002028 |
| eq_qq_test.test | RUN | 0.346338 | 0.743194 | 1.155068 | 0.001975 | 0.002023 | 0.002010 |
| inverse_q_test.test | RUN | 0.402795 | 0.989617 | 1.398551 | 0.001940 | 0.002085 | 0.002112 |
| mag_q_test.test | RUN | 0.350656 | 0.743355 | 1.198436 | 0.001518 | 0.001781 | 0.001932 |
| mag_sqr_q_test.test | RUN | 0.331618 | 0.747569 | 1.161672 | 0.001875 | 0.002062 | 0.001955 |
| minus_q_test.test | RUN | 0.345903 | 0.727386 | 1.128396 | 0.001942 | 0.002100 | 0.001944 |
| minus_eq_qq_test.test | RUN | 0.339599 | 0.734151 | 1.145496 | 0.001956 | 0.002038 | 0.001937 |
| minus_qq_test.test | RUN | 0.341596 | 0.754997 | 1.186728 | 0.001990 | 0.002090 | 0.001756 |
| mul_eq_qs_test.test | RUN | 0.340123 | 0.697804 | 1.142615 | 0.001968 | 0.001890 | 0.001963 |
| mul_qs_test.test | RUN | 0.341492 | 0.742261 | 1.155380 | 0.002327 | 0.002048 | 0.002039 |
| mul_qv_test.test | RUN | 0.418890 | 1.008554 | 1.517824 | 0.002010 | 0.001908 | 0.002078 |
| mul_qq_test.test | RUN | 0.415032 | 1.011448 | 1.481982 | 0.001958 | 0.001855 | 0.001799 |
| mul_eq_qq_test.test | RUN | 0.419213 | 1.016200 | 1.482501 | 0.001953 | 0.002093 | 0.001958 |
| plus_eq_qq_test.test | RUN | 0.334232 | 0.708238 | 1.154535 | 0.001840 | 0.001952 | 0.001872 |
| plus_qq_test.test | RUN | 0.341973 | 0.746164 | 1.157507 | 0.002038 | 0.002082 | 0.002040 |
| scalar_cast_q_test.test | RUN | 0.338736 | 0.684175 | 1.146552 | 0.001884 | 0.002025 | 0.001984 |
| slerp_test.test | RUN | 0.362350 | 1.416811 | 1.378492 | 0.025923 | 0.019866 | 0.021348 |
| convert_to_test.test | RUN | 0.485753 | 1.280611 | 2.109373 | 0.001873 | 0.001783 | 0.001755 |
| rot_mat_test.test | RUN | 0.758097 | 5.736273 | 5.932631 | 0.072169 | 0.055020 | 0.049651 |
| rot_quat_test.test | RUN | 0.423910 | 1.200907 | 1.463647 | 0.002026 | 0.001956 | 0.002054 |
| rotx_mat_test.test | RUN | 0.461615 | 1.534542 | 1.901097 | 0.001828 | 0.002104 | 0.002091 |
| rotx_quat_test.test | RUN | 0.394356 | 1.017247 | 1.347603 | 0.001842 | 0.001914 | 0.001745 |
| roty_mat_test.test | RUN | 0.453380 | 1.526118 | 1.870397 | 0.001883 | 0.001972 | 0.002014 |
| roty_quat_test.test | RUN | 0.406159 | 1.011435 | 1.393835 | 0.001888 | 0.001861 | 0.001950 |
| rotz_mat_test.test | RUN | 0.477887 | 1.784416 | 1.747176 | 0.001882 | 0.001912 | 0.001852 |
| rotz_quat_test.test | RUN | 0.404810 | 1.028304 | 1.415702 | 0.001923 | 0.001928 | 0.001982 |
| zero_vec_test.test | RUN | 0.344576 | 0.877266 | 1.224726 | 0.001981 | 0.001853 | 0.002078 |
| zero_mat_test.test | RUN | 0.427456 | 1.411962 | 1.625290 | 0.001789 | 0.001656 | 0.001896 |
| zero_quat_test.test | RUN | 0.335649 | 0.755687 | 1.116176 | 0.001875 | 0.001982 | 0.001952 |
| identity_mat_test.test | RUN | 0.401456 | 1.052890 | 1.443738 | 0.001835 | 0.001847 | 0.001761 |
| identity_quat_test.test | RUN | 0.339894 | 0.694913 | 1.169944 | 0.002114 | 0.002060 | 0.002042 |
| col_test.test | RUN | 0.659809 | 2.222922 | 3.191408 | 0.002024 | 0.001774 | 0.001955 |
| col_mat_test.test | RUN | 0.432086 | 1.031623 | 1.502660 | 0.001900 | 0.002018 | 0.002050 |
| neg_col_test.test | RUN | 0.478648 | 1.405743 | 2.000331 | 0.001847 | 0.002076 | 0.001971 |
| neg_row_test.test | RUN | 0.491397 | 1.425621 | 1.963244 | 0.002044 | 0.001651 | 0.001942 |
| del_col_test.test | RUN | 0.505095 | 1.585613 | 1.989384 | 0.002020 | 0.001895 | 0.002028 |
| del_row_test.test | RUN | 0.496725 | 1.542332 | 1.992873 | 0.001917 | 0.002078 | 0.002044 |
| del_row_col_test.test | RUN | 0.696831 | 2.987784 | 3.779775 | 0.001942 | 0.001944 | 0.001874 |
| swap_cols_test.test | RUN | 0.834318 | 3.860796 | 4.544375 | 0.001721 | 0.001899 | 0.001987 |
| swap_rows_test.test | RUN | 0.918200 | 4.113386 | 4.319615 | 0.001871 | 0.002026 | 0.001882 |
| diag_test.test | RUN | 0.429699 | 1.056676 | 1.707407 | 0.001884 | 0.001908 | 0.001794 |
| diag_mat_test.test | RUN | 0.442837 | 1.037654 | 1.480885 | 0.001868 | 0.001881 | 0.001874 |
| row_test.test | RUN | 0.625171 | 2.139532 | 3.050035 | 0.001930 | 0.002110 | 0.002020 |
| row_mat_test.test | RUN | 0.417068 | 0.963613 | 1.563825 | 0.001934 | 0.001848 | 0.001935 |
| transpose_test.test | RUN | 0.490570 | 1.523462 | 1.964852 | 0.001673 | 0.002036 | 0.002046 |
| translation_test.test | RUN | 0.399504 | 0.982443 | 1.548114 | 0.001950 | 0.001859 | 0.002008 |
| translation_mat_test.test | RUN | 0.431273 | 0.992117 | 1.575613 | 0.002006 | 0.001696 | 0.001731 |
| swizzle_const_fail.test | COMPILE_FAIL | 0.154614 | 0.281237 | 0.486093 | — | — | — |
| swizzle2_test2.test | RUN | 0.180035 | 0.406302 | 0.630993 | 0.001824 | 0.001992 | 0.001916 |
| swizzle2_test3.test | RUN | 0.178752 | 0.400081 | 0.574587 | 0.001896 | 0.001661 | 0.001758 |
| swizzle2_test4.test | RUN | 0.182392 | 0.418125 | 0.629112 | 0.001727 | 0.002032 | 0.001483 |
| swizzle2_test.test | RUN | 0.572274 | 1.173642 | 2.107129 | 0.002038 | 0.002006 | 0.001893 |
| swizzle3_test2.test | RUN | 0.204536 | 0.432966 | 0.705301 | 0.001812 | 0.001873 | 0.001602 |
| swizzle3_test3.test | RUN | 0.203320 | 0.449359 | 0.709731 | 0.001640 | 0.002024 | 0.001466 |
| swizzle3_test4.test | RUN | 0.205896 | 0.433198 | 0.717365 | 0.001782 | 0.001863 | 0.001642 |
| swizzle3_test.test | RUN | 0.559353 | 1.162779 | 2.035797 | 0.001948 | 0.001704 | 0.001908 |
| swizzle4_test2.test | RUN | 0.348995 | 0.648893 | 1.269694 | 0.002058 | 0.002046 | 0.001706 |
| swizzle4_test3.test | RUN | 0.344911 | 0.653215 | 1.232336 | 0.001941 | 0.001395 | 0.001886 |
| swizzle4_test4.test | RUN | 0.354989 | 0.663686 | 1.224040 | 0.001778 | 0.001760 | 0.001922 |
| swizzle4_test.test | RUN | 0.575264 | 1.326611 | 2.194514 | 0.001658 | 0.001815 | 0.001746 |
| deduce_scalar_test.test | COMPILE | 0.027614 | 0.057617 | 0.103747 | — | — | — |
| deduce_scalar_mq_test.test | RUN | 0.223134 | 0.478010 | 0.711763 | 0.001703 | 0.001678 | 0.001783 |
| deduce_scalar_mv_test.test | RUN | 0.263875 | 0.581415 | 0.891320 | 0.001835 | 0.001855 | 0.001999 |
| deduce_scalar_fail.test | COMPILE_FAIL | 0.023154 | 0.037752 | 0.080370 | — | — | — |
| deduce_mat_test.test | COMPILE | 0.025944 | 0.055356 | 0.089031 | — | — | — |
| deduce_quat_test.test | COMPILE | 0.024236 | 0.053357 | 0.084334 | — | — | — |
| deduce_vec_test.test | COMPILE | 0.028262 | 0.051040 | 0.088961 | — | — | — |
| interop_test.test | RUN | 0.273172 | 0.713997 | 1.376091 | 0.000884 | 0.000687 | 0.001998 |
| transform_test.test | RUN | 0.426636 | 1.053450 | 1.818059 | 0.001648 | 0.001515 | 0.001234 |
| projection_test.test | RUN | 0.349984 | 0.674208 | 1.084327 | 0.001553 | 0.001487 | 0.001296 |
| scalar_traits_test.test | COMPILE | 0.027934 | 0.056380 | 0.091996 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.891× | 0.882×, 0.899× | 1.011× |
| clang | 0.973× | 0.979×, 0.966× | 0.987× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| access_m_test.test | 10 | 0.001230s | 0.001191s | 0.001197s | byte equality observed |
| access_q_test.test | 10 | 0.001229s | 0.001216s | 0.001235s | byte equality observed |
| access_v_test.test | 10 | 0.001213s | 0.001231s | 0.001262s | byte equality observed |
| assign_test.test | 10 | 0.001227s | 0.001252s | 0.001214s | byte equality observed |
| cmp_mm_test.test | 10 | 0.001240s | 0.001214s | 0.001244s | byte equality observed |
| cmp_qq_test.test | 10 | 0.001218s | 0.001230s | 0.001239s | byte equality observed |
| cmp_vv_test.test | 10 | 0.001212s | 0.001194s | 0.001225s | byte equality observed |
| col_mat_test.test | 10 | 0.001236s | 0.001221s | 0.001197s | byte equality observed |
| col_test.test | 10 | 0.001215s | 0.001244s | 0.001219s | byte equality observed |
| conjugate_test.test | 10 | 0.001227s | 0.001178s | 0.001225s | byte equality observed |
| convert_to_test.test | 10 | 0.001216s | 0.001256s | 0.001242s | byte equality observed |
| cross_test.test | 10 | 0.001194s | 0.001243s | 0.001224s | byte equality observed |
| deduce_scalar_mq_test.test | 10 | 0.001208s | 0.001213s | 0.001189s | byte equality observed |
| deduce_scalar_mv_test.test | 10 | 0.001227s | 0.001231s | 0.001173s | byte equality observed |
| del_col_test.test | 10 | 0.001260s | 0.001204s | 0.001198s | byte equality observed |
| del_row_col_test.test | 10 | 0.001196s | 0.001225s | 0.001193s | byte equality observed |
| del_row_test.test | 10 | 0.001218s | 0.001226s | 0.001199s | byte equality observed |
| determinant_test.test | 10 | 0.001231s | 0.001181s | 0.001225s | byte equality observed |
| diag_mat_test.test | 10 | 0.001211s | 0.001208s | 0.001248s | byte equality observed |
| diag_test.test | 10 | 0.001227s | 0.001199s | 0.001216s | byte equality observed |
| div_eq_ms_test.test | 10 | 0.001194s | 0.001217s | 0.001256s | byte equality observed |
| div_eq_qs_test.test | 10 | 0.001224s | 0.001167s | 0.001232s | byte equality observed |
| div_eq_vs_test.test | 10 | 0.001208s | 0.001200s | 0.001243s | byte equality observed |
| div_ms_test.test | 10 | 0.001180s | 0.001228s | 0.001257s | byte equality observed |
| div_qs_test.test | 10 | 0.001220s | 0.001235s | 0.001210s | byte equality observed |
| div_vs_test.test | 10 | 0.001197s | 0.001230s | 0.001189s | byte equality observed |
| dot_qq_test.test | 10 | 0.001212s | 0.001198s | 0.001162s | byte equality observed |
| dot_vv_test.test | 10 | 0.001252s | 0.001226s | 0.001214s | byte equality observed |
| eq_mm_test.test | 10 | 0.001191s | 0.001230s | 0.001241s | byte equality observed |
| eq_qq_test.test | 10 | 0.001172s | 0.001244s | 0.001256s | byte equality observed |
| eq_vv_test.test | 10 | 0.001227s | 0.001191s | 0.001230s | byte equality observed |
| identity_mat_test.test | 10 | 0.001198s | 0.001200s | 0.001216s | byte equality observed |
| identity_quat_test.test | 10 | 0.001198s | 0.001226s | 0.001196s | byte equality observed |
| interop_test.test | 10 | 0.000560s | 0.000560s | 0.001146s | byte equality observed |
| inverse_m_test.test | 10 | 0.001262s | 0.001231s | 0.001258s | byte equality observed |
| inverse_q_test.test | 10 | 0.001174s | 0.001197s | 0.001225s | byte equality observed |
| mag_q_test.test | 10 | 0.001199s | 0.001232s | 0.001202s | byte equality observed |
| mag_sqr_q_test.test | 10 | 0.001170s | 0.001221s | 0.001191s | byte equality observed |
| mag_sqr_v_test.test | 10 | 0.001222s | 0.001205s | 0.001189s | byte equality observed |
| mag_v_test.test | 10 | 0.001203s | 0.001210s | 0.001214s | byte equality observed |
| mat_index_test.test | 10 | 0.001213s | 0.001209s | 0.001200s | byte equality observed |
| mat_traits_array_test.test | 10 | 0.001216s | 0.001180s | 0.001188s | byte equality observed |
| mat_traits_std_array_test.test | 10 | 0.001172s | 0.001203s | 0.001175s | byte equality observed |
| math_test.test | 10 | 0.001828s | 0.001738s | 0.001568s | byte equality observed |
| minus_eq_mm_test.test | 10 | 0.001171s | 0.001169s | 0.001198s | byte equality observed |
| minus_eq_qq_test.test | 10 | 0.001186s | 0.001156s | 0.001232s | byte equality observed |
| minus_eq_vv_test.test | 10 | 0.001174s | 0.001148s | 0.001228s | byte equality observed |
| minus_m_test.test | 10 | 0.001185s | 0.001183s | 0.001215s | byte equality observed |
| minus_mm_test.test | 10 | 0.001242s | 0.001204s | 0.001186s | byte equality observed |
| minus_q_test.test | 10 | 0.001231s | 0.001213s | 0.001186s | byte equality observed |
| minus_qq_test.test | 10 | 0.001205s | 0.001220s | 0.001230s | byte equality observed |
| minus_v_test.test | 10 | 0.001240s | 0.001230s | 0.001191s | byte equality observed |
| minus_vv_test.test | 10 | 0.001220s | 0.001184s | 0.001231s | byte equality observed |
| mul_eq_mm_test.test | 10 | 0.001178s | 0.001174s | 0.001175s | byte equality observed |
| mul_eq_ms_test.test | 10 | 0.001178s | 0.001178s | 0.001206s | byte equality observed |
| mul_eq_qq_test.test | 10 | 0.001187s | 0.001192s | 0.001201s | byte equality observed |
| mul_eq_qs_test.test | 10 | 0.001191s | 0.001215s | 0.001272s | byte equality observed |
| mul_eq_vs_test.test | 10 | 0.001205s | 0.001155s | 0.001200s | byte equality observed |
| mul_mm_test.test | 10 | 0.001215s | 0.001189s | 0.001231s | byte equality observed |
| mul_ms_test.test | 10 | 0.001199s | 0.001218s | 0.001178s | byte equality observed |
| mul_mv_test.test | 10 | 0.001231s | 0.001203s | 0.001178s | byte equality observed |
| mul_qq_test.test | 10 | 0.001222s | 0.001252s | 0.001208s | byte equality observed |
| mul_qs_test.test | 10 | 0.001244s | 0.001234s | 0.001177s | byte equality observed |
| mul_qv_test.test | 10 | 0.001233s | 0.001252s | 0.001191s | byte equality observed |
| mul_sm_test.test | 10 | 0.001231s | 0.001197s | 0.001225s | byte equality observed |
| mul_sv_test.test | 10 | 0.001216s | 0.001202s | 0.001211s | byte equality observed |
| mul_vm_test.test | 10 | 0.001219s | 0.001255s | 0.001182s | byte equality observed |
| mul_vs_test.test | 10 | 0.001161s | 0.001239s | 0.001171s | byte equality observed |
| neg_col_test.test | 10 | 0.001196s | 0.001197s | 0.001235s | byte equality observed |
| neg_row_test.test | 10 | 0.001179s | 0.001185s | 0.001230s | byte equality observed |
| normalize_q_test.test | 10 | 0.001200s | 0.001177s | 0.001228s | byte equality observed |
| normalize_v_test.test | 10 | 0.001201s | 0.001195s | 0.001186s | byte equality observed |
| plus_eq_mm_test.test | 10 | 0.001192s | 0.001205s | 0.001187s | byte equality observed |
| plus_eq_qq_test.test | 9 | 0.001193s | 0.001222s | 0.001242s | byte equality observed |
| plus_eq_vv_test.test | 10 | 0.001228s | 0.001188s | 0.001185s | byte equality observed |
| plus_mm_test.test | 10 | 0.001194s | 0.001191s | 0.001254s | byte equality observed |
| plus_qq_test.test | 10 | 0.001271s | 0.001188s | 0.001224s | byte equality observed |
| plus_vv_test.test | 10 | 0.001192s | 0.001207s | 0.001188s | byte equality observed |
| projection_test.test | 10 | 0.001225s | 0.001188s | 0.001252s | byte equality observed |
| quat_traits_array_test.test | 10 | 0.001236s | 0.001222s | 0.001205s | byte equality observed |
| quat_traits_std_array_test.test | 10 | 0.001127s | 0.001145s | 0.001109s | byte equality observed |
| rot_mat_test.test | 1 | 0.046786s | 0.032904s | 0.033414s | byte equality observed |
| rot_quat_test.test | 10 | 0.001104s | 0.001097s | 0.001095s | byte equality observed |
| rotx_mat_test.test | 10 | 0.001121s | 0.001160s | 0.001145s | byte equality observed |
| rotx_quat_test.test | 10 | 0.001218s | 0.001236s | 0.001232s | byte equality observed |
| roty_mat_test.test | 10 | 0.001226s | 0.001251s | 0.001222s | byte equality observed |
| roty_quat_test.test | 10 | 0.001279s | 0.001247s | 0.001191s | byte equality observed |
| rotz_mat_test.test | 10 | 0.001250s | 0.001301s | 0.001207s | byte equality observed |
| rotz_quat_test.test | 10 | 0.001234s | 0.001188s | 0.001239s | byte equality observed |
| row_mat_test.test | 10 | 0.001222s | 0.001266s | 0.001243s | byte equality observed |
| row_test.test | 10 | 0.001242s | 0.001213s | 0.001193s | byte equality observed |
| scalar_cast_m_test.test | 10 | 0.001268s | 0.001248s | 0.001201s | byte equality observed |
| scalar_cast_q_test.test | 10 | 0.001204s | 0.001224s | 0.001241s | byte equality observed |
| scalar_cast_v_test.test | 10 | 0.001191s | 0.001149s | 0.001280s | byte equality observed |
| slerp_test.test | 2 | 0.017485s | 0.014252s | 0.017302s | byte equality observed |
| swap_cols_test.test | 10 | 0.001122s | 0.001091s | 0.001350s | byte equality observed |
| swap_rows_test.test | 10 | 0.001111s | 0.001187s | 0.001359s | byte equality observed |
| swizzle2_test.test | 10 | 0.001231s | 0.001201s | 0.001403s | byte equality observed |
| swizzle2_test2.test | 10 | 0.001262s | 0.001252s | 0.001378s | byte equality observed |
| swizzle2_test3.test | 10 | 0.001191s | 0.001253s | 0.001399s | byte equality observed |
| swizzle2_test4.test | 10 | 0.001240s | 0.001279s | 0.001443s | byte equality observed |
| swizzle3_test.test | 10 | 0.001240s | 0.001302s | 0.001409s | byte equality observed |
| swizzle3_test2.test | 10 | 0.001255s | 0.001352s | 0.001414s | byte equality observed |
| swizzle3_test3.test | 10 | 0.001199s | 0.001271s | 0.001434s | byte equality observed |
| swizzle3_test4.test | 10 | 0.001190s | 0.001335s | 0.001447s | byte equality observed |
| swizzle4_test.test | 10 | 0.001250s | 0.001311s | 0.001422s | byte equality observed |
| swizzle4_test2.test | 10 | 0.001208s | 0.001299s | 0.001398s | byte equality observed |
| swizzle4_test3.test | 10 | 0.001226s | 0.001337s | 0.001440s | byte equality observed |
| swizzle4_test4.test | 10 | 0.001233s | 0.001326s | 0.001391s | byte equality observed |
| to_string_test.test | 10 | 0.001238s | 0.001314s | 0.001479s | byte equality observed |
| transform_test.test | 10 | 0.001222s | 0.001342s | 0.001417s | byte equality observed |
| translation_mat_test.test | 10 | 0.001279s | 0.001390s | 0.001401s | byte equality observed |
| translation_test.test | 9 | 0.001295s | 0.001387s | 0.001439s | byte equality observed |
| transpose_test.test | 10 | 0.001319s | 0.001368s | 0.001468s | byte equality observed |
| vec_index_test.test | 10 | 0.001343s | 0.001410s | 0.001445s | byte equality observed |
| vec_register_test.test | 10 | 0.001330s | 0.001446s | 0.001421s | byte equality observed |
| vec_traits_array_test.test | 10 | 0.001332s | 0.001435s | 0.001434s | byte equality observed |
| vec_traits_gnuc_test.test | 10 | 0.001380s | 0.001420s | 0.001426s | byte equality observed |
| vec_traits_std_array_test.test | 10 | 0.001388s | 0.001387s | 0.001440s | byte equality observed |
| zero_mat_test.test | 10 | 0.001372s | 0.001402s | 0.001465s | byte equality observed |
| zero_quat_test.test | 10 | 0.001407s | 0.001390s | 0.001408s | byte equality observed |
| zero_vec_test.test | 10 | 0.001425s | 0.001427s | 0.001421s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
