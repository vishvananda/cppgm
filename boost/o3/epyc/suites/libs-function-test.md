# libs/function/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| function_test.test | RUN | 0.370688 | 1.996268 | 1.997090 | 0.001654 | 0.002032 | 0.002065 |
| function_test_no_rtti.test | RUN | 0.370996 | 1.975027 | 1.935311 | 0.001918 | 0.002004 | 0.002220 |
| function_n_test.test | RUN | 0.345175 | 1.655509 | 1.691317 | 0.002010 | 0.002012 | 0.001972 |
| allocator_test.test | RUN | 0.285804 | 0.926405 | 1.166359 | 0.001916 | 0.002059 | 0.001978 |
| stateless_test.test | RUN | 0.224306 | 0.521297 | 0.739110 | 0.001959 | 0.001888 | 0.002014 |
| lambda_test.test | RUN | 0.463568 | 1.258593 | 1.659140 | 0.001967 | 0.001919 | 0.001802 |
| function_test_fail1.test | COMPILE_FAIL | 0.164435 | 0.355875 | 0.505574 | — | — | — |
| function_test_fail2.test | COMPILE_FAIL | 0.177718 | 0.364561 | 0.573145 | — | — | — |
| function_30.test | COMPILE | 0.178183 | 0.384595 | 0.571158 | — | — | — |
| function_30_repeat.test | COMPILE | 0.177950 | 0.393557 | 0.551446 | — | — | — |
| function_arith_cxx98.test | RUN | 0.232264 | 0.624609 | 0.825803 | 0.001779 | 0.001920 | 0.002238 |
| function_arith_portable.test | RUN | 0.221625 | 0.593188 | 0.802912 | 0.001656 | 0.001709 | 0.001965 |
| sum_avg_cxx98.test | RUN | 0.216037 | 0.513322 | 0.764927 | 0.001772 | 0.001762 | 0.001990 |
| sum_avg_portable.test | RUN | 0.208125 | 0.471662 | 0.705553 | 0.001939 | 0.001886 | 0.002033 |
| mem_fun_cxx98.test | RUN | 0.243486 | 0.722576 | 0.920235 | 0.002030 | 0.001616 | 0.001841 |
| mem_fun_portable.test | RUN | 0.240469 | 0.650322 | 0.875723 | 0.001868 | 0.001835 | 0.001630 |
| std_bind_cxx98.test | RUN | 0.226579 | 0.611596 | 0.797108 | 0.001621 | 0.001708 | 0.001927 |
| std_bind_portable.test | RUN | 0.224177 | 0.554379 | 0.788736 | 0.001922 | 0.002006 | 0.001826 |
| function_ref_cxx98.test | RUN | 0.222380 | 0.517226 | 0.731449 | 0.001846 | 0.001802 | 0.001910 |
| function_ref_portable.test | RUN | 0.216209 | 0.479449 | 0.723151 | 0.001732 | 0.001834 | 0.001942 |
| contains_test.test | RUN | 0.256832 | 0.950745 | 1.105788 | 0.001766 | 0.001970 | 0.001888 |
| contains2_test.test | RUN | 0.241817 | 0.686421 | 0.884761 | 0.002022 | 0.001975 | 0.002046 |
| nothrow_swap.test | RUN | 0.229541 | 0.644861 | 0.843958 | 0.001885 | 0.001904 | 0.002080 |
| rvalues_test.test | RUN | 0.262487 | 0.787420 | 0.949114 | 0.001839 | 0.001864 | 0.001909 |
| function_typeof_test.test | COMPILE | 0.176317 | 0.371583 | 0.564077 | — | — | — |
| result_arg_types_test.test | RUN | 0.237333 | 0.566684 | 0.846205 | 0.001596 | 0.002090 | 0.001645 |
| result_arg_n_types_test.test | RUN | 0.263555 | 0.625771 | 1.052987 | 0.002013 | 0.002064 | 0.002074 |
| test_bad_function_call_shared.test | RUN | 0.216493 | 0.539307 | 0.746705 | 0.001904 | 0.002309 | 0.002056 |
| test_bad_function_call_static.test | RUN | 0.219679 | 0.520459 | 0.752177 | 0.001976 | 0.001953 | 0.001680 |
| mixed_cxxstd_shared.test | RUN | 0.239325 | 0.601594 | 0.874700 | 0.002018 | 0.001886 | 0.002126 |
| mixed_cxxstd_static.test | RUN | 0.228484 | 0.613337 | 0.819604 | 0.001865 | 0.001862 | 0.001951 |
| mixed_cxxstd_shared_0x.test | RUN | 0.233552 | 0.601140 | 0.886659 | 0.001585 | 0.002226 | 0.002396 |
| mixed_cxxstd_static_0x.test | RUN | 0.232862 | 0.610097 | 0.854639 | 0.001992 | 0.001728 | 0.001948 |
| mixed_cxxstd_shared_14.test | RUN | 0.235949 | 0.618789 | 0.813210 | 0.002008 | 0.001846 | 0.002244 |
| mixed_cxxstd_static_14.test | RUN | 0.233522 | 0.608017 | 0.876200 | 0.001824 | 0.002066 | 0.002090 |
| return_function_shared.test | RUN | 0.227131 | 0.602417 | 0.817310 | 0.001878 | 0.002182 | 0.002257 |
| return_function_static.test | RUN | 0.225744 | 0.613671 | 0.868839 | 0.001978 | 0.002095 | 0.002048 |
| return_function_shared_0x.test | RUN | 0.226675 | 0.604634 | 0.830318 | 0.001759 | 0.002274 | 0.002359 |
| return_function_static_0x.test | RUN | 0.230585 | 0.600245 | 0.847435 | 0.001938 | 0.002048 | 0.002004 |
| return_function_shared_14.test | RUN | 0.227009 | 0.604552 | 0.836231 | 0.002088 | 0.002104 | 0.002331 |
| return_function_static_14.test | RUN | 0.227163 | 0.606898 | 0.832368 | 0.001712 | 0.002092 | 0.002008 |
| quick.test | RUN | 0.235273 | 0.594024 | 0.782145 | 0.001907 | 0.001911 | 0.001636 |
| issue_42.test | COMPILE | 0.183076 | 0.402999 | 0.582083 | — | — | — |
| fn_eq_bind_test.test | RUN | 0.299013 | 0.828180 | 1.193074 | 0.001668 | 0.001976 | 0.001806 |
| contains_test_no_rtti.test | RUN | 0.270924 | 0.936164 | 1.136134 | 0.001761 | 0.001906 | 0.001572 |
| contains2_test_no_rtti.test | RUN | 0.248039 | 0.707783 | 0.914769 | 0.001709 | 0.001766 | 0.001322 |
| contains3_test.test | RUN | 0.227892 | 0.551351 | 0.833892 | 0.001905 | 0.001727 | 0.001690 |
| contains3_test_no_rtti.test | RUN | 0.142419 | 0.465129 | 0.529858 | 0.001576 | 0.001492 | 0.001260 |
| issue_53.test | COMPILE | 0.125386 | 0.300113 | 0.385052 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.994× | 0.997×, 0.992× | 1.012× |
| clang | 0.999× | 1.006×, 0.991× | 0.987× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| allocator_test.test | 10 | 0.001118s | 0.001131s | 0.001120s | byte equality observed |
| contains2_test.test | 10 | 0.001121s | 0.001132s | 0.001118s | byte equality observed |
| contains2_test_no_rtti.test | 10 | 0.001119s | 0.001099s | 0.001086s | byte equality observed |
| contains3_test.test | 10 | 0.001111s | 0.001086s | 0.001085s | byte equality observed |
| contains3_test_no_rtti.test | 10 | 0.001110s | 0.001088s | 0.001129s | byte equality observed |
| contains_test.test | 10 | 0.001129s | 0.001108s | 0.001178s | byte equality observed |
| contains_test_no_rtti.test | 10 | 0.001193s | 0.001160s | 0.001278s | byte equality observed |
| fn_eq_bind_test.test | 10 | 0.001193s | 0.001181s | 0.001217s | byte equality observed |
| function_arith_cxx98.test | 10 | 0.001238s | 0.001302s | 0.001232s | byte equality observed |
| function_arith_portable.test | 10 | 0.001245s | 0.001267s | 0.001241s | byte equality observed |
| function_n_test.test | 10 | 0.001233s | 0.001214s | 0.001222s | byte equality observed |
| function_ref_cxx98.test | 10 | 0.001206s | 0.001206s | 0.001141s | byte equality observed |
| function_ref_portable.test | 10 | 0.001175s | 0.001156s | 0.001191s | byte equality observed |
| function_test.test | 10 | 0.001261s | 0.001293s | 0.001232s | byte equality observed |
| function_test_no_rtti.test | 10 | 0.001270s | 0.001274s | 0.001277s | byte equality observed |
| lambda_test.test | 10 | 0.001280s | 0.001284s | 0.001260s | byte equality observed |
| mem_fun_cxx98.test | 10 | 0.001225s | 0.001246s | 0.001221s | byte equality observed |
| mem_fun_portable.test | 10 | 0.001205s | 0.001236s | 0.001180s | byte equality observed |
| mixed_cxxstd_shared.test | 10 | 0.001351s | 0.001274s | 0.001342s | byte equality observed |
| mixed_cxxstd_shared_0x.test | 9 | 0.001357s | 0.001292s | 0.001306s | byte equality observed |
| mixed_cxxstd_shared_14.test | 10 | 0.001305s | 0.001325s | 0.001335s | byte equality observed |
| mixed_cxxstd_static.test | 10 | 0.001203s | 0.001282s | 0.001239s | byte equality observed |
| mixed_cxxstd_static_0x.test | 10 | 0.001225s | 0.001200s | 0.001223s | byte equality observed |
| mixed_cxxstd_static_14.test | 10 | 0.001200s | 0.001242s | 0.001190s | byte equality observed |
| nothrow_swap.test | 10 | 0.001215s | 0.001246s | 0.001196s | byte equality observed |
| quick.test | 10 | 0.001233s | 0.001204s | 0.001220s | byte equality observed |
| result_arg_n_types_test.test | 10 | 0.001193s | 0.001204s | 0.001208s | byte equality observed |
| result_arg_types_test.test | 10 | 0.001222s | 0.001276s | 0.001243s | byte equality observed |
| return_function_shared.test | 10 | 0.001309s | 0.001296s | 0.001314s | byte equality observed |
| return_function_shared_0x.test | 10 | 0.001318s | 0.001290s | 0.001290s | byte equality observed |
| return_function_shared_14.test | 10 | 0.001323s | 0.001317s | 0.001289s | byte equality observed |
| return_function_static.test | 10 | 0.001235s | 0.001199s | 0.001146s | byte equality observed |
| return_function_static_0x.test | 10 | 0.001246s | 0.001208s | 0.001189s | byte equality observed |
| return_function_static_14.test | 10 | 0.001220s | 0.001198s | 0.001178s | byte equality observed |
| rvalues_test.test | 10 | 0.001236s | 0.001249s | 0.001220s | byte equality observed |
| stateless_test.test | 10 | 0.001191s | 0.001205s | 0.001218s | byte equality observed |
| std_bind_cxx98.test | 10 | 0.001174s | 0.001204s | 0.001150s | byte equality observed |
| std_bind_portable.test | 10 | 0.001191s | 0.001190s | 0.001180s | byte equality observed |
| sum_avg_cxx98.test | 10 | 0.001176s | 0.001182s | 0.001153s | byte equality observed |
| sum_avg_portable.test | 10 | 0.001195s | 0.001218s | 0.001214s | byte equality observed |
| test_bad_function_call_shared.test | 10 | 0.001320s | 0.001313s | 0.001322s | byte equality observed |
| test_bad_function_call_static.test | 10 | 0.001272s | 0.001311s | 0.001308s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
