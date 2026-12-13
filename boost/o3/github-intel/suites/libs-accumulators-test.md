# libs/accumulators/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| count.test | RUN | 0.555344 | 1.699379 | 1.814514 | 0.002182 | 0.002002 | 0.001860 |
| covariance.test | RUN | 1.058726 | 4.350217 | 4.756504 | 0.002080 | 0.002074 | 0.001928 |
| droppable.test | RUN | 0.690066 | 2.272327 | 2.538595 | 0.002166 | 0.001977 | 0.001880 |
| error_of.test | RUN | 0.748930 | 2.214065 | 2.642393 | 0.001733 | 0.002012 | 0.001724 |
| extended_p_square.test | RUN | 0.819409 | 2.866820 | 2.785772 | 0.003203 | 0.003572 | 0.003112 |
| extended_p_square_quantile.test | RUN | 1.044044 | 4.551157 | 4.114796 | 0.006583 | 0.007423 | 0.005965 |
| external_accumulator.test | RUN | 0.676241 | 2.205603 | 2.357296 | 0.002048 | 0.002210 | 0.001958 |
| external_weights.test | RUN | 0.593585 | 1.632519 | 1.877125 | 0.001794 | 0.002300 | 0.001806 |
| kurtosis.test | RUN | 0.881023 | 2.716488 | 3.291770 | 0.002751 | 0.003851 | 0.002729 |
| max.test | RUN | 0.558532 | 1.629146 | 1.786169 | 0.002250 | 0.002032 | 0.001829 |
| mean.test | RUN | 0.728889 | 2.321249 | 2.714132 | 0.002105 | 0.002120 | 0.001876 |
| median.test | RUN | 1.029001 | 4.683647 | 4.012026 | 0.103311 | 0.122449 | 0.098640 |
| min.test | RUN | 0.558949 | 1.667311 | 1.803540 | 0.001942 | 0.002141 | 0.001880 |
| moment.test | RUN | 0.636156 | 1.860219 | 2.173465 | 0.001975 | 0.002091 | 0.002045 |
| p_square_cumul_dist.test | RUN | 0.831385 | 3.283237 | 3.097145 | 0.727810 | 0.904040 | 0.705120 |
| p_square_quantile.test | RUN | 0.759545 | 2.930280 | 2.570644 | 0.021559 | 0.023846 | 0.021281 |
| reference.test | RUN | 0.624186 | 1.842818 | 2.158838 | 0.001982 | 0.002100 | 0.001887 |
| rolling_count.test | RUN | 0.627488 | 2.130249 | 2.061860 | 0.001995 | 0.002139 | 0.001912 |
| rolling_sum.test | RUN | 0.659390 | 2.135911 | 2.245164 | 0.002060 | 0.002078 | 0.002082 |
| rolling_mean.test | RUN | 0.953557 | 3.772912 | 3.642453 | 0.002009 | 0.002307 | 0.001945 |
| rolling_variance.test | RUN | 1.097807 | 4.455023 | 4.195570 | 0.002007 | 0.002340 | 0.002056 |
| rolling_moment.test | RUN | 0.786422 | 2.570003 | 2.728354 | 0.002116 | 0.002101 | 0.001968 |
| skewness.test | RUN | 0.846296 | 2.644967 | 3.074374 | 0.002790 | 0.003701 | 0.002810 |
| sum.test | RUN | 0.582925 | 1.798361 | 1.957743 | 0.001911 | 0.002118 | 0.001839 |
| sum_kahan.test | RUN | 0.631324 | 1.922577 | 2.108626 | 0.010798 | 0.018627 | 0.011019 |
| tail.test | RUN | 0.699029 | 2.693136 | 2.363566 | 0.001846 | 0.002076 | 0.002116 |
| tail_mean.test | RUN | 0.966320 | 3.061317 | 3.488201 | 0.018385 | 0.023217 | 0.019259 |
| tail_quantile.test | RUN | 0.783275 | 2.586018 | 2.699144 | 0.021353 | 0.023692 | 0.020489 |
| variance.test | RUN | 0.740824 | 2.257572 | 2.627363 | 0.001954 | 0.002247 | 0.001887 |
| vector.test | RUN | 0.818011 | 2.836663 | 3.248365 | 0.001758 | 0.002056 | 0.001932 |
| weighted_covariance.test | RUN | 1.082354 | 4.444420 | 4.725726 | 0.001805 | 0.001646 | 0.001815 |
| weighted_extended_p_square.test | RUN | 0.737348 | 2.571458 | 2.514692 | 0.018119 | 0.020358 | 0.016774 |
| weighted_kurtosis.test | RUN | 0.867575 | 2.548304 | 2.987993 | 0.002699 | 0.003912 | 0.002716 |
| weighted_mean.test | RUN | 0.732066 | 2.285340 | 2.622373 | 0.001772 | 0.001958 | 0.001570 |
| weighted_median.test | RUN | 0.947702 | 3.092964 | 3.403224 | 0.979536 | 1.057031 | 0.970244 |
| weighted_moment.test | RUN | 0.588564 | 1.716528 | 1.977372 | 0.001967 | 0.002011 | 0.001773 |
| weighted_p_square_cumul_dist.test | RUN | 0.738724 | 2.635631 | 2.432071 | 0.098534 | 0.118120 | 0.097708 |
| weighted_p_square_quantile.test | RUN | 0.689846 | 2.562982 | 2.080903 | 0.021965 | 0.026340 | 0.021568 |
| weighted_skewness.test | RUN | 0.805862 | 2.216351 | 2.870986 | 0.002436 | 0.004220 | 0.002718 |
| weighted_sum.test | RUN | 0.440502 | 1.425962 | 1.558950 | 0.001712 | 0.001893 | 0.001803 |
| weighted_sum_kahan.test | RUN | 0.540867 | 1.527033 | 1.672148 | 0.005920 | 0.010000 | 0.006361 |
| weighted_variance.test | RUN | 0.902331 | 2.833233 | 3.299682 | 0.002295 | 0.002316 | 0.002036 |
| valarray.test | RUN | 0.840839 | 2.689191 | 3.080396 | 0.001883 | 0.002189 | 0.001928 |
| tail_variate_means.test | RUN | 1.061509 | 4.260058 | 4.304270 | 0.002001 | 0.002098 | 0.001982 |
| pot_quantile.test | RUN | 1.306464 | 4.735789 | 5.123472 | 0.008790 | 0.010757 | 0.008524 |
| weighted_pot_quantile.test | RUN | 1.295303 | 4.425382 | 5.143495 | 0.022574 | 0.018868 | 0.022134 |
| weighted_tail_mean.test | RUN | 1.129653 | 3.704244 | 4.288373 | 0.019281 | 0.021376 | 0.019156 |
| weighted_tail_quantile.test | RUN | 1.144000 | 3.118487 | 3.891090 | 0.015619 | 0.017833 | 0.015214 |
| weighted_tail_variate_means.test | RUN | 1.226224 | 3.892306 | 4.378443 | 0.001377 | 0.001464 | 0.001337 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.168× | 1.158×, 1.179× | 0.988× |
| clang | 0.992× | 0.994×, 0.990× | 0.982× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| count.test | 1 | 0.001913s | 0.001782s | 0.001798s | byte equality observed |
| covariance.test | 3 | 0.001749s | 0.001684s | 0.001694s | byte equality observed |
| droppable.test | 1 | 0.001796s | 0.001880s | 0.001727s | byte equality observed |
| error_of.test | 1 | 0.001665s | 0.001798s | 0.001640s | byte equality observed |
| extended_p_square.test | 4 | 0.002839s | 0.002881s | 0.002748s | byte equality observed |
| extended_p_square_quantile.test | 3 | 0.005874s | 0.006469s | 0.005835s | byte equality observed |
| external_accumulator.test | 8 | 0.001556s | 0.001521s | 0.001504s | byte equality observed |
| external_weights.test | 6 | 0.001536s | 0.001489s | 0.001462s | byte equality observed |
| kurtosis.test | 3 | 0.002283s | 0.003107s | 0.002238s | byte equality observed |
| max.test | 7 | 0.001585s | 0.001528s | 0.001549s | byte equality observed |
| mean.test | 10 | 0.001586s | 0.001537s | 0.001533s | byte equality observed |
| median.test | 1 | 0.099794s | 0.122226s | 0.099575s | byte equality observed |
| min.test | 5 | 0.001554s | 0.001510s | 0.001533s | byte equality observed |
| moment.test | 7 | 0.001553s | 0.001499s | 0.001500s | byte equality observed |
| p_square_cumul_dist.test | 1 | 0.624484s | 0.783993s | 0.615460s | byte equality observed |
| p_square_quantile.test | 1 | 0.021510s | 0.023030s | 0.020615s | byte equality observed |
| pot_quantile.test | 3 | 0.008302s | 0.009559s | 0.008096s | byte equality observed |
| reference.test | 10 | 0.001512s | 0.001473s | 0.001466s | byte equality observed |
| rolling_count.test | 10 | 0.001570s | 0.001506s | 0.001520s | byte equality observed |
| rolling_mean.test | 10 | 0.001642s | 0.001567s | 0.001584s | byte equality observed |
| rolling_moment.test | 10 | 0.001624s | 0.001531s | 0.001533s | byte equality observed |
| rolling_sum.test | 5 | 0.001581s | 0.001522s | 0.001528s | byte equality observed |
| rolling_variance.test | 3 | 0.001668s | 0.001600s | 0.001571s | byte equality observed |
| skewness.test | 3 | 0.002317s | 0.003046s | 0.002295s | byte equality observed |
| sum.test | 10 | 0.001542s | 0.001481s | 0.001483s | byte equality observed |
| sum_kahan.test | 2 | 0.010156s | 0.017601s | 0.010367s | byte equality observed |
| tail.test | 5 | 0.001540s | 0.001460s | 0.001491s | byte equality observed |
| tail_mean.test | 1 | 0.017889s | 0.017433s | 0.018152s | byte equality observed |
| tail_quantile.test | 1 | 0.020731s | 0.021086s | 0.019564s | byte equality observed |
| tail_variate_means.test | 10 | 0.001555s | 0.001477s | 0.001473s | byte equality observed |
| valarray.test | 8 | 0.001533s | 0.001456s | 0.001443s | byte equality observed |
| variance.test | 10 | 0.001574s | 0.001521s | 0.001515s | byte equality observed |
| vector.test | 10 | 0.001507s | 0.001464s | 0.001417s | byte equality observed |
| weighted_covariance.test | 9 | 0.001503s | 0.001482s | 0.001464s | byte equality observed |
| weighted_extended_p_square.test | 1 | 0.016998s | 0.022028s | 0.015740s | byte equality observed |
| weighted_kurtosis.test | 5 | 0.002342s | 0.003432s | 0.002391s | byte equality observed |
| weighted_mean.test | 8 | 0.001462s | 0.001446s | 0.001419s | byte equality observed |
| weighted_median.test | 1 | 0.851205s | 0.922728s | 0.855349s | byte equality observed |
| weighted_moment.test | 10 | 0.001442s | 0.001408s | 0.001386s | byte equality observed |
| weighted_p_square_cumul_dist.test | 1 | 0.100876s | 0.142865s | 0.100375s | byte equality observed |
| weighted_p_square_quantile.test | 1 | 0.021590s | 0.026699s | 0.021272s | byte equality observed |
| weighted_pot_quantile.test | 1 | 0.021498s | 0.023199s | 0.020573s | byte equality observed |
| weighted_skewness.test | 6 | 0.002247s | 0.003511s | 0.002290s | byte equality observed |
| weighted_sum.test | 10 | 0.001433s | 0.001396s | 0.001369s | byte equality observed |
| weighted_sum_kahan.test | 3 | 0.005739s | 0.009257s | 0.005633s | byte equality observed |
| weighted_tail_mean.test | 2 | 0.018438s | 0.018886s | 0.018290s | byte equality observed |
| weighted_tail_quantile.test | 1 | 0.019246s | 0.021107s | 0.018717s | byte equality observed |
| weighted_tail_variate_means.test | 10 | 0.001500s | 0.001474s | 0.001438s | byte equality observed |
| weighted_variance.test | 9 | 0.001620s | 0.001753s | 0.001585s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
