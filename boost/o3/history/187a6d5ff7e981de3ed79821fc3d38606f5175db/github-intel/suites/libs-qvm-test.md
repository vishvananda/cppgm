# libs/qvm/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| math_test.test | RUN | 0.184030 | 0.543855 | 0.580638 | 0.001580 | 0.001632 | 0.001398 |
| mat_traits_array_test.test | RUN | 0.149176 | 0.546340 | 0.439485 | 0.001136 | 0.001127 | 0.001074 |
| mat_traits_std_array_test.test | RUN | 0.147850 | 0.406911 | 0.461236 | 0.001190 | 0.001473 | 0.000921 |
| vec_traits_array_test.test | RUN | 0.126674 | 0.419940 | 0.380230 | 0.001144 | 0.001158 | 0.001000 |
| vec_traits_gnuc_test.test | RUN | 0.239859 | 0.501706 | 0.708859 | 0.001142 | 0.001153 | 0.001048 |
| vec_traits_std_array_test.test | RUN | 0.121490 | 0.318963 | 0.377451 | 0.001201 | 0.001198 | 0.001148 |
| quat_traits_array_test.test | RUN | 0.122227 | 0.440569 | 0.375069 | 0.001276 | 0.001127 | 0.001147 |
| quat_traits_std_array_test.test | RUN | 0.121288 | 0.331118 | 0.373667 | 0.001257 | 0.001136 | 0.001003 |
| access_m_test.test | RUN | 0.198373 | 0.772711 | 0.847317 | 0.001110 | 0.001135 | 0.001098 |
| access_m_fail1.test | COMPILE_FAIL | 0.019223 | 0.030566 | 0.053609 | — | — | — |
| access_m_fail2.test | COMPILE_FAIL | 0.019368 | 0.031058 | 0.052844 | — | — | — |
| access_q_test.test | RUN | 0.168612 | 0.393516 | 0.497065 | 0.001033 | 0.001362 | 0.001053 |
| access_q_fail.test | COMPILE_FAIL | 0.014657 | 0.026171 | 0.043678 | — | — | — |
| access_v_test.test | RUN | 0.166361 | 0.412685 | 0.496722 | 0.001110 | 0.001118 | 0.001069 |
| access_v_fail1.test | COMPILE_FAIL | 0.012978 | 0.023671 | 0.038196 | — | — | — |
| access_v_fail2.test | COMPILE_FAIL | 0.013566 | 0.023642 | 0.038982 | — | — | — |
| assign_test.test | RUN | 0.260181 | 0.648706 | 0.912382 | 0.001498 | 0.001244 | 0.001143 |
| to_string_test.test | RUN | 0.306238 | 1.137843 | 5.404890 | 0.001082 | 0.001221 | 0.001063 |
| cmp_vv_test.test | RUN | 0.206791 | 0.543389 | 0.610623 | 0.000922 | 0.001292 | 0.001107 |
| cross_test.test | RUN | 0.198938 | 0.479845 | 0.594750 | 0.001069 | 0.001091 | 0.001024 |
| div_eq_vs_test.test | RUN | 0.189551 | 0.456039 | 0.601932 | 0.000887 | 0.001027 | 0.001119 |
| div_vs_test.test | RUN | 0.198946 | 0.556717 | 0.637596 | 0.001151 | 0.001184 | 0.000993 |
| dot_vv_test.test | RUN | 0.194083 | 0.499426 | 0.564616 | 0.001147 | 0.001128 | 0.001030 |
| eq_vv_test.test | RUN | 0.214687 | 0.571459 | 0.631292 | 0.001117 | 0.001209 | 0.001113 |
| mag_v_test.test | RUN | 0.188320 | 0.467751 | 0.571407 | 0.001343 | 0.001138 | 0.001031 |
| mag_sqr_v_test.test | RUN | 0.188342 | 0.452625 | 0.568289 | 0.001107 | 0.001193 | 0.001077 |
| minus_v_test.test | RUN | 0.193960 | 0.533441 | 0.624100 | 0.001030 | 0.001072 | 0.001130 |
| minus_eq_vv_test.test | RUN | 0.204038 | 0.521999 | 0.615094 | 0.001045 | 0.001176 | 0.001087 |
| minus_vv_test.test | RUN | 0.199863 | 0.571283 | 0.604376 | 0.001314 | 0.001277 | 0.001027 |
| mul_eq_vs_test.test | RUN | 0.193648 | 0.444695 | 0.572130 | 0.001105 | 0.001094 | 0.001077 |
| mul_vs_test.test | RUN | 0.197443 | 0.566961 | 0.654386 | 0.001012 | 0.001283 | 0.001121 |
| mul_sv_test.test | RUN | 0.208029 | 0.572378 | 0.660458 | 0.001047 | 0.001149 | 0.000967 |
| mul_vm_test.test | RUN | 0.286458 | 1.018543 | 0.933800 | 0.001127 | 0.001144 | 0.001052 |
| normalize_v_test.test | RUN | 0.207256 | 0.689296 | 0.669987 | 0.001387 | 0.001386 | 0.001088 |
| plus_eq_vv_test.test | RUN | 0.192448 | 0.519330 | 0.620832 | 0.001360 | 0.001019 | 0.001005 |
| plus_vv_test.test | RUN | 0.205781 | 0.563408 | 0.642025 | 0.001051 | 0.001141 | 0.001060 |
| scalar_cast_v_test.test | RUN | 0.184410 | 0.410154 | 0.530225 | 0.001011 | 0.001204 | 0.001050 |
| vec_index_test.test | RUN | 0.159668 | 0.423071 | 0.502563 | 0.001229 | 0.001088 | 0.000960 |
| vec_register_test.test | RUN | 0.108192 | 0.383957 | 0.356119 | 0.001332 | 0.001272 | 0.001070 |
| cmp_mm_test.test | RUN | 0.346030 | 1.245112 | 1.314533 | 0.001229 | 0.001213 | 0.001140 |
| determinant_test.test | RUN | 0.221875 | 0.631567 | 0.686160 | 0.001133 | 0.001284 | 0.001178 |
| div_eq_ms_test.test | RUN | 0.231123 | 0.582673 | 0.794377 | 0.001108 | 0.001119 | 0.001037 |
| div_ms_test.test | RUN | 0.272964 | 0.930154 | 0.977742 | 0.001105 | 0.001139 | 0.001118 |
| eq_mm_test.test | RUN | 0.323691 | 1.152790 | 1.272187 | 0.001177 | 0.001315 | 0.001077 |
| minus_m_test.test | RUN | 0.270177 | 0.909530 | 0.925597 | 0.001110 | 0.001338 | 0.001075 |
| minus_eq_mm_test.test | RUN | 0.255104 | 0.855197 | 0.877125 | 0.001112 | 0.001226 | 0.001089 |
| minus_mm_test.test | RUN | 0.282277 | 1.067147 | 1.027048 | 0.001048 | 0.001224 | 0.001029 |
| mul_eq_mm_test.test | RUN | 0.232391 | 0.795486 | 0.754359 | 0.001319 | 0.001250 | 0.001046 |
| mul_eq_ms_test.test | RUN | 0.230167 | 0.576867 | 0.805670 | 0.001059 | 0.001297 | 0.001032 |
| mul_mm_test.test | RUN | 0.340980 | 1.783710 | 1.301412 | 0.001162 | 0.001220 | 0.001095 |
| mul_ms_test.test | RUN | 0.272884 | 0.944278 | 0.979738 | 0.001079 | 0.001241 | 0.001052 |
| mul_sm_test.test | RUN | 0.276994 | 0.930412 | 0.986945 | 0.001257 | 0.001185 | 0.000996 |
| mul_mv_test.test | RUN | 0.282238 | 1.010166 | 0.999872 | 0.001085 | 0.001248 | 0.001023 |
| inverse_m_test.test | RUN | 0.385306 | 1.843393 | 1.434683 | 0.001155 | 0.001276 | 0.001077 |
| plus_eq_mm_test.test | RUN | 0.260988 | 0.857811 | 0.897200 | 0.001137 | 0.001178 | 0.001039 |
| plus_mm_test.test | RUN | 0.289114 | 1.076137 | 1.012073 | 0.001191 | 0.001220 | 0.001083 |
| scalar_cast_m_test.test | RUN | 0.213863 | 0.480573 | 0.636407 | 0.001101 | 0.001434 | 0.001029 |
| mat_index_test.test | RUN | 0.175792 | 0.463866 | 0.548901 | 0.001040 | 0.001242 | 0.001070 |
| cmp_qq_test.test | RUN | 0.187182 | 0.430913 | 0.530165 | 0.001155 | 0.001122 | 0.000963 |
| conjugate_test.test | RUN | 0.189172 | 0.434205 | 0.543500 | 0.001363 | 0.001223 | 0.001064 |
| normalize_q_test.test | RUN | 0.188998 | 0.494540 | 0.564538 | 0.001081 | 0.001332 | 0.001002 |
| div_eq_qs_test.test | RUN | 0.176693 | 0.416133 | 0.552586 | 0.001098 | 0.001275 | 0.001039 |
| div_qs_test.test | RUN | 0.192179 | 0.431205 | 0.552276 | 0.001154 | 0.001116 | 0.000994 |
| dot_qq_test.test | RUN | 0.188536 | 0.423404 | 0.553594 | 0.001202 | 0.001226 | 0.001045 |
| eq_qq_test.test | RUN | 0.194314 | 0.456756 | 0.557594 | 0.001053 | 0.001198 | 0.001038 |
| inverse_q_test.test | RUN | 0.231852 | 0.602782 | 0.698823 | 0.001091 | 0.001264 | 0.001111 |
| mag_q_test.test | RUN | 0.186205 | 0.428188 | 0.542134 | 0.001094 | 0.001130 | 0.001003 |
| mag_sqr_q_test.test | RUN | 0.184499 | 0.440711 | 0.537175 | 0.001260 | 0.001143 | 0.001091 |
| minus_q_test.test | RUN | 0.187679 | 0.439831 | 0.544657 | 0.001173 | 0.001078 | 0.001005 |
| minus_eq_qq_test.test | RUN | 0.190067 | 0.448182 | 0.552667 | 0.001059 | 0.001096 | 0.001130 |
| minus_qq_test.test | RUN | 0.192619 | 0.442103 | 0.557228 | 0.001056 | 0.001112 | 0.001075 |
| mul_eq_qs_test.test | RUN | 0.181708 | 0.423425 | 0.538067 | 0.001153 | 0.001083 | 0.001100 |
| mul_qs_test.test | RUN | 0.182228 | 0.444309 | 0.549116 | 0.001062 | 0.001195 | 0.001060 |
| mul_qv_test.test | RUN | 0.237530 | 0.610667 | 0.720201 | 0.001093 | 0.001353 | 0.001142 |
| mul_qq_test.test | RUN | 0.226356 | 0.614633 | 0.695295 | 0.001134 | 0.001290 | 0.000851 |
| mul_eq_qq_test.test | RUN | 0.215210 | 0.604653 | 0.679596 | 0.001146 | 0.001158 | 0.001054 |
| plus_eq_qq_test.test | RUN | 0.192794 | 0.434795 | 0.537925 | 0.001029 | 0.001278 | 0.001027 |
| plus_qq_test.test | RUN | 0.185294 | 0.448806 | 0.545521 | 0.001164 | 0.001202 | 0.001055 |
| scalar_cast_q_test.test | RUN | 0.185424 | 0.418421 | 0.552616 | 0.001131 | 0.001079 | 0.001065 |
| slerp_test.test | RUN | 0.207519 | 0.883166 | 0.665586 | 0.015038 | 0.012218 | 0.013198 |
| convert_to_test.test | RUN | 0.273127 | 0.792606 | 1.030920 | 0.001129 | 0.001165 | 0.001031 |
| rot_mat_test.test | RUN | 0.474841 | 3.654410 | 3.226567 | 0.032132 | 0.033067 | 0.035727 |
| rot_quat_test.test | RUN | 0.233548 | 0.727965 | 0.719514 | 0.001154 | 0.001284 | 0.001107 |
| rotx_mat_test.test | RUN | 0.267191 | 0.944239 | 0.957788 | 0.001148 | 0.001157 | 0.000971 |
| rotx_quat_test.test | RUN | 0.225516 | 0.609835 | 0.661592 | 0.001158 | 0.001267 | 0.001015 |
| roty_mat_test.test | RUN | 0.268921 | 0.973424 | 0.945700 | 0.001297 | 0.001147 | 0.001196 |
| roty_quat_test.test | RUN | 0.230408 | 0.612066 | 0.678356 | 0.001137 | 0.001135 | 0.001102 |
| rotz_mat_test.test | RUN | 0.278965 | 1.053802 | 0.932141 | 0.001102 | 0.001194 | 0.000976 |
| rotz_quat_test.test | RUN | 0.225720 | 0.617002 | 0.685354 | 0.001214 | 0.001386 | 0.001174 |
| zero_vec_test.test | RUN | 0.195780 | 0.532318 | 0.592211 | 0.001084 | 0.001048 | 0.001006 |
| zero_mat_test.test | RUN | 0.239542 | 0.861762 | 0.788839 | 0.001112 | 0.001224 | 0.001044 |
| zero_quat_test.test | RUN | 0.180577 | 0.437497 | 0.545781 | 0.001206 | 0.001239 | 0.001006 |
| identity_mat_test.test | RUN | 0.219531 | 0.645735 | 0.713257 | 0.001208 | 0.001172 | 0.001039 |
| identity_quat_test.test | RUN | 0.186125 | 0.422060 | 0.531271 | 0.001096 | 0.001272 | 0.001077 |
| col_test.test | RUN | 0.363738 | 1.348026 | 1.557517 | 0.001131 | 0.001205 | 0.001089 |
| col_mat_test.test | RUN | 0.228888 | 0.602463 | 0.728180 | 0.001178 | 0.001297 | 0.001362 |
| neg_col_test.test | RUN | 0.266270 | 0.852334 | 0.954256 | 0.001100 | 0.001270 | 0.001056 |
| neg_row_test.test | RUN | 0.273345 | 0.869656 | 0.934531 | 0.001102 | 0.001273 | 0.001081 |
| del_col_test.test | RUN | 0.283379 | 0.959427 | 0.974617 | 0.001254 | 0.001338 | 0.001031 |
| del_row_test.test | RUN | 0.279624 | 0.933919 | 0.974808 | 0.001176 | 0.001178 | 0.001079 |
| del_row_col_test.test | RUN | 0.394503 | 1.769323 | 1.795334 | 0.001203 | 0.001268 | 0.001139 |
| swap_cols_test.test | RUN | 0.493315 | 2.361183 | 2.231910 | 0.001235 | 0.001203 | 0.001094 |
| swap_rows_test.test | RUN | 0.567097 | 2.496136 | 2.185296 | 0.001202 | 0.001302 | 0.001058 |
| diag_test.test | RUN | 0.246951 | 0.629246 | 0.841828 | 0.001097 | 0.001227 | 0.001096 |
| diag_mat_test.test | RUN | 0.241691 | 0.615069 | 0.728293 | 0.001094 | 0.001334 | 0.000986 |
| row_test.test | RUN | 0.360395 | 1.343624 | 1.570033 | 0.001113 | 0.001234 | 0.001075 |
| row_mat_test.test | RUN | 0.233405 | 0.596614 | 0.738426 | 0.001163 | 0.001270 | 0.001090 |
| transpose_test.test | RUN | 0.280880 | 0.925260 | 0.984087 | 0.001227 | 0.001109 | 0.001071 |
| translation_test.test | RUN | 0.224149 | 0.570254 | 0.736668 | 0.001279 | 0.001161 | 0.001037 |
| translation_mat_test.test | RUN | 0.242129 | 0.578974 | 0.791803 | 0.001188 | 0.001259 | 0.001006 |
| swizzle_const_fail.test | COMPILE_FAIL | 0.078830 | 0.170569 | 0.220251 | — | — | — |
| swizzle2_test2.test | RUN | 0.098576 | 0.253735 | 0.291545 | 0.001250 | 0.001117 | 0.001090 |
| swizzle2_test3.test | RUN | 0.101826 | 0.248028 | 0.290716 | 0.001164 | 0.001192 | 0.000976 |
| swizzle2_test4.test | RUN | 0.095449 | 0.240757 | 0.295408 | 0.001002 | 0.001155 | 0.001067 |
| swizzle2_test.test | RUN | 0.331257 | 0.683060 | 0.931023 | 0.001158 | 0.001060 | 0.001009 |
| swizzle3_test2.test | RUN | 0.109782 | 0.269877 | 0.326896 | 0.001263 | 0.001244 | 0.001065 |
| swizzle3_test3.test | RUN | 0.108694 | 0.265205 | 0.325820 | 0.001211 | 0.001132 | 0.001072 |
| swizzle3_test4.test | RUN | 0.110836 | 0.271856 | 0.328589 | 0.001158 | 0.001032 | 0.001020 |
| swizzle3_test.test | RUN | 0.313001 | 0.701970 | 0.940348 | 0.001110 | 0.001201 | 0.001059 |
| swizzle4_test2.test | RUN | 0.184402 | 0.382510 | 0.532766 | 0.001250 | 0.001168 | 0.001026 |
| swizzle4_test3.test | RUN | 0.187989 | 0.378943 | 0.515111 | 0.001105 | 0.001053 | 0.001067 |
| swizzle4_test4.test | RUN | 0.186871 | 0.385620 | 0.507767 | 0.001105 | 0.001228 | 0.001004 |
| swizzle4_test.test | RUN | 0.328445 | 0.760894 | 0.975627 | 0.001093 | 0.001196 | 0.001074 |
| deduce_scalar_test.test | COMPILE | 0.016247 | 0.037334 | 0.048168 | — | — | — |
| deduce_scalar_mq_test.test | RUN | 0.117932 | 0.294095 | 0.345856 | 0.001201 | 0.001109 | 0.001026 |
| deduce_scalar_mv_test.test | RUN | 0.143107 | 0.324589 | 0.432827 | 0.001095 | 0.001115 | 0.001033 |
| deduce_scalar_fail.test | COMPILE_FAIL | 0.013092 | 0.022976 | 0.036491 | — | — | — |
| deduce_mat_test.test | COMPILE | 0.013340 | 0.032093 | 0.041177 | — | — | — |
| deduce_quat_test.test | COMPILE | 0.014235 | 0.030335 | 0.039684 | — | — | — |
| deduce_vec_test.test | COMPILE | 0.013147 | 0.029063 | 0.040444 | — | — | — |
| interop_test.test | RUN | 0.151790 | 0.422106 | 0.595703 | 0.000384 | 0.000530 | 0.001058 |
| transform_test.test | RUN | 0.295612 | 0.599317 | 0.792010 | 0.000895 | 0.000889 | 0.000795 |
| projection_test.test | RUN | 0.200564 | 0.414666 | 0.554346 | 0.000919 | 0.000875 | 0.000759 |
| scalar_traits_test.test | COMPILE | 0.014953 | 0.033360 | 0.044726 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.976× | 0.978×, 0.973× | 1.004× |
| clang | 1.018× | 1.018×, 1.018× | 0.994× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1363 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| access_m_test.test | 10 | 0.000817s | 0.000789s | 0.000822s | byte equality observed |
| access_q_test.test | 10 | 0.000812s | 0.000827s | 0.000813s | byte equality observed |
| access_v_test.test | 10 | 0.000838s | 0.000803s | 0.000835s | byte equality observed |
| assign_test.test | 10 | 0.000829s | 0.000844s | 0.000820s | byte equality observed |
| cmp_mm_test.test | 10 | 0.000837s | 0.000874s | 0.000804s | byte equality observed |
| cmp_qq_test.test | 10 | 0.000835s | 0.000868s | 0.000837s | byte equality observed |
| cmp_vv_test.test | 10 | 0.000821s | 0.000834s | 0.000837s | byte equality observed |
| col_mat_test.test | 10 | 0.000817s | 0.000838s | 0.000830s | byte equality observed |
| col_test.test | 10 | 0.000837s | 0.000849s | 0.000853s | byte equality observed |
| conjugate_test.test | 10 | 0.000815s | 0.000817s | 0.000807s | byte equality observed |
| convert_to_test.test | 10 | 0.000816s | 0.000795s | 0.000820s | byte equality observed |
| cross_test.test | 10 | 0.000815s | 0.000798s | 0.000816s | byte equality observed |
| deduce_scalar_mq_test.test | 10 | 0.000836s | 0.000809s | 0.000823s | byte equality observed |
| deduce_scalar_mv_test.test | 10 | 0.000838s | 0.000838s | 0.000815s | byte equality observed |
| del_col_test.test | 10 | 0.000844s | 0.000836s | 0.000794s | byte equality observed |
| del_row_col_test.test | 10 | 0.000835s | 0.000843s | 0.000824s | byte equality observed |
| del_row_test.test | 10 | 0.000824s | 0.000842s | 0.000794s | byte equality observed |
| determinant_test.test | 10 | 0.000848s | 0.000810s | 0.000812s | byte equality observed |
| diag_mat_test.test | 10 | 0.000809s | 0.000799s | 0.000812s | byte equality observed |
| diag_test.test | 10 | 0.000815s | 0.000810s | 0.000827s | byte equality observed |
| div_eq_ms_test.test | 10 | 0.000825s | 0.000798s | 0.000849s | byte equality observed |
| div_eq_qs_test.test | 10 | 0.000835s | 0.000809s | 0.000823s | byte equality observed |
| div_eq_vs_test.test | 10 | 0.000817s | 0.000807s | 0.000825s | byte equality observed |
| div_ms_test.test | 10 | 0.000832s | 0.000803s | 0.000827s | byte equality observed |
| div_qs_test.test | 10 | 0.000823s | 0.000811s | 0.000814s | byte equality observed |
| div_vs_test.test | 10 | 0.000812s | 0.000829s | 0.000824s | byte equality observed |
| dot_qq_test.test | 10 | 0.000810s | 0.000793s | 0.000813s | byte equality observed |
| dot_vv_test.test | 10 | 0.000835s | 0.000797s | 0.000834s | byte equality observed |
| eq_mm_test.test | 10 | 0.000840s | 0.000827s | 0.000809s | byte equality observed |
| eq_qq_test.test | 10 | 0.000832s | 0.000811s | 0.000796s | byte equality observed |
| eq_vv_test.test | 10 | 0.000812s | 0.000825s | 0.000802s | byte equality observed |
| identity_mat_test.test | 10 | 0.000838s | 0.000842s | 0.000846s | byte equality observed |
| identity_quat_test.test | 10 | 0.000815s | 0.000822s | 0.000805s | byte equality observed |
| interop_test.test | 10 | 0.000365s | 0.000368s | 0.000819s | byte equality observed |
| inverse_m_test.test | 10 | 0.000857s | 0.000837s | 0.000847s | byte equality observed |
| inverse_q_test.test | 10 | 0.000824s | 0.000832s | 0.000796s | byte equality observed |
| mag_q_test.test | 10 | 0.000827s | 0.000807s | 0.000805s | byte equality observed |
| mag_sqr_q_test.test | 10 | 0.000816s | 0.000812s | 0.000809s | byte equality observed |
| mag_sqr_v_test.test | 10 | 0.000830s | 0.000816s | 0.000813s | byte equality observed |
| mag_v_test.test | 10 | 0.000818s | 0.000803s | 0.000800s | byte equality observed |
| mat_index_test.test | 10 | 0.000819s | 0.000838s | 0.000826s | byte equality observed |
| mat_traits_array_test.test | 10 | 0.000796s | 0.000808s | 0.000787s | byte equality observed |
| mat_traits_std_array_test.test | 10 | 0.000801s | 0.000802s | 0.000833s | byte equality observed |
| math_test.test | 10 | 0.001237s | 0.001176s | 0.001099s | byte equality observed |
| minus_eq_mm_test.test | 10 | 0.000819s | 0.000812s | 0.000802s | byte equality observed |
| minus_eq_qq_test.test | 10 | 0.000807s | 0.000841s | 0.000792s | byte equality observed |
| minus_eq_vv_test.test | 10 | 0.000813s | 0.000821s | 0.000819s | byte equality observed |
| minus_m_test.test | 10 | 0.000839s | 0.000810s | 0.000816s | byte equality observed |
| minus_mm_test.test | 10 | 0.000821s | 0.000821s | 0.000824s | byte equality observed |
| minus_q_test.test | 10 | 0.000817s | 0.000826s | 0.000808s | byte equality observed |
| minus_qq_test.test | 10 | 0.000807s | 0.000811s | 0.000795s | byte equality observed |
| minus_v_test.test | 10 | 0.000826s | 0.000821s | 0.000816s | byte equality observed |
| minus_vv_test.test | 10 | 0.000798s | 0.000834s | 0.000805s | byte equality observed |
| mul_eq_mm_test.test | 10 | 0.000818s | 0.000808s | 0.000794s | byte equality observed |
| mul_eq_ms_test.test | 10 | 0.000809s | 0.000823s | 0.000805s | byte equality observed |
| mul_eq_qq_test.test | 10 | 0.000832s | 0.000808s | 0.000820s | byte equality observed |
| mul_eq_qs_test.test | 10 | 0.000821s | 0.000798s | 0.000810s | byte equality observed |
| mul_eq_vs_test.test | 10 | 0.000832s | 0.000799s | 0.000801s | byte equality observed |
| mul_mm_test.test | 10 | 0.000849s | 0.000818s | 0.000847s | byte equality observed |
| mul_ms_test.test | 10 | 0.000828s | 0.000804s | 0.000812s | byte equality observed |
| mul_mv_test.test | 10 | 0.000806s | 0.000815s | 0.000807s | byte equality observed |
| mul_qq_test.test | 10 | 0.000824s | 0.000830s | 0.000843s | byte equality observed |
| mul_qs_test.test | 10 | 0.000823s | 0.000800s | 0.000799s | byte equality observed |
| mul_qv_test.test | 10 | 0.000825s | 0.000830s | 0.000826s | byte equality observed |
| mul_sm_test.test | 10 | 0.000823s | 0.000789s | 0.000806s | byte equality observed |
| mul_sv_test.test | 10 | 0.000811s | 0.000798s | 0.000811s | byte equality observed |
| mul_vm_test.test | 10 | 0.000827s | 0.000801s | 0.000837s | byte equality observed |
| mul_vs_test.test | 10 | 0.000819s | 0.000808s | 0.000819s | byte equality observed |
| neg_col_test.test | 10 | 0.000820s | 0.000830s | 0.000834s | byte equality observed |
| neg_row_test.test | 10 | 0.000811s | 0.000833s | 0.000837s | byte equality observed |
| normalize_q_test.test | 10 | 0.000804s | 0.000824s | 0.000794s | byte equality observed |
| normalize_v_test.test | 10 | 0.000820s | 0.000819s | 0.000808s | byte equality observed |
| plus_eq_mm_test.test | 10 | 0.000814s | 0.000818s | 0.000838s | byte equality observed |
| plus_eq_qq_test.test | 10 | 0.000812s | 0.000821s | 0.000794s | byte equality observed |
| plus_eq_vv_test.test | 10 | 0.000806s | 0.000793s | 0.000804s | byte equality observed |
| plus_mm_test.test | 10 | 0.000832s | 0.000789s | 0.000822s | byte equality observed |
| plus_qq_test.test | 10 | 0.000807s | 0.000786s | 0.000809s | byte equality observed |
| plus_vv_test.test | 10 | 0.000819s | 0.000792s | 0.000777s | byte equality observed |
| projection_test.test | 10 | 0.000833s | 0.000819s | 0.000799s | byte equality observed |
| quat_traits_array_test.test | 10 | 0.000799s | 0.000818s | 0.000785s | byte equality observed |
| quat_traits_std_array_test.test | 10 | 0.000776s | 0.000794s | 0.000760s | byte equality observed |
| rot_mat_test.test | 1 | 0.022967s | 0.022136s | 0.026503s | byte equality observed |
| rot_quat_test.test | 10 | 0.000758s | 0.000763s | 0.000778s | byte equality observed |
| rotx_mat_test.test | 10 | 0.000769s | 0.000794s | 0.000785s | byte equality observed |
| rotx_quat_test.test | 10 | 0.000832s | 0.000858s | 0.000825s | byte equality observed |
| roty_mat_test.test | 10 | 0.000826s | 0.000811s | 0.000861s | byte equality observed |
| roty_quat_test.test | 10 | 0.000824s | 0.000838s | 0.000822s | byte equality observed |
| rotz_mat_test.test | 10 | 0.000841s | 0.000859s | 0.000817s | byte equality observed |
| rotz_quat_test.test | 10 | 0.000823s | 0.000840s | 0.000836s | byte equality observed |
| row_mat_test.test | 10 | 0.000801s | 0.000831s | 0.000790s | byte equality observed |
| row_test.test | 10 | 0.000801s | 0.000839s | 0.000801s | byte equality observed |
| scalar_cast_m_test.test | 10 | 0.000813s | 0.000817s | 0.000805s | byte equality observed |
| scalar_cast_q_test.test | 10 | 0.000836s | 0.000814s | 0.000808s | byte equality observed |
| scalar_cast_v_test.test | 10 | 0.000799s | 0.000790s | 0.000793s | byte equality observed |
| slerp_test.test | 2 | 0.010926s | 0.009260s | 0.009882s | byte equality observed |
| swap_cols_test.test | 10 | 0.000756s | 0.000754s | 0.000741s | byte equality observed |
| swap_rows_test.test | 10 | 0.000761s | 0.000794s | 0.000747s | byte equality observed |
| swizzle2_test.test | 10 | 0.000814s | 0.000807s | 0.000809s | byte equality observed |
| swizzle2_test2.test | 10 | 0.000819s | 0.000842s | 0.000818s | byte equality observed |
| swizzle2_test3.test | 10 | 0.000811s | 0.000839s | 0.000847s | byte equality observed |
| swizzle2_test4.test | 10 | 0.000800s | 0.000822s | 0.000829s | byte equality observed |
| swizzle3_test.test | 10 | 0.000826s | 0.000812s | 0.000826s | byte equality observed |
| swizzle3_test2.test | 10 | 0.000822s | 0.000814s | 0.000828s | byte equality observed |
| swizzle3_test3.test | 10 | 0.000812s | 0.000814s | 0.000846s | byte equality observed |
| swizzle3_test4.test | 10 | 0.000827s | 0.000806s | 0.000799s | byte equality observed |
| swizzle4_test.test | 10 | 0.000835s | 0.000796s | 0.000810s | byte equality observed |
| swizzle4_test2.test | 10 | 0.000818s | 0.000811s | 0.000802s | byte equality observed |
| swizzle4_test3.test | 10 | 0.000830s | 0.000827s | 0.000821s | byte equality observed |
| swizzle4_test4.test | 10 | 0.000816s | 0.000803s | 0.000816s | byte equality observed |
| to_string_test.test | 10 | 0.000858s | 0.000839s | 0.000847s | byte equality observed |
| transform_test.test | 10 | 0.000831s | 0.000810s | 0.000827s | byte equality observed |
| translation_mat_test.test | 10 | 0.000796s | 0.000791s | 0.000804s | byte equality observed |
| translation_test.test | 10 | 0.000807s | 0.000778s | 0.000805s | byte equality observed |
| transpose_test.test | 10 | 0.000819s | 0.000836s | 0.000818s | byte equality observed |
| vec_index_test.test | 10 | 0.000811s | 0.000834s | 0.000813s | byte equality observed |
| vec_register_test.test | 10 | 0.000817s | 0.000833s | 0.000846s | byte equality observed |
| vec_traits_array_test.test | 10 | 0.000822s | 0.000818s | 0.000809s | byte equality observed |
| vec_traits_gnuc_test.test | 10 | 0.000810s | 0.000825s | 0.000822s | byte equality observed |
| vec_traits_std_array_test.test | 10 | 0.000803s | 0.000827s | 0.000841s | byte equality observed |
| zero_mat_test.test | 10 | 0.000825s | 0.000807s | 0.000861s | byte equality observed |
| zero_quat_test.test | 10 | 0.000797s | 0.000822s | 0.000849s | byte equality observed |
| zero_vec_test.test | 10 | 0.000810s | 0.000813s | 0.000812s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
