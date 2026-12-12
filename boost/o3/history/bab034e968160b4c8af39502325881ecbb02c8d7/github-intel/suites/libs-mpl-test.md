# libs/mpl/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| increased_arity.test | COMPILE | 0.299344 | 1.303686 | 1.000561 | — | — | — |
| largest_int.test | COMPILE | 0.095037 | 0.393740 | 0.346688 | — | — | — |
| msvc_is_class.test | COMPILE | 0.011964 | 0.042279 | 0.051574 | — | — | — |
| template_arity.test | COMPILE | 0.103275 | 0.390064 | 0.346958 | — | — | — |
| is_seq.test | COMPILE | 0.004054 | 0.026975 | 0.030894 | — | — | — |
| token_equal.test | COMPILE | 0.003912 | 0.021163 | 0.027405 | — | — | — |
| advance.test | COMPILE | 0.110066 | 0.407684 | 0.407350 | — | — | — |
| always.test | COMPILE | 0.112107 | 0.431786 | 0.414968 | — | — | — |
| apply.test | COMPILE | 0.117568 | 0.432981 | 0.432027 | — | — | — |
| apply_wrap.test | COMPILE | 0.101550 | 0.404098 | 0.397866 | — | — | — |
| arithmetic.test | COMPILE | 0.111329 | 0.422912 | 0.425806 | — | — | — |
| as_sequence.test | COMPILE | 0.120163 | 0.466387 | 0.441159 | — | — | — |
| assert.test | COMPILE | 0.026761 | 0.081932 | 0.093651 | — | — | — |
| at.test | COMPILE | 0.118981 | 0.488399 | 0.427129 | — | — | — |
| back.test | COMPILE | 0.113836 | 0.441612 | 0.409683 | — | — | — |
| bind.test | COMPILE | 0.109686 | 0.427980 | 0.401874 | — | — | — |
| bitwise.test | COMPILE | 0.110207 | 0.435792 | 0.409832 | — | — | — |
| bool.test | RUN | 0.101946 | 0.382547 | 0.421651 | 0.001095 | 0.003679 | 0.003314 |
| comparison.test | COMPILE | 0.107849 | 0.410335 | 0.442951 | — | — | — |
| contains.test | COMPILE | 0.130076 | 0.501077 | 0.547698 | — | — | — |
| copy.test | COMPILE | 0.162436 | 0.619321 | 0.653778 | — | — | — |
| copy_if.test | COMPILE | 0.141335 | 0.563994 | 0.543822 | — | — | — |
| count.test | COMPILE | 0.130733 | 0.517835 | 0.491604 | — | — | — |
| count_if.test | COMPILE | 0.137193 | 0.511656 | 0.497066 | — | — | — |
| deque.test | COMPILE | 0.134421 | 0.499034 | 0.472782 | — | — | — |
| distance.test | COMPILE | 0.124192 | 0.479280 | 0.432493 | — | — | — |
| empty.test | COMPILE | 0.106909 | 0.434470 | 0.390822 | — | — | — |
| equal.test | COMPILE | 0.129986 | 0.506980 | 0.453353 | — | — | — |
| erase.test | COMPILE | 0.148198 | 0.572866 | 0.514419 | — | — | — |
| erase_range.test | COMPILE | 0.140453 | 0.533458 | 0.488799 | — | — | — |
| eval_if.test | COMPILE | 0.102105 | 0.395322 | 0.361762 | — | — | — |
| filter_view.test | COMPILE | 0.135855 | 0.534087 | 0.482784 | — | — | — |
| find.test | COMPILE | 0.134449 | 0.491715 | 0.478403 | — | — | — |
| find_if.test | COMPILE | 0.136768 | 0.518081 | 0.484985 | — | — | — |
| fold.test | COMPILE | 0.142277 | 0.535841 | 0.515146 | — | — | — |
| for_each.test | RUN | 0.215546 | 0.870007 | 0.779150 | 0.001123 | 0.003336 | 0.001866 |
| front.test | COMPILE | 0.116184 | 0.432967 | 0.394954 | — | — | — |
| get_tag_def.test | COMPILE | 0.105154 | 0.399839 | 0.330392 | — | — | — |
| has_xxx.test | COMPILE | 0.105927 | 0.419500 | 0.379699 | — | — | — |
| identity.test | COMPILE | 0.113033 | 0.456402 | 0.394982 | — | — | — |
| if.test | COMPILE | 0.101522 | 0.393695 | 0.364521 | — | — | — |
| index_of.test | COMPILE | 0.128023 | 0.545957 | 0.466256 | — | — | — |
| inherit.test | COMPILE | 0.106045 | 0.432083 | 0.382133 | — | — | — |
| insert.test | COMPILE | 0.146311 | 0.612675 | 0.585443 | — | — | — |
| insert_range.test | COMPILE | 0.199746 | 0.768453 | 0.865749 | — | — | — |
| int.test | RUN | 0.105468 | 0.403839 | 0.434192 | 0.001166 | 0.002910 | 0.002546 |
| char.test | RUN | 0.107911 | 0.404315 | 0.431404 | 0.001334 | 0.002851 | 0.003252 |
| char_unsigned.test | RUN | 0.109339 | 0.420133 | 0.414870 | 0.000831 | 0.004142 | 0.002174 |
| integral_c.test | RUN | 0.120818 | 0.546217 | 0.506134 | 0.001114 | 0.003111 | 0.002228 |
| integral_c_unsigned.test | RUN | 0.115806 | 0.520770 | 0.499692 | 0.001191 | 0.003250 | 0.001747 |
| is_placeholder.test | COMPILE | 0.101136 | 0.371896 | 0.372368 | — | — | — |
| is_sequence.test | COMPILE | 0.114167 | 0.497512 | 0.455661 | — | — | — |
| iterator_tags.test | COMPILE | 0.105894 | 0.433584 | 0.377775 | — | — | — |
| joint_view.test | COMPILE | 0.138936 | 0.549100 | 0.497885 | — | — | — |
| lambda.test | COMPILE | 0.130054 | 0.491163 | 0.466495 | — | — | — |
| lambda_args.test | COMPILE | 0.123645 | 0.453226 | 0.460204 | — | — | — |
| list.test | COMPILE | 0.125882 | 0.475602 | 0.446388 | — | — | — |
| list_c.test | COMPILE | 0.126308 | 0.513747 | 0.469819 | — | — | — |
| logical.test | COMPILE | 0.099924 | 0.411029 | 0.366306 | — | — | — |
| lower_bound.test | COMPILE | 0.127623 | 0.526218 | 0.482295 | — | — | — |
| map.test | COMPILE | 0.153838 | 0.643403 | 0.600136 | — | — | — |
| max_element.test | COMPILE | 0.124509 | 0.456856 | 0.456724 | — | — | — |
| min_max.test | COMPILE | 0.105710 | 0.405811 | 0.382789 | — | — | — |
| multiset.test | COMPILE | 0.136073 | 0.525707 | 0.484585 | — | — | — |
| next.test | COMPILE | 0.097238 | 0.393866 | 0.388686 | — | — | — |
| no_has_xxx.test | COMPILE | 0.108445 | 0.414306 | 0.417794 | — | — | — |
| numeric_ops.test | COMPILE | 0.118640 | 0.468217 | 0.444312 | — | — | — |
| pair_view.test | COMPILE | 0.137796 | 0.528868 | 0.512143 | — | — | — |
| partition.test | COMPILE | 0.147508 | 0.560027 | 0.541343 | — | — | — |
| pop_front.test | COMPILE | 0.123181 | 0.469970 | 0.443465 | — | — | — |
| push_back.test | COMPILE | 0.105141 | 0.399617 | 0.371282 | — | — | — |
| push_front.test | COMPILE | 0.121374 | 0.509964 | 0.419851 | — | — | — |
| quote.test | COMPILE | 0.101673 | 0.389648 | 0.338112 | — | — | — |
| range_c.test | COMPILE | 0.130719 | 0.491761 | 0.430589 | — | — | — |
| remove.test | COMPILE | 0.136048 | 0.509741 | 0.450101 | — | — | — |
| remove_if.test | COMPILE | 0.139622 | 0.549057 | 0.485012 | — | — | — |
| replace.test | COMPILE | 0.149980 | 0.599489 | 0.500702 | — | — | — |
| replace_if.test | COMPILE | 0.150805 | 0.608382 | 0.507211 | — | — | — |
| reverse.test | COMPILE | 0.143656 | 0.578918 | 0.477631 | — | — | — |
| same_as.test | COMPILE | 0.109914 | 0.423385 | 0.368798 | — | — | — |
| set.test | COMPILE | 0.185318 | 0.743599 | 0.730078 | — | — | — |
| set_c.test | COMPILE | 0.143937 | 0.493864 | 0.460056 | — | — | — |
| single_view.test | COMPILE | 0.131245 | 0.469257 | 0.410337 | — | — | — |
| size.test | COMPILE | 0.120503 | 0.458530 | 0.404058 | — | — | — |
| size_t.test | RUN | 0.106272 | 0.380612 | 0.393600 | 0.001203 | 0.004193 | 0.002313 |
| sizeof.test | COMPILE | 0.105086 | 0.360741 | 0.340451 | — | — | — |
| sort.test | COMPILE | 0.163997 | 0.612429 | 0.602937 | — | — | — |
| stable_partition.test | COMPILE | 0.154424 | 0.583433 | 0.575872 | — | — | — |
| transform.test | COMPILE | 0.160741 | 0.639979 | 0.613719 | — | — | — |
| transform_view.test | COMPILE | 0.132465 | 0.501045 | 0.485692 | — | — | — |
| unique.test | COMPILE | 0.136262 | 0.511187 | 0.484720 | — | — | — |
| unpack_args.test | COMPILE | 0.126379 | 0.481820 | 0.433315 | — | — | — |
| upper_bound.test | COMPILE | 0.134010 | 0.472481 | 0.441180 | — | — | — |
| vector.test | COMPILE | 0.154768 | 0.575075 | 0.557030 | — | — | — |
| vector_c.test | COMPILE | 0.134522 | 0.480271 | 0.451089 | — | — | — |
| zip_view.test | COMPILE | 0.185387 | 0.719553 | 0.695042 | — | — | — |
| string.test | RUN | 0.295333 | 1.434443 | 1.068487 | 0.000897 | 0.002562 | 0.001189 |
| issue_69.test | RUN | 0.010213 | 0.057223 | 0.066947 | 0.000394 | 0.000871 | 0.004008 |
| issue_84.test | RUN | 0.031117 | 0.101168 | 0.092006 | 0.000391 | 0.000917 | 0.001595 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.041× | 1.056×, 1.026× | 1.033× |
| clang | 1.111× | 1.132×, 1.089× | 1.032× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| bool.test | 10 | 0.000832s | 0.000879s | 0.000835s | byte equality observed |
| char.test | 10 | 0.000861s | 0.000859s | 0.000845s | byte equality observed |
| char_unsigned.test | 10 | 0.000854s | 0.000874s | 0.000857s | byte equality observed |
| for_each.test | 10 | 0.000854s | 0.000881s | 0.000870s | byte equality observed |
| int.test | 10 | 0.000867s | 0.000903s | 0.000821s | byte equality observed |
| integral_c.test | 10 | 0.000845s | 0.000926s | 0.000827s | byte equality observed |
| integral_c_unsigned.test | 10 | 0.000840s | 0.000933s | 0.000839s | byte equality observed |
| issue_69.test | 10 | 0.000397s | 0.000435s | 0.000802s | byte equality observed |
| issue_84.test | 10 | 0.000383s | 0.000420s | 0.000784s | byte equality observed |
| size_t.test | 10 | 0.000829s | 0.000902s | 0.000814s | byte equality observed |
| string.test | 10 | 0.000840s | 0.000922s | 0.000829s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
