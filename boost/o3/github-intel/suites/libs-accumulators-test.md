# libs/accumulators/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| count.test | RUN | 0.571533 | 1.733229 | 1.916269 | 0.002243 | 0.002521 | 0.002057 |
| covariance.test | RUN | 1.107084 | 4.535439 | 4.861928 | 0.002178 | 0.002371 | 0.002012 |
| droppable.test | RUN | 0.725027 | 2.362523 | 2.566693 | 0.002190 | 0.001958 | 0.002162 |
| error_of.test | RUN | 0.771816 | 2.300789 | 2.783772 | 0.002004 | 0.002222 | 0.001929 |
| extended_p_square.test | RUN | 0.816028 | 3.018147 | 2.842537 | 0.003689 | 0.003959 | 0.003208 |
| extended_p_square_quantile.test | RUN | 1.072401 | 4.715832 | 4.076901 | 0.006768 | 0.007854 | 0.006197 |
| external_accumulator.test | RUN | 0.679618 | 2.231975 | 2.494945 | 0.002121 | 0.002299 | 0.002173 |
| external_weights.test | RUN | 0.589256 | 1.730729 | 1.946869 | 0.001887 | 0.002292 | 0.001919 |
| kurtosis.test | RUN | 0.932363 | 2.872670 | 3.293688 | 0.003179 | 0.004236 | 0.002992 |
| max.test | RUN | 0.571634 | 1.679740 | 1.816974 | 0.002405 | 0.002381 | 0.001915 |
| mean.test | RUN | 0.757496 | 2.426947 | 2.729304 | 0.002138 | 0.002479 | 0.002232 |
| median.test | RUN | 1.058730 | 4.885668 | 4.205787 | 0.102705 | 0.119560 | 0.100921 |
| min.test | RUN | 0.569987 | 1.693636 | 1.839555 | 0.002269 | 0.002408 | 0.002237 |
| moment.test | RUN | 0.640324 | 1.974628 | 2.164869 | 0.001984 | 0.002247 | 0.001964 |
| p_square_cumul_dist.test | RUN | 0.828126 | 3.443865 | 3.131313 | 0.727264 | 0.910052 | 0.704122 |
| p_square_quantile.test | RUN | 0.753950 | 3.051709 | 2.593309 | 0.022359 | 0.024497 | 0.021044 |
| reference.test | RUN | 0.615460 | 1.908339 | 2.164329 | 0.001893 | 0.002669 | 0.002246 |
| rolling_count.test | RUN | 0.669744 | 2.201713 | 2.111434 | 0.002054 | 0.002382 | 0.002038 |
| rolling_sum.test | RUN | 0.666223 | 2.234823 | 2.272028 | 0.002388 | 0.002404 | 0.002161 |
| rolling_mean.test | RUN | 0.955555 | 3.972634 | 3.680780 | 0.002287 | 0.002642 | 0.002104 |
| rolling_variance.test | RUN | 1.107780 | 4.720185 | 4.208745 | 0.002378 | 0.002454 | 0.002081 |
| rolling_moment.test | RUN | 0.816946 | 2.685421 | 2.802118 | 0.002395 | 0.002544 | 0.002199 |
| skewness.test | RUN | 0.877843 | 2.779486 | 3.101116 | 0.002910 | 0.004112 | 0.002973 |
| sum.test | RUN | 0.597692 | 1.894310 | 2.082325 | 0.002183 | 0.002382 | 0.002116 |
| sum_kahan.test | RUN | 0.653281 | 2.019467 | 2.153046 | 0.011177 | 0.018983 | 0.011382 |
| tail.test | RUN | 0.711099 | 2.787852 | 2.436714 | 0.001996 | 0.002382 | 0.002021 |
| tail_mean.test | RUN | 0.977167 | 3.225862 | 3.546564 | 0.019474 | 0.018963 | 0.018849 |
| tail_quantile.test | RUN | 0.802870 | 2.710470 | 2.784077 | 0.021506 | 0.024272 | 0.021215 |
| variance.test | RUN | 0.764691 | 2.376203 | 2.722641 | 0.002226 | 0.002487 | 0.002109 |
| vector.test | RUN | 0.832650 | 2.912676 | 3.283029 | 0.002022 | 0.002604 | 0.002208 |
| weighted_covariance.test | RUN | 1.104612 | 4.587363 | 4.945937 | 0.001898 | 0.002406 | 0.002044 |
| weighted_extended_p_square.test | RUN | 0.758419 | 2.681739 | 2.579594 | 0.019137 | 0.021162 | 0.017620 |
| weighted_kurtosis.test | RUN | 0.880151 | 2.630797 | 3.098144 | 0.002885 | 0.004492 | 0.003076 |
| weighted_mean.test | RUN | 0.749699 | 2.339589 | 2.682143 | 0.001968 | 0.002457 | 0.002033 |
| weighted_median.test | RUN | 0.952531 | 3.232176 | 3.471579 | 0.975878 | 1.056151 | 0.976939 |
| weighted_moment.test | RUN | 0.611054 | 1.738073 | 2.074039 | 0.002234 | 0.002192 | 0.001950 |
| weighted_p_square_cumul_dist.test | RUN | 0.746946 | 2.722190 | 2.506442 | 0.098525 | 0.134595 | 0.095949 |
| weighted_p_square_quantile.test | RUN | 0.698569 | 2.507083 | 2.065544 | 0.021571 | 0.027572 | 0.022304 |
| weighted_skewness.test | RUN | 0.832423 | 2.581851 | 2.883284 | 0.002956 | 0.004560 | 0.002685 |
| weighted_sum.test | RUN | 0.446321 | 1.480171 | 1.563184 | 0.001812 | 0.002352 | 0.002143 |
| weighted_sum_kahan.test | RUN | 0.543351 | 1.606203 | 1.707072 | 0.006742 | 0.010833 | 0.006504 |
| weighted_variance.test | RUN | 0.879925 | 2.940125 | 3.421752 | 0.002425 | 0.002693 | 0.002207 |
| valarray.test | RUN | 0.865957 | 2.769977 | 3.176186 | 0.002118 | 0.002385 | 0.001878 |
| tail_variate_means.test | RUN | 1.124469 | 4.468166 | 4.390900 | 0.002051 | 0.002388 | 0.001908 |
| pot_quantile.test | RUN | 1.335999 | 4.960522 | 5.188525 | 0.008805 | 0.010622 | 0.008669 |
| weighted_pot_quantile.test | RUN | 1.328732 | 4.618999 | 5.236220 | 0.023247 | 0.019009 | 0.021760 |
| weighted_tail_mean.test | RUN | 1.153314 | 3.808877 | 4.338374 | 0.019678 | 0.021621 | 0.015448 |
| weighted_tail_quantile.test | RUN | 1.122340 | 3.294474 | 3.909254 | 0.015719 | 0.018658 | 0.015268 |
| weighted_tail_variate_means.test | RUN | 1.256836 | 4.119271 | 4.632866 | 0.001468 | 0.001689 | 0.001392 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.167× | 1.169×, 1.166× | 1.002× |
| clang | 0.983× | 0.987×, 0.979× | 1.000× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| count.test | 1 | 0.002112s | 0.001824s | 0.001837s | byte equality observed |
| covariance.test | 1 | 0.002081s | 0.001940s | 0.001902s | byte equality observed |
| droppable.test | 1 | 0.001942s | 0.001835s | 0.001960s | byte equality observed |
| error_of.test | 6 | 0.001600s | 0.001544s | 0.001549s | byte equality observed |
| extended_p_square.test | 6 | 0.002868s | 0.002986s | 0.002769s | byte equality observed |
| extended_p_square_quantile.test | 3 | 0.006077s | 0.006637s | 0.005552s | byte equality observed |
| external_accumulator.test | 6 | 0.001616s | 0.001577s | 0.001592s | byte equality observed |
| external_weights.test | 7 | 0.001546s | 0.001512s | 0.001487s | byte equality observed |
| kurtosis.test | 6 | 0.002313s | 0.003083s | 0.002286s | byte equality observed |
| max.test | 7 | 0.001618s | 0.001543s | 0.001535s | byte equality observed |
| mean.test | 8 | 0.001625s | 0.001591s | 0.001577s | byte equality observed |
| median.test | 1 | 0.100207s | 0.113731s | 0.098237s | byte equality observed |
| min.test | 10 | 0.001580s | 0.001534s | 0.001526s | byte equality observed |
| moment.test | 6 | 0.001583s | 0.001558s | 0.001527s | byte equality observed |
| p_square_cumul_dist.test | 1 | 0.634473s | 0.788830s | 0.623108s | byte equality observed |
| p_square_quantile.test | 1 | 0.021622s | 0.023860s | 0.020743s | byte equality observed |
| pot_quantile.test | 3 | 0.008407s | 0.009468s | 0.008202s | byte equality observed |
| reference.test | 10 | 0.001538s | 0.001516s | 0.001517s | byte equality observed |
| rolling_count.test | 10 | 0.001602s | 0.001541s | 0.001554s | byte equality observed |
| rolling_mean.test | 10 | 0.001659s | 0.001617s | 0.001615s | byte equality observed |
| rolling_moment.test | 10 | 0.001630s | 0.001589s | 0.001579s | byte equality observed |
| rolling_sum.test | 10 | 0.001597s | 0.001546s | 0.001556s | byte equality observed |
| rolling_variance.test | 9 | 0.001670s | 0.001637s | 0.001617s | byte equality observed |
| skewness.test | 4 | 0.002267s | 0.003053s | 0.002270s | byte equality observed |
| sum.test | 4 | 0.001575s | 0.001530s | 0.001536s | byte equality observed |
| sum_kahan.test | 2 | 0.010278s | 0.017427s | 0.010412s | byte equality observed |
| tail.test | 10 | 0.001595s | 0.001486s | 0.001496s | byte equality observed |
| tail_mean.test | 1 | 0.017295s | 0.017964s | 0.017989s | byte equality observed |
| tail_quantile.test | 1 | 0.020346s | 0.022455s | 0.019863s | byte equality observed |
| tail_variate_means.test | 10 | 0.001555s | 0.001488s | 0.001489s | byte equality observed |
| valarray.test | 10 | 0.001551s | 0.001531s | 0.001505s | byte equality observed |
| variance.test | 10 | 0.001586s | 0.001519s | 0.001548s | byte equality observed |
| vector.test | 10 | 0.001519s | 0.001499s | 0.001510s | byte equality observed |
| weighted_covariance.test | 10 | 0.001555s | 0.001506s | 0.001484s | byte equality observed |
| weighted_extended_p_square.test | 1 | 0.017066s | 0.019856s | 0.015778s | byte equality observed |
| weighted_kurtosis.test | 5 | 0.002368s | 0.003610s | 0.002413s | byte equality observed |
| weighted_mean.test | 9 | 0.001511s | 0.001476s | 0.001461s | byte equality observed |
| weighted_median.test | 1 | 0.856317s | 0.919815s | 0.864124s | byte equality observed |
| weighted_moment.test | 10 | 0.001470s | 0.001427s | 0.001431s | byte equality observed |
| weighted_p_square_cumul_dist.test | 1 | 0.101591s | 0.144307s | 0.102775s | byte equality observed |
| weighted_p_square_quantile.test | 1 | 0.021590s | 0.025802s | 0.021906s | byte equality observed |
| weighted_pot_quantile.test | 1 | 0.021528s | 0.023227s | 0.021143s | byte equality observed |
| weighted_skewness.test | 5 | 0.002259s | 0.003464s | 0.002412s | byte equality observed |
| weighted_sum.test | 10 | 0.001467s | 0.001429s | 0.001433s | byte equality observed |
| weighted_sum_kahan.test | 3 | 0.005808s | 0.009298s | 0.005791s | byte equality observed |
| weighted_tail_mean.test | 2 | 0.018447s | 0.019036s | 0.018660s | byte equality observed |
| weighted_tail_quantile.test | 1 | 0.019255s | 0.021260s | 0.019243s | byte equality observed |
| weighted_tail_variate_means.test | 10 | 0.001516s | 0.001476s | 0.001492s | byte equality observed |
| weighted_variance.test | 4 | 0.001708s | 0.001827s | 0.001665s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
