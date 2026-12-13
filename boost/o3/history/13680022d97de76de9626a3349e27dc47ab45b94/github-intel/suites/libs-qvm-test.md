# libs/qvm/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| math_test.test | RUN | 0.187827 | 0.550161 | 0.577779 | 0.001569 | 0.001630 | 0.001361 |
| mat_traits_array_test.test | RUN | 0.145262 | 0.554573 | 0.450136 | 0.001231 | 0.001152 | 0.001164 |
| mat_traits_std_array_test.test | RUN | 0.142057 | 0.417889 | 0.452336 | 0.001194 | 0.001124 | 0.001222 |
| vec_traits_array_test.test | RUN | 0.128083 | 0.425470 | 0.384582 | 0.000787 | 0.001173 | 0.000932 |
| vec_traits_gnuc_test.test | RUN | 0.221759 | 0.504307 | 0.715567 | 0.001036 | 0.001061 | 0.001022 |
| vec_traits_std_array_test.test | RUN | 0.118941 | 0.321696 | 0.381100 | 0.001242 | 0.001347 | 0.001124 |
| quat_traits_array_test.test | RUN | 0.128064 | 0.454482 | 0.367601 | 0.001131 | 0.001128 | 0.001163 |
| quat_traits_std_array_test.test | RUN | 0.120286 | 0.328219 | 0.378704 | 0.001221 | 0.001156 | 0.001059 |
| access_m_test.test | RUN | 0.192858 | 0.778638 | 0.862763 | 0.001132 | 0.001212 | 0.001018 |
| access_m_fail1.test | COMPILE_FAIL | 0.018552 | 0.032230 | 0.052432 | — | — | — |
| access_m_fail2.test | COMPILE_FAIL | 0.018681 | 0.033746 | 0.054498 | — | — | — |
| access_q_test.test | RUN | 0.164175 | 0.402762 | 0.499647 | 0.001115 | 0.001128 | 0.001050 |
| access_q_fail.test | COMPILE_FAIL | 0.014859 | 0.026327 | 0.044432 | — | — | — |
| access_v_test.test | RUN | 0.161452 | 0.424757 | 0.498112 | 0.000969 | 0.001119 | 0.001161 |
| access_v_fail1.test | COMPILE_FAIL | 0.011865 | 0.023215 | 0.039374 | — | — | — |
| access_v_fail2.test | COMPILE_FAIL | 0.013036 | 0.023493 | 0.038748 | — | — | — |
| assign_test.test | RUN | 0.252741 | 0.646424 | 0.927865 | 0.001323 | 0.001221 | 0.001103 |
| to_string_test.test | RUN | 0.300237 | 1.141196 | 5.493063 | 0.001124 | 0.001287 | 0.001056 |
| cmp_vv_test.test | RUN | 0.203761 | 0.549215 | 0.620771 | 0.001125 | 0.001236 | 0.001056 |
| cross_test.test | RUN | 0.196280 | 0.482697 | 0.614203 | 0.001046 | 0.001282 | 0.001023 |
| div_eq_vs_test.test | RUN | 0.182889 | 0.453685 | 0.594474 | 0.001226 | 0.001238 | 0.001180 |
| div_vs_test.test | RUN | 0.201026 | 0.571968 | 0.647847 | 0.000989 | 0.001170 | 0.001154 |
| dot_vv_test.test | RUN | 0.184853 | 0.492204 | 0.608005 | 0.001141 | 0.001213 | 0.001142 |
| eq_vv_test.test | RUN | 0.212879 | 0.569321 | 0.645187 | 0.000983 | 0.001178 | 0.001191 |
| mag_v_test.test | RUN | 0.184036 | 0.461335 | 0.578252 | 0.001203 | 0.001132 | 0.001075 |
| mag_sqr_v_test.test | RUN | 0.182728 | 0.453104 | 0.575128 | 0.001052 | 0.001252 | 0.001049 |
| minus_v_test.test | RUN | 0.190520 | 0.542955 | 0.622393 | 0.001158 | 0.001172 | 0.000992 |
| minus_eq_vv_test.test | RUN | 0.193287 | 0.516392 | 0.605259 | 0.001077 | 0.001220 | 0.001072 |
| minus_vv_test.test | RUN | 0.202192 | 0.562626 | 0.624075 | 0.001243 | 0.001251 | 0.000790 |
| mul_eq_vs_test.test | RUN | 0.183471 | 0.449308 | 0.584439 | 0.001170 | 0.001195 | 0.001056 |
| mul_vs_test.test | RUN | 0.195110 | 0.567096 | 0.645907 | 0.001064 | 0.001150 | 0.001035 |
| mul_sv_test.test | RUN | 0.197778 | 0.563996 | 0.643198 | 0.001025 | 0.001156 | 0.000919 |
| mul_vm_test.test | RUN | 0.277214 | 1.011593 | 0.953577 | 0.001050 | 0.001189 | 0.001065 |
| normalize_v_test.test | RUN | 0.200589 | 0.697542 | 0.669346 | 0.001345 | 0.001318 | 0.000988 |
| plus_eq_vv_test.test | RUN | 0.191565 | 0.525084 | 0.616809 | 0.001212 | 0.001173 | 0.001239 |
| plus_vv_test.test | RUN | 0.198506 | 0.568656 | 0.637678 | 0.001002 | 0.001160 | 0.000945 |
| scalar_cast_v_test.test | RUN | 0.181530 | 0.413092 | 0.536245 | 0.000959 | 0.001295 | 0.001023 |
| vec_index_test.test | RUN | 0.158522 | 0.433968 | 0.505410 | 0.001114 | 0.001194 | 0.000954 |
| vec_register_test.test | RUN | 0.105499 | 0.386651 | 0.361461 | 0.001276 | 0.001153 | 0.000975 |
| cmp_mm_test.test | RUN | 0.342990 | 1.262841 | 1.324942 | 0.001081 | 0.001171 | 0.001049 |
| determinant_test.test | RUN | 0.217405 | 0.635173 | 0.699679 | 0.001077 | 0.001205 | 0.001106 |
| div_eq_ms_test.test | RUN | 0.232694 | 0.584963 | 0.801262 | 0.001077 | 0.001220 | 0.001016 |
| div_ms_test.test | RUN | 0.266842 | 0.931237 | 0.970871 | 0.001027 | 0.001159 | 0.001004 |
| eq_mm_test.test | RUN | 0.318999 | 1.157994 | 1.252150 | 0.001099 | 0.001143 | 0.001028 |
| minus_m_test.test | RUN | 0.260208 | 0.925250 | 0.951366 | 0.001148 | 0.001194 | 0.001134 |
| minus_eq_mm_test.test | RUN | 0.259164 | 0.856830 | 0.866393 | 0.001050 | 0.001170 | 0.001000 |
| minus_mm_test.test | RUN | 0.282095 | 1.078046 | 1.043894 | 0.001028 | 0.001139 | 0.001071 |
| mul_eq_mm_test.test | RUN | 0.231333 | 0.796293 | 0.782432 | 0.001133 | 0.001342 | 0.001115 |
| mul_eq_ms_test.test | RUN | 0.226564 | 0.583159 | 0.804772 | 0.001066 | 0.001282 | 0.001097 |
| mul_mm_test.test | RUN | 0.330244 | 1.792712 | 1.307323 | 0.001079 | 0.001282 | 0.001215 |
| mul_ms_test.test | RUN | 0.271129 | 0.938365 | 1.005647 | 0.001164 | 0.001237 | 0.001117 |
| mul_sm_test.test | RUN | 0.271358 | 0.935628 | 1.014551 | 0.001155 | 0.001063 | 0.001178 |
| mul_mv_test.test | RUN | 0.279556 | 1.013396 | 1.010290 | 0.001058 | 0.001074 | 0.001133 |
| inverse_m_test.test | RUN | 0.381495 | 1.854522 | 1.449573 | 0.001174 | 0.001100 | 0.001200 |
| plus_eq_mm_test.test | RUN | 0.250467 | 0.868094 | 0.889039 | 0.001059 | 0.001137 | 0.001042 |
| plus_mm_test.test | RUN | 0.281600 | 1.088274 | 1.051645 | 0.001080 | 0.001141 | 0.001043 |
| scalar_cast_m_test.test | RUN | 0.210410 | 0.475571 | 0.629400 | 0.001034 | 0.001123 | 0.001026 |
| mat_index_test.test | RUN | 0.179687 | 0.466809 | 0.555648 | 0.001048 | 0.001151 | 0.000997 |
| cmp_qq_test.test | RUN | 0.186456 | 0.423741 | 0.525293 | 0.001072 | 0.001056 | 0.001025 |
| conjugate_test.test | RUN | 0.182945 | 0.440372 | 0.556640 | 0.001059 | 0.001259 | 0.001006 |
| normalize_q_test.test | RUN | 0.188508 | 0.491708 | 0.575805 | 0.001026 | 0.001333 | 0.000967 |
| div_eq_qs_test.test | RUN | 0.183970 | 0.415119 | 0.533556 | 0.001051 | 0.001185 | 0.001015 |
| div_qs_test.test | RUN | 0.183291 | 0.450426 | 0.549314 | 0.001080 | 0.001096 | 0.001010 |
| dot_qq_test.test | RUN | 0.183311 | 0.428437 | 0.566904 | 0.001032 | 0.001316 | 0.000949 |
| eq_qq_test.test | RUN | 0.185830 | 0.452089 | 0.567177 | 0.000967 | 0.001299 | 0.000971 |
| inverse_q_test.test | RUN | 0.224628 | 0.601640 | 0.698814 | 0.001302 | 0.001154 | 0.001021 |
| mag_q_test.test | RUN | 0.190698 | 0.441418 | 0.544892 | 0.001049 | 0.001071 | 0.000987 |
| mag_sqr_q_test.test | RUN | 0.180462 | 0.445346 | 0.551851 | 0.001052 | 0.001270 | 0.001051 |
| minus_q_test.test | RUN | 0.183399 | 0.439683 | 0.560614 | 0.000953 | 0.001322 | 0.000996 |
| minus_eq_qq_test.test | RUN | 0.186325 | 0.443024 | 0.548485 | 0.001025 | 0.001133 | 0.001019 |
| minus_qq_test.test | RUN | 0.193463 | 0.459745 | 0.557051 | 0.001036 | 0.001261 | 0.001000 |
| mul_eq_qs_test.test | RUN | 0.177047 | 0.413045 | 0.553502 | 0.000993 | 0.001165 | 0.001004 |
| mul_qs_test.test | RUN | 0.184051 | 0.446914 | 0.566036 | 0.001004 | 0.001253 | 0.000998 |
| mul_qv_test.test | RUN | 0.230634 | 0.607099 | 0.726228 | 0.001118 | 0.001326 | 0.001098 |
| mul_qq_test.test | RUN | 0.220070 | 0.611826 | 0.710524 | 0.001078 | 0.001243 | 0.000999 |
| mul_eq_qq_test.test | RUN | 0.223015 | 0.615160 | 0.696534 | 0.001074 | 0.001182 | 0.001020 |
| plus_eq_qq_test.test | RUN | 0.181721 | 0.445459 | 0.556666 | 0.001019 | 0.001274 | 0.001050 |
| plus_qq_test.test | RUN | 0.181922 | 0.442728 | 0.558468 | 0.001052 | 0.001209 | 0.001172 |
| scalar_cast_q_test.test | RUN | 0.178217 | 0.413100 | 0.545459 | 0.001055 | 0.001114 | 0.000976 |
| slerp_test.test | RUN | 0.199554 | 0.889865 | 0.684691 | 0.015239 | 0.013099 | 0.012872 |
| convert_to_test.test | RUN | 0.272301 | 0.780661 | 1.048574 | 0.001066 | 0.001199 | 0.001105 |
| rot_mat_test.test | RUN | 0.466272 | 3.672344 | 3.255828 | 0.033108 | 0.033131 | 0.033394 |
| rot_quat_test.test | RUN | 0.228234 | 0.719989 | 0.729176 | 0.001210 | 0.001307 | 0.001078 |
| rotx_mat_test.test | RUN | 0.260925 | 0.943120 | 0.967573 | 0.001060 | 0.001173 | 0.001076 |
| rotx_quat_test.test | RUN | 0.221141 | 0.621430 | 0.684693 | 0.000895 | 0.001197 | 0.001078 |
| roty_mat_test.test | RUN | 0.265989 | 0.968904 | 0.912381 | 0.001227 | 0.001193 | 0.001014 |
| roty_quat_test.test | RUN | 0.226878 | 0.616252 | 0.689950 | 0.001082 | 0.001218 | 0.001055 |
| rotz_mat_test.test | RUN | 0.276472 | 1.063882 | 1.022841 | 0.001085 | 0.001100 | 0.001077 |
| rotz_quat_test.test | RUN | 0.223363 | 0.611215 | 0.641745 | 0.001031 | 0.001360 | 0.001049 |
| zero_vec_test.test | RUN | 0.187027 | 0.541672 | 0.580707 | 0.001065 | 0.001085 | 0.001067 |
| zero_mat_test.test | RUN | 0.239831 | 0.884940 | 0.838557 | 0.001010 | 0.001143 | 0.001026 |
| zero_quat_test.test | RUN | 0.182763 | 0.433427 | 0.519523 | 0.001062 | 0.001183 | 0.000988 |
| identity_mat_test.test | RUN | 0.214728 | 0.652872 | 0.706720 | 0.001032 | 0.001123 | 0.001043 |
| identity_quat_test.test | RUN | 0.181139 | 0.430205 | 0.536590 | 0.001016 | 0.001177 | 0.001018 |
| col_test.test | RUN | 0.355340 | 1.366028 | 1.564048 | 0.001020 | 0.001181 | 0.001020 |
| col_mat_test.test | RUN | 0.228987 | 0.624820 | 0.734564 | 0.001049 | 0.001266 | 0.001113 |
| neg_col_test.test | RUN | 0.255067 | 0.859856 | 0.953064 | 0.000964 | 0.001266 | 0.001077 |
| neg_row_test.test | RUN | 0.270223 | 0.872831 | 0.948137 | 0.000995 | 0.001344 | 0.001082 |
| del_col_test.test | RUN | 0.275442 | 0.945034 | 0.987216 | 0.001106 | 0.001182 | 0.001115 |
| del_row_test.test | RUN | 0.276990 | 0.947296 | 0.983674 | 0.001113 | 0.001302 | 0.001061 |
| del_row_col_test.test | RUN | 0.392418 | 1.767031 | 1.833805 | 0.001069 | 0.001208 | 0.001132 |
| swap_cols_test.test | RUN | 0.489303 | 2.370850 | 2.237037 | 0.001297 | 0.001123 | 0.001049 |
| swap_rows_test.test | RUN | 0.559687 | 2.455806 | 2.215228 | 0.001044 | 0.001314 | 0.001041 |
| diag_test.test | RUN | 0.243739 | 0.634930 | 0.830106 | 0.001129 | 0.001309 | 0.001052 |
| diag_mat_test.test | RUN | 0.235842 | 0.630898 | 0.761074 | 0.001082 | 0.001120 | 0.000993 |
| row_test.test | RUN | 0.351403 | 1.382031 | 1.546236 | 0.001110 | 0.001290 | 0.000975 |
| row_mat_test.test | RUN | 0.231363 | 0.615602 | 0.737025 | 0.001131 | 0.001060 | 0.001012 |
| transpose_test.test | RUN | 0.283405 | 0.911747 | 0.998121 | 0.001028 | 0.001159 | 0.001008 |
| translation_test.test | RUN | 0.222773 | 0.574109 | 0.746926 | 0.001037 | 0.001139 | 0.000976 |
| translation_mat_test.test | RUN | 0.237998 | 0.587265 | 0.796669 | 0.001053 | 0.001216 | 0.001041 |
| swizzle_const_fail.test | COMPILE_FAIL | 0.077966 | 0.165943 | 0.222682 | — | — | — |
| swizzle2_test2.test | RUN | 0.096780 | 0.248951 | 0.297620 | 0.001022 | 0.001134 | 0.001011 |
| swizzle2_test3.test | RUN | 0.092979 | 0.247524 | 0.294994 | 0.000955 | 0.001081 | 0.001024 |
| swizzle2_test4.test | RUN | 0.099830 | 0.252777 | 0.295105 | 0.001022 | 0.001243 | 0.001017 |
| swizzle2_test.test | RUN | 0.315285 | 0.695533 | 0.950922 | 0.001021 | 0.001122 | 0.000998 |
| swizzle3_test2.test | RUN | 0.106699 | 0.268996 | 0.317326 | 0.001098 | 0.001149 | 0.001038 |
| swizzle3_test3.test | RUN | 0.106218 | 0.271540 | 0.337042 | 0.001169 | 0.001149 | 0.001014 |
| swizzle3_test4.test | RUN | 0.107224 | 0.264479 | 0.329170 | 0.001007 | 0.001226 | 0.000990 |
| swizzle3_test.test | RUN | 0.311881 | 0.689310 | 0.939757 | 0.000811 | 0.001125 | 0.000885 |
| swizzle4_test2.test | RUN | 0.184489 | 0.373204 | 0.537050 | 0.001071 | 0.001190 | 0.001031 |
| swizzle4_test3.test | RUN | 0.185749 | 0.387457 | 0.516794 | 0.001088 | 0.001184 | 0.001021 |
| swizzle4_test4.test | RUN | 0.177765 | 0.383910 | 0.516925 | 0.001064 | 0.001174 | 0.001038 |
| swizzle4_test.test | RUN | 0.319940 | 0.763490 | 0.994222 | 0.001013 | 0.001175 | 0.000994 |
| deduce_scalar_test.test | COMPILE | 0.015710 | 0.035799 | 0.050000 | — | — | — |
| deduce_scalar_mq_test.test | RUN | 0.117448 | 0.294514 | 0.365046 | 0.001024 | 0.001122 | 0.000960 |
| deduce_scalar_mv_test.test | RUN | 0.139434 | 0.327287 | 0.419456 | 0.000947 | 0.001114 | 0.000945 |
| deduce_scalar_fail.test | COMPILE_FAIL | 0.012382 | 0.022030 | 0.039047 | — | — | — |
| deduce_mat_test.test | COMPILE | 0.013890 | 0.031776 | 0.042568 | — | — | — |
| deduce_quat_test.test | COMPILE | 0.013066 | 0.030399 | 0.042053 | — | — | — |
| deduce_vec_test.test | COMPILE | 0.013950 | 0.031268 | 0.042002 | — | — | — |
| interop_test.test | RUN | 0.141831 | 0.385692 | 0.608740 | 0.000366 | 0.000360 | 0.000841 |
| transform_test.test | RUN | 0.284101 | 0.616059 | 0.797283 | 0.000790 | 0.000827 | 0.000747 |
| projection_test.test | RUN | 0.196664 | 0.486851 | 0.586790 | 0.000786 | 0.000873 | 0.000734 |
| scalar_traits_test.test | COMPILE | 0.014324 | 0.032387 | 0.044944 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.978× | 0.976×, 0.981× | 1.009× |
| clang | 1.020× | 1.022×, 1.018× | 0.991× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| access_m_test.test | 10 | 0.000809s | 0.000805s | 0.000806s | byte equality observed |
| access_q_test.test | 10 | 0.000811s | 0.000818s | 0.000821s | byte equality observed |
| access_v_test.test | 10 | 0.000815s | 0.000821s | 0.000810s | byte equality observed |
| assign_test.test | 10 | 0.000823s | 0.000827s | 0.000834s | byte equality observed |
| cmp_mm_test.test | 10 | 0.000812s | 0.000820s | 0.000840s | byte equality observed |
| cmp_qq_test.test | 10 | 0.000786s | 0.000767s | 0.000809s | byte equality observed |
| cmp_vv_test.test | 10 | 0.000771s | 0.000798s | 0.000796s | byte equality observed |
| col_mat_test.test | 10 | 0.000809s | 0.000799s | 0.000786s | byte equality observed |
| col_test.test | 10 | 0.000796s | 0.000808s | 0.000810s | byte equality observed |
| conjugate_test.test | 10 | 0.000796s | 0.000804s | 0.000822s | byte equality observed |
| convert_to_test.test | 10 | 0.000805s | 0.000825s | 0.000802s | byte equality observed |
| cross_test.test | 10 | 0.000804s | 0.000788s | 0.000824s | byte equality observed |
| deduce_scalar_mq_test.test | 10 | 0.000795s | 0.000788s | 0.000819s | byte equality observed |
| deduce_scalar_mv_test.test | 10 | 0.000823s | 0.000792s | 0.000801s | byte equality observed |
| del_col_test.test | 10 | 0.000783s | 0.000814s | 0.000786s | byte equality observed |
| del_row_col_test.test | 10 | 0.000790s | 0.000788s | 0.000793s | byte equality observed |
| del_row_test.test | 10 | 0.000807s | 0.000787s | 0.000789s | byte equality observed |
| determinant_test.test | 10 | 0.000810s | 0.000794s | 0.000810s | byte equality observed |
| diag_mat_test.test | 10 | 0.000795s | 0.000783s | 0.000793s | byte equality observed |
| diag_test.test | 10 | 0.000789s | 0.000795s | 0.000813s | byte equality observed |
| div_eq_ms_test.test | 10 | 0.000823s | 0.000767s | 0.000792s | byte equality observed |
| div_eq_qs_test.test | 10 | 0.000815s | 0.000786s | 0.000783s | byte equality observed |
| div_eq_vs_test.test | 10 | 0.000819s | 0.000777s | 0.000810s | byte equality observed |
| div_ms_test.test | 10 | 0.000812s | 0.000810s | 0.000791s | byte equality observed |
| div_qs_test.test | 10 | 0.000801s | 0.000819s | 0.000798s | byte equality observed |
| div_vs_test.test | 10 | 0.000798s | 0.000816s | 0.000771s | byte equality observed |
| dot_qq_test.test | 10 | 0.000808s | 0.000818s | 0.000797s | byte equality observed |
| dot_vv_test.test | 10 | 0.000783s | 0.000814s | 0.000812s | byte equality observed |
| eq_mm_test.test | 10 | 0.000812s | 0.000838s | 0.000804s | byte equality observed |
| eq_qq_test.test | 10 | 0.000794s | 0.000799s | 0.000772s | byte equality observed |
| eq_vv_test.test | 10 | 0.000791s | 0.000786s | 0.000803s | byte equality observed |
| identity_mat_test.test | 10 | 0.000803s | 0.000805s | 0.000819s | byte equality observed |
| identity_quat_test.test | 10 | 0.000779s | 0.000800s | 0.000774s | byte equality observed |
| interop_test.test | 10 | 0.000368s | 0.000365s | 0.000790s | byte equality observed |
| inverse_m_test.test | 10 | 0.000840s | 0.000854s | 0.000833s | byte equality observed |
| inverse_q_test.test | 10 | 0.000811s | 0.000791s | 0.000816s | byte equality observed |
| mag_q_test.test | 10 | 0.000812s | 0.000788s | 0.000777s | byte equality observed |
| mag_sqr_q_test.test | 10 | 0.000803s | 0.000800s | 0.000808s | byte equality observed |
| mag_sqr_v_test.test | 10 | 0.000789s | 0.000825s | 0.000810s | byte equality observed |
| mag_v_test.test | 10 | 0.000812s | 0.000824s | 0.000795s | byte equality observed |
| mat_index_test.test | 10 | 0.000814s | 0.000829s | 0.000803s | byte equality observed |
| mat_traits_array_test.test | 10 | 0.000803s | 0.000803s | 0.000806s | byte equality observed |
| mat_traits_std_array_test.test | 10 | 0.000775s | 0.000779s | 0.000802s | byte equality observed |
| math_test.test | 10 | 0.001194s | 0.001138s | 0.001048s | byte equality observed |
| minus_eq_mm_test.test | 10 | 0.000784s | 0.000783s | 0.000801s | byte equality observed |
| minus_eq_qq_test.test | 10 | 0.000800s | 0.000775s | 0.000830s | byte equality observed |
| minus_eq_vv_test.test | 10 | 0.000818s | 0.000799s | 0.000824s | byte equality observed |
| minus_m_test.test | 10 | 0.000802s | 0.000802s | 0.000807s | byte equality observed |
| minus_mm_test.test | 10 | 0.000813s | 0.000801s | 0.000821s | byte equality observed |
| minus_q_test.test | 10 | 0.000805s | 0.000810s | 0.000814s | byte equality observed |
| minus_qq_test.test | 10 | 0.000806s | 0.000792s | 0.000848s | byte equality observed |
| minus_v_test.test | 10 | 0.000792s | 0.000823s | 0.000823s | byte equality observed |
| minus_vv_test.test | 10 | 0.000785s | 0.000829s | 0.000801s | byte equality observed |
| mul_eq_mm_test.test | 10 | 0.000802s | 0.000822s | 0.000799s | byte equality observed |
| mul_eq_ms_test.test | 10 | 0.000815s | 0.000810s | 0.000819s | byte equality observed |
| mul_eq_qq_test.test | 10 | 0.000824s | 0.000814s | 0.000812s | byte equality observed |
| mul_eq_qs_test.test | 10 | 0.000831s | 0.000783s | 0.000812s | byte equality observed |
| mul_eq_vs_test.test | 10 | 0.000805s | 0.000800s | 0.000804s | byte equality observed |
| mul_mm_test.test | 10 | 0.000802s | 0.000825s | 0.000823s | byte equality observed |
| mul_ms_test.test | 10 | 0.000816s | 0.000806s | 0.000827s | byte equality observed |
| mul_mv_test.test | 10 | 0.000816s | 0.000801s | 0.000784s | byte equality observed |
| mul_qq_test.test | 10 | 0.000803s | 0.000793s | 0.000818s | byte equality observed |
| mul_qs_test.test | 10 | 0.000797s | 0.000807s | 0.000810s | byte equality observed |
| mul_qv_test.test | 10 | 0.000796s | 0.000837s | 0.000811s | byte equality observed |
| mul_sm_test.test | 10 | 0.000796s | 0.000809s | 0.000795s | byte equality observed |
| mul_sv_test.test | 10 | 0.000788s | 0.000801s | 0.000785s | byte equality observed |
| mul_vm_test.test | 10 | 0.000786s | 0.000816s | 0.000801s | byte equality observed |
| mul_vs_test.test | 10 | 0.000794s | 0.000804s | 0.000803s | byte equality observed |
| neg_col_test.test | 10 | 0.000779s | 0.000791s | 0.000811s | byte equality observed |
| neg_row_test.test | 10 | 0.000804s | 0.000784s | 0.000821s | byte equality observed |
| normalize_q_test.test | 10 | 0.000816s | 0.000801s | 0.000805s | byte equality observed |
| normalize_v_test.test | 10 | 0.000788s | 0.000798s | 0.000776s | byte equality observed |
| plus_eq_mm_test.test | 10 | 0.000795s | 0.000794s | 0.000778s | byte equality observed |
| plus_eq_qq_test.test | 10 | 0.000802s | 0.000773s | 0.000774s | byte equality observed |
| plus_eq_vv_test.test | 10 | 0.000790s | 0.000806s | 0.000783s | byte equality observed |
| plus_mm_test.test | 10 | 0.000791s | 0.000816s | 0.000803s | byte equality observed |
| plus_qq_test.test | 10 | 0.000802s | 0.000815s | 0.000831s | byte equality observed |
| plus_vv_test.test | 10 | 0.000786s | 0.000814s | 0.000833s | byte equality observed |
| projection_test.test | 10 | 0.000807s | 0.000781s | 0.000819s | byte equality observed |
| quat_traits_array_test.test | 10 | 0.000803s | 0.000801s | 0.000790s | byte equality observed |
| quat_traits_std_array_test.test | 10 | 0.000773s | 0.000770s | 0.000752s | byte equality observed |
| rot_mat_test.test | 1 | 0.023189s | 0.021892s | 0.026400s | byte equality observed |
| rot_quat_test.test | 10 | 0.000741s | 0.000730s | 0.000739s | byte equality observed |
| rotx_mat_test.test | 10 | 0.000730s | 0.000742s | 0.000733s | byte equality observed |
| rotx_quat_test.test | 10 | 0.000799s | 0.000825s | 0.000786s | byte equality observed |
| roty_mat_test.test | 10 | 0.000819s | 0.000838s | 0.000821s | byte equality observed |
| roty_quat_test.test | 10 | 0.000797s | 0.000824s | 0.000826s | byte equality observed |
| rotz_mat_test.test | 10 | 0.000812s | 0.000804s | 0.000829s | byte equality observed |
| rotz_quat_test.test | 10 | 0.000798s | 0.000811s | 0.000836s | byte equality observed |
| row_mat_test.test | 10 | 0.000787s | 0.000782s | 0.000806s | byte equality observed |
| row_test.test | 10 | 0.000780s | 0.000783s | 0.000804s | byte equality observed |
| scalar_cast_m_test.test | 10 | 0.000808s | 0.000810s | 0.000818s | byte equality observed |
| scalar_cast_q_test.test | 10 | 0.000810s | 0.000812s | 0.000813s | byte equality observed |
| scalar_cast_v_test.test | 10 | 0.000809s | 0.000804s | 0.000793s | byte equality observed |
| slerp_test.test | 2 | 0.010931s | 0.009462s | 0.009700s | byte equality observed |
| swap_cols_test.test | 10 | 0.000743s | 0.000713s | 0.000746s | byte equality observed |
| swap_rows_test.test | 10 | 0.000735s | 0.000727s | 0.000748s | byte equality observed |
| swizzle2_test.test | 10 | 0.000796s | 0.000800s | 0.000830s | byte equality observed |
| swizzle2_test2.test | 10 | 0.000813s | 0.000839s | 0.000820s | byte equality observed |
| swizzle2_test3.test | 10 | 0.000782s | 0.000835s | 0.000796s | byte equality observed |
| swizzle2_test4.test | 10 | 0.000828s | 0.000820s | 0.000799s | byte equality observed |
| swizzle3_test.test | 10 | 0.000797s | 0.000796s | 0.000780s | byte equality observed |
| swizzle3_test2.test | 10 | 0.000806s | 0.000808s | 0.000817s | byte equality observed |
| swizzle3_test3.test | 10 | 0.000819s | 0.000846s | 0.000826s | byte equality observed |
| swizzle3_test4.test | 10 | 0.000830s | 0.000815s | 0.000812s | byte equality observed |
| swizzle4_test.test | 10 | 0.000803s | 0.000817s | 0.000791s | byte equality observed |
| swizzle4_test2.test | 10 | 0.000820s | 0.000818s | 0.000789s | byte equality observed |
| swizzle4_test3.test | 10 | 0.000810s | 0.000833s | 0.000796s | byte equality observed |
| swizzle4_test4.test | 10 | 0.000814s | 0.000810s | 0.000786s | byte equality observed |
| to_string_test.test | 10 | 0.000841s | 0.000834s | 0.000858s | byte equality observed |
| transform_test.test | 10 | 0.000807s | 0.000786s | 0.000815s | byte equality observed |
| translation_mat_test.test | 10 | 0.000800s | 0.000787s | 0.000790s | byte equality observed |
| translation_test.test | 10 | 0.000806s | 0.000800s | 0.000829s | byte equality observed |
| transpose_test.test | 10 | 0.000791s | 0.000791s | 0.000825s | byte equality observed |
| vec_index_test.test | 10 | 0.000802s | 0.000819s | 0.000796s | byte equality observed |
| vec_register_test.test | 10 | 0.000816s | 0.000806s | 0.000840s | byte equality observed |
| vec_traits_array_test.test | 10 | 0.000821s | 0.000816s | 0.000809s | byte equality observed |
| vec_traits_gnuc_test.test | 10 | 0.000808s | 0.000787s | 0.000776s | byte equality observed |
| vec_traits_std_array_test.test | 10 | 0.000782s | 0.000798s | 0.000780s | byte equality observed |
| zero_mat_test.test | 10 | 0.000803s | 0.000803s | 0.000795s | byte equality observed |
| zero_quat_test.test | 10 | 0.000818s | 0.000824s | 0.000785s | byte equality observed |
| zero_vec_test.test | 10 | 0.000785s | 0.000807s | 0.000816s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
