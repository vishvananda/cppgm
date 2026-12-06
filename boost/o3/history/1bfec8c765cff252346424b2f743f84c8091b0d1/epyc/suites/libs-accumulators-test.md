# libs/accumulators/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| count.test | RUN | 0.558575 | 1.705935 | 1.612024 | 0.003322 | 0.003534 | 0.002997 |
| covariance.test | RUN | 1.147985 | 4.360485 | 4.147104 | 0.003249 | 0.003441 | 0.003046 |
| droppable.test | RUN | 0.712153 | 2.230682 | 2.235938 | 0.003255 | 0.003288 | 0.002531 |
| error_of.test | RUN | 0.780219 | 2.222934 | 2.363813 | 0.003217 | 0.003035 | 0.002803 |
| extended_p_square.test | RUN | 0.852786 | 2.875694 | 2.473982 | 0.005017 | 0.004516 | 0.004007 |
| extended_p_square_quantile.test | RUN | 1.087789 | 4.647771 | 3.511203 | 0.006762 | 0.007790 | 0.006543 |
| external_accumulator.test | RUN | 0.712789 | 2.125752 | 2.118906 | 0.002951 | 0.003318 | 0.002932 |
| external_weights.test | RUN | 0.636857 | 1.755264 | 1.663019 | 0.002914 | 0.003133 | 0.002843 |
| kurtosis.test | RUN | 0.885231 | 2.801581 | 2.841257 | 0.003626 | 0.004567 | 0.005490 |
| max.test | RUN | 0.564700 | 1.655976 | 1.654246 | 0.002997 | 0.003054 | 0.002927 |
| mean.test | RUN | 0.744222 | 2.358974 | 2.480087 | 0.002989 | 0.003480 | 0.002975 |
| median.test | RUN | 0.994437 | 4.709148 | 3.729078 | 0.090626 | 0.104570 | 0.091063 |
| min.test | RUN | 0.548131 | 1.680660 | 1.615893 | 0.003181 | 0.003140 | 0.002678 |
| moment.test | RUN | 0.617537 | 1.867205 | 1.931650 | 0.002964 | 0.003272 | 0.002868 |
| p_square_cumul_dist.test | RUN | 0.803192 | 3.245137 | 2.730769 | 0.624938 | 0.777861 | 0.623380 |
| p_square_quantile.test | RUN | 0.725944 | 2.892312 | 2.358985 | 0.021145 | 0.021848 | 0.018877 |
| reference.test | RUN | 0.635647 | 1.867401 | 1.938140 | 0.002780 | 0.003023 | 0.002742 |
| rolling_count.test | RUN | 0.654646 | 2.043767 | 1.881036 | 0.002805 | 0.003249 | 0.002808 |
| rolling_sum.test | RUN | 0.640225 | 2.080121 | 1.932018 | 0.003035 | 0.006905 | 0.003068 |
| rolling_mean.test | RUN | 0.914112 | 3.863053 | 3.258060 | 0.002907 | 0.003466 | 0.003066 |
| rolling_variance.test | RUN | 1.052974 | 4.591964 | 3.670830 | 0.002821 | 0.003345 | 0.003002 |
| rolling_moment.test | RUN | 0.787359 | 2.659223 | 2.508031 | 0.003177 | 0.003610 | 0.003096 |
| skewness.test | RUN | 0.825393 | 2.669786 | 2.726383 | 0.003464 | 0.004725 | 0.003638 |
| sum.test | RUN | 0.556427 | 1.885998 | 1.731549 | 0.002603 | 0.003472 | 0.002848 |
| sum_kahan.test | RUN | 0.622166 | 1.993899 | 1.876517 | 0.011786 | 0.021557 | 0.010960 |
| tail.test | RUN | 0.649930 | 2.690324 | 2.114439 | 0.002616 | 0.003221 | 0.002838 |
| tail_mean.test | RUN | 0.926185 | 3.183598 | 3.114194 | 0.016506 | 0.021215 | 0.018781 |
| tail_quantile.test | RUN | 0.768897 | 2.474720 | 2.418855 | 0.021790 | 0.023683 | 0.020263 |
| variance.test | RUN | 0.736955 | 2.209079 | 2.349271 | 0.002626 | 0.003292 | 0.002929 |
| vector.test | RUN | 0.775354 | 2.732925 | 2.854896 | 0.002651 | 0.002652 | 0.002695 |
| weighted_covariance.test | RUN | 1.043981 | 4.281488 | 4.241827 | 0.002829 | 0.002800 | 0.002872 |
| weighted_extended_p_square.test | RUN | 0.706382 | 2.491745 | 2.198135 | 0.016340 | 0.019849 | 0.015882 |
| weighted_kurtosis.test | RUN | 0.875985 | 2.539066 | 2.701260 | 0.003402 | 0.005379 | 0.003594 |
| weighted_mean.test | RUN | 0.696241 | 2.277168 | 2.299167 | 0.002547 | 0.002824 | 0.002504 |
| weighted_median.test | RUN | 0.970499 | 2.979490 | 3.017758 | 0.846113 | 0.941738 | 0.877038 |
| weighted_moment.test | RUN | 0.609307 | 1.695824 | 1.703327 | 0.003004 | 0.003169 | 0.002784 |
| weighted_p_square_cumul_dist.test | RUN | 0.757360 | 2.485159 | 2.046511 | 0.081731 | 0.124725 | 0.091413 |
| weighted_p_square_quantile.test | RUN | 0.712963 | 2.582056 | 1.990760 | 0.019738 | 0.024372 | 0.019598 |
| weighted_skewness.test | RUN | 0.783701 | 2.356366 | 2.596114 | 0.003438 | 0.004929 | 0.003436 |
| weighted_sum.test | RUN | 0.495183 | 1.373133 | 1.403559 | 0.003063 | 0.002886 | 0.002416 |
| weighted_sum_kahan.test | RUN | 0.540307 | 1.483602 | 1.488295 | 0.007175 | 0.011759 | 0.007181 |
| weighted_variance.test | RUN | 0.916039 | 2.775801 | 3.016127 | 0.002854 | 0.003372 | 0.002995 |
| valarray.test | RUN | 0.820281 | 2.622356 | 2.892998 | 0.003196 | 0.004085 | 0.002771 |
| tail_variate_means.test | RUN | 1.071496 | 4.154932 | 3.986554 | 0.002735 | 0.002975 | 0.002890 |
| pot_quantile.test | RUN | 1.299117 | 4.569886 | 4.732365 | 0.009100 | 0.012484 | 0.009147 |
| weighted_pot_quantile.test | RUN | 1.267103 | 4.398025 | 4.636088 | 0.017643 | 0.024498 | 0.020903 |
| weighted_tail_mean.test | RUN | 1.130798 | 3.496859 | 3.947185 | 0.018235 | 0.022319 | 0.018063 |
| weighted_tail_quantile.test | RUN | 1.131707 | 3.138329 | 3.451649 | 0.015319 | 0.018344 | 0.015853 |
| weighted_tail_variate_means.test | RUN | 1.290410 | 3.915851 | 4.018509 | 0.002040 | 0.002241 | 0.002010 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.125× | 1.140×, 1.110× | 0.993× |
| clang | 1.009× | 1.011×, 1.008× | 1.022× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| count.test | 1 | 0.002520s | 0.002191s | 0.002424s | byte equality observed |
| covariance.test | 1 | 0.002524s | 0.002382s | 0.002321s | byte equality observed |
| droppable.test | 1 | 0.002458s | 0.002320s | 0.002356s | byte equality observed |
| error_of.test | 1 | 0.002402s | 0.002202s | 0.002363s | byte equality observed |
| extended_p_square.test | 5 | 0.003296s | 0.003049s | 0.003211s | byte equality observed |
| extended_p_square_quantile.test | 3 | 0.005782s | 0.005857s | 0.005700s | byte equality observed |
| external_accumulator.test | 5 | 0.002085s | 0.001860s | 0.002095s | byte equality observed |
| external_weights.test | 7 | 0.001932s | 0.001769s | 0.001928s | byte equality observed |
| kurtosis.test | 5 | 0.002681s | 0.003246s | 0.002750s | byte equality observed |
| max.test | 6 | 0.002013s | 0.001823s | 0.002074s | byte equality observed |
| mean.test | 6 | 0.002040s | 0.001863s | 0.002134s | byte equality observed |
| median.test | 1 | 0.094348s | 0.096205s | 0.089743s | byte equality observed |
| min.test | 6 | 0.001997s | 0.001856s | 0.002113s | byte equality observed |
| moment.test | 4 | 0.002017s | 0.001887s | 0.002143s | byte equality observed |
| p_square_cumul_dist.test | 1 | 0.617784s | 0.717813s | 0.629303s | byte equality observed |
| p_square_quantile.test | 1 | 0.020603s | 0.020893s | 0.020508s | byte equality observed |
| pot_quantile.test | 2 | 0.008523s | 0.009559s | 0.008790s | byte equality observed |
| reference.test | 7 | 0.002148s | 0.001904s | 0.002236s | byte equality observed |
| rolling_count.test | 5 | 0.002155s | 0.001904s | 0.002236s | byte equality observed |
| rolling_mean.test | 8 | 0.002190s | 0.001974s | 0.002220s | byte equality observed |
| rolling_moment.test | 8 | 0.002135s | 0.001966s | 0.002218s | byte equality observed |
| rolling_sum.test | 9 | 0.002107s | 0.001880s | 0.002084s | byte equality observed |
| rolling_variance.test | 8 | 0.002140s | 0.001984s | 0.002097s | byte equality observed |
| skewness.test | 5 | 0.002756s | 0.003272s | 0.002902s | byte equality observed |
| sum.test | 9 | 0.002067s | 0.001881s | 0.002158s | byte equality observed |
| sum_kahan.test | 1 | 0.011532s | 0.019868s | 0.010477s | byte equality observed |
| tail.test | 9 | 0.002025s | 0.001868s | 0.002122s | byte equality observed |
| tail_mean.test | 2 | 0.017350s | 0.018762s | 0.018607s | byte equality observed |
| tail_quantile.test | 1 | 0.020563s | 0.021256s | 0.020806s | byte equality observed |
| tail_variate_means.test | 7 | 0.001998s | 0.001800s | 0.002271s | byte equality observed |
| valarray.test | 8 | 0.001951s | 0.001781s | 0.002042s | byte equality observed |
| variance.test | 8 | 0.002016s | 0.001890s | 0.002129s | byte equality observed |
| vector.test | 9 | 0.001930s | 0.001766s | 0.001972s | byte equality observed |
| weighted_covariance.test | 7 | 0.001970s | 0.001750s | 0.001934s | byte equality observed |
| weighted_extended_p_square.test | 1 | 0.016296s | 0.018703s | 0.015501s | byte equality observed |
| weighted_kurtosis.test | 5 | 0.002792s | 0.003726s | 0.002823s | byte equality observed |
| weighted_mean.test | 7 | 0.001920s | 0.001766s | 0.001961s | byte equality observed |
| weighted_median.test | 1 | 0.822951s | 0.878861s | 0.836549s | byte equality observed |
| weighted_moment.test | 8 | 0.001933s | 0.001792s | 0.002106s | byte equality observed |
| weighted_p_square_cumul_dist.test | 1 | 0.093576s | 0.128997s | 0.091092s | byte equality observed |
| weighted_p_square_quantile.test | 1 | 0.021075s | 0.026009s | 0.020799s | byte equality observed |
| weighted_pot_quantile.test | 1 | 0.021774s | 0.022534s | 0.021276s | byte equality observed |
| weighted_skewness.test | 5 | 0.003049s | 0.003901s | 0.003119s | byte equality observed |
| weighted_sum.test | 8 | 0.002001s | 0.001798s | 0.002147s | byte equality observed |
| weighted_sum_kahan.test | 2 | 0.006769s | 0.010956s | 0.006311s | byte equality observed |
| weighted_tail_mean.test | 1 | 0.018448s | 0.019351s | 0.019132s | byte equality observed |
| weighted_tail_quantile.test | 1 | 0.019353s | 0.021483s | 0.019742s | byte equality observed |
| weighted_tail_variate_means.test | 7 | 0.002040s | 0.001815s | 0.002227s | byte equality observed |
| weighted_variance.test | 8 | 0.002092s | 0.002111s | 0.002191s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
