# libs/accumulators/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| count.test | RUN | 0.570725 | 1.754944 | 1.942738 | 0.002210 | 0.002413 | 0.002169 |
| covariance.test | RUN | 1.132051 | 4.594622 | 5.167491 | 0.002351 | 0.002204 | 0.002372 |
| droppable.test | RUN | 0.716015 | 2.391980 | 2.833188 | 0.002101 | 0.002317 | 0.002125 |
| error_of.test | RUN | 0.791879 | 2.291280 | 2.956055 | 0.002025 | 0.002121 | 0.002194 |
| extended_p_square.test | RUN | 0.854496 | 2.988818 | 2.991443 | 0.003344 | 0.003738 | 0.003529 |
| extended_p_square_quantile.test | RUN | 1.093980 | 4.614232 | 4.428773 | 0.006804 | 0.007413 | 0.006879 |
| external_accumulator.test | RUN | 0.707322 | 2.188445 | 2.598265 | 0.002094 | 0.002338 | 0.002341 |
| external_weights.test | RUN | 0.617320 | 1.707156 | 2.060063 | 0.001894 | 0.001831 | 0.002139 |
| kurtosis.test | RUN | 0.904664 | 2.795808 | 3.465267 | 0.002935 | 0.003838 | 0.003329 |
| max.test | RUN | 0.573374 | 1.684340 | 2.008604 | 0.002341 | 0.002204 | 0.002437 |
| mean.test | RUN | 0.773739 | 2.374660 | 2.877890 | 0.002269 | 0.002355 | 0.002423 |
| median.test | RUN | 1.068499 | 4.790678 | 4.387966 | 0.104216 | 0.115122 | 0.104664 |
| min.test | RUN | 0.590053 | 1.692637 | 1.886366 | 0.001920 | 0.002098 | 0.002057 |
| moment.test | RUN | 0.660875 | 1.881697 | 2.317715 | 0.002187 | 0.002088 | 0.002453 |
| p_square_cumul_dist.test | RUN | 0.884304 | 3.332580 | 3.255551 | 0.729009 | 0.905253 | 0.693445 |
| p_square_quantile.test | RUN | 0.785686 | 3.001479 | 2.769130 | 0.022167 | 0.024179 | 0.021126 |
| reference.test | RUN | 0.656465 | 1.859889 | 2.335792 | 0.002328 | 0.002307 | 0.001994 |
| rolling_count.test | RUN | 0.672247 | 2.005650 | 2.254460 | 0.001907 | 0.002169 | 0.002304 |
| rolling_sum.test | RUN | 0.641936 | 2.145253 | 2.372945 | 0.002230 | 0.002145 | 0.002400 |
| rolling_mean.test | RUN | 1.011078 | 3.980542 | 3.914938 | 0.002400 | 0.002404 | 0.002507 |
| rolling_variance.test | RUN | 1.151981 | 4.563690 | 4.423466 | 0.002460 | 0.002411 | 0.002495 |
| rolling_moment.test | RUN | 0.809357 | 2.636273 | 2.960075 | 0.002221 | 0.002326 | 0.002432 |
| skewness.test | RUN | 0.893573 | 2.725411 | 3.202391 | 0.003186 | 0.003802 | 0.003102 |
| sum.test | RUN | 0.612238 | 1.838200 | 2.130062 | 0.002122 | 0.002170 | 0.002250 |
| sum_kahan.test | RUN | 0.675897 | 1.999395 | 2.222045 | 0.010664 | 0.018864 | 0.011564 |
| tail.test | RUN | 0.722753 | 2.725696 | 2.543231 | 0.001932 | 0.002183 | 0.002235 |
| tail_mean.test | RUN | 1.001490 | 3.159994 | 3.783119 | 0.018950 | 0.021112 | 0.019160 |
| tail_quantile.test | RUN | 0.819461 | 2.596366 | 2.874839 | 0.019260 | 0.024004 | 0.019236 |
| variance.test | RUN | 0.775729 | 2.327546 | 2.797875 | 0.002491 | 0.002156 | 0.002416 |
| vector.test | RUN | 0.853621 | 2.874763 | 3.423582 | 0.002111 | 0.002210 | 0.002397 |
| weighted_covariance.test | RUN | 1.137669 | 4.472889 | 5.170232 | 0.002185 | 0.002048 | 0.002077 |
| weighted_extended_p_square.test | RUN | 0.775750 | 2.613778 | 2.655848 | 0.018118 | 0.020977 | 0.017769 |
| weighted_kurtosis.test | RUN | 0.912018 | 2.563874 | 3.196872 | 0.003098 | 0.004300 | 0.003265 |
| weighted_mean.test | RUN | 0.760110 | 2.273360 | 2.803580 | 0.002177 | 0.002057 | 0.002199 |
| weighted_median.test | RUN | 0.991195 | 3.188424 | 3.695410 | 0.984080 | 1.054914 | 0.969854 |
| weighted_moment.test | RUN | 0.615606 | 1.713926 | 2.147974 | 0.001976 | 0.002023 | 0.002306 |
| weighted_p_square_cumul_dist.test | RUN | 0.766270 | 2.587326 | 2.407376 | 0.098308 | 0.144569 | 0.097550 |
| weighted_p_square_quantile.test | RUN | 0.716575 | 2.611839 | 2.372739 | 0.021588 | 0.027321 | 0.021074 |
| weighted_skewness.test | RUN | 0.840289 | 2.529835 | 3.080507 | 0.002625 | 0.004230 | 0.003126 |
| weighted_sum.test | RUN | 0.452238 | 1.436977 | 1.623825 | 0.001790 | 0.001977 | 0.002167 |
| weighted_sum_kahan.test | RUN | 0.555827 | 1.546001 | 1.794002 | 0.006085 | 0.010412 | 0.006696 |
| weighted_variance.test | RUN | 0.955240 | 2.867765 | 3.551802 | 0.002120 | 0.002563 | 0.002443 |
| valarray.test | RUN | 0.886515 | 2.749652 | 3.332192 | 0.002179 | 0.001987 | 0.002316 |
| tail_variate_means.test | RUN | 1.136582 | 4.432416 | 4.628937 | 0.002123 | 0.002158 | 0.002371 |
| pot_quantile.test | RUN | 1.362486 | 4.901494 | 5.539045 | 0.009191 | 0.010769 | 0.008922 |
| weighted_pot_quantile.test | RUN | 1.362269 | 4.698853 | 5.528660 | 0.022803 | 0.026214 | 0.021767 |
| weighted_tail_mean.test | RUN | 1.187635 | 3.700457 | 4.452528 | 0.019938 | 0.021534 | 0.015587 |
| weighted_tail_quantile.test | RUN | 1.207122 | 3.039241 | 4.152380 | 0.016060 | 0.017986 | 0.015872 |
| weighted_tail_variate_means.test | RUN | 1.333765 | 4.002928 | 4.916454 | 0.001636 | 0.001475 | 0.001518 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.165× | 1.170×, 1.160× | 0.989× |
| clang | 0.996× | 1.000×, 0.992× | 1.000× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| count.test | 1 | 0.001930s | 0.001847s | 0.001906s | byte equality observed |
| covariance.test | 1 | 0.001902s | 0.001880s | 0.001865s | byte equality observed |
| droppable.test | 1 | 0.001866s | 0.001890s | 0.001896s | byte equality observed |
| error_of.test | 1 | 0.001841s | 0.001715s | 0.001721s | byte equality observed |
| extended_p_square.test | 6 | 0.002811s | 0.002981s | 0.002734s | byte equality observed |
| extended_p_square_quantile.test | 3 | 0.006032s | 0.006603s | 0.005791s | byte equality observed |
| external_accumulator.test | 7 | 0.001580s | 0.001532s | 0.001528s | byte equality observed |
| external_weights.test | 6 | 0.001547s | 0.001466s | 0.001458s | byte equality observed |
| kurtosis.test | 6 | 0.002296s | 0.003050s | 0.002276s | byte equality observed |
| max.test | 10 | 0.001558s | 0.001528s | 0.001492s | byte equality observed |
| mean.test | 9 | 0.001582s | 0.001550s | 0.001504s | byte equality observed |
| median.test | 1 | 0.100354s | 0.113662s | 0.097092s | byte equality observed |
| min.test | 9 | 0.001540s | 0.001516s | 0.001497s | byte equality observed |
| moment.test | 6 | 0.001534s | 0.001512s | 0.001516s | byte equality observed |
| p_square_cumul_dist.test | 1 | 0.632408s | 0.796524s | 0.634847s | byte equality observed |
| p_square_quantile.test | 1 | 0.021607s | 0.023848s | 0.020674s | byte equality observed |
| pot_quantile.test | 3 | 0.008342s | 0.009470s | 0.008112s | byte equality observed |
| reference.test | 9 | 0.001527s | 0.001488s | 0.001476s | byte equality observed |
| rolling_count.test | 10 | 0.001568s | 0.001515s | 0.001527s | byte equality observed |
| rolling_mean.test | 10 | 0.001658s | 0.001598s | 0.001586s | byte equality observed |
| rolling_moment.test | 10 | 0.001601s | 0.001585s | 0.001545s | byte equality observed |
| rolling_sum.test | 10 | 0.001571s | 0.001522s | 0.001512s | byte equality observed |
| rolling_variance.test | 9 | 0.001650s | 0.001596s | 0.001579s | byte equality observed |
| skewness.test | 5 | 0.002276s | 0.003045s | 0.002257s | byte equality observed |
| sum.test | 10 | 0.001530s | 0.001502s | 0.001496s | byte equality observed |
| sum_kahan.test | 2 | 0.010456s | 0.017469s | 0.010429s | byte equality observed |
| tail.test | 10 | 0.001539s | 0.001490s | 0.001476s | byte equality observed |
| tail_mean.test | 2 | 0.017535s | 0.018189s | 0.018416s | byte equality observed |
| tail_quantile.test | 1 | 0.020576s | 0.021771s | 0.020467s | byte equality observed |
| tail_variate_means.test | 9 | 0.001521s | 0.001493s | 0.001469s | byte equality observed |
| valarray.test | 8 | 0.001515s | 0.001488s | 0.001489s | byte equality observed |
| variance.test | 10 | 0.001601s | 0.001527s | 0.001511s | byte equality observed |
| vector.test | 10 | 0.001508s | 0.001486s | 0.001440s | byte equality observed |
| weighted_covariance.test | 10 | 0.001490s | 0.001482s | 0.001442s | byte equality observed |
| weighted_extended_p_square.test | 1 | 0.016979s | 0.020021s | 0.016622s | byte equality observed |
| weighted_kurtosis.test | 6 | 0.002282s | 0.003547s | 0.002334s | byte equality observed |
| weighted_mean.test | 8 | 0.001490s | 0.001439s | 0.001400s | byte equality observed |
| weighted_median.test | 1 | 0.855503s | 0.927065s | 0.864172s | byte equality observed |
| weighted_moment.test | 10 | 0.001451s | 0.001409s | 0.001382s | byte equality observed |
| weighted_p_square_cumul_dist.test | 1 | 0.101098s | 0.142776s | 0.097552s | byte equality observed |
| weighted_p_square_quantile.test | 1 | 0.021684s | 0.026755s | 0.021767s | byte equality observed |
| weighted_pot_quantile.test | 1 | 0.021628s | 0.023324s | 0.020849s | byte equality observed |
| weighted_skewness.test | 6 | 0.002269s | 0.003541s | 0.002333s | byte equality observed |
| weighted_sum.test | 10 | 0.001443s | 0.001409s | 0.001395s | byte equality observed |
| weighted_sum_kahan.test | 3 | 0.005759s | 0.009313s | 0.005756s | byte equality observed |
| weighted_tail_mean.test | 2 | 0.018493s | 0.019359s | 0.018712s | byte equality observed |
| weighted_tail_quantile.test | 1 | 0.019278s | 0.021452s | 0.019962s | byte equality observed |
| weighted_tail_variate_means.test | 9 | 0.001513s | 0.001467s | 0.001464s | byte equality observed |
| weighted_variance.test | 10 | 0.001628s | 0.001803s | 0.001534s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
