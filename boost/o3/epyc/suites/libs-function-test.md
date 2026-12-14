# libs/function/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| function_test.test | RUN | 0.378189 | 1.983726 | 2.014642 | 0.001854 | 0.001854 | 0.002238 |
| function_test_no_rtti.test | RUN | 0.374808 | 1.977326 | 2.016403 | 0.001587 | 0.002168 | 0.002093 |
| function_n_test.test | RUN | 0.348763 | 1.660178 | 1.696773 | 0.001705 | 0.002015 | 0.002054 |
| allocator_test.test | RUN | 0.286368 | 0.925106 | 1.207725 | 0.001789 | 0.001996 | 0.002014 |
| stateless_test.test | RUN | 0.219384 | 0.524222 | 0.749969 | 0.002030 | 0.001788 | 0.002048 |
| lambda_test.test | RUN | 0.470980 | 1.257076 | 1.689041 | 0.002089 | 0.001802 | 0.001710 |
| function_test_fail1.test | COMPILE_FAIL | 0.162490 | 0.353617 | 0.521748 | — | — | — |
| function_test_fail2.test | COMPILE_FAIL | 0.170844 | 0.375869 | 0.582737 | — | — | — |
| function_30.test | COMPILE | 0.178566 | 0.372251 | 0.577086 | — | — | — |
| function_30_repeat.test | COMPILE | 0.173833 | 0.380095 | 0.575991 | — | — | — |
| function_arith_cxx98.test | RUN | 0.236248 | 0.625918 | 0.838339 | 0.001777 | 0.001785 | 0.002030 |
| function_arith_portable.test | RUN | 0.220094 | 0.589293 | 0.823141 | 0.001720 | 0.001782 | 0.002126 |
| sum_avg_cxx98.test | RUN | 0.220047 | 0.531412 | 0.771266 | 0.001655 | 0.001799 | 0.001974 |
| sum_avg_portable.test | RUN | 0.217946 | 0.470031 | 0.711379 | 0.001894 | 0.002141 | 0.001914 |
| mem_fun_cxx98.test | RUN | 0.248589 | 0.721268 | 0.925333 | 0.001857 | 0.001929 | 0.002028 |
| mem_fun_portable.test | RUN | 0.243817 | 0.657505 | 0.924283 | 0.001669 | 0.001837 | 0.002090 |
| std_bind_cxx98.test | RUN | 0.230251 | 0.617772 | 0.791418 | 0.001552 | 0.001720 | 0.001969 |
| std_bind_portable.test | RUN | 0.228343 | 0.563780 | 0.712912 | 0.001949 | 0.001994 | 0.002054 |
| function_ref_cxx98.test | RUN | 0.218222 | 0.513450 | 0.766078 | 0.001794 | 0.001963 | 0.001910 |
| function_ref_portable.test | RUN | 0.215574 | 0.472911 | 0.753223 | 0.001805 | 0.001817 | 0.002016 |
| contains_test.test | RUN | 0.264120 | 0.960206 | 1.139827 | 0.001838 | 0.002076 | 0.001795 |
| contains2_test.test | RUN | 0.242220 | 0.687274 | 0.928578 | 0.001945 | 0.001998 | 0.001629 |
| nothrow_swap.test | RUN | 0.234869 | 0.666858 | 0.893302 | 0.001850 | 0.002083 | 0.001982 |
| rvalues_test.test | RUN | 0.268134 | 0.781271 | 1.012808 | 0.001931 | 0.002158 | 0.001926 |
| function_typeof_test.test | COMPILE | 0.175104 | 0.379154 | 0.567602 | — | — | — |
| result_arg_types_test.test | RUN | 0.256002 | 0.558234 | 0.951437 | 0.001972 | 0.001779 | 0.002052 |
| result_arg_n_types_test.test | RUN | 0.281333 | 0.615219 | 1.040859 | 0.001860 | 0.001720 | 0.002050 |
| test_bad_function_call_shared.test | RUN | 0.222885 | 0.538868 | 0.809798 | 0.002022 | 0.002054 | 0.002200 |
| test_bad_function_call_static.test | RUN | 0.217758 | 0.512337 | 0.774538 | 0.001666 | 0.001884 | 0.002000 |
| mixed_cxxstd_shared.test | RUN | 0.234386 | 0.623446 | 0.871378 | 0.001852 | 0.001867 | 0.002030 |
| mixed_cxxstd_static.test | RUN | 0.226276 | 0.611818 | 0.848950 | 0.001936 | 0.001832 | 0.001709 |
| mixed_cxxstd_shared_0x.test | RUN | 0.229954 | 0.613550 | 0.874862 | 0.002056 | 0.002304 | 0.002318 |
| mixed_cxxstd_static_0x.test | RUN | 0.236810 | 0.617552 | 0.868857 | 0.001699 | 0.002078 | 0.001766 |
| mixed_cxxstd_shared_14.test | RUN | 0.233288 | 0.595982 | 0.873520 | 0.002018 | 0.002160 | 0.002302 |
| mixed_cxxstd_static_14.test | RUN | 0.228211 | 0.610669 | 0.870583 | 0.001864 | 0.002130 | 0.001973 |
| return_function_shared.test | RUN | 0.222113 | 0.613969 | 0.846689 | 0.002020 | 0.001978 | 0.002294 |
| return_function_static.test | RUN | 0.236842 | 0.613979 | 0.820875 | 0.001794 | 0.001854 | 0.002062 |
| return_function_shared_0x.test | RUN | 0.228324 | 0.612420 | 0.825176 | 0.002210 | 0.002376 | 0.002216 |
| return_function_static_0x.test | RUN | 0.230374 | 0.606637 | 0.794895 | 0.001646 | 0.002093 | 0.002155 |
| return_function_shared_14.test | RUN | 0.226722 | 0.609371 | 0.852599 | 0.002188 | 0.002212 | 0.002289 |
| return_function_static_14.test | RUN | 0.222962 | 0.608558 | 0.879986 | 0.001728 | 0.002065 | 0.002150 |
| quick.test | RUN | 0.226222 | 0.593411 | 0.860982 | 0.001708 | 0.001876 | 0.002017 |
| issue_42.test | COMPILE | 0.176742 | 0.394670 | 0.540184 | — | — | — |
| fn_eq_bind_test.test | RUN | 0.301561 | 0.839562 | 1.219483 | 0.001718 | 0.002010 | 0.002110 |
| contains_test_no_rtti.test | RUN | 0.265492 | 0.951449 | 1.169029 | 0.001899 | 0.001483 | 0.001674 |
| contains2_test_no_rtti.test | RUN | 0.244959 | 0.713415 | 0.938239 | 0.001704 | 0.001896 | 0.001805 |
| contains3_test.test | RUN | 0.230052 | 0.548000 | 0.795643 | 0.001656 | 0.001786 | 0.002012 |
| contains3_test_no_rtti.test | RUN | 0.137864 | 0.437817 | 0.542427 | 0.001339 | 0.001356 | 0.001316 |
| issue_53.test | COMPILE | 0.123746 | 0.306430 | 0.380178 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.000× | 0.999×, 1.001× | 1.001× |
| clang | 0.996× | 1.006×, 0.985× | 0.983× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1359 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| allocator_test.test | 10 | 0.001134s | 0.001130s | 0.001124s | byte equality observed |
| contains2_test.test | 10 | 0.001123s | 0.001112s | 0.001107s | byte equality observed |
| contains2_test_no_rtti.test | 10 | 0.001136s | 0.001127s | 0.001104s | byte equality observed |
| contains3_test.test | 10 | 0.001121s | 0.001129s | 0.001102s | byte equality observed |
| contains3_test_no_rtti.test | 10 | 0.001133s | 0.001117s | 0.001151s | byte equality observed |
| contains_test.test | 10 | 0.001138s | 0.001122s | 0.001188s | byte equality observed |
| contains_test_no_rtti.test | 10 | 0.001227s | 0.001264s | 0.001227s | byte equality observed |
| fn_eq_bind_test.test | 10 | 0.001239s | 0.001255s | 0.001280s | byte equality observed |
| function_arith_cxx98.test | 10 | 0.001227s | 0.001249s | 0.001275s | byte equality observed |
| function_arith_portable.test | 10 | 0.001240s | 0.001254s | 0.001206s | byte equality observed |
| function_n_test.test | 10 | 0.001223s | 0.001264s | 0.001218s | byte equality observed |
| function_ref_cxx98.test | 10 | 0.001191s | 0.001223s | 0.001209s | byte equality observed |
| function_ref_portable.test | 10 | 0.001177s | 0.001223s | 0.001176s | byte equality observed |
| function_test.test | 10 | 0.001259s | 0.001222s | 0.001240s | byte equality observed |
| function_test_no_rtti.test | 10 | 0.001260s | 0.001280s | 0.001264s | byte equality observed |
| lambda_test.test | 10 | 0.001250s | 0.001194s | 0.001155s | byte equality observed |
| mem_fun_cxx98.test | 10 | 0.001223s | 0.001232s | 0.001216s | byte equality observed |
| mem_fun_portable.test | 10 | 0.001205s | 0.001219s | 0.001189s | byte equality observed |
| mixed_cxxstd_shared.test | 10 | 0.001353s | 0.001318s | 0.001300s | byte equality observed |
| mixed_cxxstd_shared_0x.test | 10 | 0.001316s | 0.001361s | 0.001364s | byte equality observed |
| mixed_cxxstd_shared_14.test | 10 | 0.001290s | 0.001315s | 0.001336s | byte equality observed |
| mixed_cxxstd_static.test | 10 | 0.001201s | 0.001220s | 0.001214s | byte equality observed |
| mixed_cxxstd_static_0x.test | 10 | 0.001244s | 0.001222s | 0.001218s | byte equality observed |
| mixed_cxxstd_static_14.test | 10 | 0.001229s | 0.001245s | 0.001175s | byte equality observed |
| nothrow_swap.test | 10 | 0.001214s | 0.001252s | 0.001217s | byte equality observed |
| quick.test | 10 | 0.001265s | 0.001222s | 0.001246s | byte equality observed |
| result_arg_n_types_test.test | 10 | 0.001209s | 0.001189s | 0.001225s | byte equality observed |
| result_arg_types_test.test | 8 | 0.001194s | 0.001183s | 0.001192s | byte equality observed |
| return_function_shared.test | 10 | 0.001317s | 0.001355s | 0.001318s | byte equality observed |
| return_function_shared_0x.test | 10 | 0.001327s | 0.001305s | 0.001329s | byte equality observed |
| return_function_shared_14.test | 10 | 0.001326s | 0.001344s | 0.001316s | byte equality observed |
| return_function_static.test | 10 | 0.001226s | 0.001166s | 0.001167s | byte equality observed |
| return_function_static_0x.test | 10 | 0.001221s | 0.001196s | 0.001198s | byte equality observed |
| return_function_static_14.test | 10 | 0.001216s | 0.001213s | 0.001188s | byte equality observed |
| rvalues_test.test | 10 | 0.001212s | 0.001248s | 0.001233s | byte equality observed |
| stateless_test.test | 10 | 0.001205s | 0.001285s | 0.001253s | byte equality observed |
| std_bind_cxx98.test | 10 | 0.001186s | 0.001162s | 0.001162s | byte equality observed |
| std_bind_portable.test | 10 | 0.001161s | 0.001189s | 0.001212s | byte equality observed |
| sum_avg_cxx98.test | 10 | 0.001214s | 0.001267s | 0.001146s | byte equality observed |
| sum_avg_portable.test | 10 | 0.001183s | 0.001190s | 0.001239s | byte equality observed |
| test_bad_function_call_shared.test | 10 | 0.001333s | 0.001312s | 0.001356s | byte equality observed |
| test_bad_function_call_static.test | 10 | 0.001264s | 0.001217s | 0.001327s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
