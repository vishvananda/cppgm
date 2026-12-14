# libs/qvm/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| math_test.test | RUN | 0.339279 | 0.877721 | 1.230267 | 0.002188 | 0.002682 | 0.002582 |
| mat_traits_array_test.test | RUN | 0.268372 | 0.898133 | 0.962411 | 0.001921 | 0.001408 | 0.001629 |
| mat_traits_std_array_test.test | RUN | 0.269841 | 0.683888 | 0.985882 | 0.001700 | 0.001707 | 0.001678 |
| vec_traits_array_test.test | RUN | 0.236238 | 0.678188 | 0.836140 | 0.001680 | 0.001740 | 0.001855 |
| vec_traits_gnuc_test.test | RUN | 0.427760 | 0.863246 | 1.664008 | 0.001863 | 0.001684 | 0.001936 |
| vec_traits_std_array_test.test | RUN | 0.228532 | 0.535048 | 0.789013 | 0.001742 | 0.001798 | 0.002092 |
| quat_traits_array_test.test | RUN | 0.222851 | 0.723564 | 0.835047 | 0.001804 | 0.001607 | 0.001934 |
| quat_traits_std_array_test.test | RUN | 0.220008 | 0.553494 | 0.787929 | 0.001538 | 0.001744 | 0.002114 |
| access_m_test.test | RUN | 0.361632 | 1.341029 | 1.785300 | 0.001788 | 0.002123 | 0.001641 |
| access_m_fail1.test | COMPILE_FAIL | 0.036937 | 0.061214 | 0.131534 | — | — | — |
| access_m_fail2.test | COMPILE_FAIL | 0.037802 | 0.060660 | 0.129840 | — | — | — |
| access_q_test.test | RUN | 0.297019 | 0.657207 | 1.000273 | 0.001914 | 0.002018 | 0.002132 |
| access_q_fail.test | COMPILE_FAIL | 0.027428 | 0.049137 | 0.100700 | — | — | — |
| access_v_test.test | RUN | 0.299557 | 0.708031 | 1.049084 | 0.001654 | 0.001872 | 0.001852 |
| access_v_fail1.test | COMPILE_FAIL | 0.025489 | 0.043995 | 0.086186 | — | — | — |
| access_v_fail2.test | COMPILE_FAIL | 0.023982 | 0.042975 | 0.087372 | — | — | — |
| assign_test.test | RUN | 0.451624 | 1.120347 | 1.898614 | 0.001870 | 0.002050 | 0.002050 |
| to_string_test.test | RUN | 0.526569 | 1.753822 | 10.286636 | 0.001736 | 0.002058 | 0.002064 |
| cmp_vv_test.test | RUN | 0.365064 | 0.906241 | 1.340387 | 0.001848 | 0.001780 | 0.001933 |
| cross_test.test | RUN | 0.361238 | 0.832787 | 1.342242 | 0.001561 | 0.001840 | 0.001609 |
| div_eq_vs_test.test | RUN | 0.349311 | 0.769820 | 1.281478 | 0.001825 | 0.001954 | 0.001730 |
| div_vs_test.test | RUN | 0.364257 | 0.932479 | 1.297004 | 0.001502 | 0.002106 | 0.001748 |
| dot_vv_test.test | RUN | 0.345865 | 0.813223 | 1.274334 | 0.001814 | 0.001995 | 0.001944 |
| eq_vv_test.test | RUN | 0.377972 | 0.936571 | 1.304761 | 0.001882 | 0.001954 | 0.001875 |
| mag_v_test.test | RUN | 0.347553 | 0.771234 | 1.258724 | 0.001736 | 0.001959 | 0.001902 |
| mag_sqr_v_test.test | RUN | 0.345450 | 0.767114 | 1.260923 | 0.001840 | 0.002074 | 0.001577 |
| minus_v_test.test | RUN | 0.356565 | 0.884519 | 1.250569 | 0.001462 | 0.002128 | 0.001984 |
| minus_eq_vv_test.test | RUN | 0.356248 | 0.858859 | 1.308374 | 0.001810 | 0.002064 | 0.001984 |
| minus_vv_test.test | RUN | 0.371256 | 0.940013 | 1.338830 | 0.001966 | 0.002096 | 0.001813 |
| mul_eq_vs_test.test | RUN | 0.348562 | 0.767872 | 1.257963 | 0.001662 | 0.002028 | 0.002096 |
| mul_vs_test.test | RUN | 0.365301 | 0.925248 | 1.297490 | 0.001858 | 0.002026 | 0.001819 |
| mul_sv_test.test | RUN | 0.366858 | 0.925856 | 1.350183 | 0.001600 | 0.001932 | 0.001692 |
| mul_vm_test.test | RUN | 0.507997 | 1.657129 | 1.916132 | 0.001714 | 0.002053 | 0.002039 |
| normalize_v_test.test | RUN | 0.365300 | 1.144011 | 1.397585 | 0.001842 | 0.001807 | 0.001565 |
| plus_eq_vv_test.test | RUN | 0.351413 | 0.886816 | 1.336645 | 0.001726 | 0.001708 | 0.001651 |
| plus_vv_test.test | RUN | 0.377363 | 0.940697 | 1.341427 | 0.001572 | 0.002086 | 0.001689 |
| scalar_cast_v_test.test | RUN | 0.336021 | 0.690055 | 1.228439 | 0.001882 | 0.001969 | 0.001727 |
| vec_index_test.test | RUN | 0.292126 | 0.717963 | 1.009328 | 0.001626 | 0.001785 | 0.001670 |
| vec_register_test.test | RUN | 0.193014 | 0.647111 | 0.755987 | 0.002104 | 0.002079 | 0.001490 |
| cmp_mm_test.test | RUN | 0.575462 | 2.009152 | 2.598510 | 0.001867 | 0.002101 | 0.002091 |
| determinant_test.test | RUN | 0.399350 | 1.026759 | 1.504597 | 0.001799 | 0.001833 | 0.002149 |
| div_eq_ms_test.test | RUN | 0.407307 | 0.971535 | 1.695208 | 0.001699 | 0.001658 | 0.001989 |
| div_ms_test.test | RUN | 0.465961 | 1.518606 | 1.957558 | 0.001843 | 0.001805 | 0.002104 |
| eq_mm_test.test | RUN | 0.548125 | 1.846088 | 2.431044 | 0.002005 | 0.001884 | 0.002186 |
| minus_m_test.test | RUN | 0.476179 | 1.488482 | 1.920360 | 0.001980 | 0.001914 | 0.002144 |
| minus_eq_mm_test.test | RUN | 0.441982 | 1.386440 | 1.768819 | 0.001738 | 0.001898 | 0.002019 |
| minus_mm_test.test | RUN | 0.499830 | 1.762250 | 2.134129 | 0.001976 | 0.002240 | 0.002144 |
| mul_eq_mm_test.test | RUN | 0.420375 | 1.307847 | 1.575799 | 0.001946 | 0.002098 | 0.002108 |
| mul_eq_ms_test.test | RUN | 0.419365 | 0.962705 | 1.727815 | 0.001882 | 0.002112 | 0.002049 |
| mul_mm_test.test | RUN | 0.579102 | 2.907014 | 2.705992 | 0.001730 | 0.001856 | 0.001949 |
| mul_ms_test.test | RUN | 0.475329 | 1.546501 | 2.073256 | 0.001849 | 0.001999 | 0.002105 |
| mul_sm_test.test | RUN | 0.478343 | 1.534378 | 2.013983 | 0.001921 | 0.002086 | 0.002114 |
| mul_mv_test.test | RUN | 0.499739 | 1.634352 | 2.131398 | 0.001883 | 0.001973 | 0.002092 |
| inverse_m_test.test | RUN | 0.628980 | 2.925752 | 2.814519 | 0.002048 | 0.002167 | 0.001778 |
| plus_eq_mm_test.test | RUN | 0.445891 | 1.414946 | 1.781265 | 0.001789 | 0.001882 | 0.002195 |
| plus_mm_test.test | RUN | 0.497964 | 1.768867 | 2.117985 | 0.001890 | 0.002006 | 0.002020 |
| scalar_cast_m_test.test | RUN | 0.398106 | 0.832468 | 1.335156 | 0.001994 | 0.001810 | 0.002146 |
| mat_index_test.test | RUN | 0.310626 | 0.758338 | 1.120061 | 0.001783 | 0.001704 | 0.002095 |
| cmp_qq_test.test | RUN | 0.345111 | 0.735020 | 1.207979 | 0.001904 | 0.001651 | 0.001803 |
| conjugate_test.test | RUN | 0.346907 | 0.725721 | 1.196492 | 0.001766 | 0.002101 | 0.001706 |
| normalize_q_test.test | RUN | 0.348483 | 0.822585 | 1.206569 | 0.001830 | 0.001736 | 0.002101 |
| div_eq_qs_test.test | RUN | 0.346942 | 0.721665 | 1.161975 | 0.001791 | 0.001736 | 0.002110 |
| div_qs_test.test | RUN | 0.341462 | 0.730124 | 1.164058 | 0.001955 | 0.001933 | 0.001920 |
| dot_qq_test.test | RUN | 0.337911 | 0.721861 | 1.194455 | 0.001980 | 0.002056 | 0.002078 |
| eq_qq_test.test | RUN | 0.346877 | 0.744987 | 1.184291 | 0.001968 | 0.002044 | 0.002032 |
| inverse_q_test.test | RUN | 0.404029 | 0.969274 | 1.530289 | 0.001748 | 0.001890 | 0.002094 |
| mag_q_test.test | RUN | 0.342089 | 0.745987 | 1.143514 | 0.001954 | 0.001914 | 0.001838 |
| mag_sqr_q_test.test | RUN | 0.336379 | 0.728399 | 1.162488 | 0.001876 | 0.002058 | 0.002026 |
| minus_q_test.test | RUN | 0.343443 | 0.728780 | 1.170835 | 0.001869 | 0.002106 | 0.001969 |
| minus_eq_qq_test.test | RUN | 0.337765 | 0.721110 | 1.149236 | 0.001707 | 0.002101 | 0.002089 |
| minus_qq_test.test | RUN | 0.340396 | 0.768028 | 1.195688 | 0.001925 | 0.002038 | 0.002106 |
| mul_eq_qs_test.test | RUN | 0.339553 | 0.697874 | 1.186270 | 0.001808 | 0.002128 | 0.001724 |
| mul_qs_test.test | RUN | 0.344165 | 0.723700 | 1.160686 | 0.001864 | 0.001976 | 0.002100 |
| mul_qv_test.test | RUN | 0.418946 | 0.996212 | 1.506382 | 0.001798 | 0.001980 | 0.002117 |
| mul_qq_test.test | RUN | 0.404189 | 1.060248 | 1.517678 | 0.001844 | 0.002061 | 0.001677 |
| mul_eq_qq_test.test | RUN | 0.416880 | 1.031918 | 1.500146 | 0.001942 | 0.002081 | 0.001932 |
| plus_eq_qq_test.test | RUN | 0.341552 | 0.717026 | 1.165121 | 0.001801 | 0.002070 | 0.001606 |
| plus_qq_test.test | RUN | 0.349199 | 0.737801 | 1.179208 | 0.001891 | 0.002166 | 0.002024 |
| scalar_cast_q_test.test | RUN | 0.337139 | 0.689847 | 1.177022 | 0.001906 | 0.002054 | 0.001938 |
| slerp_test.test | RUN | 0.360882 | 1.434185 | 1.350371 | 0.025057 | 0.020323 | 0.021242 |
| convert_to_test.test | RUN | 0.506076 | 1.293066 | 2.113426 | 0.001926 | 0.001894 | 0.002086 |
| rot_mat_test.test | RUN | 0.748435 | 5.743137 | 6.095636 | 0.071599 | 0.053983 | 0.050627 |
| rot_quat_test.test | RUN | 0.429523 | 1.203679 | 1.485315 | 0.002034 | 0.002140 | 0.001940 |
| rotx_mat_test.test | RUN | 0.466656 | 1.581930 | 2.046004 | 0.001708 | 0.001980 | 0.001898 |
| rotx_quat_test.test | RUN | 0.403741 | 1.016589 | 1.392312 | 0.001945 | 0.001929 | 0.002056 |
| roty_mat_test.test | RUN | 0.461376 | 1.560693 | 1.909235 | 0.002029 | 0.002130 | 0.001862 |
| roty_quat_test.test | RUN | 0.401779 | 0.998092 | 1.418456 | 0.001974 | 0.001953 | 0.002031 |
| rotz_mat_test.test | RUN | 0.477145 | 1.757522 | 1.903911 | 0.001931 | 0.001896 | 0.002087 |
| rotz_quat_test.test | RUN | 0.407143 | 1.033010 | 1.290418 | 0.002304 | 0.001934 | 0.001945 |
| zero_vec_test.test | RUN | 0.358456 | 0.858558 | 1.204448 | 0.001943 | 0.001692 | 0.001896 |
| zero_mat_test.test | RUN | 0.426398 | 1.413651 | 1.759720 | 0.001834 | 0.002103 | 0.001952 |
| zero_quat_test.test | RUN | 0.336789 | 0.716405 | 1.189061 | 0.001785 | 0.001801 | 0.001627 |
| identity_mat_test.test | RUN | 0.404014 | 1.092129 | 1.490201 | 0.001801 | 0.001963 | 0.001908 |
| identity_quat_test.test | RUN | 0.354201 | 0.696971 | 1.189418 | 0.001926 | 0.001960 | 0.001608 |
| col_test.test | RUN | 0.660861 | 2.274189 | 3.244222 | 0.001732 | 0.001673 | 0.002037 |
| col_mat_test.test | RUN | 0.419543 | 1.041875 | 1.606392 | 0.002032 | 0.002073 | 0.002032 |
| neg_col_test.test | RUN | 0.494452 | 1.422254 | 1.993077 | 0.001704 | 0.002097 | 0.001624 |
| neg_row_test.test | RUN | 0.477587 | 1.459690 | 1.951153 | 0.001879 | 0.001823 | 0.001482 |
| del_col_test.test | RUN | 0.502735 | 1.593881 | 2.019591 | 0.002100 | 0.001976 | 0.002058 |
| del_row_test.test | RUN | 0.497974 | 1.555682 | 2.052317 | 0.001892 | 0.002114 | 0.001993 |
| del_row_col_test.test | RUN | 0.706661 | 2.885782 | 3.891088 | 0.001944 | 0.002040 | 0.001826 |
| swap_cols_test.test | RUN | 0.854606 | 3.866343 | 4.575139 | 0.001903 | 0.001864 | 0.002000 |
| swap_rows_test.test | RUN | 0.915307 | 4.117287 | 4.447016 | 0.002143 | 0.001929 | 0.001954 |
| diag_test.test | RUN | 0.439137 | 1.062484 | 1.646508 | 0.002014 | 0.001978 | 0.001872 |
| diag_mat_test.test | RUN | 0.450456 | 1.032379 | 1.674969 | 0.001685 | 0.001658 | 0.002158 |
| row_test.test | RUN | 0.640349 | 2.192222 | 3.308725 | 0.002020 | 0.001858 | 0.001996 |
| row_mat_test.test | RUN | 0.428830 | 0.989324 | 1.497878 | 0.001637 | 0.001619 | 0.002308 |
| transpose_test.test | RUN | 0.495923 | 1.490810 | 2.003811 | 0.001700 | 0.002130 | 0.001719 |
| translation_test.test | RUN | 0.408894 | 0.948629 | 1.507089 | 0.001662 | 0.001807 | 0.002038 |
| translation_mat_test.test | RUN | 0.439138 | 0.982689 | 1.625163 | 0.001800 | 0.001787 | 0.001634 |
| swizzle_const_fail.test | COMPILE_FAIL | 0.148078 | 0.296945 | 0.453633 | — | — | — |
| swizzle2_test2.test | RUN | 0.190602 | 0.426146 | 0.646214 | 0.001678 | 0.001640 | 0.001994 |
| swizzle2_test3.test | RUN | 0.181328 | 0.427390 | 0.597587 | 0.001702 | 0.001762 | 0.001678 |
| swizzle2_test4.test | RUN | 0.182355 | 0.399528 | 0.595749 | 0.001662 | 0.001911 | 0.001816 |
| swizzle2_test.test | RUN | 0.578407 | 1.178422 | 2.151436 | 0.001963 | 0.001876 | 0.002074 |
| swizzle3_test2.test | RUN | 0.206533 | 0.436342 | 0.727603 | 0.001685 | 0.001930 | 0.001610 |
| swizzle3_test3.test | RUN | 0.203412 | 0.449540 | 0.717593 | 0.001820 | 0.001933 | 0.001683 |
| swizzle3_test4.test | RUN | 0.209882 | 0.428728 | 0.716179 | 0.001693 | 0.001782 | 0.001659 |
| swizzle3_test.test | RUN | 0.567720 | 1.211447 | 2.151845 | 0.001827 | 0.002086 | 0.001808 |
| swizzle4_test2.test | RUN | 0.347138 | 0.683990 | 1.291823 | 0.001938 | 0.002076 | 0.001829 |
| swizzle4_test3.test | RUN | 0.342117 | 0.645619 | 1.265497 | 0.001754 | 0.001914 | 0.002108 |
| swizzle4_test4.test | RUN | 0.349242 | 0.671679 | 1.207631 | 0.002052 | 0.001751 | 0.002206 |
| swizzle4_test.test | RUN | 0.575826 | 1.319313 | 2.278098 | 0.001806 | 0.001795 | 0.001970 |
| deduce_scalar_test.test | COMPILE | 0.031392 | 0.059465 | 0.103832 | — | — | — |
| deduce_scalar_mq_test.test | RUN | 0.220821 | 0.506000 | 0.811470 | 0.001706 | 0.001800 | 0.001976 |
| deduce_scalar_mv_test.test | RUN | 0.259988 | 0.563045 | 0.912874 | 0.001818 | 0.001789 | 0.002097 |
| deduce_scalar_fail.test | COMPILE_FAIL | 0.025931 | 0.039052 | 0.083358 | — | — | — |
| deduce_mat_test.test | COMPILE | 0.026013 | 0.056064 | 0.095917 | — | — | — |
| deduce_quat_test.test | COMPILE | 0.027265 | 0.055387 | 0.088427 | — | — | — |
| deduce_vec_test.test | COMPILE | 0.026776 | 0.053824 | 0.085264 | — | — | — |
| interop_test.test | RUN | 0.233453 | 0.678347 | 1.241748 | 0.000675 | 0.000705 | 0.001400 |
| transform_test.test | RUN | 0.514403 | 0.936256 | 1.896702 | 0.001574 | 0.001422 | 0.001446 |
| projection_test.test | RUN | 0.346621 | 0.804959 | 1.194011 | 0.001387 | 0.001183 | 0.001428 |
| scalar_traits_test.test | COMPILE | 0.028122 | 0.056462 | 0.097434 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.923× | 0.919×, 0.928× | 1.005× |
| clang | 0.972× | 0.968×, 0.975× | 0.971× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1359 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| access_m_test.test | 10 | 0.001202s | 0.001169s | 0.001223s | byte equality observed |
| access_q_test.test | 10 | 0.001188s | 0.001237s | 0.001245s | byte equality observed |
| access_v_test.test | 10 | 0.001215s | 0.001263s | 0.001220s | byte equality observed |
| assign_test.test | 10 | 0.001237s | 0.001226s | 0.001245s | byte equality observed |
| cmp_mm_test.test | 10 | 0.001195s | 0.001250s | 0.001253s | byte equality observed |
| cmp_qq_test.test | 10 | 0.001209s | 0.001199s | 0.001229s | byte equality observed |
| cmp_vv_test.test | 10 | 0.001228s | 0.001211s | 0.001212s | byte equality observed |
| col_mat_test.test | 10 | 0.001198s | 0.001255s | 0.001249s | byte equality observed |
| col_test.test | 10 | 0.001204s | 0.001225s | 0.001213s | byte equality observed |
| conjugate_test.test | 10 | 0.001210s | 0.001245s | 0.001221s | byte equality observed |
| convert_to_test.test | 9 | 0.001231s | 0.001259s | 0.001210s | byte equality observed |
| cross_test.test | 10 | 0.001220s | 0.001220s | 0.001182s | byte equality observed |
| deduce_scalar_mq_test.test | 10 | 0.001231s | 0.001248s | 0.001268s | byte equality observed |
| deduce_scalar_mv_test.test | 10 | 0.001226s | 0.001200s | 0.001210s | byte equality observed |
| del_col_test.test | 10 | 0.001224s | 0.001260s | 0.001272s | byte equality observed |
| del_row_col_test.test | 8 | 0.001215s | 0.001209s | 0.001233s | byte equality observed |
| del_row_test.test | 10 | 0.001221s | 0.001220s | 0.001234s | byte equality observed |
| determinant_test.test | 10 | 0.001270s | 0.001248s | 0.001294s | byte equality observed |
| diag_mat_test.test | 10 | 0.001221s | 0.001237s | 0.001258s | byte equality observed |
| diag_test.test | 10 | 0.001217s | 0.001232s | 0.001242s | byte equality observed |
| div_eq_ms_test.test | 10 | 0.001201s | 0.001283s | 0.001227s | byte equality observed |
| div_eq_qs_test.test | 8 | 0.001237s | 0.001243s | 0.001256s | byte equality observed |
| div_eq_vs_test.test | 10 | 0.001202s | 0.001183s | 0.001258s | byte equality observed |
| div_ms_test.test | 10 | 0.001228s | 0.001186s | 0.001233s | byte equality observed |
| div_qs_test.test | 10 | 0.001221s | 0.001194s | 0.001210s | byte equality observed |
| div_vs_test.test | 10 | 0.001202s | 0.001238s | 0.001262s | byte equality observed |
| dot_qq_test.test | 10 | 0.001209s | 0.001224s | 0.001228s | byte equality observed |
| dot_vv_test.test | 9 | 0.001248s | 0.001214s | 0.001232s | byte equality observed |
| eq_mm_test.test | 10 | 0.001235s | 0.001239s | 0.001247s | byte equality observed |
| eq_qq_test.test | 10 | 0.001222s | 0.001191s | 0.001238s | byte equality observed |
| eq_vv_test.test | 10 | 0.001222s | 0.001207s | 0.001230s | byte equality observed |
| identity_mat_test.test | 10 | 0.001248s | 0.001293s | 0.001220s | byte equality observed |
| identity_quat_test.test | 10 | 0.001234s | 0.001219s | 0.001205s | byte equality observed |
| interop_test.test | 10 | 0.000574s | 0.000569s | 0.001171s | byte equality observed |
| inverse_m_test.test | 10 | 0.001271s | 0.001235s | 0.001292s | byte equality observed |
| inverse_q_test.test | 10 | 0.001203s | 0.001164s | 0.001179s | byte equality observed |
| mag_q_test.test | 10 | 0.001223s | 0.001189s | 0.001206s | byte equality observed |
| mag_sqr_q_test.test | 10 | 0.001284s | 0.001273s | 0.001201s | byte equality observed |
| mag_sqr_v_test.test | 10 | 0.001197s | 0.001200s | 0.001234s | byte equality observed |
| mag_v_test.test | 10 | 0.001224s | 0.001192s | 0.001246s | byte equality observed |
| mat_index_test.test | 10 | 0.001251s | 0.001208s | 0.001247s | byte equality observed |
| mat_traits_array_test.test | 10 | 0.001223s | 0.001241s | 0.001268s | byte equality observed |
| mat_traits_std_array_test.test | 10 | 0.001203s | 0.001160s | 0.001177s | byte equality observed |
| math_test.test | 9 | 0.001827s | 0.001791s | 0.001605s | byte equality observed |
| minus_eq_mm_test.test | 10 | 0.001208s | 0.001203s | 0.001216s | byte equality observed |
| minus_eq_qq_test.test | 10 | 0.001241s | 0.001245s | 0.001233s | byte equality observed |
| minus_eq_vv_test.test | 10 | 0.001214s | 0.001208s | 0.001255s | byte equality observed |
| minus_m_test.test | 10 | 0.001224s | 0.001241s | 0.001186s | byte equality observed |
| minus_mm_test.test | 10 | 0.001244s | 0.001211s | 0.001213s | byte equality observed |
| minus_q_test.test | 10 | 0.001238s | 0.001244s | 0.001258s | byte equality observed |
| minus_qq_test.test | 10 | 0.001220s | 0.001184s | 0.001229s | byte equality observed |
| minus_v_test.test | 10 | 0.001224s | 0.001253s | 0.001213s | byte equality observed |
| minus_vv_test.test | 10 | 0.001216s | 0.001230s | 0.001225s | byte equality observed |
| mul_eq_mm_test.test | 10 | 0.001239s | 0.001228s | 0.001242s | byte equality observed |
| mul_eq_ms_test.test | 10 | 0.001233s | 0.001202s | 0.001239s | byte equality observed |
| mul_eq_qq_test.test | 10 | 0.001227s | 0.001271s | 0.001233s | byte equality observed |
| mul_eq_qs_test.test | 10 | 0.001250s | 0.001260s | 0.001215s | byte equality observed |
| mul_eq_vs_test.test | 10 | 0.001228s | 0.001254s | 0.001201s | byte equality observed |
| mul_mm_test.test | 10 | 0.001222s | 0.001211s | 0.001236s | byte equality observed |
| mul_ms_test.test | 10 | 0.001185s | 0.001213s | 0.001209s | byte equality observed |
| mul_mv_test.test | 10 | 0.001234s | 0.001200s | 0.001246s | byte equality observed |
| mul_qq_test.test | 10 | 0.001217s | 0.001215s | 0.001230s | byte equality observed |
| mul_qs_test.test | 10 | 0.001249s | 0.001282s | 0.001240s | byte equality observed |
| mul_qv_test.test | 10 | 0.001211s | 0.001210s | 0.001236s | byte equality observed |
| mul_sm_test.test | 10 | 0.001230s | 0.001212s | 0.001202s | byte equality observed |
| mul_sv_test.test | 10 | 0.001214s | 0.001189s | 0.001238s | byte equality observed |
| mul_vm_test.test | 10 | 0.001212s | 0.001179s | 0.001199s | byte equality observed |
| mul_vs_test.test | 10 | 0.001216s | 0.001191s | 0.001238s | byte equality observed |
| neg_col_test.test | 10 | 0.001208s | 0.001204s | 0.001203s | byte equality observed |
| neg_row_test.test | 10 | 0.001261s | 0.001279s | 0.001208s | byte equality observed |
| normalize_q_test.test | 10 | 0.001265s | 0.001273s | 0.001224s | byte equality observed |
| normalize_v_test.test | 10 | 0.001221s | 0.001289s | 0.001207s | byte equality observed |
| plus_eq_mm_test.test | 10 | 0.001238s | 0.001226s | 0.001221s | byte equality observed |
| plus_eq_qq_test.test | 10 | 0.001218s | 0.001240s | 0.001214s | byte equality observed |
| plus_eq_vv_test.test | 10 | 0.001210s | 0.001211s | 0.001248s | byte equality observed |
| plus_mm_test.test | 10 | 0.001221s | 0.001264s | 0.001224s | byte equality observed |
| plus_qq_test.test | 10 | 0.001220s | 0.001225s | 0.001257s | byte equality observed |
| plus_vv_test.test | 10 | 0.001188s | 0.001247s | 0.001191s | byte equality observed |
| projection_test.test | 10 | 0.001246s | 0.001195s | 0.001213s | byte equality observed |
| quat_traits_array_test.test | 10 | 0.001226s | 0.001234s | 0.001272s | byte equality observed |
| quat_traits_std_array_test.test | 10 | 0.001159s | 0.001164s | 0.001138s | byte equality observed |
| rot_mat_test.test | 1 | 0.046119s | 0.032905s | 0.032697s | byte equality observed |
| rot_quat_test.test | 10 | 0.001129s | 0.001123s | 0.001118s | byte equality observed |
| rotx_mat_test.test | 10 | 0.001129s | 0.001165s | 0.001259s | byte equality observed |
| rotx_quat_test.test | 10 | 0.001241s | 0.001235s | 0.001228s | byte equality observed |
| roty_mat_test.test | 10 | 0.001234s | 0.001324s | 0.001300s | byte equality observed |
| roty_quat_test.test | 10 | 0.001261s | 0.001234s | 0.001278s | byte equality observed |
| rotz_mat_test.test | 10 | 0.001240s | 0.001260s | 0.001356s | byte equality observed |
| rotz_quat_test.test | 10 | 0.001237s | 0.001201s | 0.001336s | byte equality observed |
| row_mat_test.test | 10 | 0.001236s | 0.001231s | 0.001403s | byte equality observed |
| row_test.test | 10 | 0.001243s | 0.001197s | 0.001385s | byte equality observed |
| scalar_cast_m_test.test | 10 | 0.001249s | 0.001244s | 0.001403s | byte equality observed |
| scalar_cast_q_test.test | 10 | 0.001241s | 0.001238s | 0.001406s | byte equality observed |
| scalar_cast_v_test.test | 10 | 0.001198s | 0.001163s | 0.001421s | byte equality observed |
| slerp_test.test | 2 | 0.017228s | 0.013524s | 0.019627s | byte equality observed |
| swap_cols_test.test | 10 | 0.001106s | 0.001133s | 0.001389s | byte equality observed |
| swap_rows_test.test | 10 | 0.001148s | 0.001214s | 0.001396s | byte equality observed |
| swizzle2_test.test | 10 | 0.001237s | 0.001192s | 0.001374s | byte equality observed |
| swizzle2_test2.test | 10 | 0.001251s | 0.001210s | 0.001438s | byte equality observed |
| swizzle2_test3.test | 10 | 0.001264s | 0.001223s | 0.001392s | byte equality observed |
| swizzle2_test4.test | 10 | 0.001219s | 0.001169s | 0.001424s | byte equality observed |
| swizzle3_test.test | 10 | 0.001225s | 0.001230s | 0.001406s | byte equality observed |
| swizzle3_test2.test | 10 | 0.001245s | 0.001227s | 0.001468s | byte equality observed |
| swizzle3_test3.test | 10 | 0.001218s | 0.001236s | 0.001416s | byte equality observed |
| swizzle3_test4.test | 9 | 0.001230s | 0.001264s | 0.001454s | byte equality observed |
| swizzle4_test.test | 9 | 0.001199s | 0.001309s | 0.001408s | byte equality observed |
| swizzle4_test2.test | 9 | 0.001212s | 0.001350s | 0.001433s | byte equality observed |
| swizzle4_test3.test | 10 | 0.001233s | 0.001334s | 0.001431s | byte equality observed |
| swizzle4_test4.test | 10 | 0.001205s | 0.001309s | 0.001446s | byte equality observed |
| to_string_test.test | 10 | 0.001218s | 0.001406s | 0.001461s | byte equality observed |
| transform_test.test | 10 | 0.001329s | 0.001451s | 0.001448s | byte equality observed |
| translation_mat_test.test | 10 | 0.001341s | 0.001353s | 0.001448s | byte equality observed |
| translation_test.test | 10 | 0.001323s | 0.001422s | 0.001441s | byte equality observed |
| transpose_test.test | 10 | 0.001364s | 0.001416s | 0.001402s | byte equality observed |
| vec_index_test.test | 10 | 0.001397s | 0.001459s | 0.001435s | byte equality observed |
| vec_register_test.test | 10 | 0.001409s | 0.001423s | 0.001445s | byte equality observed |
| vec_traits_array_test.test | 10 | 0.001422s | 0.001418s | 0.001448s | byte equality observed |
| vec_traits_gnuc_test.test | 10 | 0.001462s | 0.001434s | 0.001441s | byte equality observed |
| vec_traits_std_array_test.test | 10 | 0.001432s | 0.001449s | 0.001423s | byte equality observed |
| zero_mat_test.test | 10 | 0.001436s | 0.001435s | 0.001420s | byte equality observed |
| zero_quat_test.test | 10 | 0.001412s | 0.001448s | 0.001416s | byte equality observed |
| zero_vec_test.test | 10 | 0.001434s | 0.001429s | 0.001397s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
