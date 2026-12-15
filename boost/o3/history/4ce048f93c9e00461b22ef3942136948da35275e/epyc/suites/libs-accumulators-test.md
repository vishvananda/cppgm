# libs/accumulators/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| count.test | RUN | 0.679974 | 2.048881 | 2.059995 | 0.003735 | 0.003661 | 0.003185 |
| covariance.test | RUN | 1.338050 | 5.391605 | 5.441029 | 0.003913 | 0.003803 | 0.003608 |
| droppable.test | RUN | 0.854463 | 2.695004 | 2.861391 | 0.003220 | 0.003919 | 0.003571 |
| error_of.test | RUN | 0.928219 | 2.630353 | 3.124345 | 0.003358 | 0.003491 | 0.003151 |
| extended_p_square.test | RUN | 0.983953 | 3.397997 | 3.151339 | 0.005073 | 0.005271 | 0.004937 |
| extended_p_square_quantile.test | RUN | 1.285483 | 5.709916 | 4.638434 | 0.008084 | 0.008886 | 0.008046 |
| external_accumulator.test | RUN | 0.869836 | 2.571765 | 2.708636 | 0.003709 | 0.003720 | 0.003625 |
| external_weights.test | RUN | 0.751402 | 2.032149 | 2.138588 | 0.003353 | 0.003595 | 0.003417 |
| kurtosis.test | RUN | 1.109592 | 3.308039 | 3.738317 | 0.004380 | 0.005618 | 0.004388 |
| max.test | RUN | 0.685216 | 1.916596 | 1.961940 | 0.003512 | 0.003669 | 0.003729 |
| mean.test | RUN | 0.904599 | 2.798606 | 3.104720 | 0.003568 | 0.003887 | 0.003721 |
| median.test | RUN | 1.271395 | 5.700688 | 4.697962 | 0.111110 | 0.116850 | 0.102849 |
| min.test | RUN | 0.704853 | 1.942597 | 2.049037 | 0.002931 | 0.003561 | 0.003306 |
| moment.test | RUN | 0.776681 | 2.275152 | 2.467443 | 0.003657 | 0.003774 | 0.003290 |
| p_square_cumul_dist.test | RUN | 1.029125 | 3.839048 | 3.493108 | 0.742831 | 0.878594 | 0.742075 |
| p_square_quantile.test | RUN | 0.889784 | 3.559181 | 2.923055 | 0.025695 | 0.026216 | 0.023507 |
| reference.test | RUN | 0.780545 | 2.201606 | 2.543407 | 0.003132 | 0.003486 | 0.003881 |
| rolling_count.test | RUN | 0.786130 | 2.477008 | 2.540966 | 0.003508 | 0.003666 | 0.003652 |
| rolling_sum.test | RUN | 0.812178 | 2.531120 | 2.452584 | 0.004494 | 0.003632 | 0.003862 |
| rolling_mean.test | RUN | 1.166780 | 4.435157 | 4.347708 | 0.003534 | 0.003350 | 0.003709 |
| rolling_variance.test | RUN | 1.297435 | 5.229493 | 4.903769 | 0.003650 | 0.003262 | 0.003651 |
| rolling_moment.test | RUN | 0.975864 | 2.958172 | 3.183178 | 0.003711 | 0.003789 | 0.003828 |
| skewness.test | RUN | 1.031535 | 3.037128 | 3.566753 | 0.004321 | 0.005314 | 0.004518 |
| sum.test | RUN | 0.712515 | 2.088333 | 2.259105 | 0.003234 | 0.003738 | 0.003432 |
| sum_kahan.test | RUN | 0.772632 | 2.227467 | 2.412654 | 0.013644 | 0.024427 | 0.013183 |
| tail.test | RUN | 0.808282 | 3.173103 | 2.804266 | 0.003297 | 0.003710 | 0.003489 |
| tail_mean.test | RUN | 1.122580 | 3.584994 | 4.134048 | 0.019408 | 0.024764 | 0.020645 |
| tail_quantile.test | RUN | 0.928902 | 2.922784 | 3.167419 | 0.023090 | 0.027123 | 0.022977 |
| variance.test | RUN | 0.869524 | 2.649909 | 3.111460 | 0.003317 | 0.003623 | 0.003735 |
| vector.test | RUN | 0.932107 | 3.310448 | 3.865174 | 0.003426 | 0.003192 | 0.003238 |
| weighted_covariance.test | RUN | 1.276309 | 5.152860 | 5.625006 | 0.003367 | 0.003654 | 0.003168 |
| weighted_extended_p_square.test | RUN | 0.903641 | 2.913774 | 2.824217 | 0.018720 | 0.022959 | 0.018582 |
| weighted_kurtosis.test | RUN | 1.040024 | 2.939802 | 3.511932 | 0.003948 | 0.006098 | 0.004238 |
| weighted_mean.test | RUN | 0.887885 | 2.690037 | 3.077244 | 0.003120 | 0.003591 | 0.003360 |
| weighted_median.test | RUN | 1.110160 | 3.696691 | 3.921102 | 1.008394 | 1.063080 | 1.026312 |
| weighted_moment.test | RUN | 0.701495 | 2.007359 | 2.176476 | 0.003062 | 0.003702 | 0.003468 |
| weighted_p_square_cumul_dist.test | RUN | 0.872367 | 3.205481 | 2.775439 | 0.099655 | 0.117962 | 0.097842 |
| weighted_p_square_quantile.test | RUN | 0.807525 | 2.958853 | 2.477999 | 0.024461 | 0.028416 | 0.023538 |
| weighted_skewness.test | RUN | 0.933576 | 2.798739 | 3.364750 | 0.004126 | 0.005738 | 0.004370 |
| weighted_sum.test | RUN | 0.611939 | 1.674602 | 1.784350 | 0.003287 | 0.003497 | 0.003072 |
| weighted_sum_kahan.test | RUN | 0.657764 | 1.764423 | 1.896253 | 0.008307 | 0.013781 | 0.007973 |
| weighted_variance.test | RUN | 1.138138 | 3.303181 | 3.914291 | 0.003635 | 0.003994 | 0.003700 |
| valarray.test | RUN | 1.049373 | 3.160495 | 3.704314 | 0.003170 | 0.003456 | 0.003335 |
| tail_variate_means.test | RUN | 1.340856 | 5.200836 | 5.161752 | 0.003492 | 0.003356 | 0.003427 |
| pot_quantile.test | RUN | 1.651431 | 5.723096 | 6.033794 | 0.011297 | 0.012821 | 0.010623 |
| weighted_pot_quantile.test | RUN | 1.657452 | 5.317622 | 6.094356 | 0.026624 | 0.021420 | 0.024438 |
| weighted_tail_mean.test | RUN | 1.475627 | 4.384450 | 5.115577 | 0.022699 | 0.026758 | 0.022216 |
| weighted_tail_quantile.test | RUN | 1.453120 | 3.827899 | 4.578513 | 0.023799 | 0.021275 | 0.018318 |
| weighted_tail_variate_means.test | RUN | 1.690770 | 4.775706 | 5.486047 | 0.002723 | 0.002616 | 0.002642 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.141× | 1.146×, 1.135× | 1.009× |
| clang | 1.012× | 1.018×, 1.006× | 0.993× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| count.test | 1 | 0.002342s | 0.002355s | 0.002294s | byte equality observed |
| covariance.test | 1 | 0.002370s | 0.002264s | 0.002235s | byte equality observed |
| droppable.test | 1 | 0.002340s | 0.002166s | 0.002257s | byte equality observed |
| error_of.test | 1 | 0.002267s | 0.002298s | 0.002103s | byte equality observed |
| extended_p_square.test | 3 | 0.003179s | 0.003250s | 0.003051s | byte equality observed |
| extended_p_square_quantile.test | 3 | 0.005532s | 0.006356s | 0.005326s | byte equality observed |
| external_accumulator.test | 7 | 0.001963s | 0.001883s | 0.001903s | byte equality observed |
| external_weights.test | 4 | 0.001864s | 0.001782s | 0.001724s | byte equality observed |
| kurtosis.test | 5 | 0.002595s | 0.003405s | 0.002616s | byte equality observed |
| max.test | 5 | 0.001918s | 0.001829s | 0.001846s | byte equality observed |
| mean.test | 7 | 0.001884s | 0.001879s | 0.001854s | byte equality observed |
| median.test | 1 | 0.087822s | 0.096816s | 0.086580s | byte equality observed |
| min.test | 9 | 0.001903s | 0.001843s | 0.001823s | byte equality observed |
| moment.test | 6 | 0.001883s | 0.001847s | 0.001874s | byte equality observed |
| p_square_cumul_dist.test | 1 | 0.602318s | 0.723933s | 0.603424s | byte equality observed |
| p_square_quantile.test | 1 | 0.020933s | 0.021715s | 0.019709s | byte equality observed |
| pot_quantile.test | 2 | 0.008521s | 0.010039s | 0.008146s | byte equality observed |
| reference.test | 8 | 0.001985s | 0.001926s | 0.001886s | byte equality observed |
| rolling_count.test | 8 | 0.001919s | 0.001879s | 0.001908s | byte equality observed |
| rolling_mean.test | 8 | 0.002001s | 0.001976s | 0.001934s | byte equality observed |
| rolling_moment.test | 8 | 0.001980s | 0.001956s | 0.001893s | byte equality observed |
| rolling_sum.test | 9 | 0.001910s | 0.001836s | 0.001826s | byte equality observed |
| rolling_variance.test | 7 | 0.001937s | 0.001942s | 0.001907s | byte equality observed |
| skewness.test | 6 | 0.002561s | 0.003376s | 0.002570s | byte equality observed |
| sum.test | 6 | 0.001908s | 0.001829s | 0.001808s | byte equality observed |
| sum_kahan.test | 2 | 0.011080s | 0.019955s | 0.009816s | byte equality observed |
| tail.test | 10 | 0.001867s | 0.001831s | 0.001807s | byte equality observed |
| tail_mean.test | 2 | 0.016964s | 0.018607s | 0.017660s | byte equality observed |
| tail_quantile.test | 1 | 0.020205s | 0.021507s | 0.019152s | byte equality observed |
| tail_variate_means.test | 5 | 0.001906s | 0.001907s | 0.001860s | byte equality observed |
| valarray.test | 7 | 0.001835s | 0.001803s | 0.001790s | byte equality observed |
| variance.test | 9 | 0.001893s | 0.001840s | 0.001810s | byte equality observed |
| vector.test | 8 | 0.001812s | 0.001754s | 0.001731s | byte equality observed |
| weighted_covariance.test | 9 | 0.001818s | 0.001774s | 0.001800s | byte equality observed |
| weighted_extended_p_square.test | 1 | 0.015712s | 0.018596s | 0.015556s | byte equality observed |
| weighted_kurtosis.test | 5 | 0.002669s | 0.003816s | 0.002590s | byte equality observed |
| weighted_mean.test | 10 | 0.001751s | 0.001778s | 0.001758s | byte equality observed |
| weighted_median.test | 1 | 0.801596s | 0.877799s | 0.812946s | byte equality observed |
| weighted_moment.test | 7 | 0.001765s | 0.001771s | 0.001727s | byte equality observed |
| weighted_p_square_cumul_dist.test | 1 | 0.089896s | 0.130238s | 0.092427s | byte equality observed |
| weighted_p_square_quantile.test | 1 | 0.020949s | 0.025458s | 0.020490s | byte equality observed |
| weighted_pot_quantile.test | 1 | 0.021331s | 0.022936s | 0.020627s | byte equality observed |
| weighted_skewness.test | 5 | 0.002923s | 0.004209s | 0.002817s | byte equality observed |
| weighted_sum.test | 8 | 0.001854s | 0.001959s | 0.001880s | byte equality observed |
| weighted_sum_kahan.test | 2 | 0.006547s | 0.011314s | 0.005830s | byte equality observed |
| weighted_tail_mean.test | 1 | 0.018471s | 0.020311s | 0.018731s | byte equality observed |
| weighted_tail_quantile.test | 1 | 0.019046s | 0.021888s | 0.019026s | byte equality observed |
| weighted_tail_variate_means.test | 8 | 0.001886s | 0.001910s | 0.001894s | byte equality observed |
| weighted_variance.test | 6 | 0.001977s | 0.002162s | 0.001915s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
