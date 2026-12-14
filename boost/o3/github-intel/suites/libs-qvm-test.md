# libs/qvm/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| math_test.test | RUN | 0.198952 | 0.553650 | 0.579403 | 0.001711 | 0.001642 | 0.001447 |
| mat_traits_array_test.test | RUN | 0.152029 | 0.555437 | 0.463490 | 0.001242 | 0.001275 | 0.001072 |
| mat_traits_std_array_test.test | RUN | 0.152167 | 0.422083 | 0.464205 | 0.001552 | 0.001244 | 0.001022 |
| vec_traits_array_test.test | RUN | 0.131531 | 0.431037 | 0.395656 | 0.001216 | 0.001182 | 0.001015 |
| vec_traits_gnuc_test.test | RUN | 0.246446 | 0.517551 | 0.730971 | 0.001142 | 0.001373 | 0.001019 |
| vec_traits_std_array_test.test | RUN | 0.134070 | 0.333109 | 0.390250 | 0.001399 | 0.001388 | 0.001247 |
| quat_traits_array_test.test | RUN | 0.132388 | 0.452171 | 0.384250 | 0.001234 | 0.001173 | 0.001068 |
| quat_traits_std_array_test.test | RUN | 0.128317 | 0.335754 | 0.385676 | 0.001307 | 0.001256 | 0.001128 |
| access_m_test.test | RUN | 0.215177 | 0.801132 | 0.864928 | 0.001388 | 0.001234 | 0.001076 |
| access_m_fail1.test | COMPILE_FAIL | 0.020880 | 0.033872 | 0.054860 | — | — | — |
| access_m_fail2.test | COMPILE_FAIL | 0.020454 | 0.035105 | 0.054804 | — | — | — |
| access_q_test.test | RUN | 0.175948 | 0.411875 | 0.526306 | 0.001226 | 0.001184 | 0.001179 |
| access_q_fail.test | COMPILE_FAIL | 0.015680 | 0.026664 | 0.047394 | — | — | — |
| access_v_test.test | RUN | 0.175846 | 0.431467 | 0.522393 | 0.001147 | 0.001188 | 0.001168 |
| access_v_fail1.test | COMPILE_FAIL | 0.014231 | 0.024819 | 0.041966 | — | — | — |
| access_v_fail2.test | COMPILE_FAIL | 0.015826 | 0.024882 | 0.043954 | — | — | — |
| assign_test.test | RUN | 0.268714 | 0.670829 | 0.922348 | 0.001407 | 0.001353 | 0.001249 |
| to_string_test.test | RUN | 0.320851 | 1.155652 | 5.581008 | 0.001215 | 0.001449 | 0.001291 |
| cmp_vv_test.test | RUN | 0.214696 | 0.558308 | 0.636434 | 0.001350 | 0.001226 | 0.001182 |
| cross_test.test | RUN | 0.216852 | 0.497938 | 0.616488 | 0.001293 | 0.001404 | 0.001219 |
| div_eq_vs_test.test | RUN | 0.207344 | 0.466216 | 0.611503 | 0.000894 | 0.001319 | 0.001215 |
| div_vs_test.test | RUN | 0.212488 | 0.584143 | 0.650055 | 0.001419 | 0.001365 | 0.001065 |
| dot_vv_test.test | RUN | 0.199219 | 0.511934 | 0.601832 | 0.001124 | 0.001216 | 0.001135 |
| eq_vv_test.test | RUN | 0.229503 | 0.576146 | 0.681844 | 0.001451 | 0.001387 | 0.001195 |
| mag_v_test.test | RUN | 0.202164 | 0.472231 | 0.584254 | 0.001468 | 0.001352 | 0.001054 |
| mag_sqr_v_test.test | RUN | 0.202181 | 0.478101 | 0.559710 | 0.001230 | 0.001352 | 0.000981 |
| minus_v_test.test | RUN | 0.206178 | 0.554821 | 0.647028 | 0.001251 | 0.001111 | 0.001056 |
| minus_eq_vv_test.test | RUN | 0.209725 | 0.535911 | 0.624104 | 0.001149 | 0.001428 | 0.001026 |
| minus_vv_test.test | RUN | 0.213394 | 0.583414 | 0.633739 | 0.001177 | 0.001303 | 0.001105 |
| mul_eq_vs_test.test | RUN | 0.203346 | 0.480369 | 0.615048 | 0.001288 | 0.001165 | 0.001103 |
| mul_vs_test.test | RUN | 0.212534 | 0.581732 | 0.652567 | 0.001250 | 0.001303 | 0.001067 |
| mul_sv_test.test | RUN | 0.219549 | 0.584450 | 0.636510 | 0.001166 | 0.001294 | 0.000925 |
| mul_vm_test.test | RUN | 0.295918 | 1.048630 | 0.983527 | 0.001223 | 0.001154 | 0.001078 |
| normalize_v_test.test | RUN | 0.220578 | 0.717011 | 0.670173 | 0.001381 | 0.001325 | 0.001169 |
| plus_eq_vv_test.test | RUN | 0.205329 | 0.531723 | 0.615682 | 0.001107 | 0.001325 | 0.001201 |
| plus_vv_test.test | RUN | 0.218347 | 0.587995 | 0.665020 | 0.001251 | 0.001246 | 0.001058 |
| scalar_cast_v_test.test | RUN | 0.199862 | 0.430169 | 0.572451 | 0.001163 | 0.001201 | 0.001185 |
| vec_index_test.test | RUN | 0.175775 | 0.440451 | 0.503733 | 0.001024 | 0.001218 | 0.001078 |
| vec_register_test.test | RUN | 0.114044 | 0.401307 | 0.366316 | 0.001270 | 0.001272 | 0.001196 |
| cmp_mm_test.test | RUN | 0.370208 | 1.277239 | 1.361530 | 0.001512 | 0.001273 | 0.001148 |
| determinant_test.test | RUN | 0.236372 | 0.655863 | 0.725086 | 0.001512 | 0.001164 | 0.001236 |
| div_eq_ms_test.test | RUN | 0.238719 | 0.600284 | 0.817122 | 0.001169 | 0.001298 | 0.001346 |
| div_ms_test.test | RUN | 0.291036 | 0.959719 | 0.993694 | 0.001300 | 0.001260 | 0.001191 |
| eq_mm_test.test | RUN | 0.346419 | 1.193786 | 1.290615 | 0.001148 | 0.001102 | 0.001108 |
| minus_m_test.test | RUN | 0.278986 | 0.950120 | 0.968909 | 0.001114 | 0.001191 | 0.001122 |
| minus_eq_mm_test.test | RUN | 0.270098 | 0.878868 | 0.898448 | 0.001216 | 0.001283 | 0.001145 |
| minus_mm_test.test | RUN | 0.300340 | 1.118706 | 1.054285 | 0.001219 | 0.001225 | 0.001119 |
| mul_eq_mm_test.test | RUN | 0.251895 | 0.817836 | 0.790865 | 0.001248 | 0.001349 | 0.001250 |
| mul_eq_ms_test.test | RUN | 0.241207 | 0.603759 | 0.825614 | 0.001231 | 0.001124 | 0.001098 |
| mul_mm_test.test | RUN | 0.349084 | 1.853631 | 1.341509 | 0.001358 | 0.001204 | 0.001231 |
| mul_ms_test.test | RUN | 0.295409 | 0.958334 | 1.009793 | 0.001300 | 0.001297 | 0.001090 |
| mul_sm_test.test | RUN | 0.297384 | 0.954623 | 1.012296 | 0.001411 | 0.001230 | 0.001207 |
| mul_mv_test.test | RUN | 0.298898 | 1.025454 | 1.044035 | 0.001294 | 0.001061 | 0.001215 |
| inverse_m_test.test | RUN | 0.411046 | 1.895853 | 1.468949 | 0.001511 | 0.001245 | 0.001199 |
| plus_eq_mm_test.test | RUN | 0.280083 | 0.879043 | 0.895455 | 0.001521 | 0.001279 | 0.001246 |
| plus_mm_test.test | RUN | 0.300377 | 1.117010 | 1.057365 | 0.001178 | 0.001278 | 0.001123 |
| scalar_cast_m_test.test | RUN | 0.227110 | 0.500757 | 0.666232 | 0.001193 | 0.001451 | 0.001185 |
| mat_index_test.test | RUN | 0.183915 | 0.476061 | 0.569631 | 0.001205 | 0.001374 | 0.001247 |
| cmp_qq_test.test | RUN | 0.204902 | 0.438111 | 0.552811 | 0.001422 | 0.001157 | 0.001247 |
| conjugate_test.test | RUN | 0.195003 | 0.456529 | 0.569632 | 0.001250 | 0.001317 | 0.001196 |
| normalize_q_test.test | RUN | 0.200285 | 0.504942 | 0.581716 | 0.001159 | 0.001333 | 0.001112 |
| div_eq_qs_test.test | RUN | 0.197567 | 0.428659 | 0.559400 | 0.001205 | 0.001121 | 0.001082 |
| div_qs_test.test | RUN | 0.205748 | 0.460189 | 0.570286 | 0.001296 | 0.001171 | 0.001158 |
| dot_qq_test.test | RUN | 0.199122 | 0.439180 | 0.567535 | 0.001241 | 0.001378 | 0.001163 |
| eq_qq_test.test | RUN | 0.202189 | 0.466225 | 0.570351 | 0.001153 | 0.001386 | 0.001069 |
| inverse_q_test.test | RUN | 0.242996 | 0.613596 | 0.719052 | 0.001243 | 0.001165 | 0.001106 |
| mag_q_test.test | RUN | 0.203881 | 0.448876 | 0.556276 | 0.001435 | 0.001130 | 0.001046 |
| mag_sqr_q_test.test | RUN | 0.198451 | 0.445144 | 0.552888 | 0.001324 | 0.001364 | 0.001108 |
| minus_q_test.test | RUN | 0.195310 | 0.453639 | 0.559425 | 0.001316 | 0.001314 | 0.001110 |
| minus_eq_qq_test.test | RUN | 0.198825 | 0.451679 | 0.558007 | 0.001360 | 0.001175 | 0.001136 |
| minus_qq_test.test | RUN | 0.207325 | 0.465758 | 0.570180 | 0.001414 | 0.001117 | 0.001168 |
| mul_eq_qs_test.test | RUN | 0.196954 | 0.421323 | 0.560993 | 0.001375 | 0.001334 | 0.001092 |
| mul_qs_test.test | RUN | 0.197881 | 0.450644 | 0.554846 | 0.001295 | 0.001382 | 0.001211 |
| mul_qv_test.test | RUN | 0.247102 | 0.625569 | 0.733801 | 0.001246 | 0.001217 | 0.001128 |
| mul_qq_test.test | RUN | 0.244465 | 0.634982 | 0.713174 | 0.001474 | 0.001390 | 0.001135 |
| mul_eq_qq_test.test | RUN | 0.237235 | 0.625431 | 0.704828 | 0.001318 | 0.001242 | 0.001081 |
| plus_eq_qq_test.test | RUN | 0.198455 | 0.454848 | 0.564502 | 0.001608 | 0.001197 | 0.001141 |
| plus_qq_test.test | RUN | 0.202435 | 0.461990 | 0.562339 | 0.001300 | 0.001312 | 0.001088 |
| scalar_cast_q_test.test | RUN | 0.202043 | 0.429577 | 0.558489 | 0.001266 | 0.001194 | 0.001016 |
| slerp_test.test | RUN | 0.217016 | 0.906599 | 0.667622 | 0.015525 | 0.013054 | 0.013064 |
| convert_to_test.test | RUN | 0.298578 | 0.809903 | 1.059512 | 0.001448 | 0.001186 | 0.001182 |
| rot_mat_test.test | RUN | 0.487851 | 3.784033 | 3.315849 | 0.032215 | 0.033077 | 0.034154 |
| rot_quat_test.test | RUN | 0.250969 | 0.749488 | 0.723308 | 0.001316 | 0.001262 | 0.001186 |
| rotx_mat_test.test | RUN | 0.273166 | 0.966004 | 0.960608 | 0.001222 | 0.001235 | 0.001250 |
| rotx_quat_test.test | RUN | 0.245560 | 0.634937 | 0.681912 | 0.001233 | 0.001239 | 0.001152 |
| roty_mat_test.test | RUN | 0.274806 | 1.006739 | 0.965385 | 0.001397 | 0.001268 | 0.001222 |
| roty_quat_test.test | RUN | 0.245373 | 0.636406 | 0.687900 | 0.001262 | 0.001312 | 0.001185 |
| rotz_mat_test.test | RUN | 0.289900 | 1.095886 | 0.959549 | 0.001227 | 0.001145 | 0.001166 |
| rotz_quat_test.test | RUN | 0.237686 | 0.641460 | 0.699951 | 0.001142 | 0.001462 | 0.001216 |
| zero_vec_test.test | RUN | 0.208191 | 0.557325 | 0.598447 | 0.001346 | 0.001217 | 0.001088 |
| zero_mat_test.test | RUN | 0.257029 | 0.899076 | 0.841015 | 0.001170 | 0.001226 | 0.001062 |
| zero_quat_test.test | RUN | 0.191991 | 0.460235 | 0.529086 | 0.001273 | 0.001221 | 0.001139 |
| identity_mat_test.test | RUN | 0.228747 | 0.673260 | 0.708592 | 0.001150 | 0.001260 | 0.001010 |
| identity_quat_test.test | RUN | 0.195899 | 0.441922 | 0.548371 | 0.001311 | 0.001410 | 0.001080 |
| col_test.test | RUN | 0.382264 | 1.419391 | 1.588475 | 0.001169 | 0.001261 | 0.001129 |
| col_mat_test.test | RUN | 0.241962 | 0.633429 | 0.758150 | 0.001387 | 0.001399 | 0.001206 |
| neg_col_test.test | RUN | 0.283539 | 0.895065 | 0.955281 | 0.001218 | 0.001206 | 0.001209 |
| neg_row_test.test | RUN | 0.292329 | 0.884007 | 0.978303 | 0.001345 | 0.001406 | 0.001128 |
| del_col_test.test | RUN | 0.295649 | 0.992542 | 1.003751 | 0.001604 | 0.001380 | 0.001143 |
| del_row_test.test | RUN | 0.293424 | 0.958295 | 0.985398 | 0.001169 | 0.001202 | 0.001132 |
| del_row_col_test.test | RUN | 0.414292 | 1.784165 | 1.821139 | 0.001355 | 0.001230 | 0.001107 |
| swap_cols_test.test | RUN | 0.522679 | 2.420234 | 2.256040 | 0.001445 | 0.001380 | 0.001209 |
| swap_rows_test.test | RUN | 0.588939 | 2.552868 | 2.249672 | 0.001393 | 0.001106 | 0.001105 |
| diag_test.test | RUN | 0.258096 | 0.649636 | 0.863827 | 0.001206 | 0.001261 | 0.001106 |
| diag_mat_test.test | RUN | 0.258453 | 0.632348 | 0.756032 | 0.001277 | 0.001162 | 0.001156 |
| row_test.test | RUN | 0.381953 | 1.393809 | 1.580850 | 0.001421 | 0.001201 | 0.001168 |
| row_mat_test.test | RUN | 0.252023 | 0.599167 | 0.735299 | 0.001365 | 0.001300 | 0.001233 |
| transpose_test.test | RUN | 0.301303 | 0.955240 | 1.030281 | 0.001398 | 0.001233 | 0.001117 |
| translation_test.test | RUN | 0.244091 | 0.602370 | 0.751155 | 0.000965 | 0.000906 | 0.001058 |
| translation_mat_test.test | RUN | 0.260573 | 0.599720 | 0.831647 | 0.001015 | 0.001305 | 0.001062 |
| swizzle_const_fail.test | COMPILE_FAIL | 0.087690 | 0.168494 | 0.217125 | — | — | — |
| swizzle2_test2.test | RUN | 0.107716 | 0.261047 | 0.305385 | 0.001174 | 0.001338 | 0.001078 |
| swizzle2_test3.test | RUN | 0.104473 | 0.256006 | 0.309549 | 0.001256 | 0.001270 | 0.001046 |
| swizzle2_test4.test | RUN | 0.102153 | 0.258557 | 0.300567 | 0.001185 | 0.001268 | 0.001045 |
| swizzle2_test.test | RUN | 0.337200 | 0.694572 | 0.967452 | 0.001292 | 0.001165 | 0.001180 |
| swizzle3_test2.test | RUN | 0.117438 | 0.274440 | 0.341641 | 0.001104 | 0.001297 | 0.001064 |
| swizzle3_test3.test | RUN | 0.117184 | 0.268774 | 0.342573 | 0.001212 | 0.001313 | 0.000865 |
| swizzle3_test4.test | RUN | 0.118401 | 0.277723 | 0.347447 | 0.001194 | 0.001269 | 0.001079 |
| swizzle3_test.test | RUN | 0.341083 | 0.712670 | 0.966921 | 0.001152 | 0.001162 | 0.001196 |
| swizzle4_test2.test | RUN | 0.195563 | 0.380289 | 0.539122 | 0.001214 | 0.001380 | 0.001184 |
| swizzle4_test3.test | RUN | 0.195859 | 0.399527 | 0.542549 | 0.001200 | 0.001351 | 0.001034 |
| swizzle4_test4.test | RUN | 0.200053 | 0.381760 | 0.528155 | 0.001200 | 0.001204 | 0.001084 |
| swizzle4_test.test | RUN | 0.349097 | 0.786265 | 1.000770 | 0.001207 | 0.001353 | 0.001075 |
| deduce_scalar_test.test | COMPILE | 0.018128 | 0.037861 | 0.052067 | — | — | — |
| deduce_scalar_mq_test.test | RUN | 0.126482 | 0.300003 | 0.364804 | 0.000910 | 0.000861 | 0.001146 |
| deduce_scalar_mv_test.test | RUN | 0.147335 | 0.351729 | 0.447280 | 0.001342 | 0.001104 | 0.001208 |
| deduce_scalar_fail.test | COMPILE_FAIL | 0.013653 | 0.023215 | 0.043258 | — | — | — |
| deduce_mat_test.test | COMPILE | 0.014862 | 0.033214 | 0.048887 | — | — | — |
| deduce_quat_test.test | COMPILE | 0.015726 | 0.031533 | 0.046410 | — | — | — |
| deduce_vec_test.test | COMPILE | 0.015522 | 0.031852 | 0.044509 | — | — | — |
| interop_test.test | RUN | 0.158202 | 0.437744 | 0.628110 | 0.000563 | 0.000552 | 0.001197 |
| transform_test.test | RUN | 0.287763 | 0.571430 | 0.864665 | 0.000979 | 0.000875 | 0.000797 |
| projection_test.test | RUN | 0.209184 | 0.483324 | 0.520331 | 0.000939 | 0.000917 | 0.000836 |
| scalar_traits_test.test | COMPILE | 0.016104 | 0.034228 | 0.049937 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.980× | 0.980×, 0.980× | 0.998× |
| clang | 1.016× | 1.015×, 1.017× | 0.986× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| access_m_test.test | 10 | 0.000801s | 0.000788s | 0.000793s | byte equality observed |
| access_q_test.test | 10 | 0.000795s | 0.000797s | 0.000803s | byte equality observed |
| access_v_test.test | 10 | 0.000806s | 0.000815s | 0.000827s | byte equality observed |
| assign_test.test | 10 | 0.000797s | 0.000788s | 0.000806s | byte equality observed |
| cmp_mm_test.test | 10 | 0.000813s | 0.000823s | 0.000788s | byte equality observed |
| cmp_qq_test.test | 10 | 0.000815s | 0.000818s | 0.000782s | byte equality observed |
| cmp_vv_test.test | 10 | 0.000813s | 0.000823s | 0.000801s | byte equality observed |
| col_mat_test.test | 10 | 0.000809s | 0.000843s | 0.000811s | byte equality observed |
| col_test.test | 10 | 0.000827s | 0.000827s | 0.000835s | byte equality observed |
| conjugate_test.test | 10 | 0.000816s | 0.000814s | 0.000840s | byte equality observed |
| convert_to_test.test | 10 | 0.000807s | 0.000825s | 0.000773s | byte equality observed |
| cross_test.test | 10 | 0.000802s | 0.000809s | 0.000815s | byte equality observed |
| deduce_scalar_mq_test.test | 10 | 0.000822s | 0.000810s | 0.000802s | byte equality observed |
| deduce_scalar_mv_test.test | 10 | 0.000813s | 0.000801s | 0.000789s | byte equality observed |
| del_col_test.test | 10 | 0.000806s | 0.000779s | 0.000788s | byte equality observed |
| del_row_col_test.test | 10 | 0.000823s | 0.000788s | 0.000806s | byte equality observed |
| del_row_test.test | 10 | 0.000818s | 0.000806s | 0.000792s | byte equality observed |
| determinant_test.test | 10 | 0.000806s | 0.000809s | 0.000802s | byte equality observed |
| diag_mat_test.test | 10 | 0.000781s | 0.000800s | 0.000806s | byte equality observed |
| diag_test.test | 10 | 0.000798s | 0.000835s | 0.000792s | byte equality observed |
| div_eq_ms_test.test | 10 | 0.000797s | 0.000795s | 0.000799s | byte equality observed |
| div_eq_qs_test.test | 10 | 0.000808s | 0.000803s | 0.000793s | byte equality observed |
| div_eq_vs_test.test | 10 | 0.000813s | 0.000800s | 0.000796s | byte equality observed |
| div_ms_test.test | 10 | 0.000812s | 0.000805s | 0.000795s | byte equality observed |
| div_qs_test.test | 10 | 0.000798s | 0.000841s | 0.000810s | byte equality observed |
| div_vs_test.test | 10 | 0.000826s | 0.000824s | 0.000790s | byte equality observed |
| dot_qq_test.test | 10 | 0.000800s | 0.000797s | 0.000810s | byte equality observed |
| dot_vv_test.test | 10 | 0.000826s | 0.000812s | 0.000784s | byte equality observed |
| eq_mm_test.test | 10 | 0.000840s | 0.000809s | 0.000842s | byte equality observed |
| eq_qq_test.test | 10 | 0.000814s | 0.000813s | 0.000827s | byte equality observed |
| eq_vv_test.test | 10 | 0.000831s | 0.000806s | 0.000835s | byte equality observed |
| identity_mat_test.test | 10 | 0.000807s | 0.000801s | 0.000816s | byte equality observed |
| identity_quat_test.test | 10 | 0.000803s | 0.000807s | 0.000803s | byte equality observed |
| interop_test.test | 10 | 0.000372s | 0.000372s | 0.000817s | byte equality observed |
| inverse_m_test.test | 10 | 0.000850s | 0.000870s | 0.000835s | byte equality observed |
| inverse_q_test.test | 10 | 0.000807s | 0.000817s | 0.000822s | byte equality observed |
| mag_q_test.test | 10 | 0.000818s | 0.000795s | 0.000812s | byte equality observed |
| mag_sqr_q_test.test | 10 | 0.000826s | 0.000788s | 0.000832s | byte equality observed |
| mag_sqr_v_test.test | 10 | 0.000799s | 0.000794s | 0.000804s | byte equality observed |
| mag_v_test.test | 10 | 0.000822s | 0.000802s | 0.000826s | byte equality observed |
| mat_index_test.test | 10 | 0.000831s | 0.000812s | 0.000818s | byte equality observed |
| mat_traits_array_test.test | 10 | 0.000803s | 0.000825s | 0.000801s | byte equality observed |
| mat_traits_std_array_test.test | 10 | 0.000779s | 0.000805s | 0.000804s | byte equality observed |
| math_test.test | 10 | 0.001210s | 0.001179s | 0.001074s | byte equality observed |
| minus_eq_mm_test.test | 10 | 0.000783s | 0.000767s | 0.000797s | byte equality observed |
| minus_eq_qq_test.test | 10 | 0.000811s | 0.000813s | 0.000797s | byte equality observed |
| minus_eq_vv_test.test | 10 | 0.000811s | 0.000817s | 0.000817s | byte equality observed |
| minus_m_test.test | 10 | 0.000812s | 0.000841s | 0.000820s | byte equality observed |
| minus_mm_test.test | 10 | 0.000820s | 0.000819s | 0.000805s | byte equality observed |
| minus_q_test.test | 10 | 0.000814s | 0.000795s | 0.000822s | byte equality observed |
| minus_qq_test.test | 10 | 0.000809s | 0.000817s | 0.000837s | byte equality observed |
| minus_v_test.test | 10 | 0.000831s | 0.000833s | 0.000831s | byte equality observed |
| minus_vv_test.test | 10 | 0.000821s | 0.000821s | 0.000799s | byte equality observed |
| mul_eq_mm_test.test | 10 | 0.000814s | 0.000826s | 0.000800s | byte equality observed |
| mul_eq_ms_test.test | 10 | 0.000816s | 0.000826s | 0.000815s | byte equality observed |
| mul_eq_qq_test.test | 10 | 0.000836s | 0.000824s | 0.000828s | byte equality observed |
| mul_eq_qs_test.test | 10 | 0.000810s | 0.000794s | 0.000821s | byte equality observed |
| mul_eq_vs_test.test | 10 | 0.000801s | 0.000806s | 0.000792s | byte equality observed |
| mul_mm_test.test | 10 | 0.000791s | 0.000843s | 0.000836s | byte equality observed |
| mul_ms_test.test | 10 | 0.000798s | 0.000803s | 0.000786s | byte equality observed |
| mul_mv_test.test | 10 | 0.000809s | 0.000815s | 0.000802s | byte equality observed |
| mul_qq_test.test | 10 | 0.000796s | 0.000786s | 0.000815s | byte equality observed |
| mul_qs_test.test | 10 | 0.000774s | 0.000813s | 0.000804s | byte equality observed |
| mul_qv_test.test | 10 | 0.000808s | 0.000817s | 0.000820s | byte equality observed |
| mul_sm_test.test | 10 | 0.000809s | 0.000800s | 0.000822s | byte equality observed |
| mul_sv_test.test | 10 | 0.000793s | 0.000795s | 0.000838s | byte equality observed |
| mul_vm_test.test | 10 | 0.000802s | 0.000820s | 0.000810s | byte equality observed |
| mul_vs_test.test | 10 | 0.000803s | 0.000816s | 0.000806s | byte equality observed |
| neg_col_test.test | 10 | 0.000828s | 0.000809s | 0.000811s | byte equality observed |
| neg_row_test.test | 10 | 0.000831s | 0.000811s | 0.000772s | byte equality observed |
| normalize_q_test.test | 10 | 0.000819s | 0.000822s | 0.000816s | byte equality observed |
| normalize_v_test.test | 10 | 0.000809s | 0.000815s | 0.000842s | byte equality observed |
| plus_eq_mm_test.test | 10 | 0.000832s | 0.000786s | 0.000832s | byte equality observed |
| plus_eq_qq_test.test | 10 | 0.000825s | 0.000785s | 0.000826s | byte equality observed |
| plus_eq_vv_test.test | 10 | 0.000798s | 0.000827s | 0.000785s | byte equality observed |
| plus_mm_test.test | 10 | 0.000810s | 0.000808s | 0.000795s | byte equality observed |
| plus_qq_test.test | 10 | 0.000816s | 0.000782s | 0.000801s | byte equality observed |
| plus_vv_test.test | 10 | 0.000806s | 0.000803s | 0.000777s | byte equality observed |
| projection_test.test | 10 | 0.000816s | 0.000780s | 0.000804s | byte equality observed |
| quat_traits_array_test.test | 10 | 0.000818s | 0.000794s | 0.000830s | byte equality observed |
| quat_traits_std_array_test.test | 10 | 0.000802s | 0.000770s | 0.000768s | byte equality observed |
| rot_mat_test.test | 1 | 0.023263s | 0.022337s | 0.027041s | byte equality observed |
| rot_quat_test.test | 10 | 0.000749s | 0.000728s | 0.000735s | byte equality observed |
| rotx_mat_test.test | 10 | 0.000745s | 0.000757s | 0.000724s | byte equality observed |
| rotx_quat_test.test | 10 | 0.000813s | 0.000778s | 0.000809s | byte equality observed |
| roty_mat_test.test | 10 | 0.000849s | 0.000825s | 0.000803s | byte equality observed |
| roty_quat_test.test | 10 | 0.000837s | 0.000817s | 0.000813s | byte equality observed |
| rotz_mat_test.test | 10 | 0.000838s | 0.000836s | 0.000847s | byte equality observed |
| rotz_quat_test.test | 10 | 0.000815s | 0.000816s | 0.000793s | byte equality observed |
| row_mat_test.test | 10 | 0.000799s | 0.000795s | 0.000803s | byte equality observed |
| row_test.test | 10 | 0.000808s | 0.000806s | 0.000795s | byte equality observed |
| scalar_cast_m_test.test | 10 | 0.000797s | 0.000793s | 0.000829s | byte equality observed |
| scalar_cast_q_test.test | 10 | 0.000832s | 0.000794s | 0.000802s | byte equality observed |
| scalar_cast_v_test.test | 10 | 0.000806s | 0.000777s | 0.000785s | byte equality observed |
| slerp_test.test | 2 | 0.011010s | 0.009497s | 0.009789s | byte equality observed |
| swap_cols_test.test | 10 | 0.000730s | 0.000732s | 0.000746s | byte equality observed |
| swap_rows_test.test | 10 | 0.000754s | 0.000756s | 0.000751s | byte equality observed |
| swizzle2_test.test | 10 | 0.000769s | 0.000848s | 0.000792s | byte equality observed |
| swizzle2_test2.test | 10 | 0.000801s | 0.000826s | 0.000793s | byte equality observed |
| swizzle2_test3.test | 10 | 0.000796s | 0.000802s | 0.000816s | byte equality observed |
| swizzle2_test4.test | 10 | 0.000797s | 0.000829s | 0.000809s | byte equality observed |
| swizzle3_test.test | 10 | 0.000803s | 0.000788s | 0.000777s | byte equality observed |
| swizzle3_test2.test | 10 | 0.000800s | 0.000836s | 0.000844s | byte equality observed |
| swizzle3_test3.test | 10 | 0.000792s | 0.000798s | 0.000801s | byte equality observed |
| swizzle3_test4.test | 10 | 0.000793s | 0.000797s | 0.000795s | byte equality observed |
| swizzle4_test.test | 10 | 0.000796s | 0.000842s | 0.000789s | byte equality observed |
| swizzle4_test2.test | 10 | 0.000805s | 0.000789s | 0.000806s | byte equality observed |
| swizzle4_test3.test | 10 | 0.000812s | 0.000808s | 0.000788s | byte equality observed |
| swizzle4_test4.test | 10 | 0.000833s | 0.000781s | 0.000775s | byte equality observed |
| to_string_test.test | 10 | 0.000844s | 0.000850s | 0.000839s | byte equality observed |
| transform_test.test | 10 | 0.000822s | 0.000804s | 0.000808s | byte equality observed |
| translation_mat_test.test | 10 | 0.000803s | 0.000791s | 0.000807s | byte equality observed |
| translation_test.test | 10 | 0.000797s | 0.000797s | 0.000834s | byte equality observed |
| transpose_test.test | 10 | 0.000816s | 0.000815s | 0.000793s | byte equality observed |
| vec_index_test.test | 10 | 0.000789s | 0.000844s | 0.000806s | byte equality observed |
| vec_register_test.test | 10 | 0.000792s | 0.000815s | 0.000798s | byte equality observed |
| vec_traits_array_test.test | 10 | 0.000790s | 0.000828s | 0.000806s | byte equality observed |
| vec_traits_gnuc_test.test | 10 | 0.000793s | 0.000791s | 0.000810s | byte equality observed |
| vec_traits_std_array_test.test | 10 | 0.000813s | 0.000780s | 0.000764s | byte equality observed |
| zero_mat_test.test | 10 | 0.000824s | 0.000800s | 0.000794s | byte equality observed |
| zero_quat_test.test | 10 | 0.000829s | 0.000797s | 0.000798s | byte equality observed |
| zero_vec_test.test | 10 | 0.000807s | 0.000796s | 0.000827s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
