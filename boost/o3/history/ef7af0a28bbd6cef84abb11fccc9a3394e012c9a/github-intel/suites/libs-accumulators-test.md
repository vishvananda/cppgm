# libs/accumulators/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| count.test | RUN | 0.583101 | 1.735083 | 1.901140 | 0.002523 | 0.002530 | 0.002387 |
| covariance.test | RUN | 1.135341 | 4.615596 | 5.057701 | 0.002535 | 0.002599 | 0.002314 |
| droppable.test | RUN | 0.727949 | 2.403402 | 2.575225 | 0.002199 | 0.002368 | 0.002129 |
| error_of.test | RUN | 0.808709 | 2.289330 | 2.809488 | 0.002157 | 0.002367 | 0.002061 |
| extended_p_square.test | RUN | 0.860174 | 3.027148 | 2.898149 | 0.003436 | 0.004090 | 0.003814 |
| extended_p_square_quantile.test | RUN | 1.115520 | 4.741272 | 4.198579 | 0.006945 | 0.007775 | 0.006803 |
| external_accumulator.test | RUN | 0.710325 | 2.220224 | 2.524368 | 0.002386 | 0.002528 | 0.002436 |
| external_weights.test | RUN | 0.616096 | 1.786161 | 2.048991 | 0.002040 | 0.002421 | 0.002111 |
| kurtosis.test | RUN | 0.928362 | 2.910685 | 3.392284 | 0.003211 | 0.004118 | 0.003067 |
| max.test | RUN | 0.581994 | 1.697739 | 1.872449 | 0.002401 | 0.002441 | 0.002421 |
| mean.test | RUN | 0.795571 | 2.464453 | 2.737830 | 0.002184 | 0.002540 | 0.002358 |
| median.test | RUN | 1.085579 | 4.905097 | 4.268282 | 0.102425 | 0.118265 | 0.098745 |
| min.test | RUN | 0.589701 | 1.709528 | 1.922614 | 0.002002 | 0.002400 | 0.002238 |
| moment.test | RUN | 0.671868 | 1.993696 | 2.232315 | 0.002229 | 0.002527 | 0.002209 |
| p_square_cumul_dist.test | RUN | 0.898788 | 3.442721 | 3.120336 | 0.721764 | 0.911713 | 0.701341 |
| p_square_quantile.test | RUN | 0.790485 | 3.068695 | 2.731662 | 0.022446 | 0.024192 | 0.020980 |
| reference.test | RUN | 0.669658 | 1.894507 | 2.265790 | 0.002254 | 0.002379 | 0.002164 |
| rolling_count.test | RUN | 0.691561 | 2.205468 | 2.142946 | 0.001867 | 0.002447 | 0.002428 |
| rolling_sum.test | RUN | 0.698285 | 2.214351 | 2.323737 | 0.002350 | 0.002369 | 0.002274 |
| rolling_mean.test | RUN | 0.984047 | 4.017725 | 3.815210 | 0.002458 | 0.002530 | 0.002380 |
| rolling_variance.test | RUN | 1.169109 | 4.705466 | 4.364370 | 0.002556 | 0.002470 | 0.002525 |
| rolling_moment.test | RUN | 0.855169 | 2.695936 | 2.875633 | 0.002415 | 0.002790 | 0.002490 |
| skewness.test | RUN | 0.891894 | 2.748515 | 3.202920 | 0.003201 | 0.004105 | 0.003171 |
| sum.test | RUN | 0.613189 | 1.882861 | 2.041159 | 0.002363 | 0.002601 | 0.002241 |
| sum_kahan.test | RUN | 0.671559 | 2.032880 | 2.212350 | 0.011319 | 0.018935 | 0.011608 |
| tail.test | RUN | 0.741963 | 2.791840 | 2.517471 | 0.002096 | 0.002302 | 0.002448 |
| tail_mean.test | RUN | 1.014461 | 3.264826 | 3.650276 | 0.019168 | 0.022979 | 0.019443 |
| tail_quantile.test | RUN | 0.828754 | 2.670204 | 2.866071 | 0.021968 | 0.024674 | 0.020603 |
| variance.test | RUN | 0.786664 | 2.407429 | 2.811126 | 0.002284 | 0.002541 | 0.002487 |
| vector.test | RUN | 0.855857 | 2.952010 | 3.379408 | 0.002188 | 0.002340 | 0.002276 |
| weighted_covariance.test | RUN | 1.143626 | 4.662900 | 5.071042 | 0.002016 | 0.002278 | 0.002401 |
| weighted_extended_p_square.test | RUN | 0.785089 | 2.694624 | 2.594358 | 0.018711 | 0.019728 | 0.017439 |
| weighted_kurtosis.test | RUN | 0.907880 | 2.646809 | 3.215632 | 0.003061 | 0.004355 | 0.003055 |
| weighted_mean.test | RUN | 0.764044 | 2.391173 | 2.735455 | 0.002173 | 0.002486 | 0.002250 |
| weighted_median.test | RUN | 1.011607 | 3.309021 | 3.591505 | 0.978899 | 1.068704 | 0.972310 |
| weighted_moment.test | RUN | 0.630842 | 1.738675 | 2.073800 | 0.002061 | 0.002234 | 0.002124 |
| weighted_p_square_cumul_dist.test | RUN | 0.778301 | 2.748580 | 2.374164 | 0.098066 | 0.115107 | 0.103308 |
| weighted_p_square_quantile.test | RUN | 0.718425 | 2.682838 | 2.333201 | 0.022977 | 0.027140 | 0.022515 |
| weighted_skewness.test | RUN | 0.859075 | 2.349118 | 3.036612 | 0.002965 | 0.004452 | 0.003103 |
| weighted_sum.test | RUN | 0.457606 | 1.500134 | 1.623430 | 0.001924 | 0.002370 | 0.002078 |
| weighted_sum_kahan.test | RUN | 0.565382 | 1.636212 | 1.757136 | 0.006775 | 0.010385 | 0.006602 |
| weighted_variance.test | RUN | 0.902991 | 2.980921 | 3.468369 | 0.002306 | 0.002507 | 0.002196 |
| valarray.test | RUN | 0.898036 | 2.814194 | 3.269123 | 0.002221 | 0.002421 | 0.002140 |
| tail_variate_means.test | RUN | 1.170899 | 4.578129 | 4.510524 | 0.002296 | 0.002533 | 0.002219 |
| pot_quantile.test | RUN | 1.403565 | 5.032300 | 5.434085 | 0.009265 | 0.011035 | 0.008913 |
| weighted_pot_quantile.test | RUN | 1.400888 | 4.627000 | 5.391083 | 0.023065 | 0.019301 | 0.022247 |
| weighted_tail_mean.test | RUN | 1.162658 | 3.840215 | 4.321930 | 0.016946 | 0.022338 | 0.015561 |
| weighted_tail_quantile.test | RUN | 1.158903 | 3.350690 | 4.048704 | 0.016136 | 0.018451 | 0.015490 |
| weighted_tail_variate_means.test | RUN | 1.276268 | 4.176465 | 4.775488 | 0.001559 | 0.001566 | 0.001575 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.170× | 1.178×, 1.161× | 1.009× |
| clang | 0.995× | 0.991×, 0.999× | 1.010× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| count.test | 1 | 0.001922s | 0.001932s | 0.002036s | byte equality observed |
| covariance.test | 1 | 0.001891s | 0.001969s | 0.001878s | byte equality observed |
| droppable.test | 1 | 0.001857s | 0.001938s | 0.001879s | byte equality observed |
| error_of.test | 1 | 0.001934s | 0.001931s | 0.001927s | byte equality observed |
| extended_p_square.test | 5 | 0.002842s | 0.002992s | 0.002757s | byte equality observed |
| extended_p_square_quantile.test | 3 | 0.005871s | 0.006715s | 0.005885s | byte equality observed |
| external_accumulator.test | 5 | 0.001618s | 0.001577s | 0.001564s | byte equality observed |
| external_weights.test | 6 | 0.001557s | 0.001511s | 0.001495s | byte equality observed |
| kurtosis.test | 6 | 0.002293s | 0.003111s | 0.002366s | byte equality observed |
| max.test | 9 | 0.001592s | 0.001544s | 0.001558s | byte equality observed |
| mean.test | 9 | 0.001601s | 0.001575s | 0.001601s | byte equality observed |
| median.test | 1 | 0.100652s | 0.121951s | 0.101830s | byte equality observed |
| min.test | 10 | 0.001588s | 0.001528s | 0.001516s | byte equality observed |
| moment.test | 7 | 0.001593s | 0.001535s | 0.001544s | byte equality observed |
| p_square_cumul_dist.test | 1 | 0.626311s | 0.792888s | 0.619133s | byte equality observed |
| p_square_quantile.test | 1 | 0.021671s | 0.023793s | 0.020782s | byte equality observed |
| pot_quantile.test | 3 | 0.008392s | 0.009513s | 0.008209s | byte equality observed |
| reference.test | 10 | 0.001556s | 0.001528s | 0.001518s | byte equality observed |
| rolling_count.test | 9 | 0.001599s | 0.001527s | 0.001555s | byte equality observed |
| rolling_mean.test | 10 | 0.001676s | 0.001622s | 0.001587s | byte equality observed |
| rolling_moment.test | 10 | 0.001647s | 0.001591s | 0.001562s | byte equality observed |
| rolling_sum.test | 10 | 0.001607s | 0.001545s | 0.001544s | byte equality observed |
| rolling_variance.test | 9 | 0.001683s | 0.001586s | 0.001612s | byte equality observed |
| skewness.test | 6 | 0.002262s | 0.003089s | 0.002296s | byte equality observed |
| sum.test | 5 | 0.001567s | 0.001533s | 0.001530s | byte equality observed |
| sum_kahan.test | 2 | 0.010416s | 0.017505s | 0.010142s | byte equality observed |
| tail.test | 10 | 0.001562s | 0.001494s | 0.001579s | byte equality observed |
| tail_mean.test | 2 | 0.017888s | 0.018455s | 0.018086s | byte equality observed |
| tail_quantile.test | 1 | 0.020795s | 0.022760s | 0.019839s | byte equality observed |
| tail_variate_means.test | 8 | 0.001606s | 0.001541s | 0.001562s | byte equality observed |
| valarray.test | 10 | 0.001511s | 0.001513s | 0.001489s | byte equality observed |
| variance.test | 4 | 0.001635s | 0.001597s | 0.001590s | byte equality observed |
| vector.test | 8 | 0.001551s | 0.001524s | 0.001497s | byte equality observed |
| weighted_covariance.test | 9 | 0.001533s | 0.001476s | 0.001485s | byte equality observed |
| weighted_extended_p_square.test | 1 | 0.017524s | 0.019885s | 0.016983s | byte equality observed |
| weighted_kurtosis.test | 5 | 0.002416s | 0.003584s | 0.002376s | byte equality observed |
| weighted_mean.test | 10 | 0.001484s | 0.001466s | 0.001456s | byte equality observed |
| weighted_median.test | 1 | 0.857731s | 0.918070s | 0.860747s | byte equality observed |
| weighted_moment.test | 10 | 0.001492s | 0.001449s | 0.001445s | byte equality observed |
| weighted_p_square_cumul_dist.test | 1 | 0.101996s | 0.144425s | 0.102503s | byte equality observed |
| weighted_p_square_quantile.test | 1 | 0.021754s | 0.026118s | 0.021791s | byte equality observed |
| weighted_pot_quantile.test | 1 | 0.021765s | 0.023523s | 0.021014s | byte equality observed |
| weighted_skewness.test | 5 | 0.002315s | 0.003545s | 0.002387s | byte equality observed |
| weighted_sum.test | 10 | 0.001469s | 0.001425s | 0.001416s | byte equality observed |
| weighted_sum_kahan.test | 2 | 0.005808s | 0.009350s | 0.005723s | byte equality observed |
| weighted_tail_mean.test | 1 | 0.018554s | 0.019128s | 0.018256s | byte equality observed |
| weighted_tail_quantile.test | 1 | 0.019363s | 0.021295s | 0.018952s | byte equality observed |
| weighted_tail_variate_means.test | 8 | 0.001531s | 0.001481s | 0.001481s | byte equality observed |
| weighted_variance.test | 8 | 0.001668s | 0.001819s | 0.001623s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
