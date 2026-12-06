# libs/qvm/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| math_test.test | RUN | 0.191927 | 0.557633 | 0.570629 | 0.001663 | 0.001656 | 0.001423 |
| mat_traits_array_test.test | RUN | 0.144370 | 0.550435 | 0.452868 | 0.001342 | 0.001202 | 0.001195 |
| mat_traits_std_array_test.test | RUN | 0.146361 | 0.421568 | 0.454364 | 0.001290 | 0.001119 | 0.001234 |
| vec_traits_array_test.test | RUN | 0.126550 | 0.426133 | 0.385090 | 0.001177 | 0.001323 | 0.001052 |
| vec_traits_gnuc_test.test | RUN | 0.232895 | 0.508510 | 0.732140 | 0.001054 | 0.001330 | 0.001108 |
| vec_traits_std_array_test.test | RUN | 0.126727 | 0.323289 | 0.382436 | 0.001384 | 0.001250 | 0.001130 |
| quat_traits_array_test.test | RUN | 0.125575 | 0.454228 | 0.380319 | 0.001217 | 0.001110 | 0.001151 |
| quat_traits_std_array_test.test | RUN | 0.124731 | 0.330802 | 0.379900 | 0.001115 | 0.001250 | 0.001069 |
| access_m_test.test | RUN | 0.205226 | 0.775840 | 0.859279 | 0.001228 | 0.001246 | 0.001011 |
| access_m_fail1.test | COMPILE_FAIL | 0.019424 | 0.032778 | 0.053876 | — | — | — |
| access_m_fail2.test | COMPILE_FAIL | 0.019946 | 0.031689 | 0.055113 | — | — | — |
| access_q_test.test | RUN | 0.167340 | 0.408758 | 0.503157 | 0.001098 | 0.001224 | 0.001070 |
| access_q_fail.test | COMPILE_FAIL | 0.014653 | 0.025034 | 0.045777 | — | — | — |
| access_v_test.test | RUN | 0.164640 | 0.422837 | 0.500675 | 0.001124 | 0.001187 | 0.001128 |
| access_v_fail1.test | COMPILE_FAIL | 0.013034 | 0.024273 | 0.042291 | — | — | — |
| access_v_fail2.test | COMPILE_FAIL | 0.013442 | 0.023693 | 0.040790 | — | — | — |
| assign_test.test | RUN | 0.256945 | 0.672337 | 0.934914 | 0.001402 | 0.001386 | 0.001144 |
| to_string_test.test | RUN | 0.312795 | 1.146495 | 5.524332 | 0.001146 | 0.001240 | 0.001314 |
| cmp_vv_test.test | RUN | 0.205997 | 0.544694 | 0.631047 | 0.001239 | 0.001161 | 0.001152 |
| cross_test.test | RUN | 0.204292 | 0.493586 | 0.618622 | 0.001290 | 0.001406 | 0.001147 |
| div_eq_vs_test.test | RUN | 0.194088 | 0.457063 | 0.608505 | 0.001336 | 0.001269 | 0.001128 |
| div_vs_test.test | RUN | 0.203209 | 0.568762 | 0.648411 | 0.001304 | 0.001214 | 0.001102 |
| dot_vv_test.test | RUN | 0.193931 | 0.512399 | 0.586491 | 0.001272 | 0.001278 | 0.001238 |
| eq_vv_test.test | RUN | 0.221308 | 0.565023 | 0.662787 | 0.001091 | 0.001319 | 0.001200 |
| mag_v_test.test | RUN | 0.194039 | 0.457229 | 0.583667 | 0.001488 | 0.001144 | 0.001117 |
| mag_sqr_v_test.test | RUN | 0.187947 | 0.461164 | 0.578931 | 0.001250 | 0.001185 | 0.001090 |
| minus_v_test.test | RUN | 0.197209 | 0.545287 | 0.616691 | 0.001114 | 0.001334 | 0.001225 |
| minus_eq_vv_test.test | RUN | 0.197772 | 0.525073 | 0.609350 | 0.001103 | 0.001412 | 0.001085 |
| minus_vv_test.test | RUN | 0.205790 | 0.569159 | 0.650307 | 0.001245 | 0.001251 | 0.001152 |
| mul_eq_vs_test.test | RUN | 0.194660 | 0.466112 | 0.592812 | 0.000906 | 0.001351 | 0.001156 |
| mul_vs_test.test | RUN | 0.202919 | 0.561133 | 0.650031 | 0.001127 | 0.001318 | 0.001129 |
| mul_sv_test.test | RUN | 0.208850 | 0.567705 | 0.651976 | 0.001070 | 0.001385 | 0.001116 |
| mul_vm_test.test | RUN | 0.281715 | 1.012980 | 0.965974 | 0.001314 | 0.001277 | 0.001089 |
| normalize_v_test.test | RUN | 0.209107 | 0.709488 | 0.669544 | 0.001325 | 0.001401 | 0.001203 |
| plus_eq_vv_test.test | RUN | 0.193228 | 0.518053 | 0.621303 | 0.001095 | 0.001314 | 0.001144 |
| plus_vv_test.test | RUN | 0.210741 | 0.571864 | 0.651414 | 0.001055 | 0.001226 | 0.001043 |
| scalar_cast_v_test.test | RUN | 0.186671 | 0.425549 | 0.559933 | 0.001120 | 0.001445 | 0.001135 |
| vec_index_test.test | RUN | 0.165282 | 0.439115 | 0.495795 | 0.001244 | 0.001099 | 0.001099 |
| vec_register_test.test | RUN | 0.109828 | 0.388614 | 0.365999 | 0.001274 | 0.001222 | 0.001099 |
| cmp_mm_test.test | RUN | 0.356705 | 1.245116 | 1.333705 | 0.001195 | 0.001289 | 0.001117 |
| determinant_test.test | RUN | 0.234404 | 0.643290 | 0.707189 | 0.001119 | 0.001133 | 0.001256 |
| div_eq_ms_test.test | RUN | 0.231135 | 0.582906 | 0.804998 | 0.001255 | 0.001232 | 0.001148 |
| div_ms_test.test | RUN | 0.267769 | 0.949919 | 0.995261 | 0.001080 | 0.001218 | 0.001183 |
| eq_mm_test.test | RUN | 0.330187 | 1.163485 | 1.251120 | 0.001173 | 0.001228 | 0.001128 |
| minus_m_test.test | RUN | 0.263734 | 0.929505 | 0.963395 | 0.001114 | 0.001254 | 0.001230 |
| minus_eq_mm_test.test | RUN | 0.256632 | 0.859737 | 0.897288 | 0.001138 | 0.001206 | 0.001190 |
| minus_mm_test.test | RUN | 0.296352 | 1.091794 | 1.033675 | 0.001121 | 0.001240 | 0.001075 |
| mul_eq_mm_test.test | RUN | 0.236112 | 0.793049 | 0.791556 | 0.001266 | 0.001192 | 0.001134 |
| mul_eq_ms_test.test | RUN | 0.234221 | 0.584183 | 0.804595 | 0.001107 | 0.001226 | 0.001101 |
| mul_mm_test.test | RUN | 0.342931 | 1.816240 | 1.323284 | 0.001181 | 0.001389 | 0.001167 |
| mul_ms_test.test | RUN | 0.280711 | 0.946490 | 1.009448 | 0.001179 | 0.001205 | 0.001176 |
| mul_sm_test.test | RUN | 0.279916 | 0.935092 | 1.006914 | 0.001315 | 0.001206 | 0.001195 |
| mul_mv_test.test | RUN | 0.285634 | 1.018128 | 1.012246 | 0.001160 | 0.001359 | 0.001080 |
| inverse_m_test.test | RUN | 0.389666 | 1.862136 | 1.435920 | 0.001225 | 0.001163 | 0.001217 |
| plus_eq_mm_test.test | RUN | 0.268353 | 0.863226 | 0.895518 | 0.001133 | 0.001229 | 0.001314 |
| plus_mm_test.test | RUN | 0.296185 | 1.089847 | 1.050254 | 0.001134 | 0.001308 | 0.001106 |
| scalar_cast_m_test.test | RUN | 0.212536 | 0.489994 | 0.649384 | 0.000894 | 0.001254 | 0.001150 |
| mat_index_test.test | RUN | 0.175042 | 0.472672 | 0.561341 | 0.001113 | 0.001426 | 0.001138 |
| cmp_qq_test.test | RUN | 0.192596 | 0.433925 | 0.538226 | 0.001145 | 0.001213 | 0.001074 |
| conjugate_test.test | RUN | 0.193833 | 0.439593 | 0.557200 | 0.001277 | 0.001186 | 0.001064 |
| normalize_q_test.test | RUN | 0.195849 | 0.498190 | 0.575938 | 0.001192 | 0.001220 | 0.001101 |
| div_eq_qs_test.test | RUN | 0.188583 | 0.411707 | 0.558711 | 0.001122 | 0.001266 | 0.001112 |
| div_qs_test.test | RUN | 0.190337 | 0.451103 | 0.543050 | 0.001134 | 0.001044 | 0.001123 |
| dot_qq_test.test | RUN | 0.191206 | 0.429366 | 0.556644 | 0.001358 | 0.001229 | 0.001156 |
| eq_qq_test.test | RUN | 0.195841 | 0.456372 | 0.570552 | 0.001227 | 0.001225 | 0.001185 |
| inverse_q_test.test | RUN | 0.234086 | 0.604527 | 0.716542 | 0.001127 | 0.001238 | 0.001125 |
| mag_q_test.test | RUN | 0.186034 | 0.449416 | 0.546073 | 0.001168 | 0.001144 | 0.001182 |
| mag_sqr_q_test.test | RUN | 0.186497 | 0.437544 | 0.559449 | 0.001152 | 0.001173 | 0.001119 |
| minus_q_test.test | RUN | 0.193111 | 0.449004 | 0.557530 | 0.001182 | 0.001258 | 0.001102 |
| minus_eq_qq_test.test | RUN | 0.194956 | 0.438699 | 0.549748 | 0.001105 | 0.001057 | 0.001230 |
| minus_qq_test.test | RUN | 0.191369 | 0.461406 | 0.563988 | 0.001115 | 0.001128 | 0.001137 |
| mul_eq_qs_test.test | RUN | 0.190849 | 0.412833 | 0.550868 | 0.001265 | 0.001316 | 0.001042 |
| mul_qs_test.test | RUN | 0.188569 | 0.445620 | 0.557023 | 0.001210 | 0.001255 | 0.001092 |
| mul_qv_test.test | RUN | 0.243379 | 0.610639 | 0.718997 | 0.001227 | 0.001401 | 0.001185 |
| mul_qq_test.test | RUN | 0.230787 | 0.629062 | 0.701534 | 0.001176 | 0.001324 | 0.001156 |
| mul_eq_qq_test.test | RUN | 0.227296 | 0.609601 | 0.687230 | 0.001226 | 0.001268 | 0.001065 |
| plus_eq_qq_test.test | RUN | 0.195126 | 0.443835 | 0.550388 | 0.001290 | 0.001341 | 0.001088 |
| plus_qq_test.test | RUN | 0.196119 | 0.451501 | 0.557710 | 0.001177 | 0.001350 | 0.001191 |
| scalar_cast_q_test.test | RUN | 0.192394 | 0.423189 | 0.553827 | 0.001131 | 0.001128 | 0.001103 |
| slerp_test.test | RUN | 0.209804 | 0.893062 | 0.676029 | 0.015498 | 0.012441 | 0.013109 |
| convert_to_test.test | RUN | 0.279329 | 0.791398 | 1.051480 | 0.001312 | 0.001172 | 0.001181 |
| rot_mat_test.test | RUN | 0.469524 | 3.673726 | 3.261272 | 0.032222 | 0.031401 | 0.033429 |
| rot_quat_test.test | RUN | 0.234449 | 0.739574 | 0.726039 | 0.001112 | 0.001400 | 0.001206 |
| rotx_mat_test.test | RUN | 0.264158 | 0.961276 | 0.956432 | 0.001097 | 0.001300 | 0.001275 |
| rotx_quat_test.test | RUN | 0.230951 | 0.614324 | 0.687064 | 0.001150 | 0.001314 | 0.001113 |
| roty_mat_test.test | RUN | 0.276561 | 0.965538 | 0.967694 | 0.001337 | 0.001204 | 0.001238 |
| roty_quat_test.test | RUN | 0.227526 | 0.622624 | 0.642823 | 0.001441 | 0.001198 | 0.001252 |
| rotz_mat_test.test | RUN | 0.284056 | 1.091105 | 1.003089 | 0.001287 | 0.001257 | 0.001318 |
| rotz_quat_test.test | RUN | 0.228338 | 0.617118 | 0.680513 | 0.001318 | 0.001175 | 0.001168 |
| zero_vec_test.test | RUN | 0.202065 | 0.528650 | 0.569253 | 0.001179 | 0.001179 | 0.001175 |
| zero_mat_test.test | RUN | 0.241976 | 0.890782 | 0.842098 | 0.001317 | 0.001184 | 0.001125 |
| zero_quat_test.test | RUN | 0.187782 | 0.435575 | 0.533735 | 0.001261 | 0.001225 | 0.001116 |
| identity_mat_test.test | RUN | 0.222573 | 0.656700 | 0.699202 | 0.001215 | 0.001245 | 0.001076 |
| identity_quat_test.test | RUN | 0.193764 | 0.431325 | 0.543769 | 0.001080 | 0.001275 | 0.001096 |
| col_test.test | RUN | 0.366526 | 1.402127 | 1.589619 | 0.001110 | 0.001229 | 0.001137 |
| col_mat_test.test | RUN | 0.235648 | 0.608638 | 0.738614 | 0.001373 | 0.001288 | 0.001188 |
| neg_col_test.test | RUN | 0.270415 | 0.854283 | 0.963266 | 0.001149 | 0.001312 | 0.001213 |
| neg_row_test.test | RUN | 0.273236 | 0.886266 | 0.947993 | 0.001080 | 0.001350 | 0.001165 |
| del_col_test.test | RUN | 0.285986 | 0.963601 | 0.997069 | 0.001188 | 0.001255 | 0.001287 |
| del_row_test.test | RUN | 0.285702 | 0.933615 | 0.992295 | 0.001224 | 0.001277 | 0.001143 |
| del_row_col_test.test | RUN | 0.397436 | 1.756367 | 1.834840 | 0.001252 | 0.001251 | 0.001123 |
| swap_cols_test.test | RUN | 0.506427 | 2.401713 | 2.272654 | 0.001112 | 0.001248 | 0.001130 |
| swap_rows_test.test | RUN | 0.570390 | 2.486765 | 2.208369 | 0.001158 | 0.001409 | 0.001138 |
| diag_test.test | RUN | 0.249660 | 0.643796 | 0.862504 | 0.001189 | 0.001273 | 0.001159 |
| diag_mat_test.test | RUN | 0.237046 | 0.625045 | 0.750778 | 0.001103 | 0.001289 | 0.001158 |
| row_test.test | RUN | 0.366930 | 1.371221 | 1.570686 | 0.001190 | 0.001257 | 0.001206 |
| row_mat_test.test | RUN | 0.237399 | 0.589545 | 0.748871 | 0.001182 | 0.001168 | 0.001142 |
| transpose_test.test | RUN | 0.285743 | 0.931557 | 1.010732 | 0.001153 | 0.001227 | 0.001166 |
| translation_test.test | RUN | 0.228385 | 0.584887 | 0.753122 | 0.001225 | 0.001247 | 0.001123 |
| translation_mat_test.test | RUN | 0.244611 | 0.593641 | 0.806195 | 0.001231 | 0.001125 | 0.000989 |
| swizzle_const_fail.test | COMPILE_FAIL | 0.081695 | 0.165148 | 0.216924 | — | — | — |
| swizzle2_test2.test | RUN | 0.100746 | 0.250790 | 0.309348 | 0.001028 | 0.001210 | 0.001109 |
| swizzle2_test3.test | RUN | 0.098184 | 0.256246 | 0.308151 | 0.001246 | 0.001218 | 0.001081 |
| swizzle2_test4.test | RUN | 0.101715 | 0.252144 | 0.299744 | 0.001125 | 0.001201 | 0.001069 |
| swizzle2_test.test | RUN | 0.326314 | 0.689878 | 0.955869 | 0.001096 | 0.001132 | 0.001138 |
| swizzle3_test2.test | RUN | 0.113873 | 0.272546 | 0.340653 | 0.001304 | 0.001178 | 0.001144 |
| swizzle3_test3.test | RUN | 0.112415 | 0.272058 | 0.338343 | 0.001348 | 0.001144 | 0.001072 |
| swizzle3_test4.test | RUN | 0.114687 | 0.273153 | 0.333547 | 0.001184 | 0.001169 | 0.001092 |
| swizzle3_test.test | RUN | 0.318335 | 0.711474 | 0.955991 | 0.001172 | 0.001174 | 0.001150 |
| swizzle4_test2.test | RUN | 0.187587 | 0.390023 | 0.534962 | 0.001425 | 0.001244 | 0.001133 |
| swizzle4_test3.test | RUN | 0.194963 | 0.381225 | 0.544119 | 0.001265 | 0.001320 | 0.001006 |
| swizzle4_test4.test | RUN | 0.189520 | 0.384119 | 0.530390 | 0.001208 | 0.001343 | 0.001200 |
| swizzle4_test.test | RUN | 0.324121 | 0.761232 | 0.988456 | 0.001026 | 0.001170 | 0.001071 |
| deduce_scalar_test.test | COMPILE | 0.016444 | 0.035248 | 0.053199 | — | — | — |
| deduce_scalar_mq_test.test | RUN | 0.124100 | 0.289992 | 0.357868 | 0.001243 | 0.001108 | 0.001118 |
| deduce_scalar_mv_test.test | RUN | 0.144426 | 0.338668 | 0.429527 | 0.001099 | 0.001188 | 0.001109 |
| deduce_scalar_fail.test | COMPILE_FAIL | 0.013126 | 0.024256 | 0.038622 | — | — | — |
| deduce_mat_test.test | COMPILE | 0.014352 | 0.032450 | 0.047065 | — | — | — |
| deduce_quat_test.test | COMPILE | 0.014728 | 0.029831 | 0.043363 | — | — | — |
| deduce_vec_test.test | COMPILE | 0.015613 | 0.030953 | 0.044326 | — | — | — |
| interop_test.test | RUN | 0.152870 | 0.432440 | 0.535076 | 0.000498 | 0.000541 | 0.001090 |
| transform_test.test | RUN | 0.265512 | 0.633938 | 0.835884 | 0.001095 | 0.000909 | 0.000780 |
| projection_test.test | RUN | 0.198581 | 0.405098 | 0.535243 | 0.000947 | 0.000903 | 0.000864 |
| scalar_traits_test.test | COMPILE | 0.015147 | 0.032736 | 0.045621 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.981× | 0.980×, 0.981× | 0.995× |
| clang | 1.013× | 1.014×, 1.011× | 1.000× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| access_m_test.test | 10 | 0.000813s | 0.000833s | 0.000821s | byte equality observed |
| access_q_test.test | 10 | 0.000822s | 0.000814s | 0.000810s | byte equality observed |
| access_v_test.test | 10 | 0.000807s | 0.000803s | 0.000839s | byte equality observed |
| assign_test.test | 10 | 0.000825s | 0.000806s | 0.000843s | byte equality observed |
| cmp_mm_test.test | 10 | 0.000828s | 0.000852s | 0.000820s | byte equality observed |
| cmp_qq_test.test | 10 | 0.000826s | 0.000843s | 0.000806s | byte equality observed |
| cmp_vv_test.test | 10 | 0.000832s | 0.000847s | 0.000814s | byte equality observed |
| col_mat_test.test | 10 | 0.000831s | 0.000827s | 0.000828s | byte equality observed |
| col_test.test | 10 | 0.000816s | 0.000869s | 0.000812s | byte equality observed |
| conjugate_test.test | 10 | 0.000814s | 0.000843s | 0.000810s | byte equality observed |
| convert_to_test.test | 10 | 0.000819s | 0.000818s | 0.000814s | byte equality observed |
| cross_test.test | 10 | 0.000813s | 0.000820s | 0.000799s | byte equality observed |
| deduce_scalar_mq_test.test | 10 | 0.000828s | 0.000828s | 0.000814s | byte equality observed |
| deduce_scalar_mv_test.test | 10 | 0.000825s | 0.000814s | 0.000815s | byte equality observed |
| del_col_test.test | 10 | 0.000828s | 0.000818s | 0.000848s | byte equality observed |
| del_row_col_test.test | 10 | 0.000844s | 0.000800s | 0.000817s | byte equality observed |
| del_row_test.test | 10 | 0.000814s | 0.000819s | 0.000837s | byte equality observed |
| determinant_test.test | 10 | 0.000840s | 0.000808s | 0.000863s | byte equality observed |
| diag_mat_test.test | 10 | 0.000826s | 0.000816s | 0.000832s | byte equality observed |
| diag_test.test | 10 | 0.000826s | 0.000820s | 0.000849s | byte equality observed |
| div_eq_ms_test.test | 10 | 0.000831s | 0.000833s | 0.000842s | byte equality observed |
| div_eq_qs_test.test | 10 | 0.000821s | 0.000811s | 0.000820s | byte equality observed |
| div_eq_vs_test.test | 10 | 0.000829s | 0.000799s | 0.000805s | byte equality observed |
| div_ms_test.test | 10 | 0.000822s | 0.000810s | 0.000803s | byte equality observed |
| div_qs_test.test | 10 | 0.000837s | 0.000814s | 0.000836s | byte equality observed |
| div_vs_test.test | 10 | 0.000821s | 0.000822s | 0.000812s | byte equality observed |
| dot_qq_test.test | 10 | 0.000824s | 0.000796s | 0.000837s | byte equality observed |
| dot_vv_test.test | 10 | 0.000790s | 0.000838s | 0.000793s | byte equality observed |
| eq_mm_test.test | 10 | 0.000829s | 0.000854s | 0.000839s | byte equality observed |
| eq_qq_test.test | 10 | 0.000830s | 0.000828s | 0.000852s | byte equality observed |
| eq_vv_test.test | 10 | 0.000814s | 0.000797s | 0.000824s | byte equality observed |
| identity_mat_test.test | 10 | 0.000807s | 0.000828s | 0.000812s | byte equality observed |
| identity_quat_test.test | 10 | 0.000815s | 0.000812s | 0.000822s | byte equality observed |
| interop_test.test | 10 | 0.000373s | 0.000375s | 0.000813s | byte equality observed |
| inverse_m_test.test | 10 | 0.000855s | 0.000847s | 0.000840s | byte equality observed |
| inverse_q_test.test | 10 | 0.000829s | 0.000829s | 0.000833s | byte equality observed |
| mag_q_test.test | 10 | 0.000834s | 0.000821s | 0.000815s | byte equality observed |
| mag_sqr_q_test.test | 10 | 0.000824s | 0.000825s | 0.000820s | byte equality observed |
| mag_sqr_v_test.test | 10 | 0.000808s | 0.000822s | 0.000822s | byte equality observed |
| mag_v_test.test | 10 | 0.000842s | 0.000831s | 0.000816s | byte equality observed |
| mat_index_test.test | 10 | 0.000817s | 0.000818s | 0.000862s | byte equality observed |
| mat_traits_array_test.test | 10 | 0.000830s | 0.000830s | 0.000847s | byte equality observed |
| mat_traits_std_array_test.test | 10 | 0.000808s | 0.000799s | 0.000821s | byte equality observed |
| math_test.test | 10 | 0.001228s | 0.001182s | 0.001076s | byte equality observed |
| minus_eq_mm_test.test | 10 | 0.000808s | 0.000810s | 0.000807s | byte equality observed |
| minus_eq_qq_test.test | 10 | 0.000822s | 0.000819s | 0.000814s | byte equality observed |
| minus_eq_vv_test.test | 10 | 0.000817s | 0.000825s | 0.000813s | byte equality observed |
| minus_m_test.test | 10 | 0.000823s | 0.000814s | 0.000814s | byte equality observed |
| minus_mm_test.test | 10 | 0.000829s | 0.000821s | 0.000845s | byte equality observed |
| minus_q_test.test | 10 | 0.000850s | 0.000819s | 0.000832s | byte equality observed |
| minus_qq_test.test | 10 | 0.000810s | 0.000815s | 0.000825s | byte equality observed |
| minus_v_test.test | 10 | 0.000845s | 0.000825s | 0.000838s | byte equality observed |
| minus_vv_test.test | 10 | 0.000809s | 0.000811s | 0.000849s | byte equality observed |
| mul_eq_mm_test.test | 10 | 0.000815s | 0.000813s | 0.000839s | byte equality observed |
| mul_eq_ms_test.test | 10 | 0.000811s | 0.000782s | 0.000841s | byte equality observed |
| mul_eq_qq_test.test | 10 | 0.000836s | 0.000846s | 0.000814s | byte equality observed |
| mul_eq_qs_test.test | 10 | 0.000832s | 0.000843s | 0.000813s | byte equality observed |
| mul_eq_vs_test.test | 10 | 0.000810s | 0.000830s | 0.000838s | byte equality observed |
| mul_mm_test.test | 10 | 0.000826s | 0.000836s | 0.000813s | byte equality observed |
| mul_ms_test.test | 10 | 0.000790s | 0.000822s | 0.000811s | byte equality observed |
| mul_mv_test.test | 10 | 0.000822s | 0.000832s | 0.000848s | byte equality observed |
| mul_qq_test.test | 10 | 0.000846s | 0.000847s | 0.000842s | byte equality observed |
| mul_qs_test.test | 10 | 0.000839s | 0.000864s | 0.000823s | byte equality observed |
| mul_qv_test.test | 10 | 0.000834s | 0.000844s | 0.000811s | byte equality observed |
| mul_sm_test.test | 10 | 0.000848s | 0.000826s | 0.000831s | byte equality observed |
| mul_sv_test.test | 10 | 0.000820s | 0.000826s | 0.000818s | byte equality observed |
| mul_vm_test.test | 10 | 0.000816s | 0.000821s | 0.000844s | byte equality observed |
| mul_vs_test.test | 10 | 0.000839s | 0.000810s | 0.000835s | byte equality observed |
| neg_col_test.test | 10 | 0.000826s | 0.000817s | 0.000824s | byte equality observed |
| neg_row_test.test | 10 | 0.000850s | 0.000820s | 0.000815s | byte equality observed |
| normalize_q_test.test | 10 | 0.000834s | 0.000828s | 0.000806s | byte equality observed |
| normalize_v_test.test | 10 | 0.000839s | 0.000843s | 0.000836s | byte equality observed |
| plus_eq_mm_test.test | 10 | 0.000836s | 0.000808s | 0.000790s | byte equality observed |
| plus_eq_qq_test.test | 10 | 0.000830s | 0.000827s | 0.000814s | byte equality observed |
| plus_eq_vv_test.test | 10 | 0.000835s | 0.000799s | 0.000826s | byte equality observed |
| plus_mm_test.test | 10 | 0.000819s | 0.000824s | 0.000856s | byte equality observed |
| plus_qq_test.test | 10 | 0.000815s | 0.000841s | 0.000851s | byte equality observed |
| plus_vv_test.test | 10 | 0.000802s | 0.000842s | 0.000815s | byte equality observed |
| projection_test.test | 10 | 0.000824s | 0.000816s | 0.000828s | byte equality observed |
| quat_traits_array_test.test | 10 | 0.000802s | 0.000835s | 0.000818s | byte equality observed |
| quat_traits_std_array_test.test | 10 | 0.000786s | 0.000802s | 0.000783s | byte equality observed |
| rot_mat_test.test | 1 | 0.023367s | 0.022342s | 0.026252s | byte equality observed |
| rot_quat_test.test | 10 | 0.000756s | 0.000753s | 0.000771s | byte equality observed |
| rotx_mat_test.test | 10 | 0.000765s | 0.000769s | 0.000761s | byte equality observed |
| rotx_quat_test.test | 10 | 0.000833s | 0.000837s | 0.000837s | byte equality observed |
| roty_mat_test.test | 10 | 0.000842s | 0.000825s | 0.000847s | byte equality observed |
| roty_quat_test.test | 10 | 0.000836s | 0.000850s | 0.000860s | byte equality observed |
| rotz_mat_test.test | 10 | 0.000850s | 0.000814s | 0.000855s | byte equality observed |
| rotz_quat_test.test | 10 | 0.000843s | 0.000846s | 0.000859s | byte equality observed |
| row_mat_test.test | 10 | 0.000811s | 0.000848s | 0.000844s | byte equality observed |
| row_test.test | 10 | 0.000821s | 0.000826s | 0.000842s | byte equality observed |
| scalar_cast_m_test.test | 10 | 0.000847s | 0.000828s | 0.000837s | byte equality observed |
| scalar_cast_q_test.test | 10 | 0.000846s | 0.000826s | 0.000830s | byte equality observed |
| scalar_cast_v_test.test | 10 | 0.000809s | 0.000802s | 0.000833s | byte equality observed |
| slerp_test.test | 2 | 0.010896s | 0.009471s | 0.009805s | byte equality observed |
| swap_cols_test.test | 10 | 0.000768s | 0.000758s | 0.000756s | byte equality observed |
| swap_rows_test.test | 10 | 0.000760s | 0.000793s | 0.000777s | byte equality observed |
| swizzle2_test.test | 10 | 0.000811s | 0.000822s | 0.000788s | byte equality observed |
| swizzle2_test2.test | 10 | 0.000827s | 0.000792s | 0.000857s | byte equality observed |
| swizzle2_test3.test | 10 | 0.000833s | 0.000813s | 0.000808s | byte equality observed |
| swizzle2_test4.test | 10 | 0.000831s | 0.000809s | 0.000824s | byte equality observed |
| swizzle3_test.test | 10 | 0.000837s | 0.000853s | 0.000802s | byte equality observed |
| swizzle3_test2.test | 10 | 0.000831s | 0.000799s | 0.000805s | byte equality observed |
| swizzle3_test3.test | 10 | 0.000824s | 0.000826s | 0.000830s | byte equality observed |
| swizzle3_test4.test | 10 | 0.000832s | 0.000829s | 0.000857s | byte equality observed |
| swizzle4_test.test | 10 | 0.000829s | 0.000839s | 0.000853s | byte equality observed |
| swizzle4_test2.test | 10 | 0.000839s | 0.000834s | 0.000821s | byte equality observed |
| swizzle4_test3.test | 10 | 0.000858s | 0.000856s | 0.000813s | byte equality observed |
| swizzle4_test4.test | 10 | 0.000848s | 0.000801s | 0.000838s | byte equality observed |
| to_string_test.test | 10 | 0.000878s | 0.000864s | 0.000856s | byte equality observed |
| transform_test.test | 10 | 0.000859s | 0.000813s | 0.000809s | byte equality observed |
| translation_mat_test.test | 10 | 0.000855s | 0.000826s | 0.000819s | byte equality observed |
| translation_test.test | 10 | 0.000838s | 0.000852s | 0.000821s | byte equality observed |
| transpose_test.test | 10 | 0.000827s | 0.000832s | 0.000810s | byte equality observed |
| vec_index_test.test | 10 | 0.000823s | 0.000833s | 0.000839s | byte equality observed |
| vec_register_test.test | 10 | 0.000837s | 0.000833s | 0.000838s | byte equality observed |
| vec_traits_array_test.test | 10 | 0.000821s | 0.000805s | 0.000817s | byte equality observed |
| vec_traits_gnuc_test.test | 10 | 0.000840s | 0.000844s | 0.000829s | byte equality observed |
| vec_traits_std_array_test.test | 10 | 0.000829s | 0.000834s | 0.000819s | byte equality observed |
| zero_mat_test.test | 10 | 0.000814s | 0.000812s | 0.000826s | byte equality observed |
| zero_quat_test.test | 10 | 0.000836s | 0.000819s | 0.000832s | byte equality observed |
| zero_vec_test.test | 10 | 0.000818s | 0.000807s | 0.000817s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
