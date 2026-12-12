# libs/qvm/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| math_test.test | RUN | 0.194746 | 0.713622 | 0.705976 | 0.001672 | 0.002432 | 0.003026 |
| mat_traits_array_test.test | RUN | 0.150385 | 0.708618 | 0.522185 | 0.001419 | 0.002226 | 0.001661 |
| mat_traits_std_array_test.test | RUN | 0.149098 | 0.536998 | 0.518953 | 0.001356 | 0.002596 | 0.001261 |
| vec_traits_array_test.test | RUN | 0.130361 | 0.552376 | 0.447167 | 0.001272 | 0.002166 | 0.001842 |
| vec_traits_gnuc_test.test | RUN | 0.238624 | 0.732160 | 0.895134 | 0.001182 | 0.002921 | 0.001718 |
| vec_traits_std_array_test.test | RUN | 0.132182 | 0.461765 | 0.462468 | 0.001379 | 0.002962 | 0.002112 |
| quat_traits_array_test.test | RUN | 0.129076 | 0.619218 | 0.459082 | 0.001276 | 0.002314 | 0.001525 |
| quat_traits_std_array_test.test | RUN | 0.125954 | 0.457101 | 0.450348 | 0.001245 | 0.003424 | 0.002044 |
| access_m_test.test | RUN | 0.208971 | 1.068135 | 1.099581 | 0.001483 | 0.002668 | 0.001444 |
| access_m_fail1.test | COMPILE_FAIL | 0.019623 | 0.051601 | 0.078827 | — | — | — |
| access_m_fail2.test | COMPILE_FAIL | 0.018380 | 0.053444 | 0.080109 | — | — | — |
| access_q_test.test | RUN | 0.177781 | 0.566233 | 0.681966 | 0.001200 | 0.002644 | 0.003124 |
| access_q_fail.test | COMPILE_FAIL | 0.015416 | 0.041054 | 0.069622 | — | — | — |
| access_v_test.test | RUN | 0.177892 | 0.582448 | 0.677043 | 0.001170 | 0.002272 | 0.001380 |
| access_v_fail1.test | COMPILE_FAIL | 0.013978 | 0.033901 | 0.073818 | — | — | — |
| access_v_fail2.test | COMPILE_FAIL | 0.013669 | 0.036522 | 0.073229 | — | — | — |
| assign_test.test | RUN | 0.264048 | 0.957490 | 1.092355 | 0.001365 | 0.002836 | 0.002095 |
| to_string_test.test | RUN | 0.316014 | 1.522672 | 6.324336 | 0.001163 | 0.002040 | 0.002675 |
| cmp_vv_test.test | RUN | 0.215715 | 0.769844 | 0.741473 | 0.001260 | 0.002382 | 0.003135 |
| cross_test.test | RUN | 0.207429 | 0.715400 | 0.761383 | 0.001027 | 0.002371 | 0.001922 |
| div_eq_vs_test.test | RUN | 0.200389 | 0.658910 | 0.755452 | 0.001304 | 0.003342 | 0.002410 |
| div_vs_test.test | RUN | 0.209048 | 0.780312 | 0.768594 | 0.001308 | 0.002992 | 0.001502 |
| dot_vv_test.test | RUN | 0.201881 | 0.703594 | 0.708855 | 0.001239 | 0.002257 | 0.001564 |
| eq_vv_test.test | RUN | 0.224310 | 0.783232 | 0.771025 | 0.001074 | 0.002791 | 0.003516 |
| mag_v_test.test | RUN | 0.197652 | 0.654857 | 0.654354 | 0.001280 | 0.003102 | 0.001451 |
| mag_sqr_v_test.test | RUN | 0.195246 | 0.660155 | 0.658222 | 0.001340 | 0.002889 | 0.001492 |
| minus_v_test.test | RUN | 0.200770 | 0.746393 | 0.724861 | 0.001242 | 0.003315 | 0.002659 |
| minus_eq_vv_test.test | RUN | 0.206234 | 0.744715 | 0.676259 | 0.001143 | 0.003607 | 0.001989 |
| minus_vv_test.test | RUN | 0.208885 | 0.800622 | 0.741373 | 0.001288 | 0.002388 | 0.001424 |
| mul_eq_vs_test.test | RUN | 0.197543 | 0.680650 | 0.702002 | 0.001240 | 0.003318 | 0.002403 |
| mul_vs_test.test | RUN | 0.210337 | 0.836399 | 0.748380 | 0.001325 | 0.003336 | 0.003327 |
| mul_sv_test.test | RUN | 0.214307 | 0.783203 | 0.751990 | 0.001102 | 0.002785 | 0.002529 |
| mul_vm_test.test | RUN | 0.293288 | 1.562847 | 1.179199 | 0.001259 | 0.001911 | 0.002070 |
| normalize_v_test.test | RUN | 0.215965 | 0.908369 | 0.733565 | 0.001332 | 0.010068 | 0.001765 |
| plus_eq_vv_test.test | RUN | 0.200032 | 0.867844 | 0.685057 | 0.001205 | 0.002190 | 0.001812 |
| plus_vv_test.test | RUN | 0.213162 | 1.415221 | 0.808514 | 0.001035 | 0.001928 | 0.002648 |
| scalar_cast_v_test.test | RUN | 0.194091 | 0.667426 | 0.710246 | 0.001004 | 0.002301 | 0.002469 |
| vec_index_test.test | RUN | 0.170840 | 0.579952 | 0.663483 | 0.001158 | 0.002036 | 0.002143 |
| vec_register_test.test | RUN | 0.111164 | 0.500132 | 0.485270 | 0.001255 | 0.002629 | 0.002820 |
| cmp_mm_test.test | RUN | 0.362330 | 2.171119 | 1.624959 | 0.001425 | 0.001788 | 0.001361 |
| determinant_test.test | RUN | 0.240695 | 0.843670 | 0.862704 | 0.001244 | 0.014060 | 0.002154 |
| div_eq_ms_test.test | RUN | 0.239428 | 0.792705 | 0.948537 | 0.001327 | 0.014066 | 0.001809 |
| div_ms_test.test | RUN | 0.280700 | 1.699268 | 1.167021 | 0.001121 | 0.002678 | 0.002450 |
| eq_mm_test.test | RUN | 0.341333 | 1.825709 | 1.479006 | 0.001344 | 0.002053 | 0.001440 |
| minus_m_test.test | RUN | 0.273916 | 1.355696 | 1.103649 | 0.001193 | 0.001997 | 0.001500 |
| minus_eq_mm_test.test | RUN | 0.264264 | 1.109718 | 1.010120 | 0.001289 | 0.002069 | 0.001418 |
| minus_mm_test.test | RUN | 0.293516 | 1.434925 | 1.190028 | 0.001120 | 0.003909 | 0.002732 |
| mul_eq_mm_test.test | RUN | 0.243791 | 1.079479 | 0.881895 | 0.001235 | 0.001806 | 0.002220 |
| mul_eq_ms_test.test | RUN | 0.238099 | 0.824060 | 0.917677 | 0.001154 | 0.003313 | 0.001584 |
| mul_mm_test.test | RUN | 0.346266 | 2.299235 | 1.522754 | 0.001258 | 0.002136 | 0.002290 |
| mul_ms_test.test | RUN | 0.286953 | 1.292849 | 1.130838 | 0.001137 | 0.002676 | 0.003924 |
| mul_sm_test.test | RUN | 0.286444 | 1.233624 | 1.279384 | 0.001331 | 0.001718 | 0.001449 |
| mul_mv_test.test | RUN | 0.289434 | 1.361390 | 1.312838 | 0.001168 | 0.002596 | 0.002102 |
| inverse_m_test.test | RUN | 0.399684 | 2.468444 | 1.699470 | 0.001280 | 0.008971 | 0.001706 |
| plus_eq_mm_test.test | RUN | 0.268525 | 1.141187 | 1.049164 | 0.001115 | 0.002640 | 0.002622 |
| plus_mm_test.test | RUN | 0.296177 | 1.481441 | 1.287671 | 0.001167 | 0.002756 | 0.001860 |
| scalar_cast_m_test.test | RUN | 0.223574 | 0.678092 | 0.807404 | 0.001145 | 0.002935 | 0.002215 |
| mat_index_test.test | RUN | 0.182725 | 0.616868 | 0.697867 | 0.001053 | 0.011335 | 0.001721 |
| cmp_qq_test.test | RUN | 0.196647 | 0.835373 | 0.642866 | 0.001246 | 0.002896 | 0.001462 |
| conjugate_test.test | RUN | 0.193220 | 1.302041 | 0.642442 | 0.001356 | 0.003825 | 0.001889 |
| normalize_q_test.test | RUN | 0.203877 | 0.984881 | 0.700560 | 0.001230 | 0.001757 | 0.002008 |
| div_eq_qs_test.test | RUN | 0.192263 | 0.785131 | 0.667635 | 0.001111 | 0.002698 | 0.001720 |
| div_qs_test.test | RUN | 0.198566 | 0.681941 | 0.664947 | 0.001316 | 0.002797 | 0.001502 |
| dot_qq_test.test | RUN | 0.200478 | 0.643562 | 0.673116 | 0.001168 | 0.002834 | 0.001473 |
| eq_qq_test.test | RUN | 0.196776 | 0.687727 | 0.654523 | 0.001115 | 0.004010 | 0.002275 |
| inverse_q_test.test | RUN | 0.236834 | 0.894691 | 0.828385 | 0.001165 | 0.002152 | 0.001665 |
| mag_q_test.test | RUN | 0.202101 | 0.650224 | 0.636564 | 0.001199 | 0.003034 | 0.001908 |
| mag_sqr_q_test.test | RUN | 0.195192 | 0.650332 | 0.639869 | 0.001227 | 0.002816 | 0.002302 |
| minus_q_test.test | RUN | 0.194433 | 0.671375 | 0.704764 | 0.001014 | 0.002895 | 0.002162 |
| minus_eq_qq_test.test | RUN | 0.197975 | 0.670403 | 0.677100 | 0.001168 | 0.002709 | 0.001936 |
| minus_qq_test.test | RUN | 0.203543 | 0.685190 | 0.660132 | 0.001101 | 0.001836 | 0.002160 |
| mul_eq_qs_test.test | RUN | 0.190454 | 0.641272 | 0.640746 | 0.001179 | 0.002584 | 0.001536 |
| mul_qs_test.test | RUN | 0.188637 | 0.670181 | 0.673190 | 0.001154 | 0.003598 | 0.003058 |
| mul_qv_test.test | RUN | 0.240399 | 0.901581 | 0.940154 | 0.001174 | 0.003267 | 0.002758 |
| mul_qq_test.test | RUN | 0.232539 | 0.914353 | 0.915139 | 0.001287 | 0.003253 | 0.001955 |
| mul_eq_qq_test.test | RUN | 0.233660 | 0.896226 | 0.914246 | 0.001327 | 0.002656 | 0.001947 |
| plus_eq_qq_test.test | RUN | 0.202496 | 0.645092 | 0.755831 | 0.001195 | 0.002008 | 0.002306 |
| plus_qq_test.test | RUN | 0.202257 | 0.660775 | 0.721131 | 0.001219 | 0.002154 | 0.002220 |
| scalar_cast_q_test.test | RUN | 0.199705 | 0.615695 | 0.683892 | 0.001295 | 0.002628 | 0.011616 |
| slerp_test.test | RUN | 0.216655 | 1.183281 | 0.986760 | 0.015231 | 0.014138 | 0.015894 |
| convert_to_test.test | RUN | 0.299700 | 1.128749 | 1.999520 | 0.001207 | 0.002400 | 0.002240 |
| rot_mat_test.test | RUN | 0.496131 | 4.741904 | 4.581121 | 0.032341 | 0.033701 | 0.033842 |
| rot_quat_test.test | RUN | 0.244756 | 1.009683 | 1.061851 | 0.001361 | 0.003796 | 0.001943 |
| rotx_mat_test.test | RUN | 0.281146 | 1.320584 | 1.209852 | 0.001386 | 0.002847 | 0.002142 |
| rotx_quat_test.test | RUN | 0.241288 | 0.877303 | 0.896250 | 0.001103 | 0.002478 | 0.002406 |
| roty_mat_test.test | RUN | 0.290889 | 1.249927 | 1.153093 | 0.001399 | 0.003054 | 0.003076 |
| roty_quat_test.test | RUN | 0.235269 | 0.885437 | 0.787473 | 0.001333 | 0.002218 | 0.002084 |
| rotz_mat_test.test | RUN | 0.294126 | 1.476617 | 1.241931 | 0.001117 | 0.001722 | 0.002216 |
| rotz_quat_test.test | RUN | 0.232285 | 0.893204 | 0.863477 | 0.001314 | 0.002347 | 0.002066 |
| zero_vec_test.test | RUN | 0.204711 | 0.754772 | 0.739478 | 0.001169 | 0.001994 | 0.002949 |
| zero_mat_test.test | RUN | 0.244892 | 1.237611 | 1.073774 | 0.001312 | 0.004228 | 0.001576 |
| zero_quat_test.test | RUN | 0.192316 | 0.624157 | 0.683813 | 0.001033 | 0.002932 | 0.001819 |
| identity_mat_test.test | RUN | 0.231669 | 0.947387 | 0.866981 | 0.000928 | 0.003496 | 0.002382 |
| identity_quat_test.test | RUN | 0.198833 | 0.666499 | 0.697826 | 0.001293 | 0.002961 | 0.001724 |
| col_test.test | RUN | 0.379947 | 1.978684 | 1.927002 | 0.001179 | 0.002548 | 0.002142 |
| col_mat_test.test | RUN | 0.241801 | 0.903919 | 0.925264 | 0.001113 | 0.002754 | 0.002066 |
| neg_col_test.test | RUN | 0.277842 | 1.239996 | 1.120375 | 0.001151 | 0.002796 | 0.001996 |
| neg_row_test.test | RUN | 0.286476 | 1.263558 | 1.124124 | 0.001141 | 0.002748 | 0.002111 |
| del_col_test.test | RUN | 0.290715 | 1.392493 | 1.180437 | 0.001106 | 0.003838 | 0.001892 |
| del_row_test.test | RUN | 0.294833 | 1.347003 | 1.162795 | 0.001155 | 0.002646 | 0.002134 |
| del_row_col_test.test | RUN | 0.413755 | 2.539656 | 2.204663 | 0.001310 | 0.002588 | 0.002292 |
| swap_cols_test.test | RUN | 0.511389 | 3.360312 | 3.143656 | 0.001382 | 0.003270 | 0.002036 |
| swap_rows_test.test | RUN | 0.595271 | 3.449480 | 3.566555 | 0.001338 | 0.002598 | 0.002368 |
| diag_test.test | RUN | 0.261287 | 0.901895 | 0.956568 | 0.001224 | 0.002988 | 0.001810 |
| diag_mat_test.test | RUN | 0.261873 | 0.884702 | 1.542281 | 0.001260 | 0.002658 | 0.001888 |
| row_test.test | RUN | 0.374830 | 1.957995 | 2.592918 | 0.001550 | 0.002651 | 0.001744 |
| row_mat_test.test | RUN | 0.244418 | 0.885186 | 0.936923 | 0.001408 | 0.002758 | 0.001788 |
| transpose_test.test | RUN | 0.290383 | 1.315079 | 1.220168 | 0.001453 | 0.002874 | 0.002080 |
| translation_test.test | RUN | 0.236067 | 0.859375 | 0.852689 | 0.001294 | 0.002510 | 0.001990 |
| translation_mat_test.test | RUN | 0.252690 | 0.892557 | 0.960112 | 0.001232 | 0.002337 | 0.002342 |
| swizzle_const_fail.test | COMPILE_FAIL | 0.084868 | 0.251842 | 0.252299 | — | — | — |
| swizzle2_test2.test | RUN | 0.102864 | 0.364709 | 0.381386 | 0.001222 | 0.002680 | 0.003193 |
| swizzle2_test3.test | RUN | 0.102027 | 0.357315 | 0.367366 | 0.001194 | 0.002312 | 0.001403 |
| swizzle2_test4.test | RUN | 0.110031 | 0.452687 | 0.362411 | 0.001266 | 0.010156 | 0.001796 |
| swizzle2_test.test | RUN | 0.335954 | 1.826188 | 1.273131 | 0.001313 | 0.003252 | 0.002012 |
| swizzle3_test2.test | RUN | 0.117808 | 0.902863 | 0.404894 | 0.001163 | 0.003942 | 0.002347 |
| swizzle3_test3.test | RUN | 0.115469 | 0.914020 | 0.392225 | 0.001286 | 0.002773 | 0.002393 |
| swizzle3_test4.test | RUN | 0.117428 | 0.448578 | 0.389111 | 0.001212 | 0.004353 | 0.002355 |
| swizzle3_test.test | RUN | 0.330701 | 1.167517 | 1.217660 | 0.001096 | 0.002821 | 0.002515 |
| swizzle4_test2.test | RUN | 0.197980 | 0.643785 | 0.678715 | 0.001339 | 0.003928 | 0.001950 |
| swizzle4_test3.test | RUN | 0.193322 | 0.599279 | 0.674320 | 0.000921 | 0.002782 | 0.001964 |
| swizzle4_test4.test | RUN | 0.198327 | 0.581953 | 0.649619 | 0.001103 | 0.002656 | 0.003015 |
| swizzle4_test.test | RUN | 0.338976 | 1.199511 | 1.293804 | 0.001089 | 0.002718 | 0.001836 |
| deduce_scalar_test.test | COMPILE | 0.018171 | 0.059098 | 0.070387 | — | — | — |
| deduce_scalar_mq_test.test | RUN | 0.130559 | 0.446763 | 0.480457 | 0.001104 | 0.002094 | 0.002418 |
| deduce_scalar_mv_test.test | RUN | 0.149103 | 0.504859 | 0.528235 | 0.001173 | 0.002378 | 0.003012 |
| deduce_scalar_fail.test | COMPILE_FAIL | 0.013777 | 0.037150 | 0.056821 | — | — | — |
| deduce_mat_test.test | COMPILE | 0.015566 | 0.052921 | 0.071663 | — | — | — |
| deduce_quat_test.test | COMPILE | 0.018010 | 0.047552 | 0.066382 | — | — | — |
| deduce_vec_test.test | COMPILE | 0.016190 | 0.050997 | 0.066365 | — | — | — |
| interop_test.test | RUN | 0.141338 | 0.542599 | 0.781618 | 0.000436 | 0.001006 | 0.002080 |
| transform_test.test | RUN | 0.327433 | 0.983466 | 1.064007 | 0.000951 | 0.002701 | 0.001576 |
| projection_test.test | RUN | 0.224350 | 0.739677 | 0.694206 | 0.001042 | 0.001922 | 0.001090 |
| scalar_traits_test.test | COMPILE | 0.016075 | 0.055648 | 0.080766 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.992×† | 1.020×, 0.964× | 1.025× |
| clang | 1.024× | 1.024×, 1.023× | 1.030× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| access_m_test.test | 10 | 0.000847s | 0.000956s | 0.000830s | byte equality observed |
| access_q_test.test | 10 | 0.000853s | 0.000919s | 0.000831s | byte equality observed |
| access_v_test.test | 10 | 0.000867s | 0.000935s | 0.000834s | byte equality observed |
| assign_test.test | 10 | 0.000869s | 0.000906s | 0.000836s | byte equality observed |
| cmp_mm_test.test | 10 | 0.000878s | 0.000921s | 0.000873s | byte equality observed |
| cmp_qq_test.test | 10 | 0.000859s | 0.000881s | 0.000880s | byte equality observed |
| cmp_vv_test.test | 10 | 0.000864s | 0.000874s | 0.000838s | byte equality observed |
| col_mat_test.test | 10 | 0.000842s | 0.000905s | 0.000829s | byte equality observed |
| col_test.test | 10 | 0.000867s | 0.000923s | 0.000829s | byte equality observed |
| conjugate_test.test | 10 | 0.000869s | 0.000885s | 0.000842s | byte equality observed |
| convert_to_test.test | 10 | 0.000898s | 0.000862s | 0.000826s | byte equality observed |
| cross_test.test | 10 | 0.000859s | 0.000902s | 0.000800s | byte equality observed |
| deduce_scalar_mq_test.test | 10 | 0.000846s | 0.000911s | 0.000815s | byte equality observed |
| deduce_scalar_mv_test.test | 10 | 0.000834s | 0.000900s | 0.000850s | byte equality observed |
| del_col_test.test | 10 | 0.000850s | 0.000902s | 0.000854s | byte equality observed |
| del_row_col_test.test | 10 | 0.000878s | 0.000912s | 0.000844s | byte equality observed |
| del_row_test.test | 10 | 0.000850s | 0.000906s | 0.000812s | byte equality observed |
| determinant_test.test | 10 | 0.000876s | 0.000943s | 0.000828s | byte equality observed |
| diag_mat_test.test | 10 | 0.000866s | 0.000903s | 0.000826s | byte equality observed |
| diag_test.test | 10 | 0.000836s | 0.000918s | 0.000833s | byte equality observed |
| div_eq_ms_test.test | 10 | 0.000855s | 0.000915s | 0.000834s | byte equality observed |
| div_eq_qs_test.test | 10 | 0.000849s | 0.000904s | 0.000829s | byte equality observed |
| div_eq_vs_test.test | 10 | 0.000834s | 0.000912s | 0.000832s | byte equality observed |
| div_ms_test.test | 10 | 0.000854s | 0.000946s | 0.000826s | byte equality observed |
| div_qs_test.test | 10 | 0.000861s | 0.000918s | 0.000812s | byte equality observed |
| div_vs_test.test | 10 | 0.000857s | 0.000916s | 0.000820s | byte equality observed |
| dot_qq_test.test | 10 | 0.000862s | 0.000916s | 0.000828s | byte equality observed |
| dot_vv_test.test | 10 | 0.000850s | 0.000885s | 0.000850s | byte equality observed |
| eq_mm_test.test | 10 | 0.000853s | 0.000919s | 0.000815s | byte equality observed |
| eq_qq_test.test | 10 | 0.000845s | 0.000892s | 0.000802s | byte equality observed |
| eq_vv_test.test | 10 | 0.000858s | 0.000882s | 0.000822s | byte equality observed |
| identity_mat_test.test | 10 | 0.000854s | 0.000904s | 0.000818s | byte equality observed |
| identity_quat_test.test | 10 | 0.000847s | 0.000904s | 0.000832s | byte equality observed |
| interop_test.test | 10 | 0.000384s | 0.000418s | 0.000802s | byte equality observed |
| inverse_m_test.test | 10 | 0.000869s | 0.000985s | 0.000841s | byte equality observed |
| inverse_q_test.test | 10 | 0.000842s | 0.000881s | 0.000806s | byte equality observed |
| mag_q_test.test | 10 | 0.000852s | 0.000861s | 0.000800s | byte equality observed |
| mag_sqr_q_test.test | 10 | 0.000827s | 0.000886s | 0.000805s | byte equality observed |
| mag_sqr_v_test.test | 10 | 0.000824s | 0.000886s | 0.000837s | byte equality observed |
| mag_v_test.test | 10 | 0.000821s | 0.000926s | 0.000822s | byte equality observed |
| mat_index_test.test | 10 | 0.000859s | 0.000922s | 0.000854s | byte equality observed |
| mat_traits_array_test.test | 10 | 0.000837s | 0.000921s | 0.000837s | byte equality observed |
| mat_traits_std_array_test.test | 10 | 0.000827s | 0.000919s | 0.000806s | byte equality observed |
| math_test.test | 10 | 0.001256s | 0.001350s | 0.001076s | byte equality observed |
| minus_eq_mm_test.test | 10 | 0.000842s | 0.000910s | 0.000808s | byte equality observed |
| minus_eq_qq_test.test | 10 | 0.000846s | 0.000911s | 0.000832s | byte equality observed |
| minus_eq_vv_test.test | 10 | 0.000834s | 0.000900s | 0.000815s | byte equality observed |
| minus_m_test.test | 10 | 0.000838s | 0.000913s | 0.000835s | byte equality observed |
| minus_mm_test.test | 10 | 0.000861s | 0.000863s | 0.000836s | byte equality observed |
| minus_q_test.test | 10 | 0.000866s | 0.000885s | 0.000796s | byte equality observed |
| minus_qq_test.test | 10 | 0.000840s | 0.000891s | 0.000830s | byte equality observed |
| minus_v_test.test | 10 | 0.000831s | 0.000903s | 0.000817s | byte equality observed |
| minus_vv_test.test | 10 | 0.000870s | 0.000909s | 0.000813s | byte equality observed |
| mul_eq_mm_test.test | 10 | 0.000859s | 0.000925s | 0.000842s | byte equality observed |
| mul_eq_ms_test.test | 10 | 0.000856s | 0.000913s | 0.000859s | byte equality observed |
| mul_eq_qq_test.test | 10 | 0.000850s | 0.000916s | 0.000848s | byte equality observed |
| mul_eq_qs_test.test | 10 | 0.000841s | 0.000916s | 0.000828s | byte equality observed |
| mul_eq_vs_test.test | 10 | 0.000825s | 0.000889s | 0.000857s | byte equality observed |
| mul_mm_test.test | 10 | 0.000846s | 0.000904s | 0.000871s | byte equality observed |
| mul_ms_test.test | 10 | 0.000835s | 0.000920s | 0.000853s | byte equality observed |
| mul_mv_test.test | 10 | 0.000824s | 0.000927s | 0.000801s | byte equality observed |
| mul_qq_test.test | 10 | 0.000839s | 0.000946s | 0.000868s | byte equality observed |
| mul_qs_test.test | 10 | 0.000856s | 0.000935s | 0.000842s | byte equality observed |
| mul_qv_test.test | 10 | 0.000853s | 0.000952s | 0.000843s | byte equality observed |
| mul_sm_test.test | 10 | 0.000853s | 0.000943s | 0.000851s | byte equality observed |
| mul_sv_test.test | 10 | 0.000846s | 0.000908s | 0.000826s | byte equality observed |
| mul_vm_test.test | 10 | 0.000838s | 0.000930s | 0.000815s | byte equality observed |
| mul_vs_test.test | 10 | 0.000872s | 0.000900s | 0.000835s | byte equality observed |
| neg_col_test.test | 10 | 0.000864s | 0.000928s | 0.000849s | byte equality observed |
| neg_row_test.test | 10 | 0.000838s | 0.000904s | 0.000864s | byte equality observed |
| normalize_q_test.test | 10 | 0.000852s | 0.000902s | 0.000849s | byte equality observed |
| normalize_v_test.test | 10 | 0.000828s | 0.000891s | 0.000862s | byte equality observed |
| plus_eq_mm_test.test | 10 | 0.000837s | 0.000889s | 0.000867s | byte equality observed |
| plus_eq_qq_test.test | 10 | 0.000817s | 0.000914s | 0.000842s | byte equality observed |
| plus_eq_vv_test.test | 10 | 0.000835s | 0.000903s | 0.000835s | byte equality observed |
| plus_mm_test.test | 10 | 0.000855s | 0.000876s | 0.000890s | byte equality observed |
| plus_qq_test.test | 10 | 0.000857s | 0.000899s | 0.000844s | byte equality observed |
| plus_vv_test.test | 10 | 0.000853s | 0.000937s | 0.000831s | byte equality observed |
| projection_test.test | 10 | 0.000877s | 0.000917s | 0.000842s | byte equality observed |
| quat_traits_array_test.test | 10 | 0.000854s | 0.000912s | 0.000814s | byte equality observed |
| quat_traits_std_array_test.test | 10 | 0.000837s | 0.000891s | 0.000823s | byte equality observed |
| rot_mat_test.test | 1 | 0.023231s | 0.022375s | 0.027158s | byte equality observed |
| rot_quat_test.test | 9 | 0.000790s | 0.000887s | 0.000777s | byte equality observed |
| rotx_mat_test.test | 10 | 0.000806s | 0.000871s | 0.000780s | byte equality observed |
| rotx_quat_test.test | 10 | 0.000884s | 0.000931s | 0.000815s | byte equality observed |
| roty_mat_test.test | 10 | 0.000880s | 0.000932s | 0.000874s | byte equality observed |
| roty_quat_test.test | 10 | 0.000870s | 0.000911s | 0.000877s | byte equality observed |
| rotz_mat_test.test | 10 | 0.000874s | 0.000956s | 0.000842s | byte equality observed |
| rotz_quat_test.test | 10 | 0.000855s | 0.000922s | 0.000856s | byte equality observed |
| row_mat_test.test | 10 | 0.000858s | 0.000921s | 0.000848s | byte equality observed |
| row_test.test | 10 | 0.000859s | 0.000922s | 0.000866s | byte equality observed |
| scalar_cast_m_test.test | 10 | 0.000858s | 0.000910s | 0.000840s | byte equality observed |
| scalar_cast_q_test.test | 10 | 0.000861s | 0.000922s | 0.000844s | byte equality observed |
| scalar_cast_v_test.test | 10 | 0.000863s | 0.000906s | 0.000824s | byte equality observed |
| slerp_test.test | 2 | 0.011147s | 0.009755s | 0.009807s | byte equality observed |
| swap_cols_test.test | 10 | 0.000805s | 0.000864s | 0.000770s | byte equality observed |
| swap_rows_test.test | 10 | 0.000829s | 0.000876s | 0.000790s | byte equality observed |
| swizzle2_test.test | 10 | 0.000873s | 0.000918s | 0.000844s | byte equality observed |
| swizzle2_test2.test | 10 | 0.000854s | 0.000901s | 0.000807s | byte equality observed |
| swizzle2_test3.test | 10 | 0.000865s | 0.000941s | 0.000811s | byte equality observed |
| swizzle2_test4.test | 10 | 0.000883s | 0.000932s | 0.000824s | byte equality observed |
| swizzle3_test.test | 10 | 0.000852s | 0.000936s | 0.000836s | byte equality observed |
| swizzle3_test2.test | 10 | 0.000875s | 0.000901s | 0.000816s | byte equality observed |
| swizzle3_test3.test | 10 | 0.000859s | 0.000896s | 0.000819s | byte equality observed |
| swizzle3_test4.test | 10 | 0.000867s | 0.000898s | 0.000818s | byte equality observed |
| swizzle4_test.test | 10 | 0.000853s | 0.000893s | 0.000847s | byte equality observed |
| swizzle4_test2.test | 10 | 0.000863s | 0.000930s | 0.000840s | byte equality observed |
| swizzle4_test3.test | 10 | 0.000840s | 0.000910s | 0.000860s | byte equality observed |
| swizzle4_test4.test | 10 | 0.000837s | 0.000941s | 0.000864s | byte equality observed |
| to_string_test.test | 10 | 0.000883s | 0.000960s | 0.000881s | byte equality observed |
| transform_test.test | 10 | 0.000868s | 0.000907s | 0.000828s | byte equality observed |
| translation_mat_test.test | 10 | 0.000843s | 0.000920s | 0.000803s | byte equality observed |
| translation_test.test | 10 | 0.000828s | 0.000915s | 0.000826s | byte equality observed |
| transpose_test.test | 10 | 0.000847s | 0.000921s | 0.000859s | byte equality observed |
| vec_index_test.test | 10 | 0.000854s | 0.000929s | 0.000863s | byte equality observed |
| vec_register_test.test | 10 | 0.000867s | 0.000923s | 0.000830s | byte equality observed |
| vec_traits_array_test.test | 10 | 0.000841s | 0.000939s | 0.000814s | byte equality observed |
| vec_traits_gnuc_test.test | 10 | 0.000847s | 0.000930s | 0.000819s | byte equality observed |
| vec_traits_std_array_test.test | 10 | 0.000847s | 0.000919s | 0.000837s | byte equality observed |
| zero_mat_test.test | 10 | 0.000843s | 0.000951s | 0.000851s | byte equality observed |
| zero_quat_test.test | 10 | 0.000842s | 0.000911s | 0.000817s | byte equality observed |
| zero_vec_test.test | 10 | 0.000838s | 0.000908s | 0.000817s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
