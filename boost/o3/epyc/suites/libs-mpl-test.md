# libs/mpl/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| increased_arity.test | COMPILE | 0.490147 | 1.387186 | 1.558978 | — | — | — |
| largest_int.test | COMPILE | 0.174537 | 0.380172 | 0.547887 | — | — | — |
| msvc_is_class.test | COMPILE | 0.020720 | 0.049040 | 0.057030 | — | — | — |
| template_arity.test | COMPILE | 0.166724 | 0.385044 | 0.536896 | — | — | — |
| is_seq.test | COMPILE | 0.006897 | 0.017340 | 0.031943 | — | — | — |
| token_equal.test | COMPILE | 0.006104 | 0.018277 | 0.033736 | — | — | — |
| advance.test | COMPILE | 0.185846 | 0.434264 | 0.649983 | — | — | — |
| always.test | COMPILE | 0.189521 | 0.418120 | 0.655950 | — | — | — |
| apply.test | COMPILE | 0.208191 | 0.473388 | 0.654274 | — | — | — |
| apply_wrap.test | COMPILE | 0.178145 | 0.402764 | 0.596998 | — | — | — |
| arithmetic.test | COMPILE | 0.190131 | 0.435392 | 0.653557 | — | — | — |
| as_sequence.test | COMPILE | 0.206231 | 0.487620 | 0.657819 | — | — | — |
| assert.test | COMPILE | 0.048883 | 0.097771 | 0.121338 | — | — | — |
| at.test | COMPILE | 0.204052 | 0.475827 | 0.690788 | — | — | — |
| back.test | COMPILE | 0.196033 | 0.454533 | 0.664726 | — | — | — |
| bind.test | COMPILE | 0.195119 | 0.431551 | 0.648210 | — | — | — |
| bitwise.test | COMPILE | 0.195764 | 0.441209 | 0.662185 | — | — | — |
| bool.test | RUN | 0.171120 | 0.385158 | 0.581690 | 0.001882 | 0.002049 | 0.001999 |
| comparison.test | COMPILE | 0.190395 | 0.433521 | 0.645125 | — | — | — |
| contains.test | COMPILE | 0.228257 | 0.553830 | 0.778433 | — | — | — |
| copy.test | COMPILE | 0.280233 | 0.641511 | 0.893323 | — | — | — |
| copy_if.test | COMPILE | 0.243869 | 0.569056 | 0.833100 | — | — | — |
| count.test | COMPILE | 0.232530 | 0.522060 | 0.795852 | — | — | — |
| count_if.test | COMPILE | 0.252775 | 0.578171 | 0.827765 | — | — | — |
| deque.test | COMPILE | 0.235352 | 0.557900 | 0.789937 | — | — | — |
| distance.test | COMPILE | 0.220249 | 0.496513 | 0.727630 | — | — | — |
| empty.test | COMPILE | 0.187096 | 0.442309 | 0.632540 | — | — | — |
| equal.test | COMPILE | 0.228626 | 0.507100 | 0.753649 | — | — | — |
| erase.test | COMPILE | 0.253982 | 0.602395 | 0.864085 | — | — | — |
| erase_range.test | COMPILE | 0.242990 | 0.571241 | 0.798637 | — | — | — |
| eval_if.test | COMPILE | 0.186406 | 0.402678 | 0.613100 | — | — | — |
| filter_view.test | COMPILE | 0.239433 | 0.548437 | 0.809228 | — | — | — |
| find.test | COMPILE | 0.234407 | 0.552518 | 0.774381 | — | — | — |
| find_if.test | COMPILE | 0.246241 | 0.546808 | 0.812359 | — | — | — |
| fold.test | COMPILE | 0.250119 | 0.586655 | 0.856620 | — | — | — |
| for_each.test | RUN | 0.367233 | 0.824699 | 1.354132 | 0.001832 | 0.002090 | 0.001920 |
| front.test | COMPILE | 0.198537 | 0.470171 | 0.666207 | — | — | — |
| get_tag_def.test | COMPILE | 0.180948 | 0.386449 | 0.602763 | — | — | — |
| has_xxx.test | COMPILE | 0.190279 | 0.432044 | 0.687228 | — | — | — |
| identity.test | COMPILE | 0.199867 | 0.445702 | 0.669744 | — | — | — |
| if.test | COMPILE | 0.174454 | 0.388184 | 0.600714 | — | — | — |
| index_of.test | COMPILE | 0.223284 | 0.511921 | 0.709710 | — | — | — |
| inherit.test | COMPILE | 0.180987 | 0.397229 | 0.609407 | — | — | — |
| insert.test | COMPILE | 0.259302 | 0.620414 | 0.881686 | — | — | — |
| insert_range.test | COMPILE | 0.354291 | 0.836677 | 1.253074 | — | — | — |
| int.test | RUN | 0.186903 | 0.454078 | 0.665516 | 0.002067 | 0.001980 | 0.001672 |
| char.test | RUN | 0.193892 | 0.460072 | 0.649260 | 0.001986 | 0.001859 | 0.002038 |
| char_unsigned.test | RUN | 0.182856 | 0.444481 | 0.627284 | 0.001725 | 0.002096 | 0.002094 |
| integral_c.test | RUN | 0.207421 | 0.574957 | 0.806373 | 0.001829 | 0.001774 | 0.001848 |
| integral_c_unsigned.test | RUN | 0.211427 | 0.564095 | 0.805681 | 0.001970 | 0.001959 | 0.001648 |
| is_placeholder.test | COMPILE | 0.175053 | 0.409199 | 0.545822 | — | — | — |
| is_sequence.test | COMPILE | 0.209932 | 0.493511 | 0.721555 | — | — | — |
| iterator_tags.test | COMPILE | 0.181271 | 0.405687 | 0.613307 | — | — | — |
| joint_view.test | COMPILE | 0.237492 | 0.555487 | 0.813967 | — | — | — |
| lambda.test | COMPILE | 0.221262 | 0.520724 | 0.767128 | — | — | — |
| lambda_args.test | COMPILE | 0.209421 | 0.497002 | 0.750982 | — | — | — |
| list.test | COMPILE | 0.215553 | 0.523858 | 0.749142 | — | — | — |
| list_c.test | COMPILE | 0.218621 | 0.495039 | 0.767531 | — | — | — |
| logical.test | COMPILE | 0.177256 | 0.396951 | 0.615095 | — | — | — |
| lower_bound.test | COMPILE | 0.227419 | 0.532129 | 0.740033 | — | — | — |
| map.test | COMPILE | 0.262588 | 0.652126 | 0.944911 | — | — | — |
| max_element.test | COMPILE | 0.216361 | 0.481247 | 0.698036 | — | — | — |
| min_max.test | COMPILE | 0.183455 | 0.435372 | 0.626241 | — | — | — |
| multiset.test | COMPILE | 0.233982 | 0.563868 | 0.785255 | — | — | — |
| next.test | COMPILE | 0.173685 | 0.390729 | 0.608190 | — | — | — |
| no_has_xxx.test | COMPILE | 0.192588 | 0.432886 | 0.664112 | — | — | — |
| numeric_ops.test | COMPILE | 0.207096 | 0.485684 | 0.683191 | — | — | — |
| pair_view.test | COMPILE | 0.243274 | 0.557736 | 0.815088 | — | — | — |
| partition.test | COMPILE | 0.257994 | 0.607920 | 0.877114 | — | — | — |
| pop_front.test | COMPILE | 0.218231 | 0.503415 | 0.730181 | — | — | — |
| push_back.test | COMPILE | 0.181237 | 0.424127 | 0.622655 | — | — | — |
| push_front.test | COMPILE | 0.213573 | 0.487793 | 0.726833 | — | — | — |
| quote.test | COMPILE | 0.174377 | 0.394810 | 0.621170 | — | — | — |
| range_c.test | COMPILE | 0.226008 | 0.537877 | 0.759004 | — | — | — |
| remove.test | COMPILE | 0.232375 | 0.558230 | 0.795204 | — | — | — |
| remove_if.test | COMPILE | 0.240855 | 0.563910 | 0.824508 | — | — | — |
| replace.test | COMPILE | 0.256654 | 0.610515 | 0.886910 | — | — | — |
| replace_if.test | COMPILE | 0.263417 | 0.634205 | 0.885706 | — | — | — |
| reverse.test | COMPILE | 0.250833 | 0.595877 | 0.841004 | — | — | — |
| same_as.test | COMPILE | 0.194541 | 0.432934 | 0.629949 | — | — | — |
| set.test | COMPILE | 0.330356 | 0.835042 | 1.296172 | — | — | — |
| set_c.test | COMPILE | 0.246247 | 0.581869 | 0.831351 | — | — | — |
| single_view.test | COMPILE | 0.222251 | 0.517245 | 0.748096 | — | — | — |
| size.test | COMPILE | 0.216556 | 0.498713 | 0.714772 | — | — | — |
| size_t.test | RUN | 0.185356 | 0.459066 | 0.667809 | 0.001816 | 0.001878 | 0.001820 |
| sizeof.test | COMPILE | 0.174171 | 0.399860 | 0.612104 | — | — | — |
| sort.test | COMPILE | 0.276965 | 0.642283 | 0.919846 | — | — | — |
| stable_partition.test | COMPILE | 0.259507 | 0.616866 | 0.884943 | — | — | — |
| transform.test | COMPILE | 0.274688 | 0.659010 | 0.941203 | — | — | — |
| transform_view.test | COMPILE | 0.228256 | 0.532070 | 0.772545 | — | — | — |
| unique.test | COMPILE | 0.229755 | 0.546455 | 0.802912 | — | — | — |
| unpack_args.test | COMPILE | 0.211976 | 0.514209 | 0.746974 | — | — | — |
| upper_bound.test | COMPILE | 0.225051 | 0.506699 | 0.753540 | — | — | — |
| vector.test | COMPILE | 0.255964 | 0.622492 | 0.893241 | — | — | — |
| vector_c.test | COMPILE | 0.229539 | 0.518923 | 0.765766 | — | — | — |
| zip_view.test | COMPILE | 0.323183 | 0.761756 | 1.011745 | — | — | — |
| string.test | RUN | 0.472542 | 1.369316 | 1.423215 | 0.001574 | 0.001367 | 0.001337 |
| issue_69.test | RUN | 0.023341 | 0.058166 | 0.069211 | 0.000636 | 0.000755 | 0.001808 |
| issue_84.test | RUN | 0.055118 | 0.114207 | 0.121506 | 0.000639 | 0.000602 | 0.001363 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.020× | 1.023×, 1.016× | 1.009× |
| clang | 1.105× | 1.093×, 1.116× | 1.020× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1359 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| bool.test | 10 | 0.001232s | 0.001266s | 0.001241s | byte equality observed |
| char.test | 10 | 0.001195s | 0.001262s | 0.001226s | byte equality observed |
| char_unsigned.test | 10 | 0.001242s | 0.001240s | 0.001219s | byte equality observed |
| for_each.test | 10 | 0.001259s | 0.001236s | 0.001277s | byte equality observed |
| int.test | 10 | 0.001213s | 0.001306s | 0.001195s | byte equality observed |
| integral_c.test | 10 | 0.001239s | 0.001233s | 0.001218s | byte equality observed |
| integral_c_unsigned.test | 10 | 0.001222s | 0.001240s | 0.001195s | byte equality observed |
| issue_69.test | 10 | 0.000586s | 0.000573s | 0.001190s | byte equality observed |
| issue_84.test | 10 | 0.000560s | 0.000579s | 0.001256s | byte equality observed |
| size_t.test | 10 | 0.001220s | 0.001263s | 0.001182s | byte equality observed |
| string.test | 10 | 0.001183s | 0.001202s | 0.001265s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
