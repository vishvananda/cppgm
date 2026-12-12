# libs/accumulators/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| count.test | RUN | 0.572132 | 2.108314 | 2.499287 | 0.002221 | 0.002564 | 0.004385 |
| covariance.test | RUN | 1.117234 | 4.722568 | 6.313941 | 0.002100 | 0.002252 | 0.003644 |
| droppable.test | RUN | 0.714479 | 2.479770 | 3.346809 | 0.002087 | 0.002225 | 0.005226 |
| error_of.test | RUN | 0.776313 | 2.332559 | 3.677644 | 0.002025 | 0.002198 | 0.004285 |
| extended_p_square.test | RUN | 0.818721 | 3.121302 | 3.692714 | 0.003967 | 0.004111 | 0.006793 |
| extended_p_square_quantile.test | RUN | 1.105553 | 4.857242 | 5.281595 | 0.006798 | 0.007994 | 0.008363 |
| external_accumulator.test | RUN | 0.708988 | 2.237321 | 3.122131 | 0.002408 | 0.002327 | 0.004134 |
| external_weights.test | RUN | 0.568092 | 1.788574 | 2.633495 | 0.002025 | 0.002363 | 0.002880 |
| kurtosis.test | RUN | 0.927158 | 2.964863 | 4.025183 | 0.003001 | 0.004076 | 0.004848 |
| max.test | RUN | 0.571174 | 1.731290 | 2.190693 | 0.002279 | 0.002381 | 0.002704 |
| mean.test | RUN | 0.747301 | 2.544129 | 3.414241 | 0.002182 | 0.002430 | 0.004446 |
| median.test | RUN | 1.091282 | 4.960779 | 5.508770 | 0.098882 | 0.122702 | 0.098030 |
| min.test | RUN | 0.591425 | 1.740237 | 2.354335 | 0.002545 | 0.002898 | 0.002963 |
| moment.test | RUN | 0.691112 | 1.959591 | 2.859289 | 0.002435 | 0.002707 | 0.004034 |
| p_square_cumul_dist.test | RUN | 0.896806 | 3.468417 | 4.157904 | 0.721141 | 0.908270 | 0.665630 |
| p_square_quantile.test | RUN | 0.785654 | 3.043953 | 3.407935 | 0.022239 | 0.024497 | 0.021839 |
| reference.test | RUN | 0.628957 | 1.942965 | 2.980613 | 0.002019 | 0.002047 | 0.003960 |
| rolling_count.test | RUN | 0.702215 | 2.074727 | 2.836897 | 0.002320 | 0.002612 | 0.004422 |
| rolling_sum.test | RUN | 0.662778 | 2.262321 | 2.868758 | 0.002352 | 0.002546 | 0.004335 |
| rolling_mean.test | RUN | 1.018744 | 5.098266 | 4.702705 | 0.002401 | 0.002382 | 0.002749 |
| rolling_variance.test | RUN | 1.164087 | 6.204399 | 5.284816 | 0.002315 | 0.002675 | 0.002735 |
| rolling_moment.test | RUN | 0.854874 | 4.093124 | 3.474416 | 0.002090 | 0.002361 | 0.002524 |
| skewness.test | RUN | 1.404727 | 3.980608 | 3.712033 | 0.003945 | 0.003772 | 0.003814 |
| sum.test | RUN | 1.329817 | 1.896540 | 2.452647 | 0.003413 | 0.002272 | 0.002384 |
| sum_kahan.test | RUN | 1.338613 | 2.028170 | 2.657604 | 0.012194 | 0.019220 | 0.012211 |
| tail.test | RUN | 1.268558 | 2.827788 | 2.967292 | 0.003084 | 0.002381 | 0.003997 |
| tail_mean.test | RUN | 1.137654 | 3.287948 | 4.835563 | 0.019426 | 0.022543 | 0.021525 |
| tail_quantile.test | RUN | 0.894592 | 2.737194 | 3.698963 | 0.022110 | 0.022565 | 0.024855 |
| variance.test | RUN | 0.829719 | 2.421883 | 3.965580 | 0.002070 | 0.002294 | 0.005593 |
| vector.test | RUN | 0.877502 | 3.016790 | 5.252723 | 0.002112 | 0.002576 | 0.004089 |
| weighted_covariance.test | RUN | 1.169471 | 4.690015 | 7.236380 | 0.002078 | 0.002204 | 0.005361 |
| weighted_extended_p_square.test | RUN | 0.789781 | 2.768913 | 3.657823 | 0.017674 | 0.019976 | 0.018845 |
| weighted_kurtosis.test | RUN | 0.928401 | 2.743918 | 4.498325 | 0.002946 | 0.004272 | 0.005908 |
| weighted_mean.test | RUN | 0.772906 | 2.409134 | 3.785596 | 0.002088 | 0.002363 | 0.002592 |
| weighted_median.test | RUN | 1.044969 | 3.342855 | 4.873272 | 0.981565 | 1.060134 | 0.962809 |
| weighted_moment.test | RUN | 0.640895 | 1.795421 | 2.624552 | 0.002612 | 0.002700 | 0.004026 |
| weighted_p_square_cumul_dist.test | RUN | 0.793349 | 2.875485 | 3.692452 | 0.098482 | 0.118468 | 0.099716 |
| weighted_p_square_quantile.test | RUN | 0.746915 | 2.866508 | 3.507019 | 0.022195 | 0.028905 | 0.023760 |
| weighted_skewness.test | RUN | 0.793431 | 2.504898 | 4.566940 | 0.002784 | 0.005221 | 0.003763 |
| weighted_sum.test | RUN | 0.524587 | 1.631255 | 2.072556 | 0.001807 | 0.002163 | 0.003619 |
| weighted_sum_kahan.test | RUN | 0.571878 | 1.731383 | 2.280294 | 0.006644 | 0.010938 | 0.009102 |
| weighted_variance.test | RUN | 0.929544 | 3.187789 | 4.974657 | 0.002382 | 0.002722 | 0.004447 |
| valarray.test | RUN | 0.892169 | 3.008015 | 4.654257 | 0.002341 | 0.002402 | 0.004488 |
| tail_variate_means.test | RUN | 1.171333 | 4.744788 | 6.129483 | 0.002100 | 0.002335 | 0.003728 |
| pot_quantile.test | RUN | 1.373090 | 5.209648 | 7.016668 | 0.008967 | 0.011434 | 0.010175 |
| weighted_pot_quantile.test | RUN | 1.372827 | 5.141519 | 6.517353 | 0.023179 | 0.027245 | 0.022429 |
| weighted_tail_mean.test | RUN | 1.216294 | 4.024655 | 5.438112 | 0.019483 | 0.023215 | 0.019004 |
| weighted_tail_quantile.test | RUN | 1.210050 | 3.244402 | 4.696493 | 0.016180 | 0.018306 | 0.017098 |
| weighted_tail_variate_means.test | RUN | 1.327180 | 4.359275 | 6.121006 | 0.001583 | 0.001814 | 0.002947 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.149× | 1.150×, 1.148× | 0.996× |
| clang | 0.990× | 0.985×, 0.994× | 0.975× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| count.test | 1 | 0.003575s | 0.003438s | 0.002260s | byte equality observed |
| covariance.test | 1 | 0.003573s | 0.003379s | 0.002365s | byte equality observed |
| droppable.test | 1 | 0.003207s | 0.003320s | 0.002332s | byte equality observed |
| error_of.test | 1 | 0.003161s | 0.003415s | 0.002068s | byte equality observed |
| extended_p_square.test | 4 | 0.003207s | 0.003502s | 0.002818s | byte equality observed |
| extended_p_square_quantile.test | 3 | 0.006574s | 0.007234s | 0.005945s | byte equality observed |
| external_accumulator.test | 5 | 0.001920s | 0.001864s | 0.001599s | byte equality observed |
| external_weights.test | 6 | 0.001835s | 0.001778s | 0.001504s | byte equality observed |
| kurtosis.test | 5 | 0.002492s | 0.003472s | 0.002385s | byte equality observed |
| max.test | 6 | 0.001783s | 0.001791s | 0.001611s | byte equality observed |
| mean.test | 7 | 0.001789s | 0.001782s | 0.001610s | byte equality observed |
| median.test | 1 | 0.099668s | 0.114377s | 0.099110s | byte equality observed |
| min.test | 6 | 0.001780s | 0.001802s | 0.001554s | byte equality observed |
| moment.test | 4 | 0.001858s | 0.001832s | 0.001615s | byte equality observed |
| p_square_cumul_dist.test | 1 | 0.627850s | 0.783671s | 0.604034s | byte equality observed |
| p_square_quantile.test | 1 | 0.022183s | 0.024084s | 0.020955s | byte equality observed |
| pot_quantile.test | 2 | 0.008766s | 0.009971s | 0.008266s | byte equality observed |
| reference.test | 8 | 0.001777s | 0.001753s | 0.001567s | byte equality observed |
| rolling_count.test | 8 | 0.001807s | 0.001761s | 0.001579s | byte equality observed |
| rolling_mean.test | 8 | 0.001881s | 0.001801s | 0.001669s | byte equality observed |
| rolling_moment.test | 8 | 0.001850s | 0.001828s | 0.001628s | byte equality observed |
| rolling_sum.test | 7 | 0.001860s | 0.001775s | 0.001707s | byte equality observed |
| rolling_variance.test | 6 | 0.001967s | 0.001811s | 0.001774s | byte equality observed |
| skewness.test | 5 | 0.002579s | 0.003311s | 0.002439s | byte equality observed |
| sum.test | 8 | 0.001746s | 0.001731s | 0.001572s | byte equality observed |
| sum_kahan.test | 2 | 0.010904s | 0.018542s | 0.010561s | byte equality observed |
| tail.test | 7 | 0.001738s | 0.001663s | 0.001497s | byte equality observed |
| tail_mean.test | 1 | 0.018783s | 0.018549s | 0.018398s | byte equality observed |
| tail_quantile.test | 1 | 0.021333s | 0.023209s | 0.020183s | byte equality observed |
| tail_variate_means.test | 7 | 0.001696s | 0.001701s | 0.001597s | byte equality observed |
| valarray.test | 8 | 0.001801s | 0.001700s | 0.001501s | byte equality observed |
| variance.test | 8 | 0.001783s | 0.001736s | 0.001583s | byte equality observed |
| vector.test | 8 | 0.001752s | 0.001618s | 0.001506s | byte equality observed |
| weighted_covariance.test | 8 | 0.001662s | 0.001682s | 0.001516s | byte equality observed |
| weighted_extended_p_square.test | 1 | 0.017454s | 0.020075s | 0.016642s | byte equality observed |
| weighted_kurtosis.test | 5 | 0.002542s | 0.003779s | 0.002372s | byte equality observed |
| weighted_mean.test | 8 | 0.001626s | 0.001599s | 0.001454s | byte equality observed |
| weighted_median.test | 1 | 0.858536s | 0.921087s | 0.859096s | byte equality observed |
| weighted_moment.test | 6 | 0.001629s | 0.001615s | 0.001455s | byte equality observed |
| weighted_p_square_cumul_dist.test | 1 | 0.100322s | 0.144143s | 0.100535s | byte equality observed |
| weighted_p_square_quantile.test | 1 | 0.022272s | 0.026963s | 0.022106s | byte equality observed |
| weighted_pot_quantile.test | 1 | 0.023185s | 0.025344s | 0.021415s | byte equality observed |
| weighted_skewness.test | 4 | 0.002743s | 0.004177s | 0.002419s | byte equality observed |
| weighted_sum.test | 5 | 0.001688s | 0.001673s | 0.001462s | byte equality observed |
| weighted_sum_kahan.test | 2 | 0.006171s | 0.009694s | 0.005747s | byte equality observed |
| weighted_tail_mean.test | 1 | 0.019994s | 0.020834s | 0.019267s | byte equality observed |
| weighted_tail_quantile.test | 1 | 0.020964s | 0.022901s | 0.020238s | byte equality observed |
| weighted_tail_variate_means.test | 6 | 0.001692s | 0.001963s | 0.001604s | byte equality observed |
| weighted_variance.test | 6 | 0.001890s | 0.002071s | 0.001647s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
