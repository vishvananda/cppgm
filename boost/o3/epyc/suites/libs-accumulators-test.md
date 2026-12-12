# libs/accumulators/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| count.test | RUN | 0.965028 | 2.712020 | 3.474205 | 0.003685 | 0.003648 | 0.003191 |
| covariance.test | RUN | 1.882875 | 6.743785 | 8.959785 | 0.003765 | 0.003989 | 0.004069 |
| droppable.test | RUN | 1.227677 | 3.534460 | 4.774423 | 0.003706 | 0.003938 | 0.004148 |
| error_of.test | RUN | 1.339959 | 3.574102 | 5.099408 | 0.003526 | 0.003453 | 0.003841 |
| extended_p_square.test | RUN | 1.390761 | 4.406290 | 5.366654 | 0.005826 | 0.005867 | 0.005659 |
| extended_p_square_quantile.test | RUN | 1.720627 | 6.766042 | 7.352910 | 0.011297 | 0.011799 | 0.010618 |
| external_accumulator.test | RUN | 1.179316 | 3.375804 | 4.548403 | 0.003870 | 0.003603 | 0.003878 |
| external_weights.test | RUN | 1.038033 | 2.793223 | 3.542090 | 0.003420 | 0.003170 | 0.003609 |
| kurtosis.test | RUN | 1.502730 | 4.380853 | 6.030635 | 0.004796 | 0.005686 | 0.005240 |
| max.test | RUN | 0.976861 | 2.612037 | 3.276439 | 0.003613 | 0.003558 | 0.003822 |
| mean.test | RUN | 1.257146 | 3.727856 | 4.845745 | 0.003806 | 0.004012 | 0.003889 |
| median.test | RUN | 1.702190 | 7.047914 | 7.316980 | 0.143465 | 0.168591 | 0.149278 |
| min.test | RUN | 0.971286 | 2.592081 | 3.349833 | 0.003515 | 0.004218 | 0.003657 |
| moment.test | RUN | 1.111560 | 2.995688 | 3.998417 | 0.003851 | 0.003791 | 0.003864 |
| p_square_cumul_dist.test | RUN | 1.390301 | 5.178070 | 5.585336 | 1.037947 | 1.283178 | 1.068649 |
| p_square_quantile.test | RUN | 1.258461 | 4.565314 | 4.680908 | 0.037431 | 0.037769 | 0.032640 |
| reference.test | RUN | 1.077196 | 2.845136 | 3.966312 | 0.003895 | 0.003554 | 0.003485 |
| rolling_count.test | RUN | 1.129155 | 3.024693 | 3.843949 | 0.003511 | 0.003958 | 0.003559 |
| rolling_sum.test | RUN | 1.120188 | 3.267912 | 4.119485 | 0.004055 | 0.004124 | 0.003744 |
| rolling_mean.test | RUN | 1.614608 | 6.113604 | 6.674788 | 0.003790 | 0.003867 | 0.004016 |
| rolling_variance.test | RUN | 1.793772 | 6.716794 | 7.585359 | 0.004100 | 0.003704 | 0.004187 |
| rolling_moment.test | RUN | 1.365629 | 4.101294 | 5.128334 | 0.003951 | 0.003824 | 0.003726 |
| skewness.test | RUN | 1.472113 | 4.258934 | 5.727398 | 0.005012 | 0.005682 | 0.005378 |
| sum.test | RUN | 1.048020 | 2.860586 | 3.847946 | 0.004048 | 0.004015 | 0.003888 |
| sum_kahan.test | RUN | 1.091790 | 3.016477 | 3.953120 | 0.019459 | 0.031421 | 0.019124 |
| tail.test | RUN | 1.168179 | 4.295007 | 4.434536 | 0.003649 | 0.004084 | 0.003518 |
| tail_mean.test | RUN | 1.660286 | 4.978414 | 6.404652 | 0.024578 | 0.040095 | 0.027849 |
| tail_quantile.test | RUN | 1.409668 | 4.005430 | 5.078591 | 0.031235 | 0.044732 | 0.028984 |
| variance.test | RUN | 1.310472 | 3.702953 | 4.848883 | 0.003145 | 0.004107 | 0.003905 |
| vector.test | RUN | 1.404948 | 4.458796 | 5.854805 | 0.003712 | 0.003944 | 0.003759 |
| weighted_covariance.test | RUN | 1.872855 | 6.698125 | 8.779909 | 0.003571 | 0.003745 | 0.003411 |
| weighted_extended_p_square.test | RUN | 1.267812 | 4.144470 | 4.654087 | 0.028977 | 0.031504 | 0.026824 |
| weighted_kurtosis.test | RUN | 1.479742 | 4.074045 | 5.735673 | 0.005048 | 0.006308 | 0.004963 |
| weighted_mean.test | RUN | 1.315381 | 3.623435 | 4.880479 | 0.003270 | 0.003686 | 0.003434 |
| weighted_median.test | RUN | 1.670288 | 4.776018 | 6.426608 | 1.272637 | 1.365915 | 1.290583 |
| weighted_moment.test | RUN | 1.059668 | 2.670640 | 3.794598 | 0.003140 | 0.003703 | 0.003778 |
| weighted_p_square_cumul_dist.test | RUN | 1.310859 | 4.182494 | 4.267503 | 0.151982 | 0.167881 | 0.138041 |
| weighted_p_square_quantile.test | RUN | 1.219910 | 4.102989 | 4.267770 | 0.036505 | 0.040956 | 0.035598 |
| weighted_skewness.test | RUN | 1.420541 | 3.977159 | 5.524751 | 0.005156 | 0.006610 | 0.004520 |
| weighted_sum.test | RUN | 0.882580 | 2.305241 | 2.936801 | 0.003391 | 0.003428 | 0.003612 |
| weighted_sum_kahan.test | RUN | 0.826438 | 2.449787 | 3.185262 | 0.011294 | 0.017309 | 0.011716 |
| weighted_variance.test | RUN | 1.566473 | 4.481013 | 6.407043 | 0.003810 | 0.004318 | 0.003940 |
| valarray.test | RUN | 1.475324 | 4.330499 | 5.901450 | 0.003789 | 0.003754 | 0.003742 |
| tail_variate_means.test | RUN | 1.831291 | 6.836423 | 8.116574 | 0.003595 | 0.003704 | 0.003669 |
| pot_quantile.test | RUN | 2.275198 | 7.281323 | 9.656471 | 0.013982 | 0.015188 | 0.014077 |
| weighted_pot_quantile.test | RUN | 2.303416 | 7.038840 | 9.740784 | 0.032216 | 0.027684 | 0.034316 |
| weighted_tail_mean.test | RUN | 1.974887 | 5.736123 | 8.420158 | 0.027633 | 0.037855 | 0.029336 |
| weighted_tail_quantile.test | RUN | 2.026929 | 5.294720 | 7.111628 | 0.022489 | 0.028497 | 0.022717 |
| weighted_tail_variate_means.test | RUN | 2.187076 | 6.361346 | 8.246781 | 0.002753 | 0.002601 | 0.002460 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.189× | 1.191×, 1.186× | 0.996× |
| clang | 1.001× | 1.004×, 0.997× | 1.002× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| count.test | 3 | 0.002689s | 0.002695s | 0.002573s | byte equality observed |
| covariance.test | 1 | 0.002881s | 0.002861s | 0.002886s | byte equality observed |
| droppable.test | 1 | 0.002869s | 0.002873s | 0.002866s | byte equality observed |
| error_of.test | 1 | 0.002761s | 0.002650s | 0.002570s | byte equality observed |
| extended_p_square.test | 4 | 0.004466s | 0.004464s | 0.004132s | byte equality observed |
| extended_p_square_quantile.test | 2 | 0.009217s | 0.010162s | 0.009054s | byte equality observed |
| external_accumulator.test | 4 | 0.002613s | 0.002586s | 0.002589s | byte equality observed |
| external_weights.test | 6 | 0.002505s | 0.002433s | 0.002418s | byte equality observed |
| kurtosis.test | 4 | 0.004009s | 0.004633s | 0.003867s | byte equality observed |
| max.test | 7 | 0.002567s | 0.002615s | 0.002499s | byte equality observed |
| mean.test | 6 | 0.002631s | 0.002612s | 0.002525s | byte equality observed |
| median.test | 1 | 0.141579s | 0.167631s | 0.142766s | byte equality observed |
| min.test | 6 | 0.002518s | 0.002491s | 0.002467s | byte equality observed |
| moment.test | 5 | 0.002496s | 0.002469s | 0.002473s | byte equality observed |
| p_square_cumul_dist.test | 1 | 0.896635s | 1.146539s | 0.902970s | byte equality observed |
| p_square_quantile.test | 1 | 0.034100s | 0.034836s | 0.030670s | byte equality observed |
| pot_quantile.test | 2 | 0.012411s | 0.013647s | 0.011841s | byte equality observed |
| reference.test | 6 | 0.002499s | 0.002596s | 0.002385s | byte equality observed |
| rolling_count.test | 6 | 0.002499s | 0.002481s | 0.002402s | byte equality observed |
| rolling_mean.test | 7 | 0.002631s | 0.002579s | 0.002522s | byte equality observed |
| rolling_moment.test | 7 | 0.002589s | 0.002525s | 0.002489s | byte equality observed |
| rolling_sum.test | 6 | 0.002517s | 0.002465s | 0.002482s | byte equality observed |
| rolling_variance.test | 7 | 0.002666s | 0.002568s | 0.002566s | byte equality observed |
| skewness.test | 4 | 0.003766s | 0.004572s | 0.003777s | byte equality observed |
| sum.test | 6 | 0.002499s | 0.002473s | 0.002444s | byte equality observed |
| sum_kahan.test | 1 | 0.018090s | 0.029604s | 0.017961s | byte equality observed |
| tail.test | 6 | 0.002562s | 0.002422s | 0.002348s | byte equality observed |
| tail_mean.test | 1 | 0.023204s | 0.031447s | 0.026328s | byte equality observed |
| tail_quantile.test | 1 | 0.028761s | 0.036696s | 0.028447s | byte equality observed |
| tail_variate_means.test | 7 | 0.002477s | 0.002329s | 0.002384s | byte equality observed |
| valarray.test | 7 | 0.002451s | 0.002377s | 0.002358s | byte equality observed |
| variance.test | 7 | 0.002596s | 0.002529s | 0.002495s | byte equality observed |
| vector.test | 7 | 0.002443s | 0.002405s | 0.002326s | byte equality observed |
| weighted_covariance.test | 8 | 0.002420s | 0.002360s | 0.002326s | byte equality observed |
| weighted_extended_p_square.test | 1 | 0.027179s | 0.031631s | 0.025136s | byte equality observed |
| weighted_kurtosis.test | 4 | 0.003907s | 0.005085s | 0.003800s | byte equality observed |
| weighted_mean.test | 6 | 0.002355s | 0.002323s | 0.002301s | byte equality observed |
| weighted_median.test | 1 | 1.136162s | 1.258822s | 1.135253s | byte equality observed |
| weighted_moment.test | 6 | 0.002332s | 0.002298s | 0.002241s | byte equality observed |
| weighted_p_square_cumul_dist.test | 1 | 0.142065s | 0.199903s | 0.139328s | byte equality observed |
| weighted_p_square_quantile.test | 1 | 0.033495s | 0.038968s | 0.032419s | byte equality observed |
| weighted_pot_quantile.test | 1 | 0.030092s | 0.032549s | 0.028630s | byte equality observed |
| weighted_skewness.test | 4 | 0.003842s | 0.005150s | 0.003688s | byte equality observed |
| weighted_sum.test | 8 | 0.002319s | 0.002289s | 0.002226s | byte equality observed |
| weighted_sum_kahan.test | 2 | 0.010021s | 0.015937s | 0.009862s | byte equality observed |
| weighted_tail_mean.test | 1 | 0.023850s | 0.027520s | 0.025704s | byte equality observed |
| weighted_tail_quantile.test | 1 | 0.026563s | 0.032140s | 0.027783s | byte equality observed |
| weighted_tail_variate_means.test | 7 | 0.002407s | 0.002341s | 0.002373s | byte equality observed |
| weighted_variance.test | 4 | 0.002616s | 0.002777s | 0.002590s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
