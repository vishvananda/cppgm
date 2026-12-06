# libs/qvm/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| math_test.test | RUN | 0.192815 | 0.562897 | 0.588464 | 0.001810 | 0.001634 | 0.001594 |
| mat_traits_array_test.test | RUN | 0.150454 | 0.561485 | 0.458108 | 0.001260 | 0.001201 | 0.001120 |
| mat_traits_std_array_test.test | RUN | 0.150142 | 0.429235 | 0.462527 | 0.001318 | 0.001372 | 0.001113 |
| vec_traits_array_test.test | RUN | 0.130007 | 0.431881 | 0.392652 | 0.001306 | 0.001427 | 0.001193 |
| vec_traits_gnuc_test.test | RUN | 0.237606 | 0.517199 | 0.750177 | 0.001263 | 0.001457 | 0.001385 |
| vec_traits_std_array_test.test | RUN | 0.130661 | 0.334818 | 0.390732 | 0.001586 | 0.001416 | 0.001139 |
| quat_traits_array_test.test | RUN | 0.128433 | 0.456336 | 0.384914 | 0.001385 | 0.001220 | 0.001163 |
| quat_traits_std_array_test.test | RUN | 0.129461 | 0.335913 | 0.390739 | 0.000879 | 0.001305 | 0.001254 |
| access_m_test.test | RUN | 0.208338 | 0.802083 | 0.885347 | 0.001396 | 0.001316 | 0.001185 |
| access_m_fail1.test | COMPILE_FAIL | 0.020052 | 0.034890 | 0.058162 | — | — | — |
| access_m_fail2.test | COMPILE_FAIL | 0.019574 | 0.032734 | 0.053245 | — | — | — |
| access_q_test.test | RUN | 0.173036 | 0.417224 | 0.528383 | 0.001239 | 0.001157 | 0.001257 |
| access_q_fail.test | COMPILE_FAIL | 0.015594 | 0.023508 | 0.048499 | — | — | — |
| access_v_test.test | RUN | 0.171617 | 0.424876 | 0.523434 | 0.001205 | 0.001311 | 0.001249 |
| access_v_fail1.test | COMPILE_FAIL | 0.014228 | 0.023576 | 0.042076 | — | — | — |
| access_v_fail2.test | COMPILE_FAIL | 0.014376 | 0.025004 | 0.042961 | — | — | — |
| assign_test.test | RUN | 0.260401 | 0.690090 | 0.947558 | 0.001621 | 0.001246 | 0.001366 |
| to_string_test.test | RUN | 0.313800 | 1.156916 | 5.591389 | 0.000925 | 0.001358 | 0.001308 |
| cmp_vv_test.test | RUN | 0.213559 | 0.548502 | 0.627641 | 0.001198 | 0.001386 | 0.001145 |
| cross_test.test | RUN | 0.210054 | 0.508865 | 0.628232 | 0.001248 | 0.001421 | 0.001206 |
| div_eq_vs_test.test | RUN | 0.199095 | 0.461220 | 0.617748 | 0.001458 | 0.001359 | 0.001238 |
| div_vs_test.test | RUN | 0.206164 | 0.584139 | 0.644744 | 0.001334 | 0.001283 | 0.001330 |
| dot_vv_test.test | RUN | 0.198086 | 0.508553 | 0.602120 | 0.001157 | 0.001304 | 0.001219 |
| eq_vv_test.test | RUN | 0.223885 | 0.581194 | 0.678645 | 0.001077 | 0.001394 | 0.001369 |
| mag_v_test.test | RUN | 0.198357 | 0.471120 | 0.586908 | 0.001466 | 0.001291 | 0.001179 |
| mag_sqr_v_test.test | RUN | 0.196194 | 0.472724 | 0.566766 | 0.001188 | 0.001223 | 0.001086 |
| minus_v_test.test | RUN | 0.201382 | 0.547397 | 0.625168 | 0.001279 | 0.001280 | 0.001268 |
| minus_eq_vv_test.test | RUN | 0.201162 | 0.534496 | 0.620553 | 0.001228 | 0.001402 | 0.001179 |
| minus_vv_test.test | RUN | 0.210158 | 0.606569 | 0.653959 | 0.001502 | 0.001345 | 0.001218 |
| mul_eq_vs_test.test | RUN | 0.198660 | 0.460061 | 0.619827 | 0.001256 | 0.001351 | 0.001271 |
| mul_vs_test.test | RUN | 0.208138 | 0.578172 | 0.650837 | 0.001164 | 0.001445 | 0.001274 |
| mul_sv_test.test | RUN | 0.207163 | 0.584135 | 0.655534 | 0.001012 | 0.001335 | 0.001209 |
| mul_vm_test.test | RUN | 0.293556 | 1.043875 | 1.023691 | 0.001192 | 0.001249 | 0.001261 |
| normalize_v_test.test | RUN | 0.216576 | 0.710440 | 0.634518 | 0.001099 | 0.001565 | 0.001237 |
| plus_eq_vv_test.test | RUN | 0.200595 | 0.533218 | 0.618223 | 0.001238 | 0.001276 | 0.001138 |
| plus_vv_test.test | RUN | 0.207354 | 0.581564 | 0.641717 | 0.001028 | 0.001418 | 0.001374 |
| scalar_cast_v_test.test | RUN | 0.192062 | 0.423746 | 0.559403 | 0.001179 | 0.001431 | 0.001256 |
| vec_index_test.test | RUN | 0.170628 | 0.439894 | 0.512599 | 0.001290 | 0.001327 | 0.001280 |
| vec_register_test.test | RUN | 0.109660 | 0.393870 | 0.373248 | 0.001571 | 0.001304 | 0.001398 |
| cmp_mm_test.test | RUN | 0.356263 | 1.276476 | 1.348893 | 0.001498 | 0.001492 | 0.001402 |
| determinant_test.test | RUN | 0.238666 | 0.639383 | 0.723219 | 0.001249 | 0.001427 | 0.001456 |
| div_eq_ms_test.test | RUN | 0.236176 | 0.588044 | 0.833907 | 0.001243 | 0.001340 | 0.001448 |
| div_ms_test.test | RUN | 0.275295 | 0.955342 | 1.016805 | 0.001155 | 0.001261 | 0.001353 |
| eq_mm_test.test | RUN | 0.343277 | 1.148606 | 1.311966 | 0.001246 | 0.001442 | 0.001193 |
| minus_m_test.test | RUN | 0.272754 | 0.916074 | 0.956777 | 0.001253 | 0.001355 | 0.001232 |
| minus_eq_mm_test.test | RUN | 0.269450 | 0.874388 | 0.899285 | 0.001211 | 0.001243 | 0.001392 |
| minus_mm_test.test | RUN | 0.292059 | 1.112604 | 1.058193 | 0.001280 | 0.001473 | 0.001329 |
| mul_eq_mm_test.test | RUN | 0.245057 | 0.812945 | 0.797043 | 0.001376 | 0.001216 | 0.001314 |
| mul_eq_ms_test.test | RUN | 0.237950 | 0.584775 | 0.825587 | 0.001211 | 0.000887 | 0.001332 |
| mul_mm_test.test | RUN | 0.347409 | 1.835544 | 1.345716 | 0.001254 | 0.001304 | 0.001192 |
| mul_ms_test.test | RUN | 0.283485 | 0.961031 | 1.020487 | 0.001322 | 0.001205 | 0.001196 |
| mul_sm_test.test | RUN | 0.286742 | 0.944409 | 1.020394 | 0.001285 | 0.001419 | 0.001331 |
| mul_mv_test.test | RUN | 0.292175 | 1.015351 | 1.032320 | 0.001248 | 0.001224 | 0.001215 |
| inverse_m_test.test | RUN | 0.386283 | 1.898145 | 1.461630 | 0.001428 | 0.001464 | 0.001197 |
| plus_eq_mm_test.test | RUN | 0.269299 | 0.869528 | 0.903666 | 0.001164 | 0.001260 | 0.001360 |
| plus_mm_test.test | RUN | 0.295669 | 1.105182 | 1.060790 | 0.001133 | 0.001388 | 0.001253 |
| scalar_cast_m_test.test | RUN | 0.227408 | 0.487975 | 0.655077 | 0.001218 | 0.001323 | 0.001219 |
| mat_index_test.test | RUN | 0.177693 | 0.476125 | 0.578029 | 0.001322 | 0.001200 | 0.001214 |
| cmp_qq_test.test | RUN | 0.198499 | 0.432015 | 0.544759 | 0.001274 | 0.001402 | 0.001271 |
| conjugate_test.test | RUN | 0.195446 | 0.450116 | 0.568341 | 0.001528 | 0.001425 | 0.001236 |
| normalize_q_test.test | RUN | 0.198641 | 0.500543 | 0.587382 | 0.001215 | 0.001271 | 0.001310 |
| div_eq_qs_test.test | RUN | 0.193232 | 0.425604 | 0.560688 | 0.001259 | 0.001252 | 0.001305 |
| div_qs_test.test | RUN | 0.201248 | 0.458710 | 0.567916 | 0.001316 | 0.001288 | 0.001358 |
| dot_qq_test.test | RUN | 0.194680 | 0.442623 | 0.576667 | 0.001414 | 0.001276 | 0.001079 |
| eq_qq_test.test | RUN | 0.202628 | 0.466400 | 0.577877 | 0.001418 | 0.001386 | 0.001312 |
| inverse_q_test.test | RUN | 0.240472 | 0.611267 | 0.725541 | 0.001187 | 0.001222 | 0.001238 |
| mag_q_test.test | RUN | 0.197776 | 0.446251 | 0.566135 | 0.001261 | 0.001460 | 0.001380 |
| mag_sqr_q_test.test | RUN | 0.196914 | 0.447281 | 0.560721 | 0.001492 | 0.001276 | 0.001342 |
| minus_q_test.test | RUN | 0.196497 | 0.446453 | 0.568950 | 0.001496 | 0.001225 | 0.001347 |
| minus_eq_qq_test.test | RUN | 0.198696 | 0.453046 | 0.578566 | 0.001166 | 0.001199 | 0.001293 |
| minus_qq_test.test | RUN | 0.197693 | 0.459791 | 0.584681 | 0.001421 | 0.001392 | 0.001282 |
| mul_eq_qs_test.test | RUN | 0.195452 | 0.430528 | 0.561451 | 0.001241 | 0.001181 | 0.001224 |
| mul_qs_test.test | RUN | 0.195521 | 0.454439 | 0.567547 | 0.001263 | 0.001434 | 0.001106 |
| mul_qv_test.test | RUN | 0.245069 | 0.621723 | 0.741807 | 0.001316 | 0.001340 | 0.001224 |
| mul_qq_test.test | RUN | 0.238128 | 0.623716 | 0.720239 | 0.001336 | 0.001321 | 0.001249 |
| mul_eq_qq_test.test | RUN | 0.233343 | 0.635936 | 0.709629 | 0.001293 | 0.001451 | 0.001229 |
| plus_eq_qq_test.test | RUN | 0.193533 | 0.454460 | 0.564386 | 0.001178 | 0.001504 | 0.001165 |
| plus_qq_test.test | RUN | 0.196043 | 0.462108 | 0.546207 | 0.001333 | 0.001426 | 0.001142 |
| scalar_cast_q_test.test | RUN | 0.194168 | 0.431636 | 0.531994 | 0.001392 | 0.001271 | 0.001161 |
| slerp_test.test | RUN | 0.217202 | 0.889945 | 0.684228 | 0.015152 | 0.012787 | 0.013270 |
| convert_to_test.test | RUN | 0.288485 | 0.812945 | 1.063077 | 0.001253 | 0.001232 | 0.001155 |
| rot_mat_test.test | RUN | 0.490156 | 3.785115 | 3.316118 | 0.032972 | 0.028853 | 0.033360 |
| rot_quat_test.test | RUN | 0.244202 | 0.747594 | 0.740550 | 0.001371 | 0.001254 | 0.001368 |
| rotx_mat_test.test | RUN | 0.281664 | 0.983574 | 0.968216 | 0.001398 | 0.001327 | 0.001274 |
| rotx_quat_test.test | RUN | 0.238531 | 0.634983 | 0.696850 | 0.001336 | 0.001249 | 0.001261 |
| roty_mat_test.test | RUN | 0.279746 | 0.967990 | 0.972495 | 0.001372 | 0.001255 | 0.001273 |
| roty_quat_test.test | RUN | 0.234084 | 0.631711 | 0.652547 | 0.001401 | 0.001334 | 0.001354 |
| rotz_mat_test.test | RUN | 0.286923 | 1.126253 | 1.025622 | 0.001222 | 0.001211 | 0.001395 |
| rotz_quat_test.test | RUN | 0.234846 | 0.618183 | 0.690702 | 0.001428 | 0.001451 | 0.001101 |
| zero_vec_test.test | RUN | 0.203193 | 0.540976 | 0.585824 | 0.001469 | 0.001243 | 0.001209 |
| zero_mat_test.test | RUN | 0.252497 | 0.903866 | 0.855981 | 0.001504 | 0.001239 | 0.001223 |
| zero_quat_test.test | RUN | 0.192717 | 0.448949 | 0.546617 | 0.001398 | 0.001262 | 0.001251 |
| identity_mat_test.test | RUN | 0.228861 | 0.661372 | 0.718530 | 0.001344 | 0.001412 | 0.000952 |
| identity_quat_test.test | RUN | 0.198619 | 0.434693 | 0.557091 | 0.001382 | 0.001476 | 0.001223 |
| col_test.test | RUN | 0.374061 | 1.402778 | 1.625182 | 0.001276 | 0.001248 | 0.001250 |
| col_mat_test.test | RUN | 0.242242 | 0.609911 | 0.746804 | 0.001552 | 0.001356 | 0.001337 |
| neg_col_test.test | RUN | 0.272393 | 0.878625 | 0.974786 | 0.001232 | 0.001408 | 0.001212 |
| neg_row_test.test | RUN | 0.282972 | 0.885226 | 0.970341 | 0.001365 | 0.001340 | 0.001212 |
| del_col_test.test | RUN | 0.297312 | 0.966032 | 0.998518 | 0.001517 | 0.001267 | 0.001371 |
| del_row_test.test | RUN | 0.289914 | 0.958432 | 1.014952 | 0.001369 | 0.001445 | 0.001289 |
| del_row_col_test.test | RUN | 0.410269 | 1.799981 | 1.845669 | 0.001327 | 0.001466 | 0.001098 |
| swap_cols_test.test | RUN | 0.517374 | 2.400255 | 2.289090 | 0.001446 | 0.001210 | 0.001278 |
| swap_rows_test.test | RUN | 0.577079 | 2.511302 | 2.271690 | 0.001511 | 0.001389 | 0.001341 |
| diag_test.test | RUN | 0.255058 | 0.644386 | 0.847333 | 0.001253 | 0.001382 | 0.001351 |
| diag_mat_test.test | RUN | 0.248192 | 0.639645 | 0.794404 | 0.001347 | 0.001470 | 0.001297 |
| row_test.test | RUN | 0.379381 | 1.404623 | 1.636947 | 0.001265 | 0.001493 | 0.001202 |
| row_mat_test.test | RUN | 0.240909 | 0.623809 | 0.736026 | 0.001502 | 0.001307 | 0.001339 |
| transpose_test.test | RUN | 0.286031 | 0.925664 | 1.029275 | 0.001322 | 0.001233 | 0.001228 |
| translation_test.test | RUN | 0.235144 | 0.588673 | 0.760663 | 0.001149 | 0.001283 | 0.001217 |
| translation_mat_test.test | RUN | 0.253021 | 0.592326 | 0.819183 | 0.001129 | 0.001178 | 0.001194 |
| swizzle_const_fail.test | COMPILE_FAIL | 0.088187 | 0.172754 | 0.216033 | — | — | — |
| swizzle2_test2.test | RUN | 0.105331 | 0.258805 | 0.316371 | 0.001178 | 0.001315 | 0.001262 |
| swizzle2_test3.test | RUN | 0.101679 | 0.253008 | 0.308446 | 0.001226 | 0.001176 | 0.001117 |
| swizzle2_test4.test | RUN | 0.104895 | 0.252300 | 0.310093 | 0.001151 | 0.001239 | 0.001214 |
| swizzle2_test.test | RUN | 0.336988 | 0.694734 | 0.967027 | 0.001322 | 0.001206 | 0.001231 |
| swizzle3_test2.test | RUN | 0.116098 | 0.275933 | 0.338677 | 0.001243 | 0.001196 | 0.001481 |
| swizzle3_test3.test | RUN | 0.115587 | 0.272868 | 0.340068 | 0.001125 | 0.001191 | 0.001075 |
| swizzle3_test4.test | RUN | 0.115062 | 0.277426 | 0.338909 | 0.001097 | 0.001398 | 0.001210 |
| swizzle3_test.test | RUN | 0.327093 | 0.722321 | 0.992515 | 0.001268 | 0.001129 | 0.001255 |
| swizzle4_test2.test | RUN | 0.192075 | 0.391714 | 0.543830 | 0.001514 | 0.001292 | 0.001262 |
| swizzle4_test3.test | RUN | 0.191650 | 0.390892 | 0.553300 | 0.001308 | 0.001329 | 0.001131 |
| swizzle4_test4.test | RUN | 0.192158 | 0.391450 | 0.532343 | 0.001179 | 0.001286 | 0.001376 |
| swizzle4_test.test | RUN | 0.335714 | 0.765082 | 1.017057 | 0.001286 | 0.001171 | 0.001278 |
| deduce_scalar_test.test | COMPILE | 0.017433 | 0.037598 | 0.052765 | — | — | — |
| deduce_scalar_mq_test.test | RUN | 0.126452 | 0.297517 | 0.368164 | 0.001274 | 0.001249 | 0.001232 |
| deduce_scalar_mv_test.test | RUN | 0.148838 | 0.342470 | 0.444171 | 0.001120 | 0.001314 | 0.001290 |
| deduce_scalar_fail.test | COMPILE_FAIL | 0.013492 | 0.023944 | 0.042479 | — | — | — |
| deduce_mat_test.test | COMPILE | 0.014431 | 0.033155 | 0.049909 | — | — | — |
| deduce_quat_test.test | COMPILE | 0.015103 | 0.032028 | 0.048752 | — | — | — |
| deduce_vec_test.test | COMPILE | 0.015280 | 0.032686 | 0.048583 | — | — | — |
| interop_test.test | RUN | 0.155456 | 0.439373 | 0.630496 | 0.000477 | 0.000574 | 0.001319 |
| transform_test.test | RUN | 0.291031 | 0.617985 | 0.855695 | 0.000935 | 0.000967 | 0.000915 |
| projection_test.test | RUN | 0.186540 | 0.443506 | 0.567468 | 0.000925 | 0.000925 | 0.000939 |
| scalar_traits_test.test | COMPILE | 0.015481 | 0.033471 | 0.050023 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.978× | 0.980×, 0.977× | 1.004× |
| clang | 1.020× | 1.032×, 1.009× | 0.996× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| access_m_test.test | 10 | 0.000832s | 0.000826s | 0.000826s | byte equality observed |
| access_q_test.test | 10 | 0.000817s | 0.000807s | 0.000816s | byte equality observed |
| access_v_test.test | 10 | 0.000802s | 0.000813s | 0.000814s | byte equality observed |
| assign_test.test | 10 | 0.000830s | 0.000835s | 0.000832s | byte equality observed |
| cmp_mm_test.test | 10 | 0.000852s | 0.000832s | 0.000820s | byte equality observed |
| cmp_qq_test.test | 10 | 0.000836s | 0.000841s | 0.000851s | byte equality observed |
| cmp_vv_test.test | 10 | 0.000852s | 0.000822s | 0.000868s | byte equality observed |
| col_mat_test.test | 10 | 0.000838s | 0.000801s | 0.000837s | byte equality observed |
| col_test.test | 10 | 0.000843s | 0.000810s | 0.000824s | byte equality observed |
| conjugate_test.test | 10 | 0.000829s | 0.000813s | 0.000790s | byte equality observed |
| convert_to_test.test | 10 | 0.000843s | 0.000800s | 0.000825s | byte equality observed |
| cross_test.test | 10 | 0.000816s | 0.000833s | 0.000837s | byte equality observed |
| deduce_scalar_mq_test.test | 10 | 0.000833s | 0.000836s | 0.000826s | byte equality observed |
| deduce_scalar_mv_test.test | 10 | 0.000841s | 0.000828s | 0.000843s | byte equality observed |
| del_col_test.test | 10 | 0.000833s | 0.000822s | 0.000831s | byte equality observed |
| del_row_col_test.test | 10 | 0.000851s | 0.000822s | 0.000850s | byte equality observed |
| del_row_test.test | 10 | 0.000845s | 0.000830s | 0.000824s | byte equality observed |
| determinant_test.test | 10 | 0.000839s | 0.000837s | 0.000819s | byte equality observed |
| diag_mat_test.test | 10 | 0.000835s | 0.000821s | 0.000837s | byte equality observed |
| diag_test.test | 10 | 0.000834s | 0.000850s | 0.000890s | byte equality observed |
| div_eq_ms_test.test | 10 | 0.000817s | 0.000835s | 0.000830s | byte equality observed |
| div_eq_qs_test.test | 10 | 0.000825s | 0.000842s | 0.000827s | byte equality observed |
| div_eq_vs_test.test | 10 | 0.000812s | 0.000834s | 0.000840s | byte equality observed |
| div_ms_test.test | 10 | 0.000817s | 0.000821s | 0.000836s | byte equality observed |
| div_qs_test.test | 10 | 0.000807s | 0.000827s | 0.000817s | byte equality observed |
| div_vs_test.test | 10 | 0.000806s | 0.000788s | 0.000811s | byte equality observed |
| dot_qq_test.test | 10 | 0.000810s | 0.000834s | 0.000841s | byte equality observed |
| dot_vv_test.test | 10 | 0.000835s | 0.000845s | 0.000824s | byte equality observed |
| eq_mm_test.test | 10 | 0.000811s | 0.000861s | 0.000832s | byte equality observed |
| eq_qq_test.test | 10 | 0.000817s | 0.000804s | 0.000826s | byte equality observed |
| eq_vv_test.test | 10 | 0.000816s | 0.000803s | 0.000813s | byte equality observed |
| identity_mat_test.test | 10 | 0.000828s | 0.000838s | 0.000844s | byte equality observed |
| identity_quat_test.test | 10 | 0.000851s | 0.000819s | 0.000827s | byte equality observed |
| interop_test.test | 10 | 0.000370s | 0.000371s | 0.000815s | byte equality observed |
| inverse_m_test.test | 10 | 0.000865s | 0.000876s | 0.000850s | byte equality observed |
| inverse_q_test.test | 10 | 0.000827s | 0.000860s | 0.000825s | byte equality observed |
| mag_q_test.test | 10 | 0.000827s | 0.000791s | 0.000816s | byte equality observed |
| mag_sqr_q_test.test | 10 | 0.000814s | 0.000837s | 0.000858s | byte equality observed |
| mag_sqr_v_test.test | 10 | 0.000814s | 0.000806s | 0.000832s | byte equality observed |
| mag_v_test.test | 10 | 0.000835s | 0.000820s | 0.000814s | byte equality observed |
| mat_index_test.test | 10 | 0.000829s | 0.000837s | 0.000815s | byte equality observed |
| mat_traits_array_test.test | 10 | 0.000834s | 0.000831s | 0.000825s | byte equality observed |
| mat_traits_std_array_test.test | 10 | 0.000815s | 0.000802s | 0.000828s | byte equality observed |
| math_test.test | 10 | 0.001231s | 0.001195s | 0.001091s | byte equality observed |
| minus_eq_mm_test.test | 10 | 0.000818s | 0.000814s | 0.000821s | byte equality observed |
| minus_eq_qq_test.test | 10 | 0.000824s | 0.000823s | 0.000838s | byte equality observed |
| minus_eq_vv_test.test | 10 | 0.000828s | 0.000818s | 0.000822s | byte equality observed |
| minus_m_test.test | 10 | 0.000825s | 0.000809s | 0.000820s | byte equality observed |
| minus_mm_test.test | 10 | 0.000830s | 0.000821s | 0.000853s | byte equality observed |
| minus_q_test.test | 10 | 0.000805s | 0.000831s | 0.000850s | byte equality observed |
| minus_qq_test.test | 10 | 0.000832s | 0.000854s | 0.000836s | byte equality observed |
| minus_v_test.test | 10 | 0.000822s | 0.000824s | 0.000842s | byte equality observed |
| minus_vv_test.test | 10 | 0.000831s | 0.000811s | 0.000814s | byte equality observed |
| mul_eq_mm_test.test | 10 | 0.000836s | 0.000843s | 0.000823s | byte equality observed |
| mul_eq_ms_test.test | 10 | 0.000820s | 0.000852s | 0.000826s | byte equality observed |
| mul_eq_qq_test.test | 10 | 0.000824s | 0.000866s | 0.000853s | byte equality observed |
| mul_eq_qs_test.test | 10 | 0.000824s | 0.000847s | 0.000817s | byte equality observed |
| mul_eq_vs_test.test | 10 | 0.000828s | 0.000824s | 0.000829s | byte equality observed |
| mul_mm_test.test | 10 | 0.000834s | 0.000850s | 0.000798s | byte equality observed |
| mul_ms_test.test | 10 | 0.000830s | 0.000824s | 0.000826s | byte equality observed |
| mul_mv_test.test | 10 | 0.000809s | 0.000813s | 0.000816s | byte equality observed |
| mul_qq_test.test | 10 | 0.000837s | 0.000840s | 0.000838s | byte equality observed |
| mul_qs_test.test | 10 | 0.000815s | 0.000819s | 0.000856s | byte equality observed |
| mul_qv_test.test | 10 | 0.000841s | 0.000827s | 0.000828s | byte equality observed |
| mul_sm_test.test | 10 | 0.000821s | 0.000846s | 0.000828s | byte equality observed |
| mul_sv_test.test | 10 | 0.000816s | 0.000800s | 0.000819s | byte equality observed |
| mul_vm_test.test | 10 | 0.000849s | 0.000821s | 0.000852s | byte equality observed |
| mul_vs_test.test | 10 | 0.000824s | 0.000818s | 0.000833s | byte equality observed |
| neg_col_test.test | 10 | 0.000821s | 0.000843s | 0.000825s | byte equality observed |
| neg_row_test.test | 10 | 0.000809s | 0.000859s | 0.000810s | byte equality observed |
| normalize_q_test.test | 10 | 0.000824s | 0.000873s | 0.000819s | byte equality observed |
| normalize_v_test.test | 10 | 0.000833s | 0.000852s | 0.000833s | byte equality observed |
| plus_eq_mm_test.test | 10 | 0.000866s | 0.000874s | 0.000845s | byte equality observed |
| plus_eq_qq_test.test | 10 | 0.000835s | 0.000842s | 0.000818s | byte equality observed |
| plus_eq_vv_test.test | 10 | 0.000810s | 0.000802s | 0.000816s | byte equality observed |
| plus_mm_test.test | 10 | 0.000838s | 0.000807s | 0.000842s | byte equality observed |
| plus_qq_test.test | 10 | 0.000819s | 0.000808s | 0.000820s | byte equality observed |
| plus_vv_test.test | 10 | 0.000831s | 0.000818s | 0.000876s | byte equality observed |
| projection_test.test | 10 | 0.000841s | 0.000814s | 0.000861s | byte equality observed |
| quat_traits_array_test.test | 10 | 0.000835s | 0.000845s | 0.000846s | byte equality observed |
| quat_traits_std_array_test.test | 10 | 0.000804s | 0.000838s | 0.000780s | byte equality observed |
| rot_mat_test.test | 1 | 0.023067s | 0.021985s | 0.026765s | byte equality observed |
| rot_quat_test.test | 10 | 0.000772s | 0.000758s | 0.000768s | byte equality observed |
| rotx_mat_test.test | 10 | 0.000791s | 0.000793s | 0.000770s | byte equality observed |
| rotx_quat_test.test | 10 | 0.000836s | 0.000844s | 0.000808s | byte equality observed |
| roty_mat_test.test | 10 | 0.000852s | 0.000848s | 0.000829s | byte equality observed |
| roty_quat_test.test | 10 | 0.000853s | 0.000868s | 0.000857s | byte equality observed |
| rotz_mat_test.test | 10 | 0.000872s | 0.000849s | 0.000861s | byte equality observed |
| rotz_quat_test.test | 10 | 0.000846s | 0.000849s | 0.000852s | byte equality observed |
| row_mat_test.test | 10 | 0.000817s | 0.000832s | 0.000850s | byte equality observed |
| row_test.test | 10 | 0.000822s | 0.000838s | 0.000810s | byte equality observed |
| scalar_cast_m_test.test | 10 | 0.000831s | 0.000859s | 0.000821s | byte equality observed |
| scalar_cast_q_test.test | 10 | 0.000830s | 0.000860s | 0.000840s | byte equality observed |
| scalar_cast_v_test.test | 10 | 0.000812s | 0.000830s | 0.000824s | byte equality observed |
| slerp_test.test | 2 | 0.011038s | 0.009334s | 0.009758s | byte equality observed |
| swap_cols_test.test | 10 | 0.000761s | 0.000755s | 0.000764s | byte equality observed |
| swap_rows_test.test | 10 | 0.000776s | 0.000783s | 0.000763s | byte equality observed |
| swizzle2_test.test | 10 | 0.000813s | 0.000813s | 0.000838s | byte equality observed |
| swizzle2_test2.test | 10 | 0.000811s | 0.000849s | 0.000856s | byte equality observed |
| swizzle2_test3.test | 10 | 0.000821s | 0.000811s | 0.000832s | byte equality observed |
| swizzle2_test4.test | 10 | 0.000837s | 0.000820s | 0.000810s | byte equality observed |
| swizzle3_test.test | 10 | 0.000826s | 0.000807s | 0.000853s | byte equality observed |
| swizzle3_test2.test | 10 | 0.000835s | 0.000842s | 0.000844s | byte equality observed |
| swizzle3_test3.test | 10 | 0.000849s | 0.000800s | 0.000843s | byte equality observed |
| swizzle3_test4.test | 10 | 0.000846s | 0.000823s | 0.000843s | byte equality observed |
| swizzle4_test.test | 10 | 0.000825s | 0.000837s | 0.000860s | byte equality observed |
| swizzle4_test2.test | 10 | 0.000845s | 0.000806s | 0.000845s | byte equality observed |
| swizzle4_test3.test | 10 | 0.000829s | 0.000807s | 0.000854s | byte equality observed |
| swizzle4_test4.test | 10 | 0.000845s | 0.000822s | 0.000834s | byte equality observed |
| to_string_test.test | 10 | 0.000842s | 0.000824s | 0.000872s | byte equality observed |
| transform_test.test | 10 | 0.000840s | 0.000804s | 0.000825s | byte equality observed |
| translation_mat_test.test | 10 | 0.000791s | 0.000807s | 0.000810s | byte equality observed |
| translation_test.test | 10 | 0.000820s | 0.000809s | 0.000810s | byte equality observed |
| transpose_test.test | 10 | 0.000824s | 0.000844s | 0.000816s | byte equality observed |
| vec_index_test.test | 10 | 0.000821s | 0.000827s | 0.000830s | byte equality observed |
| vec_register_test.test | 10 | 0.000823s | 0.000843s | 0.000818s | byte equality observed |
| vec_traits_array_test.test | 10 | 0.000815s | 0.000823s | 0.000819s | byte equality observed |
| vec_traits_gnuc_test.test | 10 | 0.000829s | 0.000815s | 0.000842s | byte equality observed |
| vec_traits_std_array_test.test | 10 | 0.000837s | 0.000799s | 0.000818s | byte equality observed |
| zero_mat_test.test | 10 | 0.000856s | 0.000795s | 0.000804s | byte equality observed |
| zero_quat_test.test | 10 | 0.000841s | 0.000827s | 0.000816s | byte equality observed |
| zero_vec_test.test | 10 | 0.000818s | 0.000812s | 0.000833s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
