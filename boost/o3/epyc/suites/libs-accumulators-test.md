# libs/accumulators/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| count.test | RUN | 0.953902 | 2.705205 | 3.508103 | 0.004092 | 0.003753 | 0.003970 |
| covariance.test | RUN | 1.853651 | 6.595576 | 8.936815 | 0.003830 | 0.003742 | 0.004077 |
| droppable.test | RUN | 1.184272 | 3.681712 | 4.722354 | 0.003626 | 0.003957 | 0.004147 |
| error_of.test | RUN | 1.301039 | 3.529465 | 5.106672 | 0.003557 | 0.003840 | 0.003885 |
| extended_p_square.test | RUN | 1.402611 | 4.554816 | 5.387206 | 0.005713 | 0.005588 | 0.005809 |
| extended_p_square_quantile.test | RUN | 1.773048 | 6.824830 | 7.379243 | 0.010527 | 0.011912 | 0.010778 |
| external_accumulator.test | RUN | 1.200962 | 3.350268 | 4.621551 | 0.003995 | 0.003715 | 0.004105 |
| external_weights.test | RUN | 1.024918 | 2.785408 | 3.690879 | 0.003606 | 0.003409 | 0.003811 |
| kurtosis.test | RUN | 1.564100 | 4.337782 | 6.157948 | 0.005284 | 0.005905 | 0.005368 |
| max.test | RUN | 0.974208 | 2.560143 | 3.516018 | 0.003801 | 0.003828 | 0.003766 |
| mean.test | RUN | 1.338074 | 3.766809 | 4.938129 | 0.003411 | 0.004053 | 0.003515 |
| median.test | RUN | 1.794023 | 7.095862 | 7.550565 | 0.143366 | 0.163093 | 0.146289 |
| min.test | RUN | 0.967064 | 2.594845 | 3.429533 | 0.003699 | 0.004017 | 0.004170 |
| moment.test | RUN | 1.116820 | 3.005520 | 4.199384 | 0.003893 | 0.003629 | 0.003716 |
| p_square_cumul_dist.test | RUN | 1.420117 | 5.093883 | 5.784432 | 1.045534 | 1.283108 | 1.053424 |
| p_square_quantile.test | RUN | 1.253424 | 4.540463 | 4.886804 | 0.036538 | 0.037853 | 0.032677 |
| reference.test | RUN | 1.088218 | 3.012638 | 3.866461 | 0.003793 | 0.003444 | 0.004197 |
| rolling_count.test | RUN | 1.094901 | 3.295735 | 4.273932 | 0.003323 | 0.003858 | 0.004114 |
| rolling_sum.test | RUN | 1.110600 | 3.360664 | 4.280367 | 0.004089 | 0.003919 | 0.003877 |
| rolling_mean.test | RUN | 1.587113 | 5.921147 | 6.892228 | 0.003766 | 0.004074 | 0.004126 |
| rolling_variance.test | RUN | 1.806297 | 6.697908 | 7.731438 | 0.003724 | 0.003766 | 0.004340 |
| rolling_moment.test | RUN | 1.378132 | 4.013470 | 5.191534 | 0.004075 | 0.003591 | 0.004204 |
| skewness.test | RUN | 1.453356 | 4.199103 | 5.834684 | 0.005492 | 0.006307 | 0.005635 |
| sum.test | RUN | 1.019925 | 2.859920 | 3.867099 | 0.003981 | 0.004096 | 0.004028 |
| sum_kahan.test | RUN | 1.102475 | 3.031616 | 3.925307 | 0.019411 | 0.031024 | 0.019610 |
| tail.test | RUN | 1.185431 | 4.184234 | 4.619780 | 0.003451 | 0.004088 | 0.003967 |
| tail_mean.test | RUN | 1.645994 | 4.976954 | 6.607103 | 0.025075 | 0.036176 | 0.028036 |
| tail_quantile.test | RUN | 1.324821 | 4.058543 | 5.195654 | 0.030912 | 0.038350 | 0.031925 |
| variance.test | RUN | 1.297728 | 3.655987 | 5.010856 | 0.003673 | 0.004077 | 0.004026 |
| vector.test | RUN | 1.362486 | 4.431144 | 5.997579 | 0.003634 | 0.003837 | 0.003524 |
| weighted_covariance.test | RUN | 1.859000 | 6.622453 | 9.112464 | 0.003675 | 0.003963 | 0.003766 |
| weighted_extended_p_square.test | RUN | 1.287177 | 4.087719 | 4.737279 | 0.029941 | 0.032639 | 0.026984 |
| weighted_kurtosis.test | RUN | 1.484041 | 4.096867 | 6.010087 | 0.004888 | 0.006641 | 0.005048 |
| weighted_mean.test | RUN | 1.256295 | 3.607722 | 5.008435 | 0.003583 | 0.003785 | 0.003814 |
| weighted_median.test | RUN | 1.643730 | 4.849770 | 6.511758 | 1.273997 | 1.379054 | 1.293593 |
| weighted_moment.test | RUN | 1.048992 | 2.707883 | 3.709646 | 0.003589 | 0.003605 | 0.003897 |
| weighted_p_square_cumul_dist.test | RUN | 1.239966 | 4.012558 | 4.303536 | 0.138071 | 0.165660 | 0.137671 |
| weighted_p_square_quantile.test | RUN | 1.173113 | 4.151073 | 4.464668 | 0.036482 | 0.041199 | 0.035427 |
| weighted_skewness.test | RUN | 1.414449 | 3.890725 | 5.605311 | 0.005234 | 0.006210 | 0.004965 |
| weighted_sum.test | RUN | 0.900973 | 2.220374 | 3.036525 | 0.003389 | 0.003799 | 0.003809 |
| weighted_sum_kahan.test | RUN | 0.811208 | 2.393657 | 3.159753 | 0.011261 | 0.017541 | 0.011450 |
| weighted_variance.test | RUN | 1.555970 | 4.519512 | 6.515060 | 0.003498 | 0.004213 | 0.003977 |
| valarray.test | RUN | 1.484715 | 4.218940 | 5.826097 | 0.003367 | 0.003898 | 0.003955 |
| tail_variate_means.test | RUN | 1.910263 | 6.626247 | 8.317858 | 0.003276 | 0.003763 | 0.003877 |
| pot_quantile.test | RUN | 2.250367 | 7.290835 | 9.809098 | 0.014001 | 0.016166 | 0.013702 |
| weighted_pot_quantile.test | RUN | 2.272441 | 7.042282 | 9.878751 | 0.029637 | 0.027073 | 0.032266 |
| weighted_tail_mean.test | RUN | 2.025099 | 5.811040 | 8.518291 | 0.025763 | 0.036705 | 0.028624 |
| weighted_tail_quantile.test | RUN | 1.917071 | 5.150827 | 7.396318 | 0.022340 | 0.028750 | 0.022815 |
| weighted_tail_variate_means.test | RUN | 2.134365 | 6.107695 | 8.359998 | 0.002598 | 0.002453 | 0.002512 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.188× | 1.196×, 1.179× | 0.994× |
| clang | 0.991× | 0.990×, 0.992× | 1.003× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1359 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| count.test | 1 | 0.002884s | 0.002705s | 0.002654s | byte equality observed |
| covariance.test | 1 | 0.002890s | 0.002804s | 0.002741s | byte equality observed |
| droppable.test | 1 | 0.002909s | 0.002993s | 0.002744s | byte equality observed |
| error_of.test | 4 | 0.002638s | 0.002497s | 0.002470s | byte equality observed |
| extended_p_square.test | 4 | 0.004537s | 0.004597s | 0.004255s | byte equality observed |
| extended_p_square_quantile.test | 2 | 0.009473s | 0.010136s | 0.008840s | byte equality observed |
| external_accumulator.test | 5 | 0.002690s | 0.002613s | 0.002562s | byte equality observed |
| external_weights.test | 5 | 0.002570s | 0.002414s | 0.002435s | byte equality observed |
| kurtosis.test | 4 | 0.004065s | 0.004771s | 0.003994s | byte equality observed |
| max.test | 5 | 0.002644s | 0.002551s | 0.002525s | byte equality observed |
| mean.test | 5 | 0.002641s | 0.002573s | 0.002600s | byte equality observed |
| median.test | 1 | 0.142604s | 0.166565s | 0.140450s | byte equality observed |
| min.test | 6 | 0.002547s | 0.002474s | 0.002481s | byte equality observed |
| moment.test | 6 | 0.002523s | 0.002439s | 0.002473s | byte equality observed |
| p_square_cumul_dist.test | 1 | 0.905328s | 1.156338s | 0.909876s | byte equality observed |
| p_square_quantile.test | 1 | 0.034384s | 0.035227s | 0.030710s | byte equality observed |
| pot_quantile.test | 2 | 0.012279s | 0.013254s | 0.011890s | byte equality observed |
| reference.test | 6 | 0.002536s | 0.002454s | 0.002459s | byte equality observed |
| rolling_count.test | 6 | 0.002551s | 0.002417s | 0.002483s | byte equality observed |
| rolling_mean.test | 7 | 0.002639s | 0.002567s | 0.002557s | byte equality observed |
| rolling_moment.test | 7 | 0.002653s | 0.002558s | 0.002534s | byte equality observed |
| rolling_sum.test | 8 | 0.002569s | 0.002431s | 0.002440s | byte equality observed |
| rolling_variance.test | 7 | 0.002664s | 0.002591s | 0.002589s | byte equality observed |
| skewness.test | 5 | 0.003819s | 0.004601s | 0.003791s | byte equality observed |
| sum.test | 7 | 0.002492s | 0.002521s | 0.002385s | byte equality observed |
| sum_kahan.test | 1 | 0.018182s | 0.029672s | 0.017881s | byte equality observed |
| tail.test | 8 | 0.002557s | 0.002408s | 0.002564s | byte equality observed |
| tail_mean.test | 1 | 0.024185s | 0.028619s | 0.024587s | byte equality observed |
| tail_quantile.test | 1 | 0.029516s | 0.039913s | 0.028078s | byte equality observed |
| tail_variate_means.test | 6 | 0.002531s | 0.002390s | 0.002452s | byte equality observed |
| valarray.test | 7 | 0.002451s | 0.002373s | 0.002400s | byte equality observed |
| variance.test | 6 | 0.002629s | 0.002465s | 0.002509s | byte equality observed |
| vector.test | 7 | 0.002479s | 0.002417s | 0.002383s | byte equality observed |
| weighted_covariance.test | 8 | 0.002474s | 0.002380s | 0.002351s | byte equality observed |
| weighted_extended_p_square.test | 1 | 0.026887s | 0.030795s | 0.024553s | byte equality observed |
| weighted_kurtosis.test | 4 | 0.003903s | 0.005181s | 0.003767s | byte equality observed |
| weighted_mean.test | 8 | 0.002403s | 0.002386s | 0.002340s | byte equality observed |
| weighted_median.test | 1 | 1.140473s | 1.268447s | 1.137052s | byte equality observed |
| weighted_moment.test | 7 | 0.002370s | 0.002379s | 0.002269s | byte equality observed |
| weighted_p_square_cumul_dist.test | 1 | 0.144131s | 0.184818s | 0.138020s | byte equality observed |
| weighted_p_square_quantile.test | 1 | 0.033741s | 0.039278s | 0.032175s | byte equality observed |
| weighted_pot_quantile.test | 1 | 0.030453s | 0.032242s | 0.028844s | byte equality observed |
| weighted_skewness.test | 4 | 0.003942s | 0.005029s | 0.003715s | byte equality observed |
| weighted_sum.test | 8 | 0.002349s | 0.002275s | 0.002264s | byte equality observed |
| weighted_sum_kahan.test | 2 | 0.010082s | 0.015707s | 0.009942s | byte equality observed |
| weighted_tail_mean.test | 1 | 0.023838s | 0.029212s | 0.024113s | byte equality observed |
| weighted_tail_quantile.test | 1 | 0.026530s | 0.033927s | 0.026148s | byte equality observed |
| weighted_tail_variate_means.test | 6 | 0.002442s | 0.002348s | 0.002322s | byte equality observed |
| weighted_variance.test | 5 | 0.002675s | 0.002791s | 0.002575s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
