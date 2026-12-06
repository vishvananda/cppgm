# libs/accumulators/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| count.test | RUN | 0.551645 | 1.675429 | 1.864449 | 0.002445 | 0.002211 | 0.002055 |
| covariance.test | RUN | 1.095287 | 4.410005 | 4.735413 | 0.002228 | 0.002270 | 0.002034 |
| droppable.test | RUN | 0.716439 | 2.319167 | 2.519883 | 0.002421 | 0.002395 | 0.002003 |
| error_of.test | RUN | 0.765124 | 2.225025 | 2.739370 | 0.002018 | 0.002167 | 0.001853 |
| extended_p_square.test | RUN | 0.803607 | 2.920418 | 2.840492 | 0.003582 | 0.003690 | 0.003273 |
| extended_p_square_quantile.test | RUN | 1.051799 | 4.586968 | 4.071599 | 0.006603 | 0.007721 | 0.006592 |
| external_accumulator.test | RUN | 0.699094 | 2.197123 | 2.408377 | 0.002102 | 0.002114 | 0.002137 |
| external_weights.test | RUN | 0.599165 | 1.675280 | 1.983139 | 0.001846 | 0.002186 | 0.001891 |
| kurtosis.test | RUN | 0.904854 | 2.822359 | 3.288342 | 0.002812 | 0.003823 | 0.002945 |
| max.test | RUN | 0.552020 | 1.715711 | 1.867106 | 0.002234 | 0.001996 | 0.002081 |
| mean.test | RUN | 0.728381 | 2.368956 | 2.689882 | 0.002280 | 0.002272 | 0.002125 |
| median.test | RUN | 1.059373 | 4.753462 | 4.112757 | 0.100260 | 0.117925 | 0.102224 |
| min.test | RUN | 0.563705 | 1.672637 | 1.862965 | 0.001824 | 0.002269 | 0.002059 |
| moment.test | RUN | 0.644287 | 1.946173 | 2.197207 | 0.002115 | 0.002108 | 0.001963 |
| p_square_cumul_dist.test | RUN | 0.834787 | 3.308602 | 3.092377 | 0.728398 | 0.900697 | 0.719243 |
| p_square_quantile.test | RUN | 0.761739 | 2.978591 | 2.652549 | 0.021943 | 0.024099 | 0.021626 |
| reference.test | RUN | 0.614514 | 1.877308 | 2.206421 | 0.001822 | 0.002197 | 0.002015 |
| rolling_count.test | RUN | 0.671217 | 1.994436 | 2.280052 | 0.001993 | 0.002395 | 0.001939 |
| rolling_sum.test | RUN | 0.639256 | 2.147243 | 2.109814 | 0.002176 | 0.002433 | 0.002139 |
| rolling_mean.test | RUN | 0.988369 | 3.920286 | 3.689603 | 0.002244 | 0.002258 | 0.002259 |
| rolling_variance.test | RUN | 1.117563 | 4.521873 | 4.279294 | 0.002105 | 0.002297 | 0.002403 |
| rolling_moment.test | RUN | 0.809366 | 2.611419 | 2.812627 | 0.002222 | 0.002216 | 0.002152 |
| skewness.test | RUN | 0.852828 | 2.670924 | 3.087064 | 0.003036 | 0.003921 | 0.002657 |
| sum.test | RUN | 0.600368 | 1.856231 | 1.975569 | 0.002206 | 0.002407 | 0.002007 |
| sum_kahan.test | RUN | 0.647743 | 1.932243 | 2.104416 | 0.010628 | 0.019134 | 0.011195 |
| tail.test | RUN | 0.696745 | 2.744951 | 2.433091 | 0.001959 | 0.002348 | 0.001902 |
| tail_mean.test | RUN | 0.973269 | 3.135764 | 3.537222 | 0.018680 | 0.021396 | 0.019051 |
| tail_quantile.test | RUN | 0.796636 | 2.575721 | 2.759313 | 0.021179 | 0.024115 | 0.020781 |
| variance.test | RUN | 0.754055 | 2.328085 | 2.686705 | 0.002046 | 0.002064 | 0.002094 |
| vector.test | RUN | 0.825731 | 2.844706 | 3.278215 | 0.001957 | 0.002090 | 0.001899 |
| weighted_covariance.test | RUN | 1.102505 | 4.375074 | 4.858391 | 0.001906 | 0.002253 | 0.002053 |
| weighted_extended_p_square.test | RUN | 0.754605 | 2.603488 | 2.527423 | 0.018470 | 0.021303 | 0.017085 |
| weighted_kurtosis.test | RUN | 0.879171 | 2.559128 | 3.020993 | 0.003007 | 0.004352 | 0.003017 |
| weighted_mean.test | RUN | 0.741237 | 2.283057 | 2.659158 | 0.001963 | 0.002156 | 0.001864 |
| weighted_median.test | RUN | 0.958698 | 3.174503 | 3.420724 | 0.973825 | 1.052213 | 0.979552 |
| weighted_moment.test | RUN | 0.606317 | 1.699845 | 2.016850 | 0.001998 | 0.002066 | 0.002024 |
| weighted_p_square_cumul_dist.test | RUN | 0.746987 | 2.599845 | 2.421298 | 0.097887 | 0.142037 | 0.095478 |
| weighted_p_square_quantile.test | RUN | 0.702641 | 2.586452 | 2.244159 | 0.021475 | 0.026792 | 0.022159 |
| weighted_skewness.test | RUN | 0.832263 | 2.503174 | 2.646639 | 0.002479 | 0.004268 | 0.002727 |
| weighted_sum.test | RUN | 0.444539 | 1.472925 | 1.628723 | 0.001772 | 0.002133 | 0.001896 |
| weighted_sum_kahan.test | RUN | 0.549107 | 1.527643 | 1.672934 | 0.006055 | 0.010463 | 0.006470 |
| weighted_variance.test | RUN | 0.926523 | 2.838339 | 3.305783 | 0.002108 | 0.002536 | 0.002133 |
| valarray.test | RUN | 0.865856 | 2.704753 | 3.124638 | 0.001968 | 0.002183 | 0.001890 |
| tail_variate_means.test | RUN | 1.101438 | 4.349133 | 4.403903 | 0.001980 | 0.002160 | 0.001881 |
| pot_quantile.test | RUN | 1.334898 | 4.830864 | 5.163300 | 0.008874 | 0.010778 | 0.008563 |
| weighted_pot_quantile.test | RUN | 1.339668 | 4.787198 | 5.167323 | 0.017371 | 0.026526 | 0.022255 |
| weighted_tail_mean.test | RUN | 1.173707 | 3.706609 | 4.473065 | 0.019810 | 0.021995 | 0.019424 |
| weighted_tail_quantile.test | RUN | 1.157060 | 3.205217 | 3.872716 | 0.015676 | 0.017950 | 0.015291 |
| weighted_tail_variate_means.test | RUN | 1.273986 | 3.993436 | 4.433083 | 0.001484 | 0.001461 | 0.001412 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.167× | 1.168×, 1.166× | 0.996× |
| clang | 1.000× | 0.999×, 1.000× | 1.001× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| count.test | 1 | 0.001925s | 0.001976s | 0.001870s | byte equality observed |
| covariance.test | 1 | 0.001994s | 0.001896s | 0.001940s | byte equality observed |
| droppable.test | 1 | 0.002012s | 0.001963s | 0.001825s | byte equality observed |
| error_of.test | 6 | 0.001610s | 0.001560s | 0.001553s | byte equality observed |
| extended_p_square.test | 4 | 0.002857s | 0.002993s | 0.002749s | byte equality observed |
| extended_p_square_quantile.test | 3 | 0.005889s | 0.006435s | 0.005787s | byte equality observed |
| external_accumulator.test | 7 | 0.001621s | 0.001595s | 0.001536s | byte equality observed |
| external_weights.test | 6 | 0.001556s | 0.001516s | 0.001507s | byte equality observed |
| kurtosis.test | 6 | 0.002286s | 0.003084s | 0.002246s | byte equality observed |
| max.test | 7 | 0.001620s | 0.001557s | 0.001570s | byte equality observed |
| mean.test | 8 | 0.001602s | 0.001572s | 0.001596s | byte equality observed |
| median.test | 1 | 0.102693s | 0.122166s | 0.097526s | byte equality observed |
| min.test | 8 | 0.001593s | 0.001556s | 0.001550s | byte equality observed |
| moment.test | 10 | 0.001580s | 0.001540s | 0.001511s | byte equality observed |
| p_square_cumul_dist.test | 1 | 0.631106s | 0.790164s | 0.633143s | byte equality observed |
| p_square_quantile.test | 1 | 0.021698s | 0.023364s | 0.020568s | byte equality observed |
| pot_quantile.test | 2 | 0.008370s | 0.009645s | 0.008135s | byte equality observed |
| reference.test | 10 | 0.001555s | 0.001526s | 0.001520s | byte equality observed |
| rolling_count.test | 10 | 0.001591s | 0.001554s | 0.001532s | byte equality observed |
| rolling_mean.test | 10 | 0.001659s | 0.001611s | 0.001611s | byte equality observed |
| rolling_moment.test | 10 | 0.001622s | 0.001588s | 0.001588s | byte equality observed |
| rolling_sum.test | 10 | 0.001597s | 0.001538s | 0.001540s | byte equality observed |
| rolling_variance.test | 8 | 0.001660s | 0.001641s | 0.001586s | byte equality observed |
| skewness.test | 6 | 0.002277s | 0.002953s | 0.002331s | byte equality observed |
| sum.test | 9 | 0.001582s | 0.001529s | 0.001513s | byte equality observed |
| sum_kahan.test | 2 | 0.010587s | 0.017351s | 0.010647s | byte equality observed |
| tail.test | 10 | 0.001539s | 0.001487s | 0.001529s | byte equality observed |
| tail_mean.test | 2 | 0.017590s | 0.018114s | 0.018428s | byte equality observed |
| tail_quantile.test | 1 | 0.020417s | 0.021200s | 0.020371s | byte equality observed |
| tail_variate_means.test | 10 | 0.001568s | 0.001506s | 0.001504s | byte equality observed |
| valarray.test | 10 | 0.001528s | 0.001511s | 0.001537s | byte equality observed |
| variance.test | 10 | 0.001624s | 0.001557s | 0.001557s | byte equality observed |
| vector.test | 10 | 0.001541s | 0.001505s | 0.001481s | byte equality observed |
| weighted_covariance.test | 9 | 0.001536s | 0.001500s | 0.001471s | byte equality observed |
| weighted_extended_p_square.test | 1 | 0.016823s | 0.020410s | 0.016280s | byte equality observed |
| weighted_kurtosis.test | 6 | 0.002343s | 0.003535s | 0.002273s | byte equality observed |
| weighted_mean.test | 10 | 0.001507s | 0.001470s | 0.001403s | byte equality observed |
| weighted_median.test | 1 | 0.853184s | 0.927055s | 0.861801s | byte equality observed |
| weighted_moment.test | 10 | 0.001494s | 0.001433s | 0.001438s | byte equality observed |
| weighted_p_square_cumul_dist.test | 1 | 0.103240s | 0.142722s | 0.097687s | byte equality observed |
| weighted_p_square_quantile.test | 1 | 0.021632s | 0.026687s | 0.021721s | byte equality observed |
| weighted_pot_quantile.test | 1 | 0.021600s | 0.023272s | 0.020802s | byte equality observed |
| weighted_skewness.test | 6 | 0.002310s | 0.003555s | 0.002360s | byte equality observed |
| weighted_sum.test | 10 | 0.001461s | 0.001445s | 0.001418s | byte equality observed |
| weighted_sum_kahan.test | 3 | 0.005756s | 0.009294s | 0.005695s | byte equality observed |
| weighted_tail_mean.test | 2 | 0.018278s | 0.019175s | 0.018394s | byte equality observed |
| weighted_tail_quantile.test | 1 | 0.019181s | 0.021090s | 0.019498s | byte equality observed |
| weighted_tail_variate_means.test | 8 | 0.001513s | 0.001489s | 0.001482s | byte equality observed |
| weighted_variance.test | 8 | 0.001660s | 0.001811s | 0.001597s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
