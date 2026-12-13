# libs/qvm/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| math_test.test | RUN | 0.195949 | 0.582886 | 0.609937 | 0.001848 | 0.001725 | 0.001654 |
| mat_traits_array_test.test | RUN | 0.153347 | 0.578593 | 0.469672 | 0.001342 | 0.001301 | 0.001302 |
| mat_traits_std_array_test.test | RUN | 0.153530 | 0.431541 | 0.477247 | 0.001345 | 0.001499 | 0.001151 |
| vec_traits_array_test.test | RUN | 0.132710 | 0.432717 | 0.399674 | 0.001191 | 0.001185 | 0.001064 |
| vec_traits_gnuc_test.test | RUN | 0.246841 | 0.522842 | 0.755142 | 0.001276 | 0.001169 | 0.001348 |
| vec_traits_std_array_test.test | RUN | 0.130929 | 0.340596 | 0.397055 | 0.001284 | 0.001339 | 0.001085 |
| quat_traits_array_test.test | RUN | 0.130635 | 0.461049 | 0.391032 | 0.001308 | 0.001419 | 0.001129 |
| quat_traits_std_array_test.test | RUN | 0.128594 | 0.344433 | 0.391459 | 0.001284 | 0.001468 | 0.001300 |
| access_m_test.test | RUN | 0.211577 | 0.822941 | 0.885071 | 0.001159 | 0.001591 | 0.001282 |
| access_m_fail1.test | COMPILE_FAIL | 0.020294 | 0.031941 | 0.057304 | — | — | — |
| access_m_fail2.test | COMPILE_FAIL | 0.020627 | 0.035013 | 0.059696 | — | — | — |
| access_q_test.test | RUN | 0.181939 | 0.424692 | 0.528498 | 0.001185 | 0.001532 | 0.001379 |
| access_q_fail.test | COMPILE_FAIL | 0.015716 | 0.027611 | 0.050438 | — | — | — |
| access_v_test.test | RUN | 0.183869 | 0.440142 | 0.531064 | 0.001142 | 0.001119 | 0.001218 |
| access_v_fail1.test | COMPILE_FAIL | 0.014025 | 0.025891 | 0.042971 | — | — | — |
| access_v_fail2.test | COMPILE_FAIL | 0.014544 | 0.025855 | 0.045666 | — | — | — |
| assign_test.test | RUN | 0.270416 | 0.709834 | 0.936350 | 0.001517 | 0.001487 | 0.001271 |
| to_string_test.test | RUN | 0.320684 | 1.191019 | 5.670973 | 0.001213 | 0.001402 | 0.001256 |
| cmp_vv_test.test | RUN | 0.218967 | 0.570748 | 0.642647 | 0.001301 | 0.001274 | 0.001217 |
| cross_test.test | RUN | 0.212752 | 0.520053 | 0.633070 | 0.001190 | 0.001638 | 0.001245 |
| div_eq_vs_test.test | RUN | 0.202498 | 0.475993 | 0.628650 | 0.001444 | 0.001448 | 0.001270 |
| div_vs_test.test | RUN | 0.214347 | 0.596028 | 0.657127 | 0.001412 | 0.001542 | 0.001128 |
| dot_vv_test.test | RUN | 0.202397 | 0.528697 | 0.623151 | 0.001308 | 0.001402 | 0.001264 |
| eq_vv_test.test | RUN | 0.228481 | 0.594323 | 0.693747 | 0.001139 | 0.001409 | 0.001313 |
| mag_v_test.test | RUN | 0.201386 | 0.490743 | 0.603383 | 0.001196 | 0.001260 | 0.001183 |
| mag_sqr_v_test.test | RUN | 0.197549 | 0.484827 | 0.576180 | 0.001222 | 0.001366 | 0.001172 |
| minus_v_test.test | RUN | 0.203845 | 0.564908 | 0.655585 | 0.001088 | 0.001572 | 0.001276 |
| minus_eq_vv_test.test | RUN | 0.205611 | 0.548752 | 0.644926 | 0.001106 | 0.001449 | 0.001310 |
| minus_vv_test.test | RUN | 0.216965 | 0.597161 | 0.647707 | 0.001440 | 0.001292 | 0.001137 |
| mul_eq_vs_test.test | RUN | 0.204612 | 0.479435 | 0.629925 | 0.001332 | 0.001357 | 0.001272 |
| mul_vs_test.test | RUN | 0.212102 | 0.594912 | 0.681207 | 0.001223 | 0.001554 | 0.001208 |
| mul_sv_test.test | RUN | 0.212653 | 0.601417 | 0.660564 | 0.001115 | 0.001414 | 0.001459 |
| mul_vm_test.test | RUN | 0.292867 | 1.063653 | 1.049435 | 0.001078 | 0.001351 | 0.001274 |
| normalize_v_test.test | RUN | 0.216437 | 0.733887 | 0.650393 | 0.001131 | 0.001291 | 0.001189 |
| plus_eq_vv_test.test | RUN | 0.198248 | 0.560459 | 0.633650 | 0.001331 | 0.001120 | 0.001337 |
| plus_vv_test.test | RUN | 0.208844 | 0.600506 | 0.668845 | 0.001191 | 0.001346 | 0.001178 |
| scalar_cast_v_test.test | RUN | 0.192876 | 0.446809 | 0.566892 | 0.001149 | 0.001230 | 0.001241 |
| vec_index_test.test | RUN | 0.174646 | 0.454274 | 0.529852 | 0.001190 | 0.001274 | 0.001217 |
| vec_register_test.test | RUN | 0.113071 | 0.407673 | 0.374006 | 0.001449 | 0.001273 | 0.001347 |
| cmp_mm_test.test | RUN | 0.356999 | 1.320459 | 1.374574 | 0.001217 | 0.001237 | 0.001289 |
| determinant_test.test | RUN | 0.231342 | 0.672908 | 0.729995 | 0.001317 | 0.001359 | 0.001437 |
| div_eq_ms_test.test | RUN | 0.237908 | 0.609301 | 0.841952 | 0.001168 | 0.001236 | 0.001338 |
| div_ms_test.test | RUN | 0.281450 | 0.994246 | 1.016375 | 0.001140 | 0.001354 | 0.001317 |
| eq_mm_test.test | RUN | 0.346497 | 1.218698 | 1.316085 | 0.001350 | 0.001482 | 0.001347 |
| minus_m_test.test | RUN | 0.273763 | 0.969783 | 0.981606 | 0.001189 | 0.001433 | 0.001216 |
| minus_eq_mm_test.test | RUN | 0.267967 | 0.905898 | 0.918358 | 0.001220 | 0.001549 | 0.001382 |
| minus_mm_test.test | RUN | 0.293014 | 1.157272 | 1.081875 | 0.001156 | 0.001493 | 0.001239 |
| mul_eq_mm_test.test | RUN | 0.247327 | 0.849727 | 0.821338 | 0.001307 | 0.001364 | 0.001196 |
| mul_eq_ms_test.test | RUN | 0.242744 | 0.609101 | 0.838264 | 0.001366 | 0.001380 | 0.001238 |
| mul_mm_test.test | RUN | 0.342060 | 1.876160 | 1.367447 | 0.001190 | 0.001394 | 0.001501 |
| mul_ms_test.test | RUN | 0.285745 | 0.998690 | 1.044243 | 0.001162 | 0.001458 | 0.001438 |
| mul_sm_test.test | RUN | 0.288705 | 0.987192 | 1.046711 | 0.001184 | 0.001481 | 0.001391 |
| mul_mv_test.test | RUN | 0.293881 | 1.066716 | 1.063639 | 0.001222 | 0.001486 | 0.001236 |
| inverse_m_test.test | RUN | 0.397080 | 1.956740 | 1.494338 | 0.001364 | 0.001382 | 0.001350 |
| plus_eq_mm_test.test | RUN | 0.265388 | 0.903899 | 0.920993 | 0.001281 | 0.001357 | 0.001362 |
| plus_mm_test.test | RUN | 0.294773 | 1.150280 | 1.080382 | 0.001234 | 0.001387 | 0.001198 |
| scalar_cast_m_test.test | RUN | 0.221681 | 0.509281 | 0.673669 | 0.001140 | 0.001321 | 0.001333 |
| mat_index_test.test | RUN | 0.181736 | 0.487967 | 0.584742 | 0.001120 | 0.001420 | 0.001355 |
| cmp_qq_test.test | RUN | 0.199389 | 0.452168 | 0.571832 | 0.001322 | 0.001538 | 0.001109 |
| conjugate_test.test | RUN | 0.194008 | 0.474263 | 0.585567 | 0.001205 | 0.001449 | 0.001220 |
| normalize_q_test.test | RUN | 0.203934 | 0.520666 | 0.604272 | 0.001223 | 0.001290 | 0.001305 |
| div_eq_qs_test.test | RUN | 0.197913 | 0.438524 | 0.567228 | 0.001230 | 0.001303 | 0.001376 |
| div_qs_test.test | RUN | 0.201175 | 0.476494 | 0.575928 | 0.001358 | 0.001335 | 0.001310 |
| dot_qq_test.test | RUN | 0.195854 | 0.445834 | 0.589136 | 0.001235 | 0.001389 | 0.001280 |
| eq_qq_test.test | RUN | 0.201674 | 0.479931 | 0.583729 | 0.001220 | 0.001294 | 0.001394 |
| inverse_q_test.test | RUN | 0.246836 | 0.621402 | 0.740008 | 0.001209 | 0.001312 | 0.001218 |
| mag_q_test.test | RUN | 0.204156 | 0.470761 | 0.570415 | 0.001162 | 0.001581 | 0.001297 |
| mag_sqr_q_test.test | RUN | 0.193544 | 0.458238 | 0.568044 | 0.001374 | 0.001513 | 0.001129 |
| minus_q_test.test | RUN | 0.194261 | 0.466144 | 0.570963 | 0.001182 | 0.001263 | 0.001238 |
| minus_eq_qq_test.test | RUN | 0.202640 | 0.465372 | 0.568447 | 0.001223 | 0.001262 | 0.001467 |
| minus_qq_test.test | RUN | 0.200246 | 0.482640 | 0.581931 | 0.001196 | 0.001330 | 0.001301 |
| mul_eq_qs_test.test | RUN | 0.201901 | 0.445849 | 0.569683 | 0.001213 | 0.001456 | 0.001195 |
| mul_qs_test.test | RUN | 0.194376 | 0.472604 | 0.581381 | 0.001162 | 0.001410 | 0.001314 |
| mul_qv_test.test | RUN | 0.246549 | 0.638874 | 0.754916 | 0.001191 | 0.001380 | 0.001274 |
| mul_qq_test.test | RUN | 0.231994 | 0.654830 | 0.729515 | 0.001259 | 0.001543 | 0.001254 |
| mul_eq_qq_test.test | RUN | 0.240861 | 0.647030 | 0.726054 | 0.001189 | 0.001285 | 0.001036 |
| plus_eq_qq_test.test | RUN | 0.193159 | 0.469887 | 0.580873 | 0.001294 | 0.001424 | 0.001153 |
| plus_qq_test.test | RUN | 0.200684 | 0.468366 | 0.580951 | 0.001157 | 0.001282 | 0.001262 |
| scalar_cast_q_test.test | RUN | 0.195895 | 0.441490 | 0.571679 | 0.001284 | 0.001223 | 0.001206 |
| slerp_test.test | RUN | 0.216469 | 0.918274 | 0.702030 | 0.015756 | 0.013526 | 0.013302 |
| convert_to_test.test | RUN | 0.291226 | 0.840863 | 1.081440 | 0.001260 | 0.001315 | 0.001289 |
| rot_mat_test.test | RUN | 0.485854 | 3.821726 | 3.389708 | 0.033228 | 0.033204 | 0.034116 |
| rot_quat_test.test | RUN | 0.250967 | 0.770483 | 0.757648 | 0.001461 | 0.001356 | 0.001368 |
| rotx_mat_test.test | RUN | 0.289008 | 1.003806 | 0.996918 | 0.001225 | 0.001587 | 0.001264 |
| rotx_quat_test.test | RUN | 0.240084 | 0.646816 | 0.718062 | 0.001228 | 0.001494 | 0.001231 |
| roty_mat_test.test | RUN | 0.283754 | 0.990986 | 0.950303 | 0.001313 | 0.001338 | 0.001262 |
| roty_quat_test.test | RUN | 0.235471 | 0.650204 | 0.732899 | 0.001264 | 0.001381 | 0.001335 |
| rotz_mat_test.test | RUN | 0.285957 | 1.149272 | 1.068876 | 0.001236 | 0.001405 | 0.001445 |
| rotz_quat_test.test | RUN | 0.240032 | 0.633001 | 0.688913 | 0.001299 | 0.001416 | 0.001336 |
| zero_vec_test.test | RUN | 0.202493 | 0.553521 | 0.605128 | 0.001353 | 0.001717 | 0.001428 |
| zero_mat_test.test | RUN | 0.253750 | 0.919054 | 0.850949 | 0.001198 | 0.001404 | 0.001352 |
| zero_quat_test.test | RUN | 0.190166 | 0.461621 | 0.568208 | 0.001196 | 0.001387 | 0.001327 |
| identity_mat_test.test | RUN | 0.228364 | 0.678586 | 0.737024 | 0.001186 | 0.001484 | 0.001169 |
| identity_quat_test.test | RUN | 0.197948 | 0.452120 | 0.563814 | 0.001240 | 0.001473 | 0.001198 |
| col_test.test | RUN | 0.372805 | 1.433454 | 1.652049 | 0.001130 | 0.001431 | 0.001435 |
| col_mat_test.test | RUN | 0.243579 | 0.628701 | 0.766322 | 0.001284 | 0.001540 | 0.001309 |
| neg_col_test.test | RUN | 0.275280 | 0.893772 | 1.002937 | 0.001288 | 0.001377 | 0.001427 |
| neg_row_test.test | RUN | 0.283096 | 0.921588 | 0.980447 | 0.001344 | 0.001361 | 0.001186 |
| del_col_test.test | RUN | 0.297060 | 1.003961 | 1.006236 | 0.001291 | 0.001482 | 0.001472 |
| del_row_test.test | RUN | 0.289279 | 0.981901 | 1.026019 | 0.001130 | 0.001549 | 0.001410 |
| del_row_col_test.test | RUN | 0.406629 | 1.865104 | 1.890637 | 0.001246 | 0.001464 | 0.001183 |
| swap_cols_test.test | RUN | 0.514001 | 2.473285 | 2.328371 | 0.001314 | 0.001558 | 0.001156 |
| swap_rows_test.test | RUN | 0.582428 | 2.608837 | 2.300294 | 0.001318 | 0.001290 | 0.001354 |
| diag_test.test | RUN | 0.254843 | 0.661847 | 0.862353 | 0.001192 | 0.001369 | 0.001253 |
| diag_mat_test.test | RUN | 0.254433 | 0.657768 | 0.795710 | 0.001121 | 0.001445 | 0.001305 |
| row_test.test | RUN | 0.381517 | 1.412404 | 1.659016 | 0.001203 | 0.001489 | 0.001283 |
| row_mat_test.test | RUN | 0.240611 | 0.633331 | 0.745355 | 0.001061 | 0.001270 | 0.001318 |
| transpose_test.test | RUN | 0.295057 | 0.969764 | 1.044176 | 0.001180 | 0.001555 | 0.001270 |
| translation_test.test | RUN | 0.240736 | 0.617340 | 0.793382 | 0.001261 | 0.001546 | 0.001262 |
| translation_mat_test.test | RUN | 0.254608 | 0.610863 | 0.848175 | 0.001266 | 0.001302 | 0.001334 |
| swizzle_const_fail.test | COMPILE_FAIL | 0.087329 | 0.173115 | 0.231404 | — | — | — |
| swizzle2_test2.test | RUN | 0.103160 | 0.259161 | 0.318765 | 0.001392 | 0.001135 | 0.001186 |
| swizzle2_test3.test | RUN | 0.103292 | 0.263746 | 0.316192 | 0.001173 | 0.001523 | 0.001258 |
| swizzle2_test4.test | RUN | 0.107391 | 0.258352 | 0.313279 | 0.000893 | 0.001351 | 0.001268 |
| swizzle2_test.test | RUN | 0.329429 | 0.712129 | 0.990075 | 0.001213 | 0.001217 | 0.001524 |
| swizzle3_test2.test | RUN | 0.117264 | 0.275958 | 0.344265 | 0.001316 | 0.001212 | 0.001162 |
| swizzle3_test3.test | RUN | 0.116251 | 0.285551 | 0.347788 | 0.001431 | 0.001379 | 0.001114 |
| swizzle3_test4.test | RUN | 0.117974 | 0.282181 | 0.343283 | 0.001072 | 0.001556 | 0.001238 |
| swizzle3_test.test | RUN | 0.329454 | 0.733183 | 1.002483 | 0.001185 | 0.001146 | 0.001214 |
| swizzle4_test2.test | RUN | 0.192429 | 0.404052 | 0.568940 | 0.001076 | 0.001338 | 0.001245 |
| swizzle4_test3.test | RUN | 0.193872 | 0.397006 | 0.558419 | 0.001005 | 0.001415 | 0.001311 |
| swizzle4_test4.test | RUN | 0.200857 | 0.398751 | 0.548094 | 0.001237 | 0.001244 | 0.000970 |
| swizzle4_test.test | RUN | 0.331971 | 0.818743 | 1.046156 | 0.001089 | 0.001385 | 0.001206 |
| deduce_scalar_test.test | COMPILE | 0.017439 | 0.037646 | 0.055888 | — | — | — |
| deduce_scalar_mq_test.test | RUN | 0.123558 | 0.303555 | 0.378302 | 0.001354 | 0.001275 | 0.001165 |
| deduce_scalar_mv_test.test | RUN | 0.150476 | 0.351385 | 0.443184 | 0.001140 | 0.001376 | 0.001344 |
| deduce_scalar_fail.test | COMPILE_FAIL | 0.013610 | 0.025211 | 0.043835 | — | — | — |
| deduce_mat_test.test | COMPILE | 0.014668 | 0.034571 | 0.047814 | — | — | — |
| deduce_quat_test.test | COMPILE | 0.015043 | 0.033067 | 0.049114 | — | — | — |
| deduce_vec_test.test | COMPILE | 0.015430 | 0.033694 | 0.048285 | — | — | — |
| interop_test.test | RUN | 0.154264 | 0.455979 | 0.635429 | 0.000382 | 0.000644 | 0.001184 |
| transform_test.test | RUN | 0.291591 | 0.623695 | 0.836942 | 0.000907 | 0.000994 | 0.000930 |
| projection_test.test | RUN | 0.201839 | 0.513732 | 0.602057 | 0.000926 | 0.001003 | 0.000923 |
| scalar_traits_test.test | COMPILE | 0.015697 | 0.035167 | 0.050118 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.977× | 0.972×, 0.981× | 1.005× |
| clang | 1.010× | 1.011×, 1.008× | 1.009× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| access_m_test.test | 10 | 0.000781s | 0.000793s | 0.000811s | byte equality observed |
| access_q_test.test | 10 | 0.000802s | 0.000821s | 0.000791s | byte equality observed |
| access_v_test.test | 10 | 0.000812s | 0.000810s | 0.000811s | byte equality observed |
| assign_test.test | 10 | 0.000797s | 0.000785s | 0.000805s | byte equality observed |
| cmp_mm_test.test | 10 | 0.000840s | 0.000808s | 0.000817s | byte equality observed |
| cmp_qq_test.test | 10 | 0.000824s | 0.000798s | 0.000824s | byte equality observed |
| cmp_vv_test.test | 10 | 0.000809s | 0.000801s | 0.000794s | byte equality observed |
| col_mat_test.test | 10 | 0.000809s | 0.000829s | 0.000818s | byte equality observed |
| col_test.test | 10 | 0.000810s | 0.000803s | 0.000820s | byte equality observed |
| conjugate_test.test | 10 | 0.000798s | 0.000809s | 0.000803s | byte equality observed |
| convert_to_test.test | 10 | 0.000803s | 0.000792s | 0.000793s | byte equality observed |
| cross_test.test | 10 | 0.000780s | 0.000794s | 0.000812s | byte equality observed |
| deduce_scalar_mq_test.test | 10 | 0.000804s | 0.000801s | 0.000826s | byte equality observed |
| deduce_scalar_mv_test.test | 10 | 0.000811s | 0.000789s | 0.000831s | byte equality observed |
| del_col_test.test | 10 | 0.000783s | 0.000786s | 0.000794s | byte equality observed |
| del_row_col_test.test | 10 | 0.000794s | 0.000783s | 0.000822s | byte equality observed |
| del_row_test.test | 10 | 0.000808s | 0.000805s | 0.000795s | byte equality observed |
| determinant_test.test | 10 | 0.000852s | 0.000816s | 0.000829s | byte equality observed |
| diag_mat_test.test | 10 | 0.000815s | 0.000816s | 0.000816s | byte equality observed |
| diag_test.test | 10 | 0.000807s | 0.000836s | 0.000824s | byte equality observed |
| div_eq_ms_test.test | 10 | 0.000768s | 0.000808s | 0.000819s | byte equality observed |
| div_eq_qs_test.test | 10 | 0.000796s | 0.000827s | 0.000818s | byte equality observed |
| div_eq_vs_test.test | 10 | 0.000785s | 0.000822s | 0.000845s | byte equality observed |
| div_ms_test.test | 10 | 0.000787s | 0.000823s | 0.000845s | byte equality observed |
| div_qs_test.test | 10 | 0.000803s | 0.000794s | 0.000817s | byte equality observed |
| div_vs_test.test | 10 | 0.000808s | 0.000815s | 0.000825s | byte equality observed |
| dot_qq_test.test | 10 | 0.000815s | 0.000785s | 0.000808s | byte equality observed |
| dot_vv_test.test | 10 | 0.000809s | 0.000767s | 0.000829s | byte equality observed |
| eq_mm_test.test | 10 | 0.000809s | 0.000790s | 0.000798s | byte equality observed |
| eq_qq_test.test | 10 | 0.000813s | 0.000806s | 0.000794s | byte equality observed |
| eq_vv_test.test | 10 | 0.000819s | 0.000777s | 0.000789s | byte equality observed |
| identity_mat_test.test | 10 | 0.000799s | 0.000801s | 0.000780s | byte equality observed |
| identity_quat_test.test | 10 | 0.000799s | 0.000801s | 0.000762s | byte equality observed |
| interop_test.test | 10 | 0.000371s | 0.000367s | 0.000754s | byte equality observed |
| inverse_m_test.test | 10 | 0.000854s | 0.000832s | 0.000813s | byte equality observed |
| inverse_q_test.test | 10 | 0.000802s | 0.000783s | 0.000783s | byte equality observed |
| mag_q_test.test | 10 | 0.000792s | 0.000788s | 0.000781s | byte equality observed |
| mag_sqr_q_test.test | 10 | 0.000814s | 0.000777s | 0.000779s | byte equality observed |
| mag_sqr_v_test.test | 10 | 0.000827s | 0.000819s | 0.000786s | byte equality observed |
| mag_v_test.test | 10 | 0.000835s | 0.000803s | 0.000799s | byte equality observed |
| mat_index_test.test | 10 | 0.000821s | 0.000824s | 0.000804s | byte equality observed |
| mat_traits_array_test.test | 10 | 0.000808s | 0.000803s | 0.000825s | byte equality observed |
| mat_traits_std_array_test.test | 10 | 0.000782s | 0.000789s | 0.000773s | byte equality observed |
| math_test.test | 10 | 0.001194s | 0.001155s | 0.001055s | byte equality observed |
| minus_eq_mm_test.test | 10 | 0.000791s | 0.000773s | 0.000784s | byte equality observed |
| minus_eq_qq_test.test | 10 | 0.000783s | 0.000814s | 0.000791s | byte equality observed |
| minus_eq_vv_test.test | 10 | 0.000774s | 0.000801s | 0.000839s | byte equality observed |
| minus_m_test.test | 10 | 0.000803s | 0.000820s | 0.000816s | byte equality observed |
| minus_mm_test.test | 10 | 0.000793s | 0.000810s | 0.000797s | byte equality observed |
| minus_q_test.test | 10 | 0.000790s | 0.000829s | 0.000813s | byte equality observed |
| minus_qq_test.test | 10 | 0.000796s | 0.000799s | 0.000787s | byte equality observed |
| minus_v_test.test | 10 | 0.000793s | 0.000808s | 0.000776s | byte equality observed |
| minus_vv_test.test | 10 | 0.000820s | 0.000799s | 0.000798s | byte equality observed |
| mul_eq_mm_test.test | 10 | 0.000816s | 0.000791s | 0.000803s | byte equality observed |
| mul_eq_ms_test.test | 10 | 0.000797s | 0.000780s | 0.000806s | byte equality observed |
| mul_eq_qq_test.test | 10 | 0.000809s | 0.000803s | 0.000820s | byte equality observed |
| mul_eq_qs_test.test | 10 | 0.000812s | 0.000777s | 0.000785s | byte equality observed |
| mul_eq_vs_test.test | 10 | 0.000790s | 0.000808s | 0.000790s | byte equality observed |
| mul_mm_test.test | 10 | 0.000812s | 0.000836s | 0.000785s | byte equality observed |
| mul_ms_test.test | 10 | 0.000805s | 0.000807s | 0.000782s | byte equality observed |
| mul_mv_test.test | 10 | 0.000820s | 0.000822s | 0.000788s | byte equality observed |
| mul_qq_test.test | 10 | 0.000829s | 0.000811s | 0.000788s | byte equality observed |
| mul_qs_test.test | 10 | 0.000814s | 0.000818s | 0.000784s | byte equality observed |
| mul_qv_test.test | 10 | 0.000818s | 0.000814s | 0.000802s | byte equality observed |
| mul_sm_test.test | 10 | 0.000832s | 0.000808s | 0.000803s | byte equality observed |
| mul_sv_test.test | 10 | 0.000820s | 0.000798s | 0.000784s | byte equality observed |
| mul_vm_test.test | 10 | 0.000815s | 0.000807s | 0.000785s | byte equality observed |
| mul_vs_test.test | 10 | 0.000794s | 0.000817s | 0.000796s | byte equality observed |
| neg_col_test.test | 10 | 0.000812s | 0.000820s | 0.000818s | byte equality observed |
| neg_row_test.test | 10 | 0.000839s | 0.000793s | 0.000801s | byte equality observed |
| normalize_q_test.test | 10 | 0.000813s | 0.000825s | 0.000777s | byte equality observed |
| normalize_v_test.test | 10 | 0.000839s | 0.000819s | 0.000785s | byte equality observed |
| plus_eq_mm_test.test | 10 | 0.000806s | 0.000830s | 0.000808s | byte equality observed |
| plus_eq_qq_test.test | 10 | 0.000782s | 0.000815s | 0.000825s | byte equality observed |
| plus_eq_vv_test.test | 10 | 0.000791s | 0.000793s | 0.000796s | byte equality observed |
| plus_mm_test.test | 10 | 0.000813s | 0.000818s | 0.000831s | byte equality observed |
| plus_qq_test.test | 10 | 0.000798s | 0.000810s | 0.000842s | byte equality observed |
| plus_vv_test.test | 10 | 0.000817s | 0.000801s | 0.000798s | byte equality observed |
| projection_test.test | 10 | 0.000783s | 0.000820s | 0.000805s | byte equality observed |
| quat_traits_array_test.test | 10 | 0.000773s | 0.000837s | 0.000825s | byte equality observed |
| quat_traits_std_array_test.test | 10 | 0.000770s | 0.000769s | 0.000786s | byte equality observed |
| rot_mat_test.test | 1 | 0.023333s | 0.022047s | 0.026415s | byte equality observed |
| rot_quat_test.test | 10 | 0.000748s | 0.000743s | 0.000747s | byte equality observed |
| rotx_mat_test.test | 10 | 0.000745s | 0.000764s | 0.000739s | byte equality observed |
| rotx_quat_test.test | 10 | 0.000816s | 0.000801s | 0.000791s | byte equality observed |
| roty_mat_test.test | 10 | 0.000844s | 0.000829s | 0.000819s | byte equality observed |
| roty_quat_test.test | 10 | 0.000828s | 0.000806s | 0.000789s | byte equality observed |
| rotz_mat_test.test | 10 | 0.000832s | 0.000829s | 0.000812s | byte equality observed |
| rotz_quat_test.test | 10 | 0.000815s | 0.000798s | 0.000792s | byte equality observed |
| row_mat_test.test | 10 | 0.000810s | 0.000820s | 0.000797s | byte equality observed |
| row_test.test | 10 | 0.000801s | 0.000816s | 0.000810s | byte equality observed |
| scalar_cast_m_test.test | 10 | 0.000802s | 0.000793s | 0.000798s | byte equality observed |
| scalar_cast_q_test.test | 10 | 0.000792s | 0.000808s | 0.000784s | byte equality observed |
| scalar_cast_v_test.test | 10 | 0.000812s | 0.000775s | 0.000808s | byte equality observed |
| slerp_test.test | 2 | 0.011053s | 0.009428s | 0.009806s | byte equality observed |
| swap_cols_test.test | 10 | 0.000740s | 0.000723s | 0.000732s | byte equality observed |
| swap_rows_test.test | 10 | 0.000742s | 0.000747s | 0.000732s | byte equality observed |
| swizzle2_test.test | 10 | 0.000773s | 0.000776s | 0.000811s | byte equality observed |
| swizzle2_test2.test | 10 | 0.000809s | 0.000798s | 0.000816s | byte equality observed |
| swizzle2_test3.test | 10 | 0.000816s | 0.000785s | 0.000781s | byte equality observed |
| swizzle2_test4.test | 10 | 0.000830s | 0.000788s | 0.000823s | byte equality observed |
| swizzle3_test.test | 10 | 0.000819s | 0.000830s | 0.000778s | byte equality observed |
| swizzle3_test2.test | 10 | 0.000799s | 0.000797s | 0.000797s | byte equality observed |
| swizzle3_test3.test | 10 | 0.000822s | 0.000802s | 0.000788s | byte equality observed |
| swizzle3_test4.test | 10 | 0.000817s | 0.000807s | 0.000793s | byte equality observed |
| swizzle4_test.test | 10 | 0.000828s | 0.000829s | 0.000811s | byte equality observed |
| swizzle4_test2.test | 10 | 0.000815s | 0.000825s | 0.000815s | byte equality observed |
| swizzle4_test3.test | 10 | 0.000806s | 0.000793s | 0.000798s | byte equality observed |
| swizzle4_test4.test | 10 | 0.000811s | 0.000823s | 0.000806s | byte equality observed |
| to_string_test.test | 10 | 0.000837s | 0.000810s | 0.000847s | byte equality observed |
| transform_test.test | 10 | 0.000837s | 0.000789s | 0.000805s | byte equality observed |
| translation_mat_test.test | 10 | 0.000795s | 0.000793s | 0.000789s | byte equality observed |
| translation_test.test | 10 | 0.000806s | 0.000809s | 0.000770s | byte equality observed |
| transpose_test.test | 10 | 0.000794s | 0.000787s | 0.000791s | byte equality observed |
| vec_index_test.test | 10 | 0.000780s | 0.000782s | 0.000771s | byte equality observed |
| vec_register_test.test | 10 | 0.000798s | 0.000790s | 0.000788s | byte equality observed |
| vec_traits_array_test.test | 10 | 0.000813s | 0.000791s | 0.000798s | byte equality observed |
| vec_traits_gnuc_test.test | 10 | 0.000797s | 0.000803s | 0.000818s | byte equality observed |
| vec_traits_std_array_test.test | 10 | 0.000793s | 0.000814s | 0.000825s | byte equality observed |
| zero_mat_test.test | 10 | 0.000798s | 0.000814s | 0.000794s | byte equality observed |
| zero_quat_test.test | 10 | 0.000812s | 0.000803s | 0.000778s | byte equality observed |
| zero_vec_test.test | 10 | 0.000815s | 0.000809s | 0.000791s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
