# libs/accumulators/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| count.test | RUN | 0.578539 | 1.720232 | 1.878519 | 0.002325 | 0.002361 | 0.002137 |
| covariance.test | RUN | 1.134354 | 4.514943 | 4.859399 | 0.002506 | 0.002130 | 0.002211 |
| droppable.test | RUN | 0.722318 | 2.355174 | 2.557681 | 0.002122 | 0.002206 | 0.002257 |
| error_of.test | RUN | 0.788346 | 2.304328 | 2.830376 | 0.002119 | 0.002215 | 0.001992 |
| extended_p_square.test | RUN | 0.859984 | 2.945647 | 2.938415 | 0.003448 | 0.003752 | 0.003363 |
| extended_p_square_quantile.test | RUN | 1.104529 | 4.670356 | 4.135086 | 0.007068 | 0.007520 | 0.006389 |
| external_accumulator.test | RUN | 0.698381 | 2.178235 | 2.476774 | 0.002218 | 0.002307 | 0.002056 |
| external_weights.test | RUN | 0.618358 | 1.745030 | 1.995314 | 0.002214 | 0.002244 | 0.001857 |
| kurtosis.test | RUN | 0.924500 | 2.838913 | 3.267664 | 0.002699 | 0.003592 | 0.002796 |
| max.test | RUN | 0.582352 | 1.662344 | 1.938833 | 0.002323 | 0.002304 | 0.002198 |
| mean.test | RUN | 0.778031 | 2.434543 | 2.715539 | 0.002310 | 0.002381 | 0.001967 |
| median.test | RUN | 1.089881 | 4.835478 | 4.150636 | 0.103131 | 0.117686 | 0.099963 |
| min.test | RUN | 0.587827 | 1.678685 | 1.825847 | 0.001918 | 0.002142 | 0.002181 |
| moment.test | RUN | 0.635587 | 1.935140 | 2.266073 | 0.002158 | 0.002181 | 0.001995 |
| p_square_cumul_dist.test | RUN | 0.883472 | 3.409563 | 3.160936 | 0.725539 | 0.901098 | 0.723212 |
| p_square_quantile.test | RUN | 0.775200 | 2.969816 | 2.604854 | 0.022144 | 0.023952 | 0.021439 |
| reference.test | RUN | 0.660028 | 1.878979 | 2.214550 | 0.001966 | 0.002164 | 0.002193 |
| rolling_count.test | RUN | 0.690531 | 2.175555 | 2.290686 | 0.001909 | 0.002356 | 0.002089 |
| rolling_sum.test | RUN | 0.643118 | 2.080344 | 2.162303 | 0.002106 | 0.002374 | 0.002184 |
| rolling_mean.test | RUN | 1.011943 | 3.975059 | 3.687872 | 0.002523 | 0.002318 | 0.002217 |
| rolling_variance.test | RUN | 1.143427 | 4.638087 | 4.327824 | 0.002462 | 0.002366 | 0.002202 |
| rolling_moment.test | RUN | 0.828957 | 2.642290 | 2.799817 | 0.002139 | 0.002221 | 0.002082 |
| skewness.test | RUN | 0.901738 | 2.721424 | 3.130279 | 0.003124 | 0.004106 | 0.002695 |
| sum.test | RUN | 0.612862 | 1.871100 | 2.013415 | 0.002252 | 0.002471 | 0.002060 |
| sum_kahan.test | RUN | 0.686789 | 2.005643 | 2.120385 | 0.011293 | 0.018469 | 0.011151 |
| tail.test | RUN | 0.715548 | 2.812015 | 2.447770 | 0.001881 | 0.002154 | 0.002085 |
| tail_mean.test | RUN | 1.018042 | 3.238535 | 3.609177 | 0.018684 | 0.021147 | 0.019295 |
| tail_quantile.test | RUN | 0.832558 | 2.626769 | 2.774907 | 0.021475 | 0.021936 | 0.021035 |
| variance.test | RUN | 0.795644 | 2.385569 | 2.696259 | 0.002235 | 0.002146 | 0.001994 |
| vector.test | RUN | 0.862934 | 2.925499 | 3.352771 | 0.002202 | 0.002279 | 0.001974 |
| weighted_covariance.test | RUN | 1.194002 | 4.587550 | 5.042199 | 0.002136 | 0.002383 | 0.001959 |
| weighted_extended_p_square.test | RUN | 0.781656 | 2.655382 | 2.524548 | 0.018157 | 0.021291 | 0.016717 |
| weighted_kurtosis.test | RUN | 0.921836 | 2.660719 | 3.117111 | 0.002762 | 0.004494 | 0.002788 |
| weighted_mean.test | RUN | 0.777820 | 2.316469 | 2.687380 | 0.002208 | 0.002330 | 0.001886 |
| weighted_median.test | RUN | 1.015782 | 3.263276 | 3.579647 | 0.978251 | 1.043474 | 0.984970 |
| weighted_moment.test | RUN | 0.636508 | 1.740905 | 2.064189 | 0.002013 | 0.002082 | 0.001925 |
| weighted_p_square_cumul_dist.test | RUN | 0.782863 | 2.715992 | 2.540924 | 0.088828 | 0.119129 | 0.095206 |
| weighted_p_square_quantile.test | RUN | 0.732549 | 2.547318 | 2.301336 | 0.022022 | 0.026128 | 0.020781 |
| weighted_skewness.test | RUN | 0.771623 | 2.551365 | 2.711759 | 0.002726 | 0.004335 | 0.002883 |
| weighted_sum.test | RUN | 0.538729 | 1.472787 | 1.651012 | 0.001700 | 0.002332 | 0.002006 |
| weighted_sum_kahan.test | RUN | 0.574817 | 1.594976 | 1.713294 | 0.006147 | 0.010369 | 0.006463 |
| weighted_variance.test | RUN | 1.002145 | 2.898470 | 3.434038 | 0.002247 | 0.002290 | 0.002211 |
| valarray.test | RUN | 0.897093 | 2.762646 | 3.290698 | 0.002635 | 0.002142 | 0.002032 |
| tail_variate_means.test | RUN | 1.164911 | 4.465169 | 4.488189 | 0.002206 | 0.002329 | 0.001876 |
| pot_quantile.test | RUN | 1.387041 | 5.019109 | 5.327553 | 0.009227 | 0.010951 | 0.008984 |
| weighted_pot_quantile.test | RUN | 1.408967 | 4.617403 | 5.313266 | 0.016870 | 0.019000 | 0.021461 |
| weighted_tail_mean.test | RUN | 1.232807 | 3.803564 | 4.472333 | 0.020298 | 0.021628 | 0.015510 |
| weighted_tail_quantile.test | RUN | 1.218130 | 3.338838 | 4.036696 | 0.016126 | 0.018331 | 0.015321 |
| weighted_tail_variate_means.test | RUN | 1.406638 | 4.114783 | 4.669790 | 0.001626 | 0.001546 | 0.001387 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.159× | 1.160×, 1.159× | 1.001× |
| clang | 0.995× | 0.995×, 0.995× | 0.992× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| count.test | 1 | 0.001851s | 0.001870s | 0.001828s | byte equality observed |
| covariance.test | 1 | 0.001942s | 0.002001s | 0.001872s | byte equality observed |
| droppable.test | 1 | 0.001881s | 0.001884s | 0.001824s | byte equality observed |
| error_of.test | 1 | 0.001849s | 0.001808s | 0.001802s | byte equality observed |
| extended_p_square.test | 5 | 0.002880s | 0.002953s | 0.002769s | byte equality observed |
| extended_p_square_quantile.test | 3 | 0.006121s | 0.006444s | 0.005830s | byte equality observed |
| external_accumulator.test | 6 | 0.001582s | 0.001532s | 0.001557s | byte equality observed |
| external_weights.test | 5 | 0.001570s | 0.001494s | 0.001436s | byte equality observed |
| kurtosis.test | 5 | 0.002306s | 0.003057s | 0.002294s | byte equality observed |
| max.test | 8 | 0.001587s | 0.001528s | 0.001493s | byte equality observed |
| mean.test | 8 | 0.001583s | 0.001576s | 0.001526s | byte equality observed |
| median.test | 1 | 0.100389s | 0.114870s | 0.097780s | byte equality observed |
| min.test | 8 | 0.001596s | 0.001521s | 0.001503s | byte equality observed |
| moment.test | 9 | 0.001562s | 0.001505s | 0.001480s | byte equality observed |
| p_square_cumul_dist.test | 1 | 0.636858s | 0.803030s | 0.624554s | byte equality observed |
| p_square_quantile.test | 1 | 0.021647s | 0.023604s | 0.020566s | byte equality observed |
| pot_quantile.test | 3 | 0.008348s | 0.009528s | 0.008123s | byte equality observed |
| reference.test | 10 | 0.001523s | 0.001504s | 0.001463s | byte equality observed |
| rolling_count.test | 10 | 0.001574s | 0.001530s | 0.001526s | byte equality observed |
| rolling_mean.test | 10 | 0.001636s | 0.001607s | 0.001575s | byte equality observed |
| rolling_moment.test | 10 | 0.001611s | 0.001575s | 0.001569s | byte equality observed |
| rolling_sum.test | 10 | 0.001571s | 0.001539s | 0.001504s | byte equality observed |
| rolling_variance.test | 9 | 0.001666s | 0.001631s | 0.001593s | byte equality observed |
| skewness.test | 6 | 0.002312s | 0.002962s | 0.002344s | byte equality observed |
| sum.test | 9 | 0.001540s | 0.001519s | 0.001503s | byte equality observed |
| sum_kahan.test | 2 | 0.010487s | 0.017173s | 0.010378s | byte equality observed |
| tail.test | 10 | 0.001516s | 0.001507s | 0.001473s | byte equality observed |
| tail_mean.test | 2 | 0.017906s | 0.019784s | 0.018318s | byte equality observed |
| tail_quantile.test | 1 | 0.020903s | 0.023890s | 0.019755s | byte equality observed |
| tail_variate_means.test | 10 | 0.001572s | 0.001455s | 0.001491s | byte equality observed |
| valarray.test | 10 | 0.001543s | 0.001461s | 0.001474s | byte equality observed |
| variance.test | 10 | 0.001587s | 0.001537s | 0.001533s | byte equality observed |
| vector.test | 10 | 0.001508s | 0.001473s | 0.001476s | byte equality observed |
| weighted_covariance.test | 9 | 0.001516s | 0.001477s | 0.001433s | byte equality observed |
| weighted_extended_p_square.test | 1 | 0.016834s | 0.019747s | 0.016736s | byte equality observed |
| weighted_kurtosis.test | 5 | 0.002347s | 0.003574s | 0.002336s | byte equality observed |
| weighted_mean.test | 10 | 0.001477s | 0.001440s | 0.001405s | byte equality observed |
| weighted_median.test | 1 | 0.857474s | 0.924154s | 0.860566s | byte equality observed |
| weighted_moment.test | 9 | 0.001466s | 0.001421s | 0.001427s | byte equality observed |
| weighted_p_square_cumul_dist.test | 1 | 0.101706s | 0.143133s | 0.100472s | byte equality observed |
| weighted_p_square_quantile.test | 1 | 0.021761s | 0.026609s | 0.021699s | byte equality observed |
| weighted_pot_quantile.test | 1 | 0.021825s | 0.023552s | 0.020850s | byte equality observed |
| weighted_skewness.test | 6 | 0.002283s | 0.003546s | 0.002328s | byte equality observed |
| weighted_sum.test | 10 | 0.001449s | 0.001421s | 0.001397s | byte equality observed |
| weighted_sum_kahan.test | 3 | 0.005802s | 0.009316s | 0.005649s | byte equality observed |
| weighted_tail_mean.test | 2 | 0.018594s | 0.019222s | 0.018706s | byte equality observed |
| weighted_tail_quantile.test | 1 | 0.019402s | 0.021372s | 0.019360s | byte equality observed |
| weighted_tail_variate_means.test | 6 | 0.001545s | 0.001516s | 0.001496s | byte equality observed |
| weighted_variance.test | 8 | 0.001614s | 0.001788s | 0.001550s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
