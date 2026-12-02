# libs/qvm/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| math_test.test | RUN | 0.196830 | 0.554775 | 0.593684 | 0.001709 | 0.001557 | 0.001500 |
| mat_traits_array_test.test | RUN | 0.150838 | 0.557592 | 0.465744 | 0.001406 | 0.001194 | 0.001194 |
| mat_traits_std_array_test.test | RUN | 0.153226 | 0.420920 | 0.464710 | 0.001470 | 0.001211 | 0.001181 |
| vec_traits_array_test.test | RUN | 0.130647 | 0.427560 | 0.398312 | 0.001452 | 0.001300 | 0.001146 |
| vec_traits_gnuc_test.test | RUN | 0.242340 | 0.507424 | 0.749528 | 0.001279 | 0.001270 | 0.001155 |
| vec_traits_std_array_test.test | RUN | 0.133395 | 0.328277 | 0.383676 | 0.001492 | 0.001155 | 0.001222 |
| quat_traits_array_test.test | RUN | 0.130319 | 0.445734 | 0.387047 | 0.001184 | 0.001137 | 0.001290 |
| quat_traits_std_array_test.test | RUN | 0.127338 | 0.336930 | 0.381706 | 0.001286 | 0.001269 | 0.001267 |
| access_m_test.test | RUN | 0.211308 | 0.783962 | 0.881711 | 0.001258 | 0.001307 | 0.001293 |
| access_m_fail1.test | COMPILE_FAIL | 0.020070 | 0.031395 | 0.055960 | — | — | — |
| access_m_fail2.test | COMPILE_FAIL | 0.020138 | 0.033308 | 0.060527 | — | — | — |
| access_q_test.test | RUN | 0.178125 | 0.400931 | 0.517108 | 0.001271 | 0.001321 | 0.001336 |
| access_q_fail.test | COMPILE_FAIL | 0.015384 | 0.026182 | 0.049042 | — | — | — |
| access_v_test.test | RUN | 0.175442 | 0.418045 | 0.510910 | 0.000835 | 0.001130 | 0.001019 |
| access_v_fail1.test | COMPILE_FAIL | 0.013741 | 0.024367 | 0.044485 | — | — | — |
| access_v_fail2.test | COMPILE_FAIL | 0.014170 | 0.023853 | 0.044516 | — | — | — |
| assign_test.test | RUN | 0.265833 | 0.666822 | 0.947009 | 0.001406 | 0.001205 | 0.001341 |
| to_string_test.test | RUN | 0.319383 | 1.143917 | 5.580931 | 0.001184 | 0.001379 | 0.001444 |
| cmp_vv_test.test | RUN | 0.216312 | 0.541681 | 0.631064 | 0.001211 | 0.001190 | 0.001052 |
| cross_test.test | RUN | 0.206769 | 0.487091 | 0.618662 | 0.001265 | 0.001164 | 0.001266 |
| div_eq_vs_test.test | RUN | 0.200089 | 0.449581 | 0.614761 | 0.001474 | 0.001318 | 0.001276 |
| div_vs_test.test | RUN | 0.205915 | 0.570870 | 0.668401 | 0.001064 | 0.001350 | 0.001184 |
| dot_vv_test.test | RUN | 0.199146 | 0.503428 | 0.614221 | 0.001357 | 0.001190 | 0.001398 |
| eq_vv_test.test | RUN | 0.229992 | 0.566024 | 0.663185 | 0.001176 | 0.001255 | 0.001165 |
| mag_v_test.test | RUN | 0.199912 | 0.460410 | 0.593951 | 0.001131 | 0.001191 | 0.001361 |
| mag_sqr_v_test.test | RUN | 0.194420 | 0.457515 | 0.588972 | 0.001315 | 0.001196 | 0.001205 |
| minus_v_test.test | RUN | 0.199058 | 0.540203 | 0.628734 | 0.001056 | 0.001190 | 0.001125 |
| minus_eq_vv_test.test | RUN | 0.207370 | 0.527105 | 0.627567 | 0.001109 | 0.001291 | 0.001150 |
| minus_vv_test.test | RUN | 0.210415 | 0.575000 | 0.665137 | 0.001365 | 0.001297 | 0.001239 |
| mul_eq_vs_test.test | RUN | 0.196529 | 0.462463 | 0.599426 | 0.001295 | 0.001086 | 0.001370 |
| mul_vs_test.test | RUN | 0.206896 | 0.565488 | 0.663773 | 0.001322 | 0.001320 | 0.001147 |
| mul_sv_test.test | RUN | 0.213788 | 0.571056 | 0.672150 | 0.001134 | 0.001177 | 0.001243 |
| mul_vm_test.test | RUN | 0.290940 | 1.019098 | 0.984320 | 0.001320 | 0.001303 | 0.001260 |
| normalize_v_test.test | RUN | 0.215699 | 0.710538 | 0.682202 | 0.001145 | 0.001317 | 0.001554 |
| plus_eq_vv_test.test | RUN | 0.198005 | 0.532094 | 0.632127 | 0.001309 | 0.001143 | 0.001190 |
| plus_vv_test.test | RUN | 0.210837 | 0.574184 | 0.641052 | 0.001094 | 0.001198 | 0.001240 |
| scalar_cast_v_test.test | RUN | 0.193731 | 0.422951 | 0.565744 | 0.001182 | 0.001174 | 0.001226 |
| vec_index_test.test | RUN | 0.168249 | 0.436565 | 0.514942 | 0.001244 | 0.001160 | 0.001266 |
| vec_register_test.test | RUN | 0.110902 | 0.390997 | 0.366947 | 0.001370 | 0.001133 | 0.001322 |
| cmp_mm_test.test | RUN | 0.355325 | 1.261378 | 1.337869 | 0.001374 | 0.001284 | 0.001262 |
| determinant_test.test | RUN | 0.229432 | 0.646302 | 0.725218 | 0.001211 | 0.001339 | 0.001194 |
| div_eq_ms_test.test | RUN | 0.231022 | 0.579293 | 0.823369 | 0.001260 | 0.001305 | 0.001216 |
| div_ms_test.test | RUN | 0.280126 | 0.950691 | 0.999500 | 0.001169 | 0.001300 | 0.001364 |
| eq_mm_test.test | RUN | 0.337212 | 1.166525 | 1.289788 | 0.001252 | 0.001221 | 0.001255 |
| minus_m_test.test | RUN | 0.276378 | 0.929976 | 0.973051 | 0.001133 | 0.001234 | 0.001292 |
| minus_eq_mm_test.test | RUN | 0.261165 | 0.854264 | 0.896077 | 0.001137 | 0.001203 | 0.001237 |
| minus_mm_test.test | RUN | 0.294189 | 1.101777 | 1.058212 | 0.001258 | 0.001357 | 0.001281 |
| mul_eq_mm_test.test | RUN | 0.241185 | 0.795768 | 0.793742 | 0.001185 | 0.001097 | 0.001266 |
| mul_eq_ms_test.test | RUN | 0.238765 | 0.571694 | 0.824697 | 0.001150 | 0.001270 | 0.001182 |
| mul_mm_test.test | RUN | 0.340663 | 1.799550 | 1.330571 | 0.001362 | 0.001307 | 0.001279 |
| mul_ms_test.test | RUN | 0.278728 | 0.953241 | 1.011637 | 0.001276 | 0.001268 | 0.001247 |
| mul_sm_test.test | RUN | 0.287229 | 0.944509 | 1.021682 | 0.001330 | 0.001148 | 0.001242 |
| mul_mv_test.test | RUN | 0.287050 | 1.006817 | 1.023341 | 0.001180 | 0.001196 | 0.001296 |
| inverse_m_test.test | RUN | 0.397054 | 1.872431 | 1.466442 | 0.001370 | 0.001356 | 0.001138 |
| plus_eq_mm_test.test | RUN | 0.273097 | 0.859240 | 0.894006 | 0.001204 | 0.001318 | 0.001257 |
| plus_mm_test.test | RUN | 0.295431 | 1.089429 | 1.063861 | 0.001260 | 0.001383 | 0.001152 |
| scalar_cast_m_test.test | RUN | 0.223573 | 0.479022 | 0.646025 | 0.001197 | 0.001236 | 0.001336 |
| mat_index_test.test | RUN | 0.179759 | 0.471201 | 0.571054 | 0.001096 | 0.001198 | 0.001185 |
| cmp_qq_test.test | RUN | 0.197501 | 0.426288 | 0.539772 | 0.001377 | 0.001185 | 0.001203 |
| conjugate_test.test | RUN | 0.193815 | 0.450045 | 0.568046 | 0.000959 | 0.001188 | 0.001089 |
| normalize_q_test.test | RUN | 0.203280 | 0.500115 | 0.587429 | 0.001245 | 0.001192 | 0.001324 |
| div_eq_qs_test.test | RUN | 0.193039 | 0.420136 | 0.554482 | 0.001151 | 0.001326 | 0.001281 |
| div_qs_test.test | RUN | 0.200724 | 0.455133 | 0.563147 | 0.001378 | 0.001172 | 0.001240 |
| dot_qq_test.test | RUN | 0.196122 | 0.431624 | 0.582443 | 0.001204 | 0.001215 | 0.001302 |
| eq_qq_test.test | RUN | 0.203838 | 0.456098 | 0.574709 | 0.001297 | 0.001201 | 0.001439 |
| inverse_q_test.test | RUN | 0.238086 | 0.606979 | 0.709169 | 0.001163 | 0.001130 | 0.001505 |
| mag_q_test.test | RUN | 0.196581 | 0.448761 | 0.566645 | 0.001216 | 0.001295 | 0.001355 |
| mag_sqr_q_test.test | RUN | 0.194755 | 0.441816 | 0.560283 | 0.001222 | 0.001266 | 0.001318 |
| minus_q_test.test | RUN | 0.193861 | 0.448190 | 0.564297 | 0.001177 | 0.001255 | 0.001179 |
| minus_eq_qq_test.test | RUN | 0.195152 | 0.451545 | 0.563917 | 0.001244 | 0.001019 | 0.001210 |
| minus_qq_test.test | RUN | 0.198171 | 0.456943 | 0.566069 | 0.001265 | 0.001156 | 0.001397 |
| mul_eq_qs_test.test | RUN | 0.193610 | 0.420761 | 0.557842 | 0.001171 | 0.001368 | 0.001214 |
| mul_qs_test.test | RUN | 0.189252 | 0.452123 | 0.567349 | 0.001036 | 0.001229 | 0.001259 |
| mul_qv_test.test | RUN | 0.240530 | 0.614528 | 0.735598 | 0.001440 | 0.001222 | 0.001245 |
| mul_qq_test.test | RUN | 0.236551 | 0.616483 | 0.715751 | 0.001238 | 0.001248 | 0.001230 |
| mul_eq_qq_test.test | RUN | 0.230627 | 0.616442 | 0.704746 | 0.001152 | 0.001325 | 0.001233 |
| plus_eq_qq_test.test | RUN | 0.189784 | 0.445459 | 0.557440 | 0.001205 | 0.001251 | 0.001344 |
| plus_qq_test.test | RUN | 0.197821 | 0.455458 | 0.569389 | 0.001306 | 0.001109 | 0.001239 |
| scalar_cast_q_test.test | RUN | 0.190713 | 0.417274 | 0.564559 | 0.001239 | 0.001222 | 0.001284 |
| slerp_test.test | RUN | 0.215737 | 0.891493 | 0.675051 | 0.015275 | 0.012969 | 0.013132 |
| convert_to_test.test | RUN | 0.289389 | 0.798534 | 1.064472 | 0.001131 | 0.001122 | 0.001285 |
| rot_mat_test.test | RUN | 0.480882 | 3.703495 | 3.303599 | 0.033408 | 0.032721 | 0.034673 |
| rot_quat_test.test | RUN | 0.239992 | 0.735475 | 0.748909 | 0.001340 | 0.001380 | 0.001290 |
| rotx_mat_test.test | RUN | 0.266996 | 0.972316 | 0.960593 | 0.001253 | 0.001356 | 0.001331 |
| rotx_quat_test.test | RUN | 0.227878 | 0.626811 | 0.694166 | 0.001269 | 0.001262 | 0.001250 |
| roty_mat_test.test | RUN | 0.276481 | 0.961233 | 0.994574 | 0.001397 | 0.001198 | 0.001328 |
| roty_quat_test.test | RUN | 0.228534 | 0.628140 | 0.695772 | 0.001466 | 0.001346 | 0.001235 |
| rotz_mat_test.test | RUN | 0.283272 | 1.111645 | 0.964172 | 0.001160 | 0.001228 | 0.001419 |
| rotz_quat_test.test | RUN | 0.233343 | 0.611524 | 0.705384 | 0.001252 | 0.001289 | 0.001344 |
| zero_vec_test.test | RUN | 0.202484 | 0.535785 | 0.611736 | 0.001322 | 0.001370 | 0.001303 |
| zero_mat_test.test | RUN | 0.240917 | 0.876769 | 0.812456 | 0.001083 | 0.001124 | 0.001202 |
| zero_quat_test.test | RUN | 0.185887 | 0.444608 | 0.560982 | 0.001135 | 0.001227 | 0.001190 |
| identity_mat_test.test | RUN | 0.227352 | 0.647975 | 0.723466 | 0.001218 | 0.001058 | 0.001221 |
| identity_quat_test.test | RUN | 0.194015 | 0.429035 | 0.559631 | 0.001331 | 0.001379 | 0.001291 |
| col_test.test | RUN | 0.371010 | 1.376241 | 1.629374 | 0.001180 | 0.001411 | 0.001184 |
| col_mat_test.test | RUN | 0.239001 | 0.608600 | 0.750820 | 0.001297 | 0.001329 | 0.001232 |
| neg_col_test.test | RUN | 0.274984 | 0.873998 | 0.977070 | 0.001192 | 0.001229 | 0.001277 |
| neg_row_test.test | RUN | 0.284073 | 0.870208 | 0.970751 | 0.001339 | 0.001200 | 0.001219 |
| del_col_test.test | RUN | 0.289481 | 0.962031 | 1.020363 | 0.001311 | 0.001221 | 0.001280 |
| del_row_test.test | RUN | 0.285331 | 0.938748 | 0.999164 | 0.001217 | 0.001218 | 0.001219 |
| del_row_col_test.test | RUN | 0.404053 | 1.804477 | 1.873005 | 0.001277 | 0.001524 | 0.001352 |
| swap_cols_test.test | RUN | 0.506293 | 2.415877 | 2.279656 | 0.001264 | 0.001259 | 0.001164 |
| swap_rows_test.test | RUN | 0.565581 | 2.530063 | 2.238695 | 0.001260 | 0.001219 | 0.001210 |
| diag_test.test | RUN | 0.252604 | 0.652250 | 0.855934 | 0.001230 | 0.001355 | 0.001163 |
| diag_mat_test.test | RUN | 0.250337 | 0.629962 | 0.794008 | 0.001305 | 0.001321 | 0.001143 |
| row_test.test | RUN | 0.366872 | 1.356781 | 1.622152 | 0.001185 | 0.001355 | 0.001366 |
| row_mat_test.test | RUN | 0.243224 | 0.604445 | 0.725847 | 0.001416 | 0.001322 | 0.001302 |
| transpose_test.test | RUN | 0.282086 | 0.940336 | 1.021821 | 0.001238 | 0.001228 | 0.001163 |
| translation_test.test | RUN | 0.229845 | 0.587068 | 0.754956 | 0.001137 | 0.001208 | 0.001181 |
| translation_mat_test.test | RUN | 0.245607 | 0.581832 | 0.821859 | 0.000988 | 0.001167 | 0.001309 |
| swizzle_const_fail.test | COMPILE_FAIL | 0.083155 | 0.170019 | 0.226840 | — | — | — |
| swizzle2_test2.test | RUN | 0.100900 | 0.249399 | 0.302652 | 0.001297 | 0.001301 | 0.001258 |
| swizzle2_test3.test | RUN | 0.104834 | 0.247308 | 0.304519 | 0.001053 | 0.001240 | 0.001169 |
| swizzle2_test4.test | RUN | 0.100571 | 0.254379 | 0.299892 | 0.001208 | 0.001234 | 0.001144 |
| swizzle2_test.test | RUN | 0.326821 | 0.698815 | 0.970604 | 0.001115 | 0.001272 | 0.001363 |
| swizzle3_test2.test | RUN | 0.116045 | 0.271918 | 0.335664 | 0.001297 | 0.001143 | 0.001200 |
| swizzle3_test3.test | RUN | 0.114028 | 0.271126 | 0.340652 | 0.001287 | 0.001116 | 0.001213 |
| swizzle3_test4.test | RUN | 0.115264 | 0.272416 | 0.331939 | 0.001160 | 0.001200 | 0.001202 |
| swizzle3_test.test | RUN | 0.318831 | 0.705892 | 0.969186 | 0.001241 | 0.001134 | 0.001426 |
| swizzle4_test2.test | RUN | 0.187679 | 0.380062 | 0.549033 | 0.001458 | 0.001320 | 0.001188 |
| swizzle4_test3.test | RUN | 0.190736 | 0.392583 | 0.546952 | 0.001323 | 0.001145 | 0.001286 |
| swizzle4_test4.test | RUN | 0.190630 | 0.388305 | 0.536320 | 0.001080 | 0.001133 | 0.001266 |
| swizzle4_test.test | RUN | 0.338717 | 0.770530 | 1.026727 | 0.001157 | 0.001226 | 0.001164 |
| deduce_scalar_test.test | COMPILE | 0.017230 | 0.038769 | 0.053417 | — | — | — |
| deduce_scalar_mq_test.test | RUN | 0.125722 | 0.295613 | 0.360746 | 0.001375 | 0.001327 | 0.001133 |
| deduce_scalar_mv_test.test | RUN | 0.153490 | 0.333960 | 0.439444 | 0.001294 | 0.001235 | 0.001142 |
| deduce_scalar_fail.test | COMPILE_FAIL | 0.013619 | 0.023837 | 0.043434 | — | — | — |
| deduce_mat_test.test | COMPILE | 0.015236 | 0.032404 | 0.046358 | — | — | — |
| deduce_quat_test.test | COMPILE | 0.015113 | 0.031851 | 0.047926 | — | — | — |
| deduce_vec_test.test | COMPILE | 0.015680 | 0.030538 | 0.046547 | — | — | — |
| interop_test.test | RUN | 0.155611 | 0.435657 | 0.592241 | 0.000405 | 0.000563 | 0.000832 |
| transform_test.test | RUN | 0.297454 | 0.608927 | 0.893934 | 0.001013 | 0.000853 | 0.000969 |
| projection_test.test | RUN | 0.205299 | 0.491081 | 0.621758 | 0.000996 | 0.000934 | 0.000893 |
| scalar_traits_test.test | COMPILE | 0.015969 | 0.033863 | 0.049782 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.973× | 0.976×, 0.970× | 0.991× |
| clang | 1.019× | 1.022×, 1.015× | 1.014× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| access_m_test.test | 10 | 0.000821s | 0.000811s | 0.000800s | byte equality observed |
| access_q_test.test | 10 | 0.000815s | 0.000816s | 0.000809s | byte equality observed |
| access_v_test.test | 10 | 0.000806s | 0.000814s | 0.000823s | byte equality observed |
| assign_test.test | 10 | 0.000808s | 0.000818s | 0.000807s | byte equality observed |
| cmp_mm_test.test | 10 | 0.000841s | 0.000798s | 0.000844s | byte equality observed |
| cmp_qq_test.test | 10 | 0.000848s | 0.000802s | 0.000849s | byte equality observed |
| cmp_vv_test.test | 10 | 0.000818s | 0.000792s | 0.000805s | byte equality observed |
| col_mat_test.test | 10 | 0.000809s | 0.000828s | 0.000817s | byte equality observed |
| col_test.test | 10 | 0.000821s | 0.000814s | 0.000825s | byte equality observed |
| conjugate_test.test | 10 | 0.000797s | 0.000800s | 0.000812s | byte equality observed |
| convert_to_test.test | 10 | 0.000818s | 0.000839s | 0.000820s | byte equality observed |
| cross_test.test | 10 | 0.000820s | 0.000795s | 0.000831s | byte equality observed |
| deduce_scalar_mq_test.test | 10 | 0.000821s | 0.000799s | 0.000833s | byte equality observed |
| deduce_scalar_mv_test.test | 10 | 0.000801s | 0.000822s | 0.000831s | byte equality observed |
| del_col_test.test | 10 | 0.000827s | 0.000800s | 0.000829s | byte equality observed |
| del_row_col_test.test | 10 | 0.000822s | 0.000828s | 0.000851s | byte equality observed |
| del_row_test.test | 10 | 0.000817s | 0.000828s | 0.000849s | byte equality observed |
| determinant_test.test | 10 | 0.000828s | 0.000848s | 0.000857s | byte equality observed |
| diag_mat_test.test | 10 | 0.000806s | 0.000816s | 0.000867s | byte equality observed |
| diag_test.test | 10 | 0.000810s | 0.000797s | 0.000819s | byte equality observed |
| div_eq_ms_test.test | 10 | 0.000808s | 0.000840s | 0.000807s | byte equality observed |
| div_eq_qs_test.test | 10 | 0.000794s | 0.000817s | 0.000806s | byte equality observed |
| div_eq_vs_test.test | 10 | 0.000809s | 0.000796s | 0.000835s | byte equality observed |
| div_ms_test.test | 10 | 0.000812s | 0.000822s | 0.000828s | byte equality observed |
| div_qs_test.test | 10 | 0.000828s | 0.000784s | 0.000832s | byte equality observed |
| div_vs_test.test | 10 | 0.000812s | 0.000804s | 0.000837s | byte equality observed |
| dot_qq_test.test | 10 | 0.000837s | 0.000832s | 0.000844s | byte equality observed |
| dot_vv_test.test | 10 | 0.000822s | 0.000830s | 0.000843s | byte equality observed |
| eq_mm_test.test | 10 | 0.000836s | 0.000822s | 0.000831s | byte equality observed |
| eq_qq_test.test | 10 | 0.000818s | 0.000815s | 0.000816s | byte equality observed |
| eq_vv_test.test | 10 | 0.000829s | 0.000823s | 0.000811s | byte equality observed |
| identity_mat_test.test | 10 | 0.000844s | 0.000813s | 0.000797s | byte equality observed |
| identity_quat_test.test | 10 | 0.000843s | 0.000792s | 0.000843s | byte equality observed |
| interop_test.test | 10 | 0.000371s | 0.000369s | 0.000812s | byte equality observed |
| inverse_m_test.test | 10 | 0.000843s | 0.000828s | 0.000839s | byte equality observed |
| inverse_q_test.test | 10 | 0.000795s | 0.000798s | 0.000834s | byte equality observed |
| mag_q_test.test | 10 | 0.000817s | 0.000785s | 0.000820s | byte equality observed |
| mag_sqr_q_test.test | 10 | 0.000813s | 0.000813s | 0.000817s | byte equality observed |
| mag_sqr_v_test.test | 10 | 0.000810s | 0.000821s | 0.000819s | byte equality observed |
| mag_v_test.test | 10 | 0.000812s | 0.000816s | 0.000818s | byte equality observed |
| mat_index_test.test | 10 | 0.000831s | 0.000783s | 0.000861s | byte equality observed |
| mat_traits_array_test.test | 10 | 0.000841s | 0.000800s | 0.000807s | byte equality observed |
| mat_traits_std_array_test.test | 10 | 0.000807s | 0.000794s | 0.000803s | byte equality observed |
| math_test.test | 10 | 0.001217s | 0.001173s | 0.001086s | byte equality observed |
| minus_eq_mm_test.test | 10 | 0.000823s | 0.000808s | 0.000797s | byte equality observed |
| minus_eq_qq_test.test | 10 | 0.000803s | 0.000800s | 0.000828s | byte equality observed |
| minus_eq_vv_test.test | 10 | 0.000818s | 0.000821s | 0.000805s | byte equality observed |
| minus_m_test.test | 10 | 0.000822s | 0.000813s | 0.000793s | byte equality observed |
| minus_mm_test.test | 10 | 0.000850s | 0.000797s | 0.000806s | byte equality observed |
| minus_q_test.test | 10 | 0.000839s | 0.000794s | 0.000802s | byte equality observed |
| minus_qq_test.test | 10 | 0.000824s | 0.000808s | 0.000840s | byte equality observed |
| minus_v_test.test | 10 | 0.000808s | 0.000789s | 0.000836s | byte equality observed |
| minus_vv_test.test | 10 | 0.000818s | 0.000815s | 0.000838s | byte equality observed |
| mul_eq_mm_test.test | 10 | 0.000801s | 0.000796s | 0.000821s | byte equality observed |
| mul_eq_ms_test.test | 10 | 0.000804s | 0.000819s | 0.000817s | byte equality observed |
| mul_eq_qq_test.test | 10 | 0.000831s | 0.000830s | 0.000827s | byte equality observed |
| mul_eq_qs_test.test | 10 | 0.000835s | 0.000814s | 0.000794s | byte equality observed |
| mul_eq_vs_test.test | 10 | 0.000816s | 0.000841s | 0.000812s | byte equality observed |
| mul_mm_test.test | 10 | 0.000833s | 0.000825s | 0.000818s | byte equality observed |
| mul_ms_test.test | 10 | 0.000827s | 0.000831s | 0.000830s | byte equality observed |
| mul_mv_test.test | 10 | 0.000816s | 0.000822s | 0.000819s | byte equality observed |
| mul_qq_test.test | 10 | 0.000819s | 0.000835s | 0.000832s | byte equality observed |
| mul_qs_test.test | 10 | 0.000818s | 0.000817s | 0.000792s | byte equality observed |
| mul_qv_test.test | 10 | 0.000838s | 0.000830s | 0.000851s | byte equality observed |
| mul_sm_test.test | 10 | 0.000819s | 0.000783s | 0.000797s | byte equality observed |
| mul_sv_test.test | 10 | 0.000811s | 0.000798s | 0.000814s | byte equality observed |
| mul_vm_test.test | 10 | 0.000832s | 0.000795s | 0.000807s | byte equality observed |
| mul_vs_test.test | 10 | 0.000799s | 0.000820s | 0.000801s | byte equality observed |
| neg_col_test.test | 10 | 0.000834s | 0.000804s | 0.000799s | byte equality observed |
| neg_row_test.test | 10 | 0.000814s | 0.000798s | 0.000810s | byte equality observed |
| normalize_q_test.test | 10 | 0.000828s | 0.000790s | 0.000805s | byte equality observed |
| normalize_v_test.test | 10 | 0.000818s | 0.000804s | 0.000837s | byte equality observed |
| plus_eq_mm_test.test | 10 | 0.000815s | 0.000790s | 0.000833s | byte equality observed |
| plus_eq_qq_test.test | 10 | 0.000793s | 0.000802s | 0.000804s | byte equality observed |
| plus_eq_vv_test.test | 10 | 0.000817s | 0.000796s | 0.000841s | byte equality observed |
| plus_mm_test.test | 10 | 0.000832s | 0.000820s | 0.000845s | byte equality observed |
| plus_qq_test.test | 10 | 0.000806s | 0.000809s | 0.000837s | byte equality observed |
| plus_vv_test.test | 10 | 0.000808s | 0.000795s | 0.000820s | byte equality observed |
| projection_test.test | 10 | 0.000830s | 0.000799s | 0.000857s | byte equality observed |
| quat_traits_array_test.test | 10 | 0.000804s | 0.000814s | 0.000823s | byte equality observed |
| quat_traits_std_array_test.test | 10 | 0.000777s | 0.000793s | 0.000776s | byte equality observed |
| rot_mat_test.test | 1 | 0.023646s | 0.022514s | 0.026575s | byte equality observed |
| rot_quat_test.test | 10 | 0.000744s | 0.000741s | 0.000760s | byte equality observed |
| rotx_mat_test.test | 10 | 0.000764s | 0.000734s | 0.000765s | byte equality observed |
| rotx_quat_test.test | 10 | 0.000816s | 0.000813s | 0.000821s | byte equality observed |
| roty_mat_test.test | 10 | 0.000841s | 0.000829s | 0.000840s | byte equality observed |
| roty_quat_test.test | 10 | 0.000835s | 0.000832s | 0.000828s | byte equality observed |
| rotz_mat_test.test | 10 | 0.000868s | 0.000847s | 0.000840s | byte equality observed |
| rotz_quat_test.test | 10 | 0.000844s | 0.000815s | 0.000833s | byte equality observed |
| row_mat_test.test | 10 | 0.000839s | 0.000803s | 0.000797s | byte equality observed |
| row_test.test | 10 | 0.000823s | 0.000831s | 0.000814s | byte equality observed |
| scalar_cast_m_test.test | 10 | 0.000826s | 0.000832s | 0.000844s | byte equality observed |
| scalar_cast_q_test.test | 10 | 0.000808s | 0.000796s | 0.000834s | byte equality observed |
| scalar_cast_v_test.test | 10 | 0.000801s | 0.000804s | 0.000821s | byte equality observed |
| slerp_test.test | 2 | 0.011011s | 0.009297s | 0.009929s | byte equality observed |
| swap_cols_test.test | 10 | 0.000774s | 0.000742s | 0.000746s | byte equality observed |
| swap_rows_test.test | 10 | 0.000758s | 0.000778s | 0.000753s | byte equality observed |
| swizzle2_test.test | 10 | 0.000826s | 0.000823s | 0.000819s | byte equality observed |
| swizzle2_test2.test | 10 | 0.000815s | 0.000816s | 0.000795s | byte equality observed |
| swizzle2_test3.test | 10 | 0.000821s | 0.000799s | 0.000831s | byte equality observed |
| swizzle2_test4.test | 10 | 0.000817s | 0.000807s | 0.000822s | byte equality observed |
| swizzle3_test.test | 10 | 0.000815s | 0.000824s | 0.000832s | byte equality observed |
| swizzle3_test2.test | 10 | 0.000828s | 0.000819s | 0.000807s | byte equality observed |
| swizzle3_test3.test | 10 | 0.000825s | 0.000808s | 0.000835s | byte equality observed |
| swizzle3_test4.test | 10 | 0.000830s | 0.000807s | 0.000839s | byte equality observed |
| swizzle4_test.test | 10 | 0.000818s | 0.000818s | 0.000833s | byte equality observed |
| swizzle4_test2.test | 10 | 0.000810s | 0.000811s | 0.000823s | byte equality observed |
| swizzle4_test3.test | 10 | 0.000841s | 0.000801s | 0.000810s | byte equality observed |
| swizzle4_test4.test | 10 | 0.000824s | 0.000828s | 0.000813s | byte equality observed |
| to_string_test.test | 10 | 0.000840s | 0.000826s | 0.000851s | byte equality observed |
| transform_test.test | 10 | 0.000826s | 0.000815s | 0.000804s | byte equality observed |
| translation_mat_test.test | 10 | 0.000804s | 0.000790s | 0.000809s | byte equality observed |
| translation_test.test | 10 | 0.000810s | 0.000798s | 0.000785s | byte equality observed |
| transpose_test.test | 10 | 0.000821s | 0.000821s | 0.000829s | byte equality observed |
| vec_index_test.test | 10 | 0.000826s | 0.000829s | 0.000833s | byte equality observed |
| vec_register_test.test | 10 | 0.000831s | 0.000791s | 0.000837s | byte equality observed |
| vec_traits_array_test.test | 10 | 0.000813s | 0.000817s | 0.000824s | byte equality observed |
| vec_traits_gnuc_test.test | 10 | 0.000818s | 0.000815s | 0.000831s | byte equality observed |
| vec_traits_std_array_test.test | 10 | 0.000840s | 0.000804s | 0.000855s | byte equality observed |
| zero_mat_test.test | 10 | 0.000809s | 0.000814s | 0.000817s | byte equality observed |
| zero_quat_test.test | 10 | 0.000833s | 0.000819s | 0.000808s | byte equality observed |
| zero_vec_test.test | 10 | 0.000815s | 0.000788s | 0.000826s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
