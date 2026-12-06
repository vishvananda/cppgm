# libs/accumulators/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| count.test | RUN | 0.574721 | 1.717809 | 1.904935 | 0.002414 | 0.002579 | 0.002146 |
| covariance.test | RUN | 1.109798 | 4.592998 | 4.971785 | 0.002251 | 0.002385 | 0.002309 |
| droppable.test | RUN | 0.714137 | 2.382295 | 2.690749 | 0.002249 | 0.002601 | 0.002289 |
| error_of.test | RUN | 0.783051 | 2.342920 | 2.825983 | 0.002090 | 0.002273 | 0.002104 |
| extended_p_square.test | RUN | 0.810778 | 2.982238 | 2.932454 | 0.003537 | 0.004113 | 0.003439 |
| extended_p_square_quantile.test | RUN | 1.080133 | 4.769828 | 4.258729 | 0.006952 | 0.007847 | 0.006730 |
| external_accumulator.test | RUN | 0.708034 | 2.217178 | 2.613644 | 0.002281 | 0.002465 | 0.002285 |
| external_weights.test | RUN | 0.601560 | 1.771269 | 2.012437 | 0.002023 | 0.002515 | 0.002131 |
| kurtosis.test | RUN | 0.900046 | 2.874799 | 3.439344 | 0.002892 | 0.003876 | 0.002965 |
| max.test | RUN | 0.573294 | 1.694544 | 1.896626 | 0.002296 | 0.002488 | 0.002451 |
| mean.test | RUN | 0.752210 | 2.451579 | 2.803489 | 0.002313 | 0.002690 | 0.002356 |
| median.test | RUN | 1.072490 | 4.923750 | 4.298430 | 0.103675 | 0.121992 | 0.100752 |
| min.test | RUN | 0.572187 | 1.695991 | 1.891933 | 0.002272 | 0.002464 | 0.002535 |
| moment.test | RUN | 0.654357 | 1.998470 | 2.284520 | 0.002035 | 0.002450 | 0.002319 |
| p_square_cumul_dist.test | RUN | 0.878001 | 3.431641 | 3.198189 | 0.732642 | 0.899497 | 0.714841 |
| p_square_quantile.test | RUN | 0.747140 | 3.078275 | 2.698939 | 0.021960 | 0.024315 | 0.021675 |
| reference.test | RUN | 0.645277 | 1.931601 | 2.285770 | 0.002461 | 0.002370 | 0.002228 |
| rolling_count.test | RUN | 0.677629 | 2.083364 | 2.356126 | 0.002079 | 0.002536 | 0.002506 |
| rolling_sum.test | RUN | 0.672770 | 2.196251 | 2.206036 | 0.002451 | 0.002394 | 0.002439 |
| rolling_mean.test | RUN | 0.998090 | 4.037775 | 3.978218 | 0.002373 | 0.002523 | 0.002654 |
| rolling_variance.test | RUN | 1.089017 | 4.597670 | 4.435167 | 0.002355 | 0.002547 | 0.002296 |
| rolling_moment.test | RUN | 0.827737 | 2.703670 | 2.903467 | 0.002351 | 0.002459 | 0.002554 |
| skewness.test | RUN | 0.857379 | 2.738967 | 3.254330 | 0.002986 | 0.004471 | 0.003215 |
| sum.test | RUN | 0.607181 | 1.925199 | 2.148649 | 0.002209 | 0.002464 | 0.002372 |
| sum_kahan.test | RUN | 0.652680 | 2.038132 | 2.235566 | 0.013087 | 0.018924 | 0.011517 |
| tail.test | RUN | 0.705299 | 2.864118 | 2.539488 | 0.002021 | 0.002627 | 0.002242 |
| tail_mean.test | RUN | 0.991510 | 3.282195 | 3.709180 | 0.018935 | 0.020323 | 0.019566 |
| tail_quantile.test | RUN | 0.811712 | 2.675462 | 2.867006 | 0.021830 | 0.026254 | 0.021032 |
| variance.test | RUN | 0.772685 | 2.426257 | 2.845121 | 0.002161 | 0.002020 | 0.002374 |
| vector.test | RUN | 0.838922 | 2.976821 | 3.388957 | 0.002183 | 0.002543 | 0.002509 |
| weighted_covariance.test | RUN | 1.121786 | 4.643349 | 5.107104 | 0.002157 | 0.002652 | 0.002311 |
| weighted_extended_p_square.test | RUN | 0.768212 | 2.712910 | 2.636892 | 0.019254 | 0.021474 | 0.017699 |
| weighted_kurtosis.test | RUN | 0.905772 | 2.706777 | 3.217574 | 0.002830 | 0.004187 | 0.003033 |
| weighted_mean.test | RUN | 0.759420 | 2.412014 | 2.811145 | 0.001819 | 0.002640 | 0.002046 |
| weighted_median.test | RUN | 0.981968 | 3.342139 | 3.673622 | 0.982301 | 1.052361 | 0.969771 |
| weighted_moment.test | RUN | 0.614716 | 1.820883 | 2.085535 | 0.002114 | 0.002590 | 0.002331 |
| weighted_p_square_cumul_dist.test | RUN | 0.757526 | 2.659836 | 2.395123 | 0.098500 | 0.143200 | 0.103478 |
| weighted_p_square_quantile.test | RUN | 0.698564 | 2.740572 | 2.324559 | 0.022267 | 0.026071 | 0.022141 |
| weighted_skewness.test | RUN | 0.766079 | 2.617105 | 3.045417 | 0.002534 | 0.004876 | 0.002961 |
| weighted_sum.test | RUN | 0.545671 | 1.457537 | 1.651993 | 0.002404 | 0.002325 | 0.002097 |
| weighted_sum_kahan.test | RUN | 0.554199 | 1.634141 | 1.751158 | 0.006501 | 0.011019 | 0.006567 |
| weighted_variance.test | RUN | 0.943858 | 2.978757 | 3.508029 | 0.002399 | 0.002914 | 0.002561 |
| valarray.test | RUN | 0.883986 | 2.806365 | 3.232586 | 0.002480 | 0.002346 | 0.002095 |
| tail_variate_means.test | RUN | 1.109206 | 4.545482 | 4.578694 | 0.002198 | 0.002397 | 0.002088 |
| pot_quantile.test | RUN | 1.372888 | 5.036143 | 5.362758 | 0.009169 | 0.011415 | 0.009030 |
| weighted_pot_quantile.test | RUN | 1.376274 | 4.985220 | 5.440302 | 0.017125 | 0.027194 | 0.022381 |
| weighted_tail_mean.test | RUN | 1.201373 | 3.943142 | 4.565513 | 0.019770 | 0.022639 | 0.019750 |
| weighted_tail_quantile.test | RUN | 1.201610 | 3.610322 | 4.124814 | 0.015891 | 0.018518 | 0.016092 |
| weighted_tail_variate_means.test | RUN | 1.341791 | 4.008116 | 4.797232 | 0.001522 | 0.001716 | 0.001688 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.169× | 1.169×, 1.169× | 1.003× |
| clang | 0.987× | 0.983×, 0.992× | 0.996× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| count.test | 1 | 0.001955s | 0.001950s | 0.001891s | byte equality observed |
| covariance.test | 1 | 0.002000s | 0.001876s | 0.001886s | byte equality observed |
| droppable.test | 1 | 0.001945s | 0.001823s | 0.002007s | byte equality observed |
| error_of.test | 1 | 0.001915s | 0.001839s | 0.001845s | byte equality observed |
| extended_p_square.test | 6 | 0.002902s | 0.003018s | 0.002768s | byte equality observed |
| extended_p_square_quantile.test | 3 | 0.006126s | 0.006728s | 0.005771s | byte equality observed |
| external_accumulator.test | 8 | 0.001609s | 0.001551s | 0.001543s | byte equality observed |
| external_weights.test | 6 | 0.001563s | 0.001553s | 0.001508s | byte equality observed |
| kurtosis.test | 6 | 0.002303s | 0.003141s | 0.002312s | byte equality observed |
| max.test | 8 | 0.001587s | 0.001554s | 0.001577s | byte equality observed |
| mean.test | 8 | 0.001623s | 0.001587s | 0.001564s | byte equality observed |
| median.test | 1 | 0.102733s | 0.113485s | 0.097685s | byte equality observed |
| min.test | 10 | 0.001608s | 0.001562s | 0.001540s | byte equality observed |
| moment.test | 8 | 0.001591s | 0.001560s | 0.001569s | byte equality observed |
| p_square_cumul_dist.test | 1 | 0.635664s | 0.804170s | 0.629635s | byte equality observed |
| p_square_quantile.test | 1 | 0.021819s | 0.024017s | 0.020642s | byte equality observed |
| pot_quantile.test | 2 | 0.008542s | 0.009449s | 0.008179s | byte equality observed |
| reference.test | 10 | 0.001581s | 0.001530s | 0.001530s | byte equality observed |
| rolling_count.test | 10 | 0.001610s | 0.001577s | 0.001551s | byte equality observed |
| rolling_mean.test | 10 | 0.001692s | 0.001640s | 0.001631s | byte equality observed |
| rolling_moment.test | 10 | 0.001651s | 0.001598s | 0.001578s | byte equality observed |
| rolling_sum.test | 10 | 0.001617s | 0.001566s | 0.001589s | byte equality observed |
| rolling_variance.test | 10 | 0.001713s | 0.001656s | 0.001618s | byte equality observed |
| skewness.test | 6 | 0.002318s | 0.003085s | 0.002392s | byte equality observed |
| sum.test | 10 | 0.001583s | 0.001544s | 0.001538s | byte equality observed |
| sum_kahan.test | 2 | 0.010482s | 0.017432s | 0.010557s | byte equality observed |
| tail.test | 10 | 0.001584s | 0.001568s | 0.001513s | byte equality observed |
| tail_mean.test | 2 | 0.017842s | 0.018398s | 0.018376s | byte equality observed |
| tail_quantile.test | 1 | 0.020708s | 0.023285s | 0.019945s | byte equality observed |
| tail_variate_means.test | 9 | 0.001599s | 0.001476s | 0.001583s | byte equality observed |
| valarray.test | 10 | 0.001570s | 0.001526s | 0.001506s | byte equality observed |
| variance.test | 10 | 0.001641s | 0.001562s | 0.001536s | byte equality observed |
| vector.test | 10 | 0.001549s | 0.001510s | 0.001483s | byte equality observed |
| weighted_covariance.test | 10 | 0.001566s | 0.001519s | 0.001466s | byte equality observed |
| weighted_extended_p_square.test | 1 | 0.017224s | 0.021414s | 0.016540s | byte equality observed |
| weighted_kurtosis.test | 5 | 0.002380s | 0.003505s | 0.002341s | byte equality observed |
| weighted_mean.test | 10 | 0.001523s | 0.001472s | 0.001463s | byte equality observed |
| weighted_median.test | 1 | 0.858881s | 0.929865s | 0.864742s | byte equality observed |
| weighted_moment.test | 8 | 0.001501s | 0.001444s | 0.001429s | byte equality observed |
| weighted_p_square_cumul_dist.test | 1 | 0.101103s | 0.143984s | 0.101261s | byte equality observed |
| weighted_p_square_quantile.test | 1 | 0.021822s | 0.026871s | 0.021580s | byte equality observed |
| weighted_pot_quantile.test | 1 | 0.021726s | 0.023560s | 0.020930s | byte equality observed |
| weighted_skewness.test | 5 | 0.002303s | 0.003603s | 0.002360s | byte equality observed |
| weighted_sum.test | 10 | 0.001475s | 0.001440s | 0.001444s | byte equality observed |
| weighted_sum_kahan.test | 3 | 0.005797s | 0.009367s | 0.005699s | byte equality observed |
| weighted_tail_mean.test | 2 | 0.018228s | 0.019342s | 0.018880s | byte equality observed |
| weighted_tail_quantile.test | 1 | 0.019572s | 0.021468s | 0.018975s | byte equality observed |
| weighted_tail_variate_means.test | 10 | 0.001554s | 0.001501s | 0.001485s | byte equality observed |
| weighted_variance.test | 9 | 0.001664s | 0.001835s | 0.001628s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
