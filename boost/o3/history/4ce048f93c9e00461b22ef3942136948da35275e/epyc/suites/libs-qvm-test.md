# libs/qvm/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| math_test.test | RUN | 0.250716 | 0.623321 | 0.497045 | 0.002121 | 0.002274 | 0.001718 |
| mat_traits_array_test.test | RUN | 0.195578 | 0.612515 | 0.383778 | 0.001858 | 0.001826 | 0.001208 |
| mat_traits_std_array_test.test | RUN | 0.199110 | 0.463853 | 0.392495 | 0.001721 | 0.001803 | 0.001118 |
| vec_traits_array_test.test | RUN | 0.174842 | 0.476128 | 0.331506 | 0.001703 | 0.001990 | 0.001140 |
| vec_traits_gnuc_test.test | RUN | 0.303499 | 0.587398 | 0.611605 | 0.001795 | 0.001734 | 0.001099 |
| vec_traits_std_array_test.test | RUN | 0.167572 | 0.382837 | 0.319516 | 0.001712 | 0.001931 | 0.001478 |
| quat_traits_array_test.test | RUN | 0.165984 | 0.509951 | 0.314638 | 0.001408 | 0.001611 | 0.001410 |
| quat_traits_std_array_test.test | RUN | 0.165081 | 0.388844 | 0.314824 | 0.001492 | 0.001621 | 0.001225 |
| access_m_test.test | RUN | 0.267314 | 0.911530 | 0.745166 | 0.001770 | 0.002287 | 0.001313 |
| access_m_fail1.test | COMPILE_FAIL | 0.025850 | 0.042231 | 0.049165 | — | — | — |
| access_m_fail2.test | COMPILE_FAIL | 0.025750 | 0.041915 | 0.050325 | — | — | — |
| access_q_test.test | RUN | 0.226399 | 0.478643 | 0.451161 | 0.002042 | 0.002191 | 0.001540 |
| access_q_fail.test | COMPILE_FAIL | 0.020637 | 0.035816 | 0.041385 | — | — | — |
| access_v_test.test | RUN | 0.224838 | 0.499412 | 0.435658 | 0.002022 | 0.001737 | 0.001337 |
| access_v_fail1.test | COMPILE_FAIL | 0.018167 | 0.031912 | 0.040356 | — | — | — |
| access_v_fail2.test | COMPILE_FAIL | 0.020089 | 0.031563 | 0.040307 | — | — | — |
| assign_test.test | RUN | 0.331679 | 0.776949 | 0.796725 | 0.002022 | 0.002158 | 0.001387 |
| to_string_test.test | RUN | 0.372234 | 1.263864 | 4.529996 | 0.001712 | 0.002220 | 0.001549 |
| cmp_vv_test.test | RUN | 0.272692 | 0.643197 | 0.521718 | 0.001672 | 0.001934 | 0.001450 |
| cross_test.test | RUN | 0.270467 | 0.587428 | 0.523762 | 0.001569 | 0.002061 | 0.001337 |
| div_eq_vs_test.test | RUN | 0.261544 | 0.545995 | 0.511194 | 0.002021 | 0.001856 | 0.001542 |
| div_vs_test.test | RUN | 0.268159 | 0.653501 | 0.537272 | 0.001772 | 0.001994 | 0.001138 |
| dot_vv_test.test | RUN | 0.254723 | 0.589762 | 0.500978 | 0.001678 | 0.001710 | 0.001532 |
| eq_vv_test.test | RUN | 0.280549 | 0.673399 | 0.547900 | 0.001642 | 0.001659 | 0.001378 |
| mag_v_test.test | RUN | 0.254889 | 0.568454 | 0.485677 | 0.002016 | 0.001834 | 0.001228 |
| mag_sqr_v_test.test | RUN | 0.252410 | 0.549602 | 0.480279 | 0.001751 | 0.002111 | 0.001314 |
| minus_v_test.test | RUN | 0.261154 | 0.631577 | 0.511546 | 0.001663 | 0.002094 | 0.001283 |
| minus_eq_vv_test.test | RUN | 0.259968 | 0.610116 | 0.526542 | 0.001714 | 0.002098 | 0.001212 |
| minus_vv_test.test | RUN | 0.274975 | 0.655308 | 0.554073 | 0.002068 | 0.001722 | 0.001312 |
| mul_eq_vs_test.test | RUN | 0.255658 | 0.536274 | 0.515917 | 0.001572 | 0.002100 | 0.001124 |
| mul_vs_test.test | RUN | 0.264362 | 0.656163 | 0.532945 | 0.001755 | 0.002186 | 0.001450 |
| mul_sv_test.test | RUN | 0.274726 | 0.680495 | 0.541486 | 0.001700 | 0.002100 | 0.001332 |
| mul_vm_test.test | RUN | 0.368107 | 1.169520 | 0.857809 | 0.001848 | 0.001874 | 0.001506 |
| normalize_v_test.test | RUN | 0.271081 | 0.801540 | 0.535466 | 0.001904 | 0.002196 | 0.001427 |
| plus_eq_vv_test.test | RUN | 0.257171 | 0.634932 | 0.530094 | 0.001919 | 0.002022 | 0.001292 |
| plus_vv_test.test | RUN | 0.278265 | 0.661880 | 0.543132 | 0.002112 | 0.002150 | 0.001187 |
| scalar_cast_v_test.test | RUN | 0.248148 | 0.487576 | 0.455837 | 0.001638 | 0.002066 | 0.001389 |
| vec_index_test.test | RUN | 0.221957 | 0.499061 | 0.425833 | 0.001562 | 0.002084 | 0.001273 |
| vec_register_test.test | RUN | 0.145992 | 0.446293 | 0.308009 | 0.001732 | 0.001818 | 0.001288 |
| cmp_mm_test.test | RUN | 0.416263 | 1.397146 | 1.096316 | 0.002118 | 0.001677 | 0.001484 |
| determinant_test.test | RUN | 0.287984 | 0.718411 | 0.592880 | 0.002040 | 0.001886 | 0.001574 |
| div_eq_ms_test.test | RUN | 0.299804 | 0.685028 | 0.668646 | 0.001870 | 0.001862 | 0.001495 |
| div_ms_test.test | RUN | 0.341835 | 1.072084 | 0.830074 | 0.001764 | 0.001757 | 0.001387 |
| eq_mm_test.test | RUN | 0.405564 | 1.277580 | 1.048929 | 0.002020 | 0.002063 | 0.001459 |
| minus_m_test.test | RUN | 0.342511 | 1.042371 | 0.803804 | 0.001677 | 0.001920 | 0.001239 |
| minus_eq_mm_test.test | RUN | 0.321873 | 0.973758 | 0.760233 | 0.002000 | 0.001996 | 0.001032 |
| minus_mm_test.test | RUN | 0.358000 | 1.228890 | 0.897434 | 0.002075 | 0.002104 | 0.001508 |
| mul_eq_mm_test.test | RUN | 0.308426 | 0.904356 | 0.659254 | 0.002078 | 0.001872 | 0.001531 |
| mul_eq_ms_test.test | RUN | 0.308835 | 0.695540 | 0.689008 | 0.002356 | 0.002050 | 0.001512 |
| mul_mm_test.test | RUN | 0.416867 | 1.959873 | 1.122773 | 0.002062 | 0.001935 | 0.001347 |
| mul_ms_test.test | RUN | 0.362084 | 1.057884 | 0.830215 | 0.001784 | 0.002034 | 0.001603 |
| mul_sm_test.test | RUN | 0.343751 | 1.047460 | 0.843932 | 0.001996 | 0.001810 | 0.001537 |
| mul_mv_test.test | RUN | 0.357240 | 1.151345 | 0.858287 | 0.002022 | 0.001729 | 0.001532 |
| inverse_m_test.test | RUN | 0.460638 | 2.062573 | 1.201102 | 0.001950 | 0.001909 | 0.001570 |
| plus_eq_mm_test.test | RUN | 0.324825 | 0.938099 | 0.739412 | 0.002004 | 0.002104 | 0.001525 |
| plus_mm_test.test | RUN | 0.360283 | 1.224192 | 0.878856 | 0.001796 | 0.001859 | 0.001491 |
| scalar_cast_m_test.test | RUN | 0.291875 | 0.561330 | 0.554626 | 0.001959 | 0.001980 | 0.001312 |
| mat_index_test.test | RUN | 0.230536 | 0.519414 | 0.466400 | 0.001718 | 0.001800 | 0.001239 |
| cmp_qq_test.test | RUN | 0.249826 | 0.489610 | 0.452345 | 0.001952 | 0.001827 | 0.001564 |
| conjugate_test.test | RUN | 0.254194 | 0.517476 | 0.462794 | 0.001976 | 0.002049 | 0.001295 |
| normalize_q_test.test | RUN | 0.257111 | 0.554166 | 0.478294 | 0.001647 | 0.001623 | 0.001196 |
| div_eq_qs_test.test | RUN | 0.251049 | 0.484212 | 0.456080 | 0.001694 | 0.001907 | 0.001432 |
| div_qs_test.test | RUN | 0.254146 | 0.523312 | 0.464731 | 0.001906 | 0.001946 | 0.001504 |
| dot_qq_test.test | RUN | 0.253689 | 0.479508 | 0.467533 | 0.001890 | 0.001938 | 0.001231 |
| eq_qq_test.test | RUN | 0.251271 | 0.520927 | 0.479473 | 0.001743 | 0.001910 | 0.001360 |
| inverse_q_test.test | RUN | 0.290079 | 0.686261 | 0.595942 | 0.001992 | 0.001774 | 0.001457 |
| mag_q_test.test | RUN | 0.241699 | 0.495567 | 0.458920 | 0.001971 | 0.002019 | 0.001562 |
| mag_sqr_q_test.test | RUN | 0.247780 | 0.508829 | 0.462082 | 0.001864 | 0.001926 | 0.001244 |
| minus_q_test.test | RUN | 0.235748 | 0.512308 | 0.489251 | 0.002007 | 0.001811 | 0.001270 |
| minus_eq_qq_test.test | RUN | 0.243708 | 0.517097 | 0.467646 | 0.001649 | 0.001796 | 0.001456 |
| minus_qq_test.test | RUN | 0.252542 | 0.525587 | 0.491492 | 0.002020 | 0.001876 | 0.001496 |
| mul_eq_qs_test.test | RUN | 0.253613 | 0.489432 | 0.481767 | 0.001961 | 0.001868 | 0.001228 |
| mul_qs_test.test | RUN | 0.244565 | 0.516449 | 0.481661 | 0.001808 | 0.002058 | 0.001575 |
| mul_qv_test.test | RUN | 0.300460 | 0.686774 | 0.605214 | 0.002098 | 0.002152 | 0.001529 |
| mul_qq_test.test | RUN | 0.285638 | 0.723252 | 0.612882 | 0.001774 | 0.001663 | 0.001497 |
| mul_eq_qq_test.test | RUN | 0.289388 | 0.718232 | 0.608891 | 0.001957 | 0.001706 | 0.001235 |
| plus_eq_qq_test.test | RUN | 0.241913 | 0.521922 | 0.468137 | 0.001943 | 0.001832 | 0.001572 |
| plus_qq_test.test | RUN | 0.249084 | 0.524509 | 0.482169 | 0.002042 | 0.001966 | 0.001541 |
| scalar_cast_q_test.test | RUN | 0.244053 | 0.489706 | 0.494082 | 0.001886 | 0.001630 | 0.001470 |
| slerp_test.test | RUN | 0.259057 | 1.031672 | 0.575898 | 0.016788 | 0.013361 | 0.012300 |
| convert_to_test.test | RUN | 0.341940 | 0.912470 | 0.880336 | 0.001932 | 0.001958 | 0.001493 |
| rot_mat_test.test | RUN | 0.522380 | 4.019833 | 2.783791 | 0.044800 | 0.036039 | 0.026542 |
| rot_quat_test.test | RUN | 0.296901 | 0.847696 | 0.616645 | 0.002033 | 0.002053 | 0.001665 |
| rotx_mat_test.test | RUN | 0.332048 | 1.093651 | 0.809230 | 0.002134 | 0.002010 | 0.001644 |
| rotx_quat_test.test | RUN | 0.291708 | 0.741297 | 0.587832 | 0.001984 | 0.002126 | 0.001556 |
| roty_mat_test.test | RUN | 0.327000 | 1.108833 | 0.814968 | 0.001936 | 0.002029 | 0.001418 |
| roty_quat_test.test | RUN | 0.289975 | 0.716105 | 0.603119 | 0.001699 | 0.002074 | 0.001513 |
| rotz_mat_test.test | RUN | 0.338428 | 1.249722 | 0.820941 | 0.002087 | 0.002139 | 0.001672 |
| rotz_quat_test.test | RUN | 0.284727 | 0.724556 | 0.595638 | 0.001711 | 0.002194 | 0.001416 |
| zero_vec_test.test | RUN | 0.260277 | 0.649646 | 0.522798 | 0.001970 | 0.002023 | 0.001286 |
| zero_mat_test.test | RUN | 0.304151 | 1.013957 | 0.710516 | 0.001958 | 0.001827 | 0.001480 |
| zero_quat_test.test | RUN | 0.239298 | 0.521539 | 0.476431 | 0.001820 | 0.001982 | 0.001454 |
| identity_mat_test.test | RUN | 0.283730 | 0.767775 | 0.603099 | 0.001778 | 0.001796 | 0.001578 |
| identity_quat_test.test | RUN | 0.240429 | 0.518169 | 0.467544 | 0.002055 | 0.002004 | 0.001285 |
| col_test.test | RUN | 0.445940 | 1.541474 | 1.346919 | 0.001936 | 0.001822 | 0.001623 |
| col_mat_test.test | RUN | 0.294005 | 0.728616 | 0.631279 | 0.002081 | 0.001996 | 0.001527 |
| neg_col_test.test | RUN | 0.332686 | 0.975965 | 0.825875 | 0.001726 | 0.002076 | 0.001440 |
| neg_row_test.test | RUN | 0.342043 | 1.004414 | 0.797282 | 0.001956 | 0.001853 | 0.001524 |
| del_col_test.test | RUN | 0.348584 | 1.092195 | 0.864920 | 0.001922 | 0.002034 | 0.001623 |
| del_row_test.test | RUN | 0.342460 | 1.068853 | 0.878964 | 0.001998 | 0.002093 | 0.001592 |
| del_row_col_test.test | RUN | 0.471524 | 2.003294 | 1.632568 | 0.001857 | 0.002086 | 0.001656 |
| swap_cols_test.test | RUN | 0.562155 | 2.670457 | 2.022387 | 0.001919 | 0.002064 | 0.001519 |
| swap_rows_test.test | RUN | 0.628622 | 2.794988 | 2.034856 | 0.001776 | 0.001994 | 0.001530 |
| diag_test.test | RUN | 0.306185 | 0.739559 | 0.781437 | 0.002048 | 0.002118 | 0.001503 |
| diag_mat_test.test | RUN | 0.321609 | 0.766474 | 0.656238 | 0.002082 | 0.002106 | 0.001635 |
| row_test.test | RUN | 0.448964 | 1.565642 | 1.399072 | 0.001955 | 0.002062 | 0.001668 |
| row_mat_test.test | RUN | 0.317219 | 0.753003 | 0.667118 | 0.001686 | 0.001762 | 0.001620 |
| transpose_test.test | RUN | 0.342208 | 1.059163 | 0.912893 | 0.001665 | 0.002100 | 0.001570 |
| translation_test.test | RUN | 0.282096 | 0.716751 | 0.688218 | 0.002046 | 0.001906 | 0.001371 |
| translation_mat_test.test | RUN | 0.304047 | 0.709839 | 0.728580 | 0.001997 | 0.002029 | 0.001393 |
| swizzle_const_fail.test | COMPILE_FAIL | 0.110400 | 0.203488 | 0.209888 | — | — | — |
| swizzle2_test2.test | RUN | 0.129951 | 0.305853 | 0.290403 | 0.001574 | 0.002028 | 0.001333 |
| swizzle2_test3.test | RUN | 0.129253 | 0.303530 | 0.290140 | 0.001938 | 0.002004 | 0.001327 |
| swizzle2_test4.test | RUN | 0.130563 | 0.307766 | 0.286738 | 0.001612 | 0.002265 | 0.001173 |
| swizzle2_test.test | RUN | 0.401759 | 0.801196 | 0.849673 | 0.001869 | 0.001871 | 0.001650 |
| swizzle3_test2.test | RUN | 0.145588 | 0.325255 | 0.310531 | 0.001699 | 0.002190 | 0.001465 |
| swizzle3_test3.test | RUN | 0.144078 | 0.330898 | 0.310432 | 0.001808 | 0.002172 | 0.001280 |
| swizzle3_test4.test | RUN | 0.146964 | 0.324785 | 0.306995 | 0.001575 | 0.002240 | 0.001380 |
| swizzle3_test.test | RUN | 0.387158 | 0.834101 | 0.861638 | 0.001552 | 0.002160 | 0.001702 |
| swizzle4_test2.test | RUN | 0.235323 | 0.441245 | 0.481125 | 0.001714 | 0.002061 | 0.001570 |
| swizzle4_test3.test | RUN | 0.241566 | 0.450132 | 0.484599 | 0.001910 | 0.001782 | 0.001292 |
| swizzle4_test4.test | RUN | 0.246890 | 0.462803 | 0.491551 | 0.001692 | 0.002098 | 0.001584 |
| swizzle4_test.test | RUN | 0.409342 | 0.894839 | 0.888440 | 0.001338 | 0.002182 | 0.001637 |
| deduce_scalar_test.test | COMPILE | 0.022531 | 0.045270 | 0.054237 | — | — | — |
| deduce_scalar_mq_test.test | RUN | 0.160047 | 0.355328 | 0.334744 | 0.001746 | 0.001913 | 0.001663 |
| deduce_scalar_mv_test.test | RUN | 0.192822 | 0.404365 | 0.383040 | 0.001375 | 0.002084 | 0.001422 |
| deduce_scalar_fail.test | COMPILE_FAIL | 0.018012 | 0.030122 | 0.042525 | — | — | — |
| deduce_mat_test.test | COMPILE | 0.018547 | 0.042061 | 0.050368 | — | — | — |
| deduce_quat_test.test | COMPILE | 0.019489 | 0.042847 | 0.045876 | — | — | — |
| deduce_vec_test.test | COMPILE | 0.019779 | 0.041786 | 0.043646 | — | — | — |
| interop_test.test | RUN | 0.181719 | 0.505864 | 0.539432 | 0.000716 | 0.000960 | 0.001293 |
| transform_test.test | RUN | 0.337973 | 0.692115 | 0.663693 | 0.001516 | 0.001552 | 0.001110 |
| projection_test.test | RUN | 0.254594 | 0.587454 | 0.547904 | 0.001504 | 0.001516 | 0.001217 |
| scalar_traits_test.test | COMPILE | 0.019700 | 0.041843 | 0.046727 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.946× | 0.933×, 0.958× | 0.984× |
| clang | 0.950×† | 0.955×, 0.945× | 1.050× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| access_m_test.test | 10 | 0.000903s | 0.000896s | 0.000904s | byte equality observed |
| access_q_test.test | 10 | 0.000893s | 0.000907s | 0.000871s | byte equality observed |
| access_v_test.test | 10 | 0.000891s | 0.000879s | 0.000864s | byte equality observed |
| assign_test.test | 10 | 0.000880s | 0.000904s | 0.000881s | byte equality observed |
| cmp_mm_test.test | 10 | 0.000906s | 0.000888s | 0.000889s | byte equality observed |
| cmp_qq_test.test | 10 | 0.000908s | 0.000871s | 0.000859s | byte equality observed |
| cmp_vv_test.test | 10 | 0.000896s | 0.000893s | 0.000900s | byte equality observed |
| col_mat_test.test | 10 | 0.000900s | 0.000904s | 0.000891s | byte equality observed |
| col_test.test | 10 | 0.000887s | 0.000894s | 0.000879s | byte equality observed |
| conjugate_test.test | 10 | 0.000903s | 0.000896s | 0.000875s | byte equality observed |
| convert_to_test.test | 10 | 0.000905s | 0.000896s | 0.000906s | byte equality observed |
| cross_test.test | 10 | 0.000907s | 0.000889s | 0.000887s | byte equality observed |
| deduce_scalar_mq_test.test | 10 | 0.000915s | 0.000887s | 0.000903s | byte equality observed |
| deduce_scalar_mv_test.test | 10 | 0.000913s | 0.000892s | 0.000880s | byte equality observed |
| del_col_test.test | 10 | 0.000907s | 0.000882s | 0.000879s | byte equality observed |
| del_row_col_test.test | 10 | 0.000904s | 0.000899s | 0.000858s | byte equality observed |
| del_row_test.test | 10 | 0.000904s | 0.000885s | 0.000890s | byte equality observed |
| determinant_test.test | 10 | 0.000905s | 0.000886s | 0.000900s | byte equality observed |
| diag_mat_test.test | 10 | 0.000897s | 0.000898s | 0.000895s | byte equality observed |
| diag_test.test | 10 | 0.000898s | 0.000913s | 0.000900s | byte equality observed |
| div_eq_ms_test.test | 10 | 0.000895s | 0.000887s | 0.000931s | byte equality observed |
| div_eq_qs_test.test | 10 | 0.000897s | 0.000886s | 0.000929s | byte equality observed |
| div_eq_vs_test.test | 10 | 0.000911s | 0.000888s | 0.000918s | byte equality observed |
| div_ms_test.test | 10 | 0.000884s | 0.000872s | 0.000916s | byte equality observed |
| div_qs_test.test | 10 | 0.000889s | 0.000898s | 0.000905s | byte equality observed |
| div_vs_test.test | 10 | 0.000889s | 0.000906s | 0.000908s | byte equality observed |
| dot_qq_test.test | 10 | 0.000898s | 0.000899s | 0.000880s | byte equality observed |
| dot_vv_test.test | 10 | 0.000894s | 0.000892s | 0.000891s | byte equality observed |
| eq_mm_test.test | 10 | 0.000910s | 0.000897s | 0.000885s | byte equality observed |
| eq_qq_test.test | 10 | 0.000896s | 0.000900s | 0.000894s | byte equality observed |
| eq_vv_test.test | 10 | 0.000905s | 0.000914s | 0.000878s | byte equality observed |
| identity_mat_test.test | 10 | 0.000898s | 0.000917s | 0.000884s | byte equality observed |
| identity_quat_test.test | 10 | 0.000930s | 0.000901s | 0.000886s | byte equality observed |
| interop_test.test | 10 | 0.000432s | 0.000417s | 0.000868s | byte equality observed |
| inverse_m_test.test | 10 | 0.000964s | 0.000952s | 0.000925s | byte equality observed |
| inverse_q_test.test | 10 | 0.000909s | 0.000891s | 0.000893s | byte equality observed |
| mag_q_test.test | 10 | 0.000900s | 0.000893s | 0.000922s | byte equality observed |
| mag_sqr_q_test.test | 10 | 0.000895s | 0.000889s | 0.000894s | byte equality observed |
| mag_sqr_v_test.test | 10 | 0.000879s | 0.000871s | 0.000905s | byte equality observed |
| mag_v_test.test | 10 | 0.000913s | 0.000900s | 0.000895s | byte equality observed |
| mat_index_test.test | 10 | 0.000896s | 0.000912s | 0.000891s | byte equality observed |
| mat_traits_array_test.test | 10 | 0.000888s | 0.000920s | 0.000885s | byte equality observed |
| mat_traits_std_array_test.test | 10 | 0.000894s | 0.000915s | 0.000873s | byte equality observed |
| math_test.test | 10 | 0.001380s | 0.001314s | 0.001161s | byte equality observed |
| minus_eq_mm_test.test | 10 | 0.000887s | 0.000894s | 0.000900s | byte equality observed |
| minus_eq_qq_test.test | 10 | 0.000889s | 0.000876s | 0.000892s | byte equality observed |
| minus_eq_vv_test.test | 10 | 0.000904s | 0.000872s | 0.000895s | byte equality observed |
| minus_m_test.test | 10 | 0.000899s | 0.000875s | 0.000882s | byte equality observed |
| minus_mm_test.test | 10 | 0.000899s | 0.000874s | 0.000908s | byte equality observed |
| minus_q_test.test | 10 | 0.000898s | 0.000895s | 0.000898s | byte equality observed |
| minus_qq_test.test | 10 | 0.000898s | 0.000894s | 0.000889s | byte equality observed |
| minus_v_test.test | 10 | 0.000902s | 0.000855s | 0.000893s | byte equality observed |
| minus_vv_test.test | 10 | 0.000888s | 0.000913s | 0.000883s | byte equality observed |
| mul_eq_mm_test.test | 10 | 0.000901s | 0.000896s | 0.000911s | byte equality observed |
| mul_eq_ms_test.test | 10 | 0.000908s | 0.000885s | 0.000897s | byte equality observed |
| mul_eq_qq_test.test | 10 | 0.000919s | 0.000895s | 0.000899s | byte equality observed |
| mul_eq_qs_test.test | 10 | 0.000889s | 0.000882s | 0.000863s | byte equality observed |
| mul_eq_vs_test.test | 10 | 0.000900s | 0.000895s | 0.000915s | byte equality observed |
| mul_mm_test.test | 10 | 0.000905s | 0.000894s | 0.000928s | byte equality observed |
| mul_ms_test.test | 10 | 0.000894s | 0.000891s | 0.000919s | byte equality observed |
| mul_mv_test.test | 10 | 0.000901s | 0.000899s | 0.000889s | byte equality observed |
| mul_qq_test.test | 10 | 0.000908s | 0.000927s | 0.000891s | byte equality observed |
| mul_qs_test.test | 10 | 0.000884s | 0.000898s | 0.000902s | byte equality observed |
| mul_qv_test.test | 10 | 0.000922s | 0.000898s | 0.000903s | byte equality observed |
| mul_sm_test.test | 10 | 0.000898s | 0.000922s | 0.000894s | byte equality observed |
| mul_sv_test.test | 10 | 0.000893s | 0.000905s | 0.000903s | byte equality observed |
| mul_vm_test.test | 10 | 0.000891s | 0.000889s | 0.000898s | byte equality observed |
| mul_vs_test.test | 10 | 0.000890s | 0.000903s | 0.000890s | byte equality observed |
| neg_col_test.test | 10 | 0.000910s | 0.000890s | 0.000902s | byte equality observed |
| neg_row_test.test | 10 | 0.000889s | 0.000878s | 0.000880s | byte equality observed |
| normalize_q_test.test | 10 | 0.000895s | 0.000915s | 0.000896s | byte equality observed |
| normalize_v_test.test | 10 | 0.000901s | 0.000905s | 0.000923s | byte equality observed |
| plus_eq_mm_test.test | 10 | 0.000892s | 0.000914s | 0.000905s | byte equality observed |
| plus_eq_qq_test.test | 10 | 0.000883s | 0.000894s | 0.000897s | byte equality observed |
| plus_eq_vv_test.test | 10 | 0.000899s | 0.000921s | 0.000897s | byte equality observed |
| plus_mm_test.test | 10 | 0.000894s | 0.000917s | 0.000925s | byte equality observed |
| plus_qq_test.test | 10 | 0.000900s | 0.000891s | 0.000895s | byte equality observed |
| plus_vv_test.test | 10 | 0.000898s | 0.000903s | 0.000886s | byte equality observed |
| projection_test.test | 10 | 0.000905s | 0.000900s | 0.000909s | byte equality observed |
| quat_traits_array_test.test | 10 | 0.000892s | 0.000894s | 0.000898s | byte equality observed |
| quat_traits_std_array_test.test | 10 | 0.000876s | 0.000859s | 0.000875s | byte equality observed |
| rot_mat_test.test | 1 | 0.027009s | 0.021021s | 0.019876s | byte equality observed |
| rot_quat_test.test | 10 | 0.000862s | 0.000868s | 0.000864s | byte equality observed |
| rotx_mat_test.test | 10 | 0.000899s | 0.000909s | 0.000905s | byte equality observed |
| rotx_quat_test.test | 10 | 0.000910s | 0.000907s | 0.000920s | byte equality observed |
| roty_mat_test.test | 10 | 0.000913s | 0.000911s | 0.000912s | byte equality observed |
| roty_quat_test.test | 10 | 0.000916s | 0.000915s | 0.000911s | byte equality observed |
| rotz_mat_test.test | 10 | 0.000930s | 0.000912s | 0.000929s | byte equality observed |
| rotz_quat_test.test | 10 | 0.000908s | 0.000915s | 0.000903s | byte equality observed |
| row_mat_test.test | 10 | 0.000902s | 0.000900s | 0.000876s | byte equality observed |
| row_test.test | 10 | 0.000915s | 0.000904s | 0.000907s | byte equality observed |
| scalar_cast_m_test.test | 10 | 0.000902s | 0.000884s | 0.000912s | byte equality observed |
| scalar_cast_q_test.test | 10 | 0.000889s | 0.000908s | 0.000891s | byte equality observed |
| scalar_cast_v_test.test | 10 | 0.000879s | 0.000864s | 0.000877s | byte equality observed |
| slerp_test.test | 3 | 0.010158s | 0.008076s | 0.008948s | byte equality observed |
| swap_cols_test.test | 10 | 0.000893s | 0.000875s | 0.000861s | byte equality observed |
| swap_rows_test.test | 10 | 0.000914s | 0.000885s | 0.000882s | byte equality observed |
| swizzle2_test.test | 10 | 0.000909s | 0.000900s | 0.000894s | byte equality observed |
| swizzle2_test2.test | 10 | 0.000902s | 0.000918s | 0.000895s | byte equality observed |
| swizzle2_test3.test | 10 | 0.000895s | 0.000890s | 0.000890s | byte equality observed |
| swizzle2_test4.test | 10 | 0.000908s | 0.000933s | 0.000907s | byte equality observed |
| swizzle3_test.test | 10 | 0.000911s | 0.000877s | 0.000896s | byte equality observed |
| swizzle3_test2.test | 10 | 0.000895s | 0.000888s | 0.000888s | byte equality observed |
| swizzle3_test3.test | 10 | 0.000890s | 0.000895s | 0.000893s | byte equality observed |
| swizzle3_test4.test | 10 | 0.000882s | 0.000884s | 0.000878s | byte equality observed |
| swizzle4_test.test | 10 | 0.000883s | 0.000900s | 0.000906s | byte equality observed |
| swizzle4_test2.test | 10 | 0.000895s | 0.000904s | 0.000894s | byte equality observed |
| swizzle4_test3.test | 10 | 0.000907s | 0.000884s | 0.000893s | byte equality observed |
| swizzle4_test4.test | 10 | 0.000899s | 0.000896s | 0.000896s | byte equality observed |
| to_string_test.test | 10 | 0.000931s | 0.000931s | 0.000968s | byte equality observed |
| transform_test.test | 10 | 0.000904s | 0.000911s | 0.000914s | byte equality observed |
| translation_mat_test.test | 10 | 0.000896s | 0.000878s | 0.000886s | byte equality observed |
| translation_test.test | 10 | 0.000901s | 0.000893s | 0.000877s | byte equality observed |
| transpose_test.test | 10 | 0.000906s | 0.000927s | 0.000882s | byte equality observed |
| vec_index_test.test | 10 | 0.000886s | 0.000899s | 0.000889s | byte equality observed |
| vec_register_test.test | 10 | 0.000912s | 0.000920s | 0.000883s | byte equality observed |
| vec_traits_array_test.test | 10 | 0.000896s | 0.000904s | 0.000881s | byte equality observed |
| vec_traits_gnuc_test.test | 10 | 0.000926s | 0.000890s | 0.000883s | byte equality observed |
| vec_traits_std_array_test.test | 10 | 0.000916s | 0.000896s | 0.000890s | byte equality observed |
| zero_mat_test.test | 10 | 0.000886s | 0.000919s | 0.000892s | byte equality observed |
| zero_quat_test.test | 10 | 0.000908s | 0.000885s | 0.000883s | byte equality observed |
| zero_vec_test.test | 10 | 0.000910s | 0.000894s | 0.000896s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
