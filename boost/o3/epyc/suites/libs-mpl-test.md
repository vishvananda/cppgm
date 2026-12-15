# libs/mpl/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| increased_arity.test | COMPILE | 0.327963 | 0.943736 | 0.716569 | — | — | — |
| largest_int.test | COMPILE | 0.129896 | 0.266342 | 0.272530 | — | — | — |
| msvc_is_class.test | COMPILE | 0.015888 | 0.036900 | 0.031465 | — | — | — |
| template_arity.test | COMPILE | 0.131198 | 0.266335 | 0.267064 | — | — | — |
| is_seq.test | COMPILE | 0.006010 | 0.014248 | 0.023423 | — | — | — |
| token_equal.test | COMPILE | 0.005697 | 0.015226 | 0.024018 | — | — | — |
| advance.test | COMPILE | 0.144967 | 0.306126 | 0.296867 | — | — | — |
| always.test | COMPILE | 0.144922 | 0.304913 | 0.306726 | — | — | — |
| apply.test | COMPILE | 0.155382 | 0.332573 | 0.321792 | — | — | — |
| apply_wrap.test | COMPILE | 0.136163 | 0.290331 | 0.280777 | — | — | — |
| arithmetic.test | COMPILE | 0.145742 | 0.316176 | 0.295279 | — | — | — |
| as_sequence.test | COMPILE | 0.154510 | 0.347404 | 0.322796 | — | — | — |
| assert.test | COMPILE | 0.034244 | 0.071226 | 0.066986 | — | — | — |
| at.test | COMPILE | 0.150385 | 0.337087 | 0.322696 | — | — | — |
| back.test | COMPILE | 0.140347 | 0.324648 | 0.305775 | — | — | — |
| bind.test | COMPILE | 0.136552 | 0.311508 | 0.297898 | — | — | — |
| bitwise.test | COMPILE | 0.140397 | 0.319303 | 0.301964 | — | — | — |
| bool.test | RUN | 0.128134 | 0.278573 | 0.261935 | 0.002124 | 0.001800 | 0.001444 |
| comparison.test | COMPILE | 0.135180 | 0.315925 | 0.286163 | — | — | — |
| contains.test | COMPILE | 0.162544 | 0.388275 | 0.340727 | — | — | — |
| copy.test | COMPILE | 0.195448 | 0.460829 | 0.418434 | — | — | — |
| copy_if.test | COMPILE | 0.174112 | 0.408276 | 0.359255 | — | — | — |
| count.test | COMPILE | 0.168390 | 0.378310 | 0.335534 | — | — | — |
| count_if.test | COMPILE | 0.177701 | 0.404077 | 0.358452 | — | — | — |
| deque.test | COMPILE | 0.168203 | 0.391012 | 0.331115 | — | — | — |
| distance.test | COMPILE | 0.160033 | 0.361539 | 0.306333 | — | — | — |
| empty.test | COMPILE | 0.138691 | 0.322024 | 0.272755 | — | — | — |
| equal.test | COMPILE | 0.160346 | 0.371134 | 0.323606 | — | — | — |
| erase.test | COMPILE | 0.177642 | 0.438291 | 0.377133 | — | — | — |
| erase_range.test | COMPILE | 0.172464 | 0.402141 | 0.350231 | — | — | — |
| eval_if.test | COMPILE | 0.126505 | 0.300347 | 0.259786 | — | — | — |
| filter_view.test | COMPILE | 0.172074 | 0.400873 | 0.348228 | — | — | — |
| find.test | COMPILE | 0.167492 | 0.384210 | 0.335840 | — | — | — |
| find_if.test | COMPILE | 0.170018 | 0.396139 | 0.347394 | — | — | — |
| fold.test | COMPILE | 0.178932 | 0.409037 | 0.362310 | — | — | — |
| for_each.test | RUN | 0.259283 | 0.630994 | 0.590672 | 0.001977 | 0.002294 | 0.001417 |
| front.test | COMPILE | 0.139825 | 0.338282 | 0.287341 | — | — | — |
| get_tag_def.test | COMPILE | 0.128206 | 0.298560 | 0.262016 | — | — | — |
| has_xxx.test | COMPILE | 0.149808 | 0.315916 | 0.304524 | — | — | — |
| identity.test | COMPILE | 0.143898 | 0.343139 | 0.291889 | — | — | — |
| if.test | COMPILE | 0.128593 | 0.294003 | 0.262899 | — | — | — |
| index_of.test | COMPILE | 0.166623 | 0.376205 | 0.328770 | — | — | — |
| inherit.test | COMPILE | 0.136066 | 0.292559 | 0.269489 | — | — | — |
| insert.test | COMPILE | 0.183292 | 0.432259 | 0.379576 | — | — | — |
| insert_range.test | COMPILE | 0.253541 | 0.572426 | 0.559033 | — | — | — |
| int.test | RUN | 0.138550 | 0.321517 | 0.288267 | 0.001943 | 0.002124 | 0.001343 |
| char.test | RUN | 0.136554 | 0.314736 | 0.285303 | 0.001934 | 0.001914 | 0.001292 |
| char_unsigned.test | RUN | 0.135970 | 0.323180 | 0.284256 | 0.001949 | 0.002126 | 0.001588 |
| integral_c.test | RUN | 0.150928 | 0.401648 | 0.349791 | 0.002013 | 0.002103 | 0.001155 |
| integral_c_unsigned.test | RUN | 0.145011 | 0.403781 | 0.329316 | 0.001844 | 0.002016 | 0.001456 |
| is_placeholder.test | COMPILE | 0.132379 | 0.292362 | 0.266250 | — | — | — |
| is_sequence.test | COMPILE | 0.152045 | 0.348899 | 0.301408 | — | — | — |
| iterator_tags.test | COMPILE | 0.135435 | 0.290391 | 0.261709 | — | — | — |
| joint_view.test | COMPILE | 0.172718 | 0.388486 | 0.355275 | — | — | — |
| lambda.test | COMPILE | 0.154812 | 0.361427 | 0.323223 | — | — | — |
| lambda_args.test | COMPILE | 0.147768 | 0.341105 | 0.326518 | — | — | — |
| list.test | COMPILE | 0.155805 | 0.364207 | 0.316850 | — | — | — |
| list_c.test | COMPILE | 0.159342 | 0.358864 | 0.331524 | — | — | — |
| logical.test | COMPILE | 0.128978 | 0.291671 | 0.255944 | — | — | — |
| lower_bound.test | COMPILE | 0.160300 | 0.372883 | 0.326892 | — | — | — |
| map.test | COMPILE | 0.190382 | 0.468904 | 0.412405 | — | — | — |
| max_element.test | COMPILE | 0.158287 | 0.360658 | 0.322929 | — | — | — |
| min_max.test | COMPILE | 0.133076 | 0.311117 | 0.268057 | — | — | — |
| multiset.test | COMPILE | 0.165881 | 0.401403 | 0.351836 | — | — | — |
| next.test | COMPILE | 0.129175 | 0.302412 | 0.259466 | — | — | — |
| no_has_xxx.test | COMPILE | 0.145797 | 0.307465 | 0.285570 | — | — | — |
| numeric_ops.test | COMPILE | 0.150284 | 0.359240 | 0.317288 | — | — | — |
| pair_view.test | COMPILE | 0.173087 | 0.392478 | 0.359027 | — | — | — |
| partition.test | COMPILE | 0.184594 | 0.431370 | 0.401839 | — | — | — |
| pop_front.test | COMPILE | 0.157395 | 0.352272 | 0.326734 | — | — | — |
| push_back.test | COMPILE | 0.132045 | 0.302021 | 0.272723 | — | — | — |
| push_front.test | COMPILE | 0.152789 | 0.353792 | 0.325866 | — | — | — |
| quote.test | COMPILE | 0.129553 | 0.292570 | 0.269104 | — | — | — |
| range_c.test | COMPILE | 0.157847 | 0.387290 | 0.342396 | — | — | — |
| remove.test | COMPILE | 0.167392 | 0.405800 | 0.360546 | — | — | — |
| remove_if.test | COMPILE | 0.170981 | 0.401409 | 0.372491 | — | — | — |
| replace.test | COMPILE | 0.181678 | 0.439864 | 0.398206 | — | — | — |
| replace_if.test | COMPILE | 0.179538 | 0.454366 | 0.401350 | — | — | — |
| reverse.test | COMPILE | 0.177314 | 0.416133 | 0.382334 | — | — | — |
| same_as.test | COMPILE | 0.135919 | 0.319509 | 0.293538 | — | — | — |
| set.test | COMPILE | 0.229162 | 0.582774 | 0.562807 | — | — | — |
| set_c.test | COMPILE | 0.168350 | 0.401295 | 0.384299 | — | — | — |
| single_view.test | COMPILE | 0.155727 | 0.379019 | 0.338252 | — | — | — |
| size.test | COMPILE | 0.146842 | 0.364556 | 0.322892 | — | — | — |
| size_t.test | RUN | 0.127767 | 0.331460 | 0.296075 | 0.001720 | 0.002160 | 0.001608 |
| sizeof.test | COMPILE | 0.121788 | 0.292709 | 0.268271 | — | — | — |
| sort.test | COMPILE | 0.185764 | 0.472061 | 0.420987 | — | — | — |
| stable_partition.test | COMPILE | 0.180863 | 0.438820 | 0.401823 | — | — | — |
| transform.test | COMPILE | 0.186965 | 0.473321 | 0.442691 | — | — | — |
| transform_view.test | COMPILE | 0.157473 | 0.384261 | 0.348150 | — | — | — |
| unique.test | COMPILE | 0.164133 | 0.412314 | 0.367338 | — | — | — |
| unpack_args.test | COMPILE | 0.151210 | 0.380800 | 0.342232 | — | — | — |
| upper_bound.test | COMPILE | 0.158573 | 0.384489 | 0.344346 | — | — | — |
| vector.test | COMPILE | 0.178599 | 0.453194 | 0.402081 | — | — | — |
| vector_c.test | COMPILE | 0.161598 | 0.383041 | 0.357232 | — | — | — |
| zip_view.test | COMPILE | 0.221992 | 0.573678 | 0.501469 | — | — | — |
| string.test | RUN | 0.337088 | 1.099311 | 0.730548 | 0.001612 | 0.001605 | 0.001170 |
| issue_69.test | RUN | 0.017311 | 0.048449 | 0.038938 | 0.000677 | 0.000821 | 0.001499 |
| issue_84.test | RUN | 0.033140 | 0.087983 | 0.073125 | 0.000750 | 0.000772 | 0.001136 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.020× | 1.043×, 0.997× | 0.963× |
| clang | 1.086× | 1.075×, 1.097× | 1.034× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| bool.test | 10 | 0.000891s | 0.000910s | 0.000851s | byte equality observed |
| char.test | 10 | 0.000873s | 0.000909s | 0.000875s | byte equality observed |
| char_unsigned.test | 10 | 0.000867s | 0.000911s | 0.000873s | byte equality observed |
| for_each.test | 10 | 0.000882s | 0.000914s | 0.000868s | byte equality observed |
| int.test | 10 | 0.000884s | 0.000887s | 0.000856s | byte equality observed |
| integral_c.test | 10 | 0.000880s | 0.000920s | 0.000873s | byte equality observed |
| integral_c_unsigned.test | 10 | 0.000870s | 0.000895s | 0.000863s | byte equality observed |
| issue_69.test | 10 | 0.000415s | 0.000440s | 0.000839s | byte equality observed |
| issue_84.test | 10 | 0.000414s | 0.000423s | 0.000867s | byte equality observed |
| size_t.test | 10 | 0.000892s | 0.000925s | 0.000877s | byte equality observed |
| string.test | 10 | 0.000883s | 0.000902s | 0.000888s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
