# libs/accumulators/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| count.test | RUN | 0.567903 | 1.681268 | 1.831250 | 0.002457 | 0.002314 | 0.001835 |
| covariance.test | RUN | 1.118615 | 4.428393 | 4.725236 | 0.002172 | 0.002146 | 0.002026 |
| droppable.test | RUN | 0.719023 | 2.318822 | 2.493593 | 0.002219 | 0.002267 | 0.001848 |
| error_of.test | RUN | 0.774734 | 2.262321 | 2.695751 | 0.002077 | 0.002076 | 0.001721 |
| extended_p_square.test | RUN | 0.807775 | 2.861661 | 2.845607 | 0.003543 | 0.003745 | 0.003129 |
| extended_p_square_quantile.test | RUN | 1.058754 | 4.563421 | 4.025826 | 0.006663 | 0.007577 | 0.006186 |
| external_accumulator.test | RUN | 0.691080 | 2.213505 | 2.377604 | 0.002332 | 0.002182 | 0.001881 |
| external_weights.test | RUN | 0.609659 | 1.641762 | 1.865039 | 0.002116 | 0.001990 | 0.001847 |
| kurtosis.test | RUN | 0.907904 | 2.745704 | 3.281780 | 0.002898 | 0.003482 | 0.002802 |
| max.test | RUN | 0.565288 | 1.658422 | 1.780501 | 0.002493 | 0.002299 | 0.001912 |
| mean.test | RUN | 0.751148 | 2.352395 | 2.711078 | 0.002212 | 0.002163 | 0.001884 |
| median.test | RUN | 1.087738 | 4.794044 | 3.991928 | 0.103580 | 0.117288 | 0.105361 |
| min.test | RUN | 0.562379 | 1.661353 | 1.792833 | 0.002130 | 0.002036 | 0.001882 |
| moment.test | RUN | 0.652207 | 1.881069 | 2.150333 | 0.002140 | 0.002103 | 0.001919 |
| p_square_cumul_dist.test | RUN | 0.881047 | 3.339471 | 3.109483 | 0.731239 | 0.902828 | 0.707612 |
| p_square_quantile.test | RUN | 0.753178 | 2.917963 | 2.549599 | 0.021101 | 0.024772 | 0.021623 |
| reference.test | RUN | 0.642048 | 1.841778 | 2.011503 | 0.002173 | 0.002108 | 0.001696 |
| rolling_count.test | RUN | 0.667722 | 2.117047 | 2.229518 | 0.001894 | 0.002155 | 0.001858 |
| rolling_sum.test | RUN | 0.671844 | 1.995685 | 2.255965 | 0.002170 | 0.002206 | 0.002002 |
| rolling_mean.test | RUN | 1.010908 | 3.830735 | 3.652890 | 0.002095 | 0.002266 | 0.002114 |
| rolling_variance.test | RUN | 1.082197 | 4.503007 | 4.148003 | 0.002379 | 0.002308 | 0.002184 |
| rolling_moment.test | RUN | 0.827518 | 2.577881 | 2.738618 | 0.002410 | 0.002266 | 0.002049 |
| skewness.test | RUN | 0.857840 | 2.671061 | 2.983275 | 0.003162 | 0.003852 | 0.002690 |
| sum.test | RUN | 0.597139 | 1.841429 | 1.978588 | 0.002225 | 0.002179 | 0.001987 |
| sum_kahan.test | RUN | 0.614320 | 1.924696 | 2.113721 | 0.011248 | 0.018166 | 0.011138 |
| tail.test | RUN | 0.705729 | 2.733998 | 2.379178 | 0.001996 | 0.002357 | 0.001899 |
| tail_mean.test | RUN | 0.976663 | 3.144767 | 3.432447 | 0.018673 | 0.020986 | 0.018865 |
| tail_quantile.test | RUN | 0.814942 | 2.542773 | 2.744280 | 0.021516 | 0.025671 | 0.020953 |
| variance.test | RUN | 0.761484 | 2.318932 | 2.615699 | 0.002173 | 0.002129 | 0.001926 |
| vector.test | RUN | 0.832171 | 2.821537 | 3.249647 | 0.001998 | 0.002235 | 0.001886 |
| weighted_covariance.test | RUN | 1.107804 | 4.430423 | 4.850759 | 0.001938 | 0.002013 | 0.001874 |
| weighted_extended_p_square.test | RUN | 0.750593 | 2.604067 | 2.416981 | 0.017812 | 0.020662 | 0.016796 |
| weighted_kurtosis.test | RUN | 0.884909 | 2.551801 | 3.017538 | 0.002795 | 0.004253 | 0.002732 |
| weighted_mean.test | RUN | 0.737430 | 2.310972 | 2.657389 | 0.002012 | 0.002130 | 0.001821 |
| weighted_median.test | RUN | 0.968617 | 3.101092 | 3.383834 | 0.978813 | 1.043358 | 0.974055 |
| weighted_moment.test | RUN | 0.609345 | 1.705959 | 1.960469 | 0.002264 | 0.002056 | 0.001782 |
| weighted_p_square_cumul_dist.test | RUN | 0.755130 | 2.672394 | 2.423620 | 0.097564 | 0.116972 | 0.095373 |
| weighted_p_square_quantile.test | RUN | 0.703188 | 2.383626 | 2.236410 | 0.022837 | 0.026012 | 0.021536 |
| weighted_skewness.test | RUN | 0.746984 | 2.490966 | 2.574466 | 0.002553 | 0.004262 | 0.002785 |
| weighted_sum.test | RUN | 0.508618 | 1.441274 | 1.575419 | 0.002127 | 0.001762 | 0.001816 |
| weighted_sum_kahan.test | RUN | 0.552580 | 1.528809 | 1.643621 | 0.006326 | 0.010022 | 0.006372 |
| weighted_variance.test | RUN | 0.919629 | 2.844210 | 3.304184 | 0.002120 | 0.002264 | 0.002087 |
| valarray.test | RUN | 0.846164 | 2.712704 | 3.064862 | 0.002111 | 0.002026 | 0.001815 |
| tail_variate_means.test | RUN | 1.109495 | 4.284846 | 4.249974 | 0.002375 | 0.002164 | 0.001887 |
| pot_quantile.test | RUN | 1.342082 | 4.744063 | 5.104842 | 0.008755 | 0.010766 | 0.008547 |
| weighted_pot_quantile.test | RUN | 1.330147 | 4.430936 | 5.150110 | 0.016718 | 0.018877 | 0.022140 |
| weighted_tail_mean.test | RUN | 1.162196 | 3.699665 | 4.297110 | 0.019754 | 0.021540 | 0.018875 |
| weighted_tail_quantile.test | RUN | 1.167749 | 3.233359 | 3.874883 | 0.015826 | 0.018036 | 0.015284 |
| weighted_tail_variate_means.test | RUN | 1.278767 | 4.044941 | 4.391794 | 0.001543 | 0.001548 | 0.001328 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.163× | 1.161×, 1.165× | 0.999× |
| clang | 0.996× | 0.993×, 0.998× | 0.998× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1363 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| count.test | 1 | 0.001631s | 0.001651s | 0.001453s | byte equality observed |
| covariance.test | 1 | 0.001717s | 0.001719s | 0.001693s | byte equality observed |
| droppable.test | 1 | 0.001705s | 0.001680s | 0.001583s | byte equality observed |
| error_of.test | 1 | 0.001659s | 0.001536s | 0.001481s | byte equality observed |
| extended_p_square.test | 5 | 0.002842s | 0.002932s | 0.002735s | byte equality observed |
| extended_p_square_quantile.test | 2 | 0.006086s | 0.006432s | 0.005857s | byte equality observed |
| external_accumulator.test | 7 | 0.001563s | 0.001547s | 0.001518s | byte equality observed |
| external_weights.test | 8 | 0.001498s | 0.001488s | 0.001475s | byte equality observed |
| kurtosis.test | 6 | 0.002336s | 0.003079s | 0.002307s | byte equality observed |
| max.test | 7 | 0.001589s | 0.001539s | 0.001528s | byte equality observed |
| mean.test | 10 | 0.001588s | 0.001556s | 0.001552s | byte equality observed |
| median.test | 1 | 0.103629s | 0.113772s | 0.096787s | byte equality observed |
| min.test | 9 | 0.001569s | 0.001531s | 0.001532s | byte equality observed |
| moment.test | 6 | 0.001583s | 0.001539s | 0.001533s | byte equality observed |
| p_square_cumul_dist.test | 1 | 0.631132s | 0.781531s | 0.619389s | byte equality observed |
| p_square_quantile.test | 1 | 0.021543s | 0.023882s | 0.020556s | byte equality observed |
| pot_quantile.test | 2 | 0.008432s | 0.009419s | 0.008107s | byte equality observed |
| reference.test | 10 | 0.001548s | 0.001523s | 0.001495s | byte equality observed |
| rolling_count.test | 10 | 0.001584s | 0.001538s | 0.001539s | byte equality observed |
| rolling_mean.test | 10 | 0.001657s | 0.001633s | 0.001606s | byte equality observed |
| rolling_moment.test | 10 | 0.001610s | 0.001586s | 0.001587s | byte equality observed |
| rolling_sum.test | 10 | 0.001578s | 0.001548s | 0.001548s | byte equality observed |
| rolling_variance.test | 10 | 0.001654s | 0.001641s | 0.001622s | byte equality observed |
| skewness.test | 6 | 0.002267s | 0.003083s | 0.002332s | byte equality observed |
| sum.test | 10 | 0.001557s | 0.001537s | 0.001518s | byte equality observed |
| sum_kahan.test | 2 | 0.010341s | 0.017210s | 0.010318s | byte equality observed |
| tail.test | 9 | 0.001550s | 0.001527s | 0.001518s | byte equality observed |
| tail_mean.test | 2 | 0.017598s | 0.019422s | 0.017962s | byte equality observed |
| tail_quantile.test | 1 | 0.020230s | 0.022517s | 0.019775s | byte equality observed |
| tail_variate_means.test | 8 | 0.001609s | 0.001519s | 0.001551s | byte equality observed |
| valarray.test | 10 | 0.001558s | 0.001505s | 0.001502s | byte equality observed |
| variance.test | 10 | 0.001594s | 0.001553s | 0.001546s | byte equality observed |
| vector.test | 10 | 0.001535s | 0.001497s | 0.001453s | byte equality observed |
| weighted_covariance.test | 10 | 0.001522s | 0.001487s | 0.001495s | byte equality observed |
| weighted_extended_p_square.test | 1 | 0.016758s | 0.022063s | 0.016429s | byte equality observed |
| weighted_kurtosis.test | 4 | 0.002357s | 0.003368s | 0.002364s | byte equality observed |
| weighted_mean.test | 8 | 0.001498s | 0.001459s | 0.001455s | byte equality observed |
| weighted_median.test | 1 | 0.852325s | 0.921945s | 0.859990s | byte equality observed |
| weighted_moment.test | 10 | 0.001473s | 0.001465s | 0.001415s | byte equality observed |
| weighted_p_square_cumul_dist.test | 1 | 0.101468s | 0.142912s | 0.101400s | byte equality observed |
| weighted_p_square_quantile.test | 1 | 0.021612s | 0.026639s | 0.021752s | byte equality observed |
| weighted_pot_quantile.test | 1 | 0.021538s | 0.023159s | 0.020761s | byte equality observed |
| weighted_skewness.test | 6 | 0.002297s | 0.003554s | 0.002339s | byte equality observed |
| weighted_sum.test | 10 | 0.001454s | 0.001435s | 0.001404s | byte equality observed |
| weighted_sum_kahan.test | 3 | 0.005748s | 0.009269s | 0.005662s | byte equality observed |
| weighted_tail_mean.test | 2 | 0.018361s | 0.019034s | 0.018063s | byte equality observed |
| weighted_tail_quantile.test | 1 | 0.019208s | 0.021027s | 0.018897s | byte equality observed |
| weighted_tail_variate_means.test | 9 | 0.001509s | 0.001477s | 0.001460s | byte equality observed |
| weighted_variance.test | 10 | 0.001632s | 0.001785s | 0.001593s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
