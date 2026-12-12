# libs/mpl/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| increased_arity.test | COMPILE | 0.489751 | 1.378952 | 1.491491 | — | — | — |
| largest_int.test | COMPILE | 0.176352 | 0.394372 | 0.538166 | — | — | — |
| msvc_is_class.test | COMPILE | 0.020190 | 0.047425 | 0.056117 | — | — | — |
| template_arity.test | COMPILE | 0.168932 | 0.380236 | 0.550800 | — | — | — |
| is_seq.test | COMPILE | 0.006732 | 0.017404 | 0.028413 | — | — | — |
| token_equal.test | COMPILE | 0.006525 | 0.018236 | 0.032411 | — | — | — |
| advance.test | COMPILE | 0.186701 | 0.410684 | 0.614879 | — | — | — |
| always.test | COMPILE | 0.190623 | 0.442891 | 0.642101 | — | — | — |
| apply.test | COMPILE | 0.203745 | 0.464194 | 0.655734 | — | — | — |
| apply_wrap.test | COMPILE | 0.174595 | 0.398956 | 0.578831 | — | — | — |
| arithmetic.test | COMPILE | 0.190257 | 0.442034 | 0.645902 | — | — | — |
| as_sequence.test | COMPILE | 0.205448 | 0.484395 | 0.657074 | — | — | — |
| assert.test | COMPILE | 0.047812 | 0.101484 | 0.120080 | — | — | — |
| at.test | COMPILE | 0.199975 | 0.470181 | 0.663864 | — | — | — |
| back.test | COMPILE | 0.193561 | 0.454936 | 0.648034 | — | — | — |
| bind.test | COMPILE | 0.187961 | 0.431061 | 0.633841 | — | — | — |
| bitwise.test | COMPILE | 0.189904 | 0.453876 | 0.650646 | — | — | — |
| bool.test | RUN | 0.171835 | 0.386571 | 0.565503 | 0.001730 | 0.002007 | 0.001953 |
| comparison.test | COMPILE | 0.186835 | 0.432614 | 0.621557 | — | — | — |
| contains.test | COMPILE | 0.225968 | 0.533111 | 0.755307 | — | — | — |
| copy.test | COMPILE | 0.271711 | 0.651758 | 0.917978 | — | — | — |
| copy_if.test | COMPILE | 0.238619 | 0.572468 | 0.818866 | — | — | — |
| count.test | COMPILE | 0.229483 | 0.517402 | 0.797296 | — | — | — |
| count_if.test | COMPILE | 0.242957 | 0.549964 | 0.800645 | — | — | — |
| deque.test | COMPILE | 0.229983 | 0.556247 | 0.766251 | — | — | — |
| distance.test | COMPILE | 0.211828 | 0.493190 | 0.703712 | — | — | — |
| empty.test | COMPILE | 0.184965 | 0.436874 | 0.662505 | — | — | — |
| equal.test | COMPILE | 0.219374 | 0.491643 | 0.727667 | — | — | — |
| erase.test | COMPILE | 0.248997 | 0.599455 | 0.850632 | — | — | — |
| erase_range.test | COMPILE | 0.234929 | 0.572889 | 0.786618 | — | — | — |
| eval_if.test | COMPILE | 0.179369 | 0.401468 | 0.610237 | — | — | — |
| filter_view.test | COMPILE | 0.239076 | 0.556594 | 0.779961 | — | — | — |
| find.test | COMPILE | 0.230321 | 0.550737 | 0.753783 | — | — | — |
| find_if.test | COMPILE | 0.238700 | 0.549389 | 0.797255 | — | — | — |
| fold.test | COMPILE | 0.246734 | 0.589491 | 0.832239 | — | — | — |
| for_each.test | RUN | 0.358213 | 0.837896 | 1.290476 | 0.001750 | 0.002014 | 0.001988 |
| front.test | COMPILE | 0.196713 | 0.476626 | 0.650747 | — | — | — |
| get_tag_def.test | COMPILE | 0.176844 | 0.388890 | 0.578474 | — | — | — |
| has_xxx.test | COMPILE | 0.198770 | 0.433395 | 0.653278 | — | — | — |
| identity.test | COMPILE | 0.198532 | 0.448536 | 0.653148 | — | — | — |
| if.test | COMPILE | 0.171966 | 0.405543 | 0.590449 | — | — | — |
| index_of.test | COMPILE | 0.228257 | 0.501532 | 0.710965 | — | — | — |
| inherit.test | COMPILE | 0.182024 | 0.400696 | 0.600553 | — | — | — |
| insert.test | COMPILE | 0.260828 | 0.605444 | 0.861984 | — | — | — |
| insert_range.test | COMPILE | 0.351258 | 0.831836 | 1.237108 | — | — | — |
| int.test | RUN | 0.188352 | 0.453627 | 0.633432 | 0.001757 | 0.002083 | 0.001984 |
| char.test | RUN | 0.185453 | 0.461245 | 0.624350 | 0.001807 | 0.002006 | 0.001659 |
| char_unsigned.test | RUN | 0.188267 | 0.456627 | 0.655232 | 0.001553 | 0.001974 | 0.002006 |
| integral_c.test | RUN | 0.209703 | 0.568871 | 0.788119 | 0.001882 | 0.001822 | 0.001798 |
| integral_c_unsigned.test | RUN | 0.202109 | 0.579050 | 0.736108 | 0.001925 | 0.001792 | 0.001860 |
| is_placeholder.test | COMPILE | 0.175637 | 0.410306 | 0.590067 | — | — | — |
| is_sequence.test | COMPILE | 0.209032 | 0.495039 | 0.702513 | — | — | — |
| iterator_tags.test | COMPILE | 0.183754 | 0.423475 | 0.611541 | — | — | — |
| joint_view.test | COMPILE | 0.236608 | 0.544156 | 0.763768 | — | — | — |
| lambda.test | COMPILE | 0.220014 | 0.504956 | 0.735634 | — | — | — |
| lambda_args.test | COMPILE | 0.213325 | 0.500154 | 0.757798 | — | — | — |
| list.test | COMPILE | 0.219395 | 0.513860 | 0.701307 | — | — | — |
| list_c.test | COMPILE | 0.216824 | 0.512356 | 0.731590 | — | — | — |
| logical.test | COMPILE | 0.180036 | 0.405054 | 0.590297 | — | — | — |
| lower_bound.test | COMPILE | 0.222373 | 0.513022 | 0.739240 | — | — | — |
| map.test | COMPILE | 0.265448 | 0.645873 | 0.923831 | — | — | — |
| max_element.test | COMPILE | 0.211731 | 0.495939 | 0.721790 | — | — | — |
| min_max.test | COMPILE | 0.186551 | 0.440314 | 0.632469 | — | — | — |
| multiset.test | COMPILE | 0.232585 | 0.560198 | 0.788002 | — | — | — |
| next.test | COMPILE | 0.178875 | 0.390829 | 0.594461 | — | — | — |
| no_has_xxx.test | COMPILE | 0.189675 | 0.447375 | 0.651351 | — | — | — |
| numeric_ops.test | COMPILE | 0.209614 | 0.501192 | 0.705413 | — | — | — |
| pair_view.test | COMPILE | 0.235684 | 0.549161 | 0.773155 | — | — | — |
| partition.test | COMPILE | 0.256616 | 0.617768 | 0.859323 | — | — | — |
| pop_front.test | COMPILE | 0.207978 | 0.509061 | 0.711136 | — | — | — |
| push_back.test | COMPILE | 0.180758 | 0.433236 | 0.612688 | — | — | — |
| push_front.test | COMPILE | 0.216349 | 0.503670 | 0.706776 | — | — | — |
| quote.test | COMPILE | 0.177181 | 0.399965 | 0.555707 | — | — | — |
| range_c.test | COMPILE | 0.222055 | 0.553151 | 0.753831 | — | — | — |
| remove.test | COMPILE | 0.232077 | 0.571300 | 0.780929 | — | — | — |
| remove_if.test | COMPILE | 0.242606 | 0.583409 | 0.797676 | — | — | — |
| replace.test | COMPILE | 0.256926 | 0.632331 | 0.867860 | — | — | — |
| replace_if.test | COMPILE | 0.259807 | 0.634377 | 0.878965 | — | — | — |
| reverse.test | COMPILE | 0.250913 | 0.585049 | 0.817200 | — | — | — |
| same_as.test | COMPILE | 0.194207 | 0.430389 | 0.623011 | — | — | — |
| set.test | COMPILE | 0.329738 | 0.842488 | 1.214341 | — | — | — |
| set_c.test | COMPILE | 0.245334 | 0.568186 | 0.844099 | — | — | — |
| single_view.test | COMPILE | 0.217759 | 0.523521 | 0.739132 | — | — | — |
| size.test | COMPILE | 0.213047 | 0.501710 | 0.705984 | — | — | — |
| size_t.test | RUN | 0.184023 | 0.464762 | 0.640209 | 0.001755 | 0.001927 | 0.002150 |
| sizeof.test | COMPILE | 0.173814 | 0.409431 | 0.560272 | — | — | — |
| sort.test | COMPILE | 0.274577 | 0.660858 | 0.930014 | — | — | — |
| stable_partition.test | COMPILE | 0.260476 | 0.634366 | 0.834756 | — | — | — |
| transform.test | COMPILE | 0.274456 | 0.666625 | 0.955684 | — | — | — |
| transform_view.test | COMPILE | 0.222691 | 0.551924 | 0.755088 | — | — | — |
| unique.test | COMPILE | 0.239579 | 0.560419 | 0.791626 | — | — | — |
| unpack_args.test | COMPILE | 0.220085 | 0.532445 | 0.729747 | — | — | — |
| upper_bound.test | COMPILE | 0.222667 | 0.519361 | 0.734547 | — | — | — |
| vector.test | COMPILE | 0.257046 | 0.641575 | 0.886963 | — | — | — |
| vector_c.test | COMPILE | 0.225905 | 0.505731 | 0.791432 | — | — | — |
| zip_view.test | COMPILE | 0.318063 | 0.779444 | 1.031043 | — | — | — |
| string.test | RUN | 0.471615 | 1.425920 | 1.436499 | 0.001489 | 0.001629 | 0.001505 |
| issue_69.test | RUN | 0.023824 | 0.058809 | 0.067440 | 0.000570 | 0.000894 | 0.002012 |
| issue_84.test | RUN | 0.055429 | 0.125289 | 0.125158 | 0.000627 | 0.000718 | 0.001419 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.993× | 1.006×, 0.980× | 0.987× |
| clang | 1.105× | 1.095×, 1.115× | 0.977× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| bool.test | 10 | 0.001205s | 0.001228s | 0.001189s | byte equality observed |
| char.test | 10 | 0.001245s | 0.001245s | 0.001189s | byte equality observed |
| char_unsigned.test | 10 | 0.001230s | 0.001193s | 0.001218s | byte equality observed |
| for_each.test | 10 | 0.001201s | 0.001218s | 0.001254s | byte equality observed |
| int.test | 10 | 0.001177s | 0.001169s | 0.001200s | byte equality observed |
| integral_c.test | 10 | 0.001190s | 0.001216s | 0.001203s | byte equality observed |
| integral_c_unsigned.test | 10 | 0.001208s | 0.001241s | 0.001230s | byte equality observed |
| issue_69.test | 10 | 0.000578s | 0.000571s | 0.001153s | byte equality observed |
| issue_84.test | 10 | 0.000591s | 0.000557s | 0.001159s | byte equality observed |
| size_t.test | 10 | 0.001179s | 0.001189s | 0.001182s | byte equality observed |
| string.test | 10 | 0.001152s | 0.001166s | 0.001194s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
