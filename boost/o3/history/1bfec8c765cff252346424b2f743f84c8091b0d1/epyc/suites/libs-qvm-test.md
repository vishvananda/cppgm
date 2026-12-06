# libs/qvm/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| math_test.test | RUN | 0.207173 | 0.495255 | 0.497092 | 0.002066 | 0.001844 | 0.001963 |
| mat_traits_array_test.test | RUN | 0.160317 | 0.482001 | 0.386266 | 0.001726 | 0.001450 | 0.001428 |
| mat_traits_std_array_test.test | RUN | 0.160949 | 0.366497 | 0.397698 | 0.001512 | 0.001265 | 0.001247 |
| vec_traits_array_test.test | RUN | 0.146901 | 0.378186 | 0.326566 | 0.001501 | 0.001553 | 0.001158 |
| vec_traits_gnuc_test.test | RUN | 0.251422 | 0.465161 | 0.629166 | 0.001599 | 0.001439 | 0.001447 |
| vec_traits_std_array_test.test | RUN | 0.139458 | 0.294827 | 0.327055 | 0.001552 | 0.001553 | 0.001490 |
| quat_traits_array_test.test | RUN | 0.135077 | 0.395191 | 0.324897 | 0.001498 | 0.001467 | 0.001314 |
| quat_traits_std_array_test.test | RUN | 0.134514 | 0.302463 | 0.325742 | 0.001526 | 0.001504 | 0.001600 |
| access_m_test.test | RUN | 0.218330 | 0.695902 | 0.741441 | 0.001561 | 0.001742 | 0.001386 |
| access_m_fail1.test | COMPILE_FAIL | 0.021234 | 0.031400 | 0.053146 | — | — | — |
| access_m_fail2.test | COMPILE_FAIL | 0.021044 | 0.031879 | 0.051592 | — | — | — |
| access_q_test.test | RUN | 0.185029 | 0.365605 | 0.428745 | 0.001589 | 0.001496 | 0.001624 |
| access_q_fail.test | COMPILE_FAIL | 0.016865 | 0.026648 | 0.044930 | — | — | — |
| access_v_test.test | RUN | 0.187630 | 0.384815 | 0.432296 | 0.001556 | 0.001570 | 0.001583 |
| access_v_fail1.test | COMPILE_FAIL | 0.015909 | 0.026115 | 0.040412 | — | — | — |
| access_v_fail2.test | COMPILE_FAIL | 0.015433 | 0.024545 | 0.041225 | — | — | — |
| assign_test.test | RUN | 0.268798 | 0.599524 | 0.777525 | 0.001727 | 0.001746 | 0.001389 |
| to_string_test.test | RUN | 0.298607 | 0.960998 | 4.579860 | 0.001528 | 0.001752 | 0.001223 |
| cmp_vv_test.test | RUN | 0.216487 | 0.501674 | 0.521322 | 0.001557 | 0.001784 | 0.001524 |
| cross_test.test | RUN | 0.226339 | 0.458328 | 0.512856 | 0.001272 | 0.001666 | 0.001320 |
| div_eq_vs_test.test | RUN | 0.204187 | 0.415793 | 0.531168 | 0.001716 | 0.001388 | 0.001361 |
| div_vs_test.test | RUN | 0.212788 | 0.515525 | 0.544582 | 0.001588 | 0.001356 | 0.001450 |
| dot_vv_test.test | RUN | 0.207346 | 0.451523 | 0.522739 | 0.001533 | 0.001599 | 0.001343 |
| eq_vv_test.test | RUN | 0.225641 | 0.505037 | 0.577299 | 0.001458 | 0.001527 | 0.001345 |
| mag_v_test.test | RUN | 0.205462 | 0.420469 | 0.475258 | 0.001438 | 0.001663 | 0.001417 |
| mag_sqr_v_test.test | RUN | 0.206051 | 0.411822 | 0.511827 | 0.001426 | 0.001695 | 0.001324 |
| minus_v_test.test | RUN | 0.210524 | 0.477703 | 0.535876 | 0.001382 | 0.001728 | 0.001231 |
| minus_eq_vv_test.test | RUN | 0.209800 | 0.503944 | 0.505992 | 0.001344 | 0.001602 | 0.001239 |
| minus_vv_test.test | RUN | 0.212733 | 0.549193 | 0.554447 | 0.001700 | 0.001734 | 0.001449 |
| mul_eq_vs_test.test | RUN | 0.203064 | 0.430183 | 0.511528 | 0.001498 | 0.001782 | 0.001377 |
| mul_vs_test.test | RUN | 0.213237 | 0.538059 | 0.530509 | 0.001438 | 0.001753 | 0.001217 |
| mul_sv_test.test | RUN | 0.217033 | 0.524941 | 0.556901 | 0.001384 | 0.001569 | 0.001595 |
| mul_vm_test.test | RUN | 0.292510 | 0.912401 | 0.829957 | 0.001193 | 0.001711 | 0.001462 |
| normalize_v_test.test | RUN | 0.223192 | 0.635033 | 0.568375 | 0.001832 | 0.001775 | 0.001371 |
| plus_eq_vv_test.test | RUN | 0.211372 | 0.496302 | 0.532403 | 0.001514 | 0.001466 | 0.001424 |
| plus_vv_test.test | RUN | 0.221351 | 0.522015 | 0.547180 | 0.001338 | 0.001806 | 0.001499 |
| scalar_cast_v_test.test | RUN | 0.196896 | 0.395930 | 0.472963 | 0.001570 | 0.001460 | 0.001339 |
| vec_index_test.test | RUN | 0.172358 | 0.394890 | 0.430877 | 0.001556 | 0.001503 | 0.001516 |
| vec_register_test.test | RUN | 0.114727 | 0.353795 | 0.311370 | 0.001627 | 0.001601 | 0.001114 |
| cmp_mm_test.test | RUN | 0.340888 | 1.125101 | 1.140218 | 0.001849 | 0.001782 | 0.001502 |
| determinant_test.test | RUN | 0.234961 | 0.603307 | 0.618697 | 0.001814 | 0.001801 | 0.001409 |
| div_eq_ms_test.test | RUN | 0.244790 | 0.531964 | 0.717009 | 0.001570 | 0.001756 | 0.001532 |
| div_ms_test.test | RUN | 0.273938 | 0.850560 | 0.857941 | 0.001429 | 0.001606 | 0.001640 |
| eq_mm_test.test | RUN | 0.330106 | 1.051931 | 1.086529 | 0.001891 | 0.001674 | 0.001262 |
| minus_m_test.test | RUN | 0.283707 | 0.846834 | 0.819781 | 0.001764 | 0.001654 | 0.001356 |
| minus_eq_mm_test.test | RUN | 0.270973 | 0.805187 | 0.760881 | 0.001763 | 0.001661 | 0.001553 |
| minus_mm_test.test | RUN | 0.301604 | 0.996752 | 0.882837 | 0.001732 | 0.001823 | 0.001561 |
| mul_eq_mm_test.test | RUN | 0.253298 | 0.726127 | 0.679539 | 0.001847 | 0.001510 | 0.001547 |
| mul_eq_ms_test.test | RUN | 0.251724 | 0.544115 | 0.680349 | 0.001754 | 0.001762 | 0.001534 |
| mul_mm_test.test | RUN | 0.338676 | 1.638645 | 1.096841 | 0.001568 | 0.001588 | 0.001433 |
| mul_ms_test.test | RUN | 0.290560 | 0.869685 | 0.852467 | 0.001626 | 0.001767 | 0.001375 |
| mul_sm_test.test | RUN | 0.295741 | 0.900052 | 0.844185 | 0.001886 | 0.001677 | 0.001600 |
| mul_mv_test.test | RUN | 0.310460 | 0.964567 | 0.850155 | 0.001753 | 0.001552 | 0.001548 |
| inverse_m_test.test | RUN | 0.379849 | 1.738052 | 1.241170 | 0.001926 | 0.001682 | 0.001326 |
| plus_eq_mm_test.test | RUN | 0.267427 | 0.793130 | 0.734182 | 0.001980 | 0.001776 | 0.001518 |
| plus_mm_test.test | RUN | 0.300295 | 1.019736 | 0.944176 | 0.001443 | 0.001757 | 0.001452 |
| scalar_cast_m_test.test | RUN | 0.231279 | 0.467346 | 0.594640 | 0.001871 | 0.001787 | 0.001456 |
| mat_index_test.test | RUN | 0.188820 | 0.439824 | 0.543616 | 0.001551 | 0.001756 | 0.001527 |
| cmp_qq_test.test | RUN | 0.210283 | 0.403679 | 0.473057 | 0.001743 | 0.001652 | 0.001430 |
| conjugate_test.test | RUN | 0.213898 | 0.423796 | 0.481576 | 0.001744 | 0.001820 | 0.001319 |
| normalize_q_test.test | RUN | 0.214327 | 0.470161 | 0.495794 | 0.001952 | 0.001533 | 0.001286 |
| div_eq_qs_test.test | RUN | 0.203425 | 0.393409 | 0.475682 | 0.001561 | 0.001560 | 0.001396 |
| div_qs_test.test | RUN | 0.216058 | 0.433272 | 0.487658 | 0.001786 | 0.001722 | 0.001408 |
| dot_qq_test.test | RUN | 0.256331 | 0.420061 | 0.489170 | 0.001541 | 0.001694 | 0.001297 |
| eq_qq_test.test | RUN | 0.216458 | 0.419799 | 0.490149 | 0.001849 | 0.001706 | 0.001517 |
| inverse_q_test.test | RUN | 0.250910 | 0.566424 | 0.610098 | 0.001577 | 0.001530 | 0.001488 |
| mag_q_test.test | RUN | 0.206124 | 0.416229 | 0.478137 | 0.001596 | 0.001606 | 0.001396 |
| mag_sqr_q_test.test | RUN | 0.215573 | 0.454119 | 0.464158 | 0.001886 | 0.001826 | 0.001213 |
| minus_q_test.test | RUN | 0.216123 | 0.444089 | 0.466942 | 0.001728 | 0.001731 | 0.001844 |
| minus_eq_qq_test.test | RUN | 0.212686 | 0.426721 | 0.480091 | 0.001551 | 0.001489 | 0.001640 |
| minus_qq_test.test | RUN | 0.220119 | 0.418661 | 0.510036 | 0.001749 | 0.001570 | 0.001335 |
| mul_eq_qs_test.test | RUN | 0.216228 | 0.390191 | 0.504833 | 0.001716 | 0.001744 | 0.001357 |
| mul_qs_test.test | RUN | 0.211187 | 0.411671 | 0.475852 | 0.001903 | 0.001783 | 0.001482 |
| mul_qv_test.test | RUN | 0.263485 | 0.552584 | 0.609836 | 0.001797 | 0.001835 | 0.001539 |
| mul_qq_test.test | RUN | 0.257330 | 0.580514 | 0.581208 | 0.001728 | 0.001643 | 0.001263 |
| mul_eq_qq_test.test | RUN | 0.250781 | 0.574538 | 0.578464 | 0.001722 | 0.001716 | 0.001300 |
| plus_eq_qq_test.test | RUN | 0.211426 | 0.411025 | 0.457530 | 0.001647 | 0.001554 | 0.001526 |
| plus_qq_test.test | RUN | 0.214270 | 0.404842 | 0.467028 | 0.001778 | 0.001745 | 0.001543 |
| scalar_cast_q_test.test | RUN | 0.210416 | 0.390331 | 0.465526 | 0.001509 | 0.001552 | 0.001393 |
| slerp_test.test | RUN | 0.229117 | 0.762051 | 0.558042 | 0.015778 | 0.012212 | 0.012398 |
| convert_to_test.test | RUN | 0.310256 | 0.699280 | 0.882105 | 0.002026 | 0.001672 | 0.001509 |
| rot_mat_test.test | RUN | 0.521448 | 3.224039 | 2.746817 | 0.041538 | 0.030550 | 0.028276 |
| rot_quat_test.test | RUN | 0.315857 | 0.657658 | 0.622905 | 0.001713 | 0.001711 | 0.001482 |
| rotx_mat_test.test | RUN | 0.352538 | 0.860247 | 0.796256 | 0.001604 | 0.001795 | 0.001582 |
| rotx_quat_test.test | RUN | 0.259233 | 0.549152 | 0.573065 | 0.001830 | 0.001643 | 0.001606 |
| roty_mat_test.test | RUN | 0.286649 | 0.850943 | 0.768167 | 0.001690 | 0.001724 | 0.001568 |
| roty_quat_test.test | RUN | 0.256759 | 0.563074 | 0.577909 | 0.001744 | 0.001770 | 0.001403 |
| rotz_mat_test.test | RUN | 0.304510 | 0.982274 | 0.873527 | 0.001696 | 0.001427 | 0.001733 |
| rotz_quat_test.test | RUN | 0.266867 | 0.550802 | 0.581891 | 0.001900 | 0.001699 | 0.001448 |
| zero_vec_test.test | RUN | 0.224109 | 0.484538 | 0.488371 | 0.001806 | 0.001620 | 0.001467 |
| zero_mat_test.test | RUN | 0.272036 | 0.790628 | 0.704920 | 0.001728 | 0.001650 | 0.001384 |
| zero_quat_test.test | RUN | 0.217857 | 0.403682 | 0.481651 | 0.001496 | 0.001589 | 0.001488 |
| identity_mat_test.test | RUN | 0.251774 | 0.606047 | 0.601967 | 0.001818 | 0.001244 | 0.001333 |
| identity_quat_test.test | RUN | 0.217723 | 0.385812 | 0.483275 | 0.002009 | 0.001876 | 0.001601 |
| col_test.test | RUN | 0.376199 | 1.227890 | 1.353405 | 0.001812 | 0.001682 | 0.001624 |
| col_mat_test.test | RUN | 0.270126 | 0.578844 | 0.635537 | 0.001813 | 0.001938 | 0.001538 |
| neg_col_test.test | RUN | 0.298321 | 0.785602 | 0.809236 | 0.001801 | 0.001616 | 0.001519 |
| neg_row_test.test | RUN | 0.301838 | 0.794771 | 0.824414 | 0.001913 | 0.001768 | 0.001636 |
| del_col_test.test | RUN | 0.315405 | 0.857367 | 0.849058 | 0.001936 | 0.002730 | 0.001595 |
| del_row_test.test | RUN | 0.306411 | 0.818110 | 0.857471 | 0.001838 | 0.002790 | 0.001540 |
| del_row_col_test.test | RUN | 0.417922 | 1.628660 | 1.568456 | 0.001876 | 0.001678 | 0.001448 |
| swap_cols_test.test | RUN | 0.504249 | 2.135878 | 1.939364 | 0.001815 | 0.001816 | 0.001530 |
| swap_rows_test.test | RUN | 0.560758 | 2.228645 | 1.876480 | 0.001513 | 0.001758 | 0.001508 |
| diag_test.test | RUN | 0.275972 | 0.585432 | 0.713897 | 0.001840 | 0.001657 | 0.001613 |
| diag_mat_test.test | RUN | 0.269848 | 0.564331 | 0.691889 | 0.001759 | 0.001613 | 0.001478 |
| row_test.test | RUN | 0.384200 | 1.214382 | 1.375952 | 0.001455 | 0.002517 | 0.001582 |
| row_mat_test.test | RUN | 0.261550 | 0.586862 | 0.617432 | 0.001681 | 0.001618 | 0.001590 |
| transpose_test.test | RUN | 0.295708 | 0.895180 | 0.872146 | 0.001462 | 0.001740 | 0.001567 |
| translation_test.test | RUN | 0.243643 | 0.578510 | 0.614983 | 0.001768 | 0.001730 | 0.001644 |
| translation_mat_test.test | RUN | 0.264641 | 0.562751 | 0.740104 | 0.001564 | 0.001620 | 0.001523 |
| swizzle_const_fail.test | COMPILE_FAIL | 0.092197 | 0.162352 | 0.187780 | — | — | — |
| swizzle2_test2.test | RUN | 0.113775 | 0.248371 | 0.291854 | 0.001460 | 0.001384 | 0.001557 |
| swizzle2_test3.test | RUN | 0.112055 | 0.237573 | 0.283303 | 0.001342 | 0.001516 | 0.001735 |
| swizzle2_test4.test | RUN | 0.111285 | 0.235335 | 0.294732 | 0.001467 | 0.001808 | 0.001369 |
| swizzle2_test.test | RUN | 0.343055 | 0.701700 | 0.936169 | 0.001802 | 0.001544 | 0.001651 |
| swizzle3_test2.test | RUN | 0.125390 | 0.256925 | 0.317625 | 0.001686 | 0.001704 | 0.001626 |
| swizzle3_test3.test | RUN | 0.123414 | 0.256073 | 0.314022 | 0.001494 | 0.001688 | 0.003150 |
| swizzle3_test4.test | RUN | 0.124221 | 0.306049 | 0.308529 | 0.001520 | 0.001873 | 0.002895 |
| swizzle3_test.test | RUN | 0.340973 | 0.717018 | 0.866096 | 0.001449 | 0.001658 | 0.001354 |
| swizzle4_test2.test | RUN | 0.201658 | 0.406570 | 0.474896 | 0.001477 | 0.001886 | 0.001446 |
| swizzle4_test3.test | RUN | 0.199936 | 0.373089 | 0.467242 | 0.001453 | 0.001754 | 0.001349 |
| swizzle4_test4.test | RUN | 0.200967 | 0.371699 | 0.455748 | 0.001547 | 0.001325 | 0.001475 |
| swizzle4_test.test | RUN | 0.344605 | 0.720908 | 0.846584 | 0.001395 | 0.001700 | 0.001576 |
| deduce_scalar_test.test | COMPILE | 0.017326 | 0.035973 | 0.050304 | — | — | — |
| deduce_scalar_mq_test.test | RUN | 0.134171 | 0.282680 | 0.302864 | 0.001573 | 0.001463 | 0.001474 |
| deduce_scalar_mv_test.test | RUN | 0.156596 | 0.308744 | 0.377924 | 0.001509 | 0.001428 | 0.001547 |
| deduce_scalar_fail.test | COMPILE_FAIL | 0.016368 | 0.023234 | 0.036928 | — | — | — |
| deduce_mat_test.test | COMPILE | 0.016677 | 0.032943 | 0.043778 | — | — | — |
| deduce_quat_test.test | COMPILE | 0.016160 | 0.032532 | 0.042407 | — | — | — |
| deduce_vec_test.test | COMPILE | 0.017395 | 0.031277 | 0.038889 | — | — | — |
| interop_test.test | RUN | 0.153531 | 0.397394 | 0.542645 | 0.000799 | 0.000683 | 0.001616 |
| transform_test.test | RUN | 0.275779 | 0.606181 | 0.765822 | 0.001378 | 0.001329 | 0.001136 |
| projection_test.test | RUN | 0.201337 | 0.397270 | 0.435406 | 0.001444 | 0.001358 | 0.001138 |
| scalar_traits_test.test | COMPILE | 0.016313 | 0.034124 | 0.047896 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.959×† | 0.983×, 0.934× | 0.979× |
| clang | 0.926× | 0.920×, 0.932× | 0.971× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| access_m_test.test | 10 | 0.001011s | 0.000925s | 0.000997s | byte equality observed |
| access_q_test.test | 10 | 0.000991s | 0.000931s | 0.000994s | byte equality observed |
| access_v_test.test | 10 | 0.001007s | 0.000919s | 0.001001s | byte equality observed |
| assign_test.test | 10 | 0.000994s | 0.000921s | 0.001010s | byte equality observed |
| cmp_mm_test.test | 10 | 0.001015s | 0.000920s | 0.000994s | byte equality observed |
| cmp_qq_test.test | 10 | 0.000972s | 0.000946s | 0.000980s | byte equality observed |
| cmp_vv_test.test | 10 | 0.000969s | 0.000904s | 0.000985s | byte equality observed |
| col_mat_test.test | 10 | 0.000964s | 0.000934s | 0.000992s | byte equality observed |
| col_test.test | 10 | 0.001007s | 0.000943s | 0.000983s | byte equality observed |
| conjugate_test.test | 10 | 0.000972s | 0.000913s | 0.000993s | byte equality observed |
| convert_to_test.test | 10 | 0.000986s | 0.000956s | 0.000991s | byte equality observed |
| cross_test.test | 10 | 0.000985s | 0.000928s | 0.000976s | byte equality observed |
| deduce_scalar_mq_test.test | 10 | 0.000990s | 0.000917s | 0.001027s | byte equality observed |
| deduce_scalar_mv_test.test | 10 | 0.001028s | 0.000927s | 0.001050s | byte equality observed |
| del_col_test.test | 10 | 0.000976s | 0.000899s | 0.001000s | byte equality observed |
| del_row_col_test.test | 10 | 0.000987s | 0.001015s | 0.001013s | byte equality observed |
| del_row_test.test | 10 | 0.000987s | 0.001021s | 0.000975s | byte equality observed |
| determinant_test.test | 10 | 0.000990s | 0.000985s | 0.001013s | byte equality observed |
| diag_mat_test.test | 10 | 0.000996s | 0.000933s | 0.001012s | byte equality observed |
| diag_test.test | 10 | 0.000980s | 0.000936s | 0.000965s | byte equality observed |
| div_eq_ms_test.test | 10 | 0.000970s | 0.000915s | 0.000982s | byte equality observed |
| div_eq_qs_test.test | 10 | 0.000974s | 0.000931s | 0.000976s | byte equality observed |
| div_eq_vs_test.test | 10 | 0.000962s | 0.000950s | 0.000988s | byte equality observed |
| div_ms_test.test | 10 | 0.000982s | 0.000935s | 0.000991s | byte equality observed |
| div_qs_test.test | 10 | 0.000948s | 0.000889s | 0.000987s | byte equality observed |
| div_vs_test.test | 10 | 0.000956s | 0.000992s | 0.000966s | byte equality observed |
| dot_qq_test.test | 10 | 0.000972s | 0.000993s | 0.001011s | byte equality observed |
| dot_vv_test.test | 10 | 0.000987s | 0.000962s | 0.000980s | byte equality observed |
| eq_mm_test.test | 10 | 0.000984s | 0.000977s | 0.000996s | byte equality observed |
| eq_qq_test.test | 10 | 0.000967s | 0.000964s | 0.001001s | byte equality observed |
| eq_vv_test.test | 10 | 0.000975s | 0.000951s | 0.000979s | byte equality observed |
| identity_mat_test.test | 10 | 0.000964s | 0.000954s | 0.001001s | byte equality observed |
| identity_quat_test.test | 10 | 0.001004s | 0.000943s | 0.000974s | byte equality observed |
| interop_test.test | 10 | 0.000452s | 0.000436s | 0.000951s | byte equality observed |
| inverse_m_test.test | 10 | 0.001037s | 0.000962s | 0.001018s | byte equality observed |
| inverse_q_test.test | 10 | 0.001008s | 0.000946s | 0.000996s | byte equality observed |
| mag_q_test.test | 10 | 0.000973s | 0.000954s | 0.000973s | byte equality observed |
| mag_sqr_q_test.test | 10 | 0.000981s | 0.000959s | 0.000987s | byte equality observed |
| mag_sqr_v_test.test | 10 | 0.000975s | 0.000926s | 0.000983s | byte equality observed |
| mag_v_test.test | 10 | 0.000985s | 0.000948s | 0.000970s | byte equality observed |
| mat_index_test.test | 10 | 0.000994s | 0.000927s | 0.000984s | byte equality observed |
| mat_traits_array_test.test | 10 | 0.000986s | 0.000933s | 0.000979s | byte equality observed |
| mat_traits_std_array_test.test | 10 | 0.000984s | 0.000908s | 0.000972s | byte equality observed |
| math_test.test | 10 | 0.001439s | 0.001310s | 0.001300s | byte equality observed |
| minus_eq_mm_test.test | 10 | 0.000980s | 0.000931s | 0.000966s | byte equality observed |
| minus_eq_qq_test.test | 10 | 0.000962s | 0.000946s | 0.000964s | byte equality observed |
| minus_eq_vv_test.test | 10 | 0.000967s | 0.000940s | 0.000957s | byte equality observed |
| minus_m_test.test | 10 | 0.000985s | 0.000921s | 0.000970s | byte equality observed |
| minus_mm_test.test | 10 | 0.000974s | 0.000929s | 0.000983s | byte equality observed |
| minus_q_test.test | 10 | 0.000980s | 0.000917s | 0.000998s | byte equality observed |
| minus_qq_test.test | 10 | 0.000954s | 0.000917s | 0.000983s | byte equality observed |
| minus_v_test.test | 10 | 0.000994s | 0.000945s | 0.000998s | byte equality observed |
| minus_vv_test.test | 10 | 0.000958s | 0.000925s | 0.000998s | byte equality observed |
| mul_eq_mm_test.test | 10 | 0.000964s | 0.000945s | 0.000970s | byte equality observed |
| mul_eq_ms_test.test | 10 | 0.000985s | 0.000966s | 0.000986s | byte equality observed |
| mul_eq_qq_test.test | 10 | 0.000983s | 0.000939s | 0.000990s | byte equality observed |
| mul_eq_qs_test.test | 10 | 0.000950s | 0.000950s | 0.000988s | byte equality observed |
| mul_eq_vs_test.test | 10 | 0.000946s | 0.000955s | 0.000982s | byte equality observed |
| mul_mm_test.test | 10 | 0.000965s | 0.000936s | 0.000975s | byte equality observed |
| mul_ms_test.test | 10 | 0.000966s | 0.000926s | 0.000992s | byte equality observed |
| mul_mv_test.test | 10 | 0.000960s | 0.000935s | 0.001006s | byte equality observed |
| mul_qq_test.test | 10 | 0.000977s | 0.000974s | 0.001019s | byte equality observed |
| mul_qs_test.test | 10 | 0.000972s | 0.000933s | 0.000983s | byte equality observed |
| mul_qv_test.test | 10 | 0.000977s | 0.000951s | 0.001008s | byte equality observed |
| mul_sm_test.test | 10 | 0.000981s | 0.000931s | 0.000973s | byte equality observed |
| mul_sv_test.test | 10 | 0.000961s | 0.000924s | 0.000966s | byte equality observed |
| mul_vm_test.test | 10 | 0.000975s | 0.000931s | 0.000972s | byte equality observed |
| mul_vs_test.test | 10 | 0.000978s | 0.000923s | 0.000969s | byte equality observed |
| neg_col_test.test | 10 | 0.000975s | 0.000936s | 0.000977s | byte equality observed |
| neg_row_test.test | 10 | 0.000992s | 0.000951s | 0.000998s | byte equality observed |
| normalize_q_test.test | 10 | 0.000965s | 0.000926s | 0.000979s | byte equality observed |
| normalize_v_test.test | 10 | 0.000986s | 0.000937s | 0.000969s | byte equality observed |
| plus_eq_mm_test.test | 10 | 0.000984s | 0.000968s | 0.000990s | byte equality observed |
| plus_eq_qq_test.test | 10 | 0.000981s | 0.000944s | 0.000991s | byte equality observed |
| plus_eq_vv_test.test | 10 | 0.000956s | 0.000947s | 0.000967s | byte equality observed |
| plus_mm_test.test | 10 | 0.000986s | 0.000957s | 0.000989s | byte equality observed |
| plus_qq_test.test | 10 | 0.000943s | 0.000946s | 0.000997s | byte equality observed |
| plus_vv_test.test | 10 | 0.000961s | 0.000933s | 0.000964s | byte equality observed |
| projection_test.test | 10 | 0.000976s | 0.000918s | 0.000944s | byte equality observed |
| quat_traits_array_test.test | 10 | 0.000976s | 0.000959s | 0.000965s | byte equality observed |
| quat_traits_std_array_test.test | 10 | 0.000968s | 0.000944s | 0.000947s | byte equality observed |
| rot_mat_test.test | 1 | 0.026602s | 0.020613s | 0.020344s | byte equality observed |
| rot_quat_test.test | 10 | 0.000966s | 0.000925s | 0.000971s | byte equality observed |
| rotx_mat_test.test | 10 | 0.001008s | 0.000934s | 0.000996s | byte equality observed |
| rotx_quat_test.test | 10 | 0.001014s | 0.000939s | 0.000986s | byte equality observed |
| roty_mat_test.test | 10 | 0.001001s | 0.000957s | 0.000993s | byte equality observed |
| roty_quat_test.test | 10 | 0.001000s | 0.000969s | 0.000998s | byte equality observed |
| rotz_mat_test.test | 10 | 0.000995s | 0.000935s | 0.001008s | byte equality observed |
| rotz_quat_test.test | 10 | 0.000994s | 0.000946s | 0.000987s | byte equality observed |
| row_mat_test.test | 10 | 0.000972s | 0.000943s | 0.001006s | byte equality observed |
| row_test.test | 10 | 0.000965s | 0.000959s | 0.001008s | byte equality observed |
| scalar_cast_m_test.test | 10 | 0.000965s | 0.000931s | 0.000970s | byte equality observed |
| scalar_cast_q_test.test | 10 | 0.000969s | 0.000935s | 0.000970s | byte equality observed |
| scalar_cast_v_test.test | 10 | 0.000945s | 0.000919s | 0.000956s | byte equality observed |
| slerp_test.test | 3 | 0.010501s | 0.008487s | 0.009005s | byte equality observed |
| swap_cols_test.test | 10 | 0.000971s | 0.000906s | 0.000958s | byte equality observed |
| swap_rows_test.test | 10 | 0.000983s | 0.000942s | 0.000947s | byte equality observed |
| swizzle2_test.test | 10 | 0.001006s | 0.000945s | 0.000968s | byte equality observed |
| swizzle2_test2.test | 10 | 0.000981s | 0.000934s | 0.000962s | byte equality observed |
| swizzle2_test3.test | 10 | 0.000986s | 0.000948s | 0.000968s | byte equality observed |
| swizzle2_test4.test | 10 | 0.000972s | 0.000943s | 0.000968s | byte equality observed |
| swizzle3_test.test | 10 | 0.000973s | 0.000955s | 0.000987s | byte equality observed |
| swizzle3_test2.test | 10 | 0.000959s | 0.000946s | 0.000960s | byte equality observed |
| swizzle3_test3.test | 10 | 0.000982s | 0.000933s | 0.000960s | byte equality observed |
| swizzle3_test4.test | 10 | 0.000988s | 0.000936s | 0.000987s | byte equality observed |
| swizzle4_test.test | 10 | 0.001012s | 0.000941s | 0.000993s | byte equality observed |
| swizzle4_test2.test | 10 | 0.000972s | 0.000943s | 0.000965s | byte equality observed |
| swizzle4_test3.test | 10 | 0.000966s | 0.000975s | 0.000966s | byte equality observed |
| swizzle4_test4.test | 10 | 0.000976s | 0.000939s | 0.000961s | byte equality observed |
| to_string_test.test | 10 | 0.001021s | 0.000965s | 0.001015s | byte equality observed |
| transform_test.test | 10 | 0.000988s | 0.000915s | 0.000952s | byte equality observed |
| translation_mat_test.test | 10 | 0.000995s | 0.000927s | 0.000976s | byte equality observed |
| translation_test.test | 10 | 0.000983s | 0.000912s | 0.000989s | byte equality observed |
| transpose_test.test | 10 | 0.000989s | 0.000932s | 0.000975s | byte equality observed |
| vec_index_test.test | 10 | 0.000989s | 0.000911s | 0.000970s | byte equality observed |
| vec_register_test.test | 10 | 0.000972s | 0.000923s | 0.000968s | byte equality observed |
| vec_traits_array_test.test | 10 | 0.000957s | 0.000931s | 0.000982s | byte equality observed |
| vec_traits_gnuc_test.test | 10 | 0.000966s | 0.000938s | 0.000978s | byte equality observed |
| vec_traits_std_array_test.test | 10 | 0.000988s | 0.000926s | 0.000998s | byte equality observed |
| zero_mat_test.test | 10 | 0.000975s | 0.000933s | 0.000994s | byte equality observed |
| zero_quat_test.test | 10 | 0.000970s | 0.000922s | 0.000975s | byte equality observed |
| zero_vec_test.test | 10 | 0.000964s | 0.000923s | 0.000988s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
