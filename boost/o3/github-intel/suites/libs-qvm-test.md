# libs/qvm/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| math_test.test | RUN | 0.195133 | 0.564962 | 0.587889 | 0.001748 | 0.001675 | 0.001628 |
| mat_traits_array_test.test | RUN | 0.151274 | 0.563384 | 0.477783 | 0.001442 | 0.000963 | 0.001174 |
| mat_traits_std_array_test.test | RUN | 0.151358 | 0.431520 | 0.486515 | 0.001439 | 0.001142 | 0.001459 |
| vec_traits_array_test.test | RUN | 0.132737 | 0.438180 | 0.392309 | 0.001354 | 0.001494 | 0.000901 |
| vec_traits_gnuc_test.test | RUN | 0.242428 | 0.513678 | 0.750374 | 0.001215 | 0.001468 | 0.001506 |
| vec_traits_std_array_test.test | RUN | 0.130432 | 0.337881 | 0.396299 | 0.001251 | 0.001246 | 0.001300 |
| quat_traits_array_test.test | RUN | 0.129206 | 0.452326 | 0.388784 | 0.001400 | 0.001286 | 0.001353 |
| quat_traits_std_array_test.test | RUN | 0.126085 | 0.338840 | 0.389133 | 0.001261 | 0.001485 | 0.001546 |
| access_m_test.test | RUN | 0.208984 | 0.806037 | 0.894593 | 0.001327 | 0.001240 | 0.001356 |
| access_m_fail1.test | COMPILE_FAIL | 0.020130 | 0.033837 | 0.054989 | — | — | — |
| access_m_fail2.test | COMPILE_FAIL | 0.020154 | 0.033147 | 0.061044 | — | — | — |
| access_q_test.test | RUN | 0.180270 | 0.412582 | 0.525235 | 0.001249 | 0.001296 | 0.001618 |
| access_q_fail.test | COMPILE_FAIL | 0.015462 | 0.026498 | 0.050142 | — | — | — |
| access_v_test.test | RUN | 0.176551 | 0.430405 | 0.527188 | 0.001208 | 0.001196 | 0.001391 |
| access_v_fail1.test | COMPILE_FAIL | 0.013742 | 0.025400 | 0.042518 | — | — | — |
| access_v_fail2.test | COMPILE_FAIL | 0.014070 | 0.025276 | 0.045458 | — | — | — |
| assign_test.test | RUN | 0.270592 | 0.687584 | 0.960146 | 0.001594 | 0.001348 | 0.001290 |
| to_string_test.test | RUN | 0.319175 | 1.169271 | 5.663362 | 0.001192 | 0.001358 | 0.001646 |
| cmp_vv_test.test | RUN | 0.216105 | 0.552312 | 0.641265 | 0.001248 | 0.001370 | 0.001306 |
| cross_test.test | RUN | 0.213089 | 0.509453 | 0.636181 | 0.001091 | 0.001403 | 0.001367 |
| div_eq_vs_test.test | RUN | 0.199530 | 0.477243 | 0.621084 | 0.001268 | 0.001423 | 0.001264 |
| div_vs_test.test | RUN | 0.207314 | 0.582077 | 0.667091 | 0.000937 | 0.001279 | 0.001296 |
| dot_vv_test.test | RUN | 0.197294 | 0.523690 | 0.615399 | 0.001250 | 0.001260 | 0.001525 |
| eq_vv_test.test | RUN | 0.225325 | 0.584577 | 0.670509 | 0.001101 | 0.001442 | 0.001421 |
| mag_v_test.test | RUN | 0.198099 | 0.486386 | 0.601526 | 0.001542 | 0.001083 | 0.001341 |
| mag_sqr_v_test.test | RUN | 0.197066 | 0.471281 | 0.600868 | 0.001408 | 0.001245 | 0.001174 |
| minus_v_test.test | RUN | 0.201400 | 0.560024 | 0.647695 | 0.001165 | 0.001270 | 0.001151 |
| minus_eq_vv_test.test | RUN | 0.201158 | 0.535734 | 0.633099 | 0.001193 | 0.001451 | 0.001100 |
| minus_vv_test.test | RUN | 0.210657 | 0.580768 | 0.641737 | 0.001411 | 0.001314 | 0.001335 |
| mul_eq_vs_test.test | RUN | 0.200934 | 0.461773 | 0.628486 | 0.001345 | 0.001304 | 0.001277 |
| mul_vs_test.test | RUN | 0.210450 | 0.582371 | 0.676416 | 0.001186 | 0.001303 | 0.001358 |
| mul_sv_test.test | RUN | 0.208906 | 0.574377 | 0.653677 | 0.001127 | 0.001419 | 0.001410 |
| mul_vm_test.test | RUN | 0.291334 | 1.027030 | 1.053569 | 0.001191 | 0.001570 | 0.001432 |
| normalize_v_test.test | RUN | 0.217082 | 0.715173 | 0.684940 | 0.001159 | 0.001346 | 0.001315 |
| plus_eq_vv_test.test | RUN | 0.200072 | 0.530758 | 0.599123 | 0.001553 | 0.001245 | 0.001373 |
| plus_vv_test.test | RUN | 0.209724 | 0.584510 | 0.656318 | 0.001250 | 0.001440 | 0.001073 |
| scalar_cast_v_test.test | RUN | 0.194998 | 0.430302 | 0.568996 | 0.001279 | 0.001226 | 0.001473 |
| vec_index_test.test | RUN | 0.172490 | 0.445884 | 0.521258 | 0.001236 | 0.001535 | 0.001335 |
| vec_register_test.test | RUN | 0.111306 | 0.392014 | 0.373419 | 0.001439 | 0.001284 | 0.001311 |
| cmp_mm_test.test | RUN | 0.357282 | 1.296463 | 1.366345 | 0.001406 | 0.001100 | 0.001403 |
| determinant_test.test | RUN | 0.231616 | 0.653981 | 0.731037 | 0.001362 | 0.001429 | 0.001341 |
| div_eq_ms_test.test | RUN | 0.239095 | 0.600671 | 0.837421 | 0.001247 | 0.001195 | 0.001542 |
| div_ms_test.test | RUN | 0.285183 | 0.973183 | 1.024313 | 0.001349 | 0.001195 | 0.001207 |
| eq_mm_test.test | RUN | 0.345935 | 1.188972 | 1.298433 | 0.001290 | 0.001356 | 0.001227 |
| minus_m_test.test | RUN | 0.274235 | 0.948313 | 0.971685 | 0.001198 | 0.001609 | 0.001339 |
| minus_eq_mm_test.test | RUN | 0.265062 | 0.873948 | 0.908226 | 0.001242 | 0.001361 | 0.001357 |
| minus_mm_test.test | RUN | 0.301690 | 1.136136 | 1.079802 | 0.001284 | 0.001483 | 0.001534 |
| mul_eq_mm_test.test | RUN | 0.244769 | 0.822341 | 0.803952 | 0.001244 | 0.001244 | 0.001400 |
| mul_eq_ms_test.test | RUN | 0.240497 | 0.583394 | 0.844537 | 0.001178 | 0.001314 | 0.001349 |
| mul_mm_test.test | RUN | 0.341527 | 1.833655 | 1.365454 | 0.001398 | 0.001279 | 0.001374 |
| mul_ms_test.test | RUN | 0.281557 | 0.977003 | 1.040052 | 0.001300 | 0.001330 | 0.001136 |
| mul_sm_test.test | RUN | 0.290869 | 0.968115 | 1.035801 | 0.001434 | 0.001292 | 0.001232 |
| mul_mv_test.test | RUN | 0.293593 | 1.031731 | 1.043172 | 0.001321 | 0.001202 | 0.001303 |
| inverse_m_test.test | RUN | 0.398881 | 1.897296 | 1.467363 | 0.001419 | 0.001466 | 0.001291 |
| plus_eq_mm_test.test | RUN | 0.268896 | 0.889755 | 0.911478 | 0.001347 | 0.001319 | 0.001363 |
| plus_mm_test.test | RUN | 0.297841 | 1.108416 | 1.072811 | 0.001463 | 0.001422 | 0.001221 |
| scalar_cast_m_test.test | RUN | 0.225977 | 0.501319 | 0.670792 | 0.001168 | 0.001273 | 0.001380 |
| mat_index_test.test | RUN | 0.187028 | 0.484411 | 0.579146 | 0.001229 | 0.001407 | 0.001399 |
| cmp_qq_test.test | RUN | 0.193523 | 0.443936 | 0.547452 | 0.001324 | 0.001234 | 0.001455 |
| conjugate_test.test | RUN | 0.199618 | 0.450554 | 0.566353 | 0.001256 | 0.001337 | 0.001293 |
| normalize_q_test.test | RUN | 0.201800 | 0.508012 | 0.589692 | 0.001143 | 0.001508 | 0.001328 |
| div_eq_qs_test.test | RUN | 0.199524 | 0.434197 | 0.562764 | 0.001173 | 0.001308 | 0.001367 |
| div_qs_test.test | RUN | 0.201430 | 0.455785 | 0.575103 | 0.001396 | 0.001217 | 0.001550 |
| dot_qq_test.test | RUN | 0.198806 | 0.440896 | 0.574292 | 0.001554 | 0.001374 | 0.001537 |
| eq_qq_test.test | RUN | 0.204477 | 0.477175 | 0.594596 | 0.001246 | 0.001545 | 0.001353 |
| inverse_q_test.test | RUN | 0.236392 | 0.621662 | 0.749583 | 0.001455 | 0.001237 | 0.001482 |
| mag_q_test.test | RUN | 0.194095 | 0.456831 | 0.565719 | 0.001406 | 0.001283 | 0.001130 |
| mag_sqr_q_test.test | RUN | 0.201785 | 0.454835 | 0.569430 | 0.001300 | 0.001493 | 0.001345 |
| minus_q_test.test | RUN | 0.198063 | 0.458904 | 0.570390 | 0.001187 | 0.001558 | 0.001372 |
| minus_eq_qq_test.test | RUN | 0.204259 | 0.454506 | 0.579581 | 0.001285 | 0.001231 | 0.001364 |
| minus_qq_test.test | RUN | 0.202667 | 0.472342 | 0.583564 | 0.001405 | 0.001411 | 0.001324 |
| mul_eq_qs_test.test | RUN | 0.197959 | 0.432029 | 0.565044 | 0.001260 | 0.001375 | 0.001458 |
| mul_qs_test.test | RUN | 0.200930 | 0.460169 | 0.571897 | 0.001392 | 0.001364 | 0.001488 |
| mul_qv_test.test | RUN | 0.248042 | 0.626964 | 0.747853 | 0.001544 | 0.001377 | 0.001594 |
| mul_qq_test.test | RUN | 0.237661 | 0.634019 | 0.723941 | 0.001226 | 0.001509 | 0.001154 |
| mul_eq_qq_test.test | RUN | 0.242532 | 0.634336 | 0.713826 | 0.001220 | 0.001196 | 0.001197 |
| plus_eq_qq_test.test | RUN | 0.202794 | 0.451168 | 0.572202 | 0.001413 | 0.001398 | 0.001345 |
| plus_qq_test.test | RUN | 0.200699 | 0.463313 | 0.574162 | 0.001294 | 0.001320 | 0.001218 |
| scalar_cast_q_test.test | RUN | 0.196333 | 0.438625 | 0.559195 | 0.001326 | 0.001243 | 0.001211 |
| slerp_test.test | RUN | 0.218266 | 0.899270 | 0.684522 | 0.015544 | 0.013602 | 0.013644 |
| convert_to_test.test | RUN | 0.294923 | 0.828818 | 1.083781 | 0.001417 | 0.001339 | 0.001420 |
| rot_mat_test.test | RUN | 0.493084 | 3.768482 | 3.332536 | 0.033002 | 0.032800 | 0.034731 |
| rot_quat_test.test | RUN | 0.243243 | 0.761039 | 0.749784 | 0.001295 | 0.001352 | 0.001388 |
| rotx_mat_test.test | RUN | 0.272393 | 0.984716 | 0.974673 | 0.001197 | 0.001501 | 0.001313 |
| rotx_quat_test.test | RUN | 0.235516 | 0.645205 | 0.709714 | 0.001375 | 0.001304 | 0.001279 |
| roty_mat_test.test | RUN | 0.284369 | 0.972745 | 0.994206 | 0.001481 | 0.001255 | 0.001366 |
| roty_quat_test.test | RUN | 0.241608 | 0.639770 | 0.700842 | 0.001435 | 0.001462 | 0.001351 |
| rotz_mat_test.test | RUN | 0.289555 | 1.126731 | 0.974526 | 0.001223 | 0.001276 | 0.001379 |
| rotz_quat_test.test | RUN | 0.234956 | 0.622135 | 0.709831 | 0.001366 | 0.001431 | 0.001502 |
| zero_vec_test.test | RUN | 0.206682 | 0.546582 | 0.611051 | 0.001349 | 0.001550 | 0.001304 |
| zero_mat_test.test | RUN | 0.255559 | 0.885061 | 0.822757 | 0.001293 | 0.001183 | 0.001128 |
| zero_quat_test.test | RUN | 0.191952 | 0.455423 | 0.563583 | 0.001580 | 0.001452 | 0.001197 |
| identity_mat_test.test | RUN | 0.230114 | 0.662739 | 0.738532 | 0.001243 | 0.001395 | 0.001511 |
| identity_quat_test.test | RUN | 0.201325 | 0.436962 | 0.564716 | 0.001310 | 0.001500 | 0.001363 |
| col_test.test | RUN | 0.381210 | 1.402822 | 1.637244 | 0.001383 | 0.001251 | 0.001348 |
| col_mat_test.test | RUN | 0.247053 | 0.614534 | 0.752210 | 0.001398 | 0.001292 | 0.001442 |
| neg_col_test.test | RUN | 0.274013 | 0.880151 | 0.977845 | 0.001353 | 0.001402 | 0.001383 |
| neg_row_test.test | RUN | 0.288961 | 0.894401 | 0.982563 | 0.001406 | 0.001285 | 0.001398 |
| del_col_test.test | RUN | 0.296375 | 0.973623 | 1.018825 | 0.001468 | 0.001369 | 0.001369 |
| del_row_test.test | RUN | 0.298020 | 0.968193 | 1.003972 | 0.001386 | 0.001381 | 0.001342 |
| del_row_col_test.test | RUN | 0.419334 | 1.813411 | 1.903852 | 0.001484 | 0.001461 | 0.001333 |
| swap_cols_test.test | RUN | 0.519724 | 2.443059 | 2.305189 | 0.001321 | 0.001459 | 0.001315 |
| swap_rows_test.test | RUN | 0.585803 | 2.554110 | 2.328264 | 0.001518 | 0.001185 | 0.001528 |
| diag_test.test | RUN | 0.262274 | 0.655277 | 0.869850 | 0.001482 | 0.001333 | 0.001256 |
| diag_mat_test.test | RUN | 0.260867 | 0.646296 | 0.779331 | 0.001254 | 0.001378 | 0.001304 |
| row_test.test | RUN | 0.384765 | 1.404022 | 1.601666 | 0.001262 | 0.001580 | 0.001322 |
| row_mat_test.test | RUN | 0.247274 | 0.608895 | 0.766240 | 0.001524 | 0.001323 | 0.001498 |
| transpose_test.test | RUN | 0.298337 | 0.957489 | 1.031597 | 0.001255 | 0.001316 | 0.001201 |
| translation_test.test | RUN | 0.240600 | 0.598740 | 0.772343 | 0.001338 | 0.001274 | 0.001391 |
| translation_mat_test.test | RUN | 0.259787 | 0.617940 | 0.817217 | 0.001247 | 0.001156 | 0.001169 |
| swizzle_const_fail.test | COMPILE_FAIL | 0.091066 | 0.166752 | 0.220200 | — | — | — |
| swizzle2_test2.test | RUN | 0.104446 | 0.256506 | 0.318939 | 0.001304 | 0.001279 | 0.001229 |
| swizzle2_test3.test | RUN | 0.104154 | 0.256722 | 0.314299 | 0.001285 | 0.001235 | 0.001242 |
| swizzle2_test4.test | RUN | 0.104049 | 0.259846 | 0.313256 | 0.001146 | 0.001380 | 0.001341 |
| swizzle2_test.test | RUN | 0.336880 | 0.708991 | 0.986721 | 0.001375 | 0.001245 | 0.001423 |
| swizzle3_test2.test | RUN | 0.117589 | 0.273375 | 0.347726 | 0.001455 | 0.001522 | 0.001435 |
| swizzle3_test3.test | RUN | 0.116563 | 0.282050 | 0.346182 | 0.001285 | 0.001471 | 0.001247 |
| swizzle3_test4.test | RUN | 0.117831 | 0.271175 | 0.341384 | 0.001290 | 0.001362 | 0.001205 |
| swizzle3_test.test | RUN | 0.328751 | 0.715375 | 0.998313 | 0.001516 | 0.001212 | 0.001378 |
| swizzle4_test2.test | RUN | 0.191741 | 0.390911 | 0.563085 | 0.001355 | 0.001373 | 0.001264 |
| swizzle4_test3.test | RUN | 0.196484 | 0.394337 | 0.548741 | 0.001212 | 0.001147 | 0.001269 |
| swizzle4_test4.test | RUN | 0.193831 | 0.401984 | 0.537718 | 0.001355 | 0.001300 | 0.001498 |
| swizzle4_test.test | RUN | 0.331049 | 0.789888 | 1.010613 | 0.001181 | 0.001379 | 0.001491 |
| deduce_scalar_test.test | COMPILE | 0.017355 | 0.038971 | 0.054284 | — | — | — |
| deduce_scalar_mq_test.test | RUN | 0.130905 | 0.305230 | 0.370965 | 0.001251 | 0.001304 | 0.001165 |
| deduce_scalar_mv_test.test | RUN | 0.149145 | 0.346419 | 0.443721 | 0.001468 | 0.001248 | 0.001423 |
| deduce_scalar_fail.test | COMPILE_FAIL | 0.014074 | 0.024732 | 0.043038 | — | — | — |
| deduce_mat_test.test | COMPILE | 0.015857 | 0.034776 | 0.047285 | — | — | — |
| deduce_quat_test.test | COMPILE | 0.015627 | 0.033132 | 0.048140 | — | — | — |
| deduce_vec_test.test | COMPILE | 0.016189 | 0.033077 | 0.047421 | — | — | — |
| interop_test.test | RUN | 0.159125 | 0.443870 | 0.558513 | 0.000653 | 0.000586 | 0.001002 |
| transform_test.test | RUN | 0.280143 | 0.628339 | 0.897559 | 0.001029 | 0.000987 | 0.000937 |
| projection_test.test | RUN | 0.208106 | 0.453205 | 0.597628 | 0.000996 | 0.001004 | 0.000967 |
| scalar_traits_test.test | COMPILE | 0.016420 | 0.034996 | 0.050865 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.979× | 0.977×, 0.981× | 1.002× |
| clang | 1.011× | 1.014×, 1.009× | 1.000× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| access_m_test.test | 10 | 0.000829s | 0.000836s | 0.000839s | byte equality observed |
| access_q_test.test | 10 | 0.000800s | 0.000803s | 0.000788s | byte equality observed |
| access_v_test.test | 10 | 0.000835s | 0.000814s | 0.000832s | byte equality observed |
| assign_test.test | 10 | 0.000815s | 0.000837s | 0.000817s | byte equality observed |
| cmp_mm_test.test | 10 | 0.000815s | 0.000836s | 0.000812s | byte equality observed |
| cmp_qq_test.test | 10 | 0.000815s | 0.000838s | 0.000814s | byte equality observed |
| cmp_vv_test.test | 10 | 0.000827s | 0.000826s | 0.000845s | byte equality observed |
| col_mat_test.test | 10 | 0.000811s | 0.000821s | 0.000862s | byte equality observed |
| col_test.test | 10 | 0.000834s | 0.000813s | 0.000834s | byte equality observed |
| conjugate_test.test | 10 | 0.000820s | 0.000819s | 0.000812s | byte equality observed |
| convert_to_test.test | 10 | 0.000816s | 0.000820s | 0.000800s | byte equality observed |
| cross_test.test | 10 | 0.000804s | 0.000830s | 0.000808s | byte equality observed |
| deduce_scalar_mq_test.test | 10 | 0.000805s | 0.000843s | 0.000793s | byte equality observed |
| deduce_scalar_mv_test.test | 10 | 0.000825s | 0.000808s | 0.000797s | byte equality observed |
| del_col_test.test | 10 | 0.000814s | 0.000833s | 0.000799s | byte equality observed |
| del_row_col_test.test | 10 | 0.000821s | 0.000818s | 0.000816s | byte equality observed |
| del_row_test.test | 10 | 0.000819s | 0.000814s | 0.000790s | byte equality observed |
| determinant_test.test | 10 | 0.000839s | 0.000839s | 0.000808s | byte equality observed |
| diag_mat_test.test | 10 | 0.000816s | 0.000806s | 0.000825s | byte equality observed |
| diag_test.test | 10 | 0.000823s | 0.000808s | 0.000836s | byte equality observed |
| div_eq_ms_test.test | 10 | 0.000801s | 0.000818s | 0.000839s | byte equality observed |
| div_eq_qs_test.test | 10 | 0.000807s | 0.000813s | 0.000819s | byte equality observed |
| div_eq_vs_test.test | 10 | 0.000826s | 0.000819s | 0.000828s | byte equality observed |
| div_ms_test.test | 10 | 0.000837s | 0.000819s | 0.000822s | byte equality observed |
| div_qs_test.test | 10 | 0.000837s | 0.000802s | 0.000825s | byte equality observed |
| div_vs_test.test | 10 | 0.000811s | 0.000812s | 0.000814s | byte equality observed |
| dot_qq_test.test | 10 | 0.000816s | 0.000807s | 0.000834s | byte equality observed |
| dot_vv_test.test | 10 | 0.000821s | 0.000820s | 0.000825s | byte equality observed |
| eq_mm_test.test | 10 | 0.000840s | 0.000806s | 0.000856s | byte equality observed |
| eq_qq_test.test | 10 | 0.000832s | 0.000809s | 0.000849s | byte equality observed |
| eq_vv_test.test | 10 | 0.000824s | 0.000814s | 0.000812s | byte equality observed |
| identity_mat_test.test | 10 | 0.000831s | 0.000819s | 0.000818s | byte equality observed |
| identity_quat_test.test | 10 | 0.000815s | 0.000812s | 0.000787s | byte equality observed |
| interop_test.test | 10 | 0.000378s | 0.000379s | 0.000801s | byte equality observed |
| inverse_m_test.test | 10 | 0.000861s | 0.000866s | 0.000838s | byte equality observed |
| inverse_q_test.test | 10 | 0.000814s | 0.000824s | 0.000781s | byte equality observed |
| mag_q_test.test | 10 | 0.000809s | 0.000818s | 0.000812s | byte equality observed |
| mag_sqr_q_test.test | 10 | 0.000816s | 0.000801s | 0.000849s | byte equality observed |
| mag_sqr_v_test.test | 10 | 0.000814s | 0.000793s | 0.000825s | byte equality observed |
| mag_v_test.test | 10 | 0.000815s | 0.000807s | 0.000795s | byte equality observed |
| mat_index_test.test | 10 | 0.000828s | 0.000836s | 0.000836s | byte equality observed |
| mat_traits_array_test.test | 10 | 0.000825s | 0.000825s | 0.000837s | byte equality observed |
| mat_traits_std_array_test.test | 10 | 0.000803s | 0.000804s | 0.000816s | byte equality observed |
| math_test.test | 10 | 0.001220s | 0.001191s | 0.001077s | byte equality observed |
| minus_eq_mm_test.test | 10 | 0.000808s | 0.000810s | 0.000799s | byte equality observed |
| minus_eq_qq_test.test | 10 | 0.000821s | 0.000839s | 0.000787s | byte equality observed |
| minus_eq_vv_test.test | 10 | 0.000800s | 0.000814s | 0.000820s | byte equality observed |
| minus_m_test.test | 10 | 0.000819s | 0.000825s | 0.000841s | byte equality observed |
| minus_mm_test.test | 10 | 0.000821s | 0.000828s | 0.000794s | byte equality observed |
| minus_q_test.test | 10 | 0.000828s | 0.000836s | 0.000826s | byte equality observed |
| minus_qq_test.test | 10 | 0.000824s | 0.000830s | 0.000825s | byte equality observed |
| minus_v_test.test | 10 | 0.000830s | 0.000833s | 0.000822s | byte equality observed |
| minus_vv_test.test | 10 | 0.000816s | 0.000822s | 0.000803s | byte equality observed |
| mul_eq_mm_test.test | 10 | 0.000826s | 0.000812s | 0.000817s | byte equality observed |
| mul_eq_ms_test.test | 10 | 0.000836s | 0.000784s | 0.000819s | byte equality observed |
| mul_eq_qq_test.test | 10 | 0.000843s | 0.000814s | 0.000808s | byte equality observed |
| mul_eq_qs_test.test | 10 | 0.000818s | 0.000805s | 0.000806s | byte equality observed |
| mul_eq_vs_test.test | 10 | 0.000802s | 0.000834s | 0.000806s | byte equality observed |
| mul_mm_test.test | 10 | 0.000808s | 0.000810s | 0.000822s | byte equality observed |
| mul_ms_test.test | 10 | 0.000823s | 0.000817s | 0.000845s | byte equality observed |
| mul_mv_test.test | 10 | 0.000815s | 0.000804s | 0.000801s | byte equality observed |
| mul_qq_test.test | 10 | 0.000830s | 0.000848s | 0.000842s | byte equality observed |
| mul_qs_test.test | 10 | 0.000821s | 0.000829s | 0.000804s | byte equality observed |
| mul_qv_test.test | 10 | 0.000827s | 0.000827s | 0.000810s | byte equality observed |
| mul_sm_test.test | 10 | 0.000833s | 0.000820s | 0.000806s | byte equality observed |
| mul_sv_test.test | 10 | 0.000809s | 0.000840s | 0.000810s | byte equality observed |
| mul_vm_test.test | 10 | 0.000813s | 0.000831s | 0.000848s | byte equality observed |
| mul_vs_test.test | 10 | 0.000831s | 0.000844s | 0.000830s | byte equality observed |
| neg_col_test.test | 10 | 0.000807s | 0.000815s | 0.000857s | byte equality observed |
| neg_row_test.test | 10 | 0.000807s | 0.000803s | 0.000846s | byte equality observed |
| normalize_q_test.test | 10 | 0.000829s | 0.000804s | 0.000837s | byte equality observed |
| normalize_v_test.test | 10 | 0.000810s | 0.000826s | 0.000821s | byte equality observed |
| plus_eq_mm_test.test | 10 | 0.000815s | 0.000843s | 0.000799s | byte equality observed |
| plus_eq_qq_test.test | 10 | 0.000835s | 0.000795s | 0.000812s | byte equality observed |
| plus_eq_vv_test.test | 10 | 0.000798s | 0.000804s | 0.000803s | byte equality observed |
| plus_mm_test.test | 10 | 0.000825s | 0.000822s | 0.000844s | byte equality observed |
| plus_qq_test.test | 10 | 0.000816s | 0.000833s | 0.000836s | byte equality observed |
| plus_vv_test.test | 10 | 0.000815s | 0.000863s | 0.000811s | byte equality observed |
| projection_test.test | 10 | 0.000818s | 0.000801s | 0.000821s | byte equality observed |
| quat_traits_array_test.test | 10 | 0.000824s | 0.000826s | 0.000818s | byte equality observed |
| quat_traits_std_array_test.test | 10 | 0.000787s | 0.000804s | 0.000774s | byte equality observed |
| rot_mat_test.test | 1 | 0.023360s | 0.021665s | 0.026290s | byte equality observed |
| rot_quat_test.test | 10 | 0.000752s | 0.000765s | 0.000759s | byte equality observed |
| rotx_mat_test.test | 10 | 0.000787s | 0.000751s | 0.000781s | byte equality observed |
| rotx_quat_test.test | 10 | 0.000824s | 0.000831s | 0.000835s | byte equality observed |
| roty_mat_test.test | 10 | 0.000858s | 0.000823s | 0.000834s | byte equality observed |
| roty_quat_test.test | 10 | 0.000846s | 0.000821s | 0.000851s | byte equality observed |
| rotz_mat_test.test | 10 | 0.000858s | 0.000834s | 0.000855s | byte equality observed |
| rotz_quat_test.test | 10 | 0.000827s | 0.000821s | 0.000812s | byte equality observed |
| row_mat_test.test | 10 | 0.000803s | 0.000804s | 0.000803s | byte equality observed |
| row_test.test | 10 | 0.000828s | 0.000818s | 0.000828s | byte equality observed |
| scalar_cast_m_test.test | 10 | 0.000829s | 0.000802s | 0.000844s | byte equality observed |
| scalar_cast_q_test.test | 10 | 0.000812s | 0.000816s | 0.000820s | byte equality observed |
| scalar_cast_v_test.test | 10 | 0.000809s | 0.000818s | 0.000843s | byte equality observed |
| slerp_test.test | 2 | 0.011074s | 0.009590s | 0.009864s | byte equality observed |
| swap_cols_test.test | 10 | 0.000749s | 0.000729s | 0.000744s | byte equality observed |
| swap_rows_test.test | 10 | 0.000778s | 0.000766s | 0.000772s | byte equality observed |
| swizzle2_test.test | 10 | 0.000827s | 0.000825s | 0.000853s | byte equality observed |
| swizzle2_test2.test | 10 | 0.000842s | 0.000849s | 0.000839s | byte equality observed |
| swizzle2_test3.test | 10 | 0.000819s | 0.000816s | 0.000782s | byte equality observed |
| swizzle2_test4.test | 10 | 0.000820s | 0.000838s | 0.000822s | byte equality observed |
| swizzle3_test.test | 10 | 0.000822s | 0.000823s | 0.000820s | byte equality observed |
| swizzle3_test2.test | 10 | 0.000841s | 0.000837s | 0.000813s | byte equality observed |
| swizzle3_test3.test | 10 | 0.000831s | 0.000824s | 0.000830s | byte equality observed |
| swizzle3_test4.test | 10 | 0.000816s | 0.000824s | 0.000820s | byte equality observed |
| swizzle4_test.test | 10 | 0.000818s | 0.000817s | 0.000836s | byte equality observed |
| swizzle4_test2.test | 10 | 0.000820s | 0.000806s | 0.000829s | byte equality observed |
| swizzle4_test3.test | 10 | 0.000837s | 0.000828s | 0.000830s | byte equality observed |
| swizzle4_test4.test | 10 | 0.000807s | 0.000841s | 0.000813s | byte equality observed |
| to_string_test.test | 10 | 0.000833s | 0.000841s | 0.000852s | byte equality observed |
| transform_test.test | 10 | 0.000826s | 0.000824s | 0.000790s | byte equality observed |
| translation_mat_test.test | 10 | 0.000809s | 0.000796s | 0.000814s | byte equality observed |
| translation_test.test | 10 | 0.000809s | 0.000800s | 0.000826s | byte equality observed |
| transpose_test.test | 10 | 0.000839s | 0.000797s | 0.000819s | byte equality observed |
| vec_index_test.test | 10 | 0.000825s | 0.000821s | 0.000824s | byte equality observed |
| vec_register_test.test | 10 | 0.000802s | 0.000788s | 0.000817s | byte equality observed |
| vec_traits_array_test.test | 10 | 0.000804s | 0.000829s | 0.000790s | byte equality observed |
| vec_traits_gnuc_test.test | 10 | 0.000819s | 0.000825s | 0.000815s | byte equality observed |
| vec_traits_std_array_test.test | 10 | 0.000845s | 0.000812s | 0.000793s | byte equality observed |
| zero_mat_test.test | 10 | 0.000817s | 0.000811s | 0.000805s | byte equality observed |
| zero_quat_test.test | 10 | 0.000835s | 0.000806s | 0.000832s | byte equality observed |
| zero_vec_test.test | 10 | 0.000819s | 0.000817s | 0.000866s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
