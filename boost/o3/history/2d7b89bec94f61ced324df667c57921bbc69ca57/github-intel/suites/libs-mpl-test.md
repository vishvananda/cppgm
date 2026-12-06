# libs/mpl/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| increased_arity.test | COMPILE | 0.298309 | 0.843437 | 0.810455 | — | — | — |
| largest_int.test | COMPILE | 0.098318 | 0.247677 | 0.279876 | — | — | — |
| msvc_is_class.test | COMPILE | 0.011486 | 0.029542 | 0.034966 | — | — | — |
| template_arity.test | COMPILE | 0.093653 | 0.244467 | 0.279416 | — | — | — |
| is_seq.test | COMPILE | 0.004214 | 0.010052 | 0.022773 | — | — | — |
| token_equal.test | COMPILE | 0.004370 | 0.010534 | 0.022179 | — | — | — |
| advance.test | COMPILE | 0.106378 | 0.266684 | 0.321661 | — | — | — |
| always.test | COMPILE | 0.112079 | 0.274157 | 0.330924 | — | — | — |
| apply.test | COMPILE | 0.114726 | 0.281469 | 0.340901 | — | — | — |
| apply_wrap.test | COMPILE | 0.101389 | 0.246513 | 0.298740 | — | — | — |
| arithmetic.test | COMPILE | 0.109687 | 0.278625 | 0.329185 | — | — | — |
| as_sequence.test | COMPILE | 0.117972 | 0.302968 | 0.335587 | — | — | — |
| assert.test | COMPILE | 0.027299 | 0.055373 | 0.065042 | — | — | — |
| at.test | COMPILE | 0.117265 | 0.294718 | 0.345446 | — | — | — |
| back.test | COMPILE | 0.112429 | 0.284432 | 0.330456 | — | — | — |
| bind.test | COMPILE | 0.107171 | 0.271710 | 0.323669 | — | — | — |
| bitwise.test | COMPILE | 0.111616 | 0.277421 | 0.322178 | — | — | — |
| bool.test | RUN | 0.103466 | 0.241223 | 0.292422 | 0.001151 | 0.001340 | 0.001070 |
| comparison.test | COMPILE | 0.108979 | 0.273862 | 0.324586 | — | — | — |
| contains.test | COMPILE | 0.131664 | 0.332447 | 0.397756 | — | — | — |
| copy.test | COMPILE | 0.157399 | 0.395775 | 0.469805 | — | — | — |
| copy_if.test | COMPILE | 0.138880 | 0.355103 | 0.425449 | — | — | — |
| count.test | COMPILE | 0.135252 | 0.327224 | 0.407477 | — | — | — |
| count_if.test | COMPILE | 0.138131 | 0.344182 | 0.417895 | — | — | — |
| deque.test | COMPILE | 0.136796 | 0.334263 | 0.400689 | — | — | — |
| distance.test | COMPILE | 0.126671 | 0.302791 | 0.366502 | — | — | — |
| empty.test | COMPILE | 0.110035 | 0.270491 | 0.324841 | — | — | — |
| equal.test | COMPILE | 0.129673 | 0.316070 | 0.372268 | — | — | — |
| erase.test | COMPILE | 0.144990 | 0.362739 | 0.434332 | — | — | — |
| erase_range.test | COMPILE | 0.137210 | 0.348958 | 0.420847 | — | — | — |
| eval_if.test | COMPILE | 0.104313 | 0.246427 | 0.308751 | — | — | — |
| filter_view.test | COMPILE | 0.142550 | 0.343694 | 0.409492 | — | — | — |
| find.test | COMPILE | 0.134164 | 0.332511 | 0.401471 | — | — | — |
| find_if.test | COMPILE | 0.140048 | 0.342866 | 0.416063 | — | — | — |
| fold.test | COMPILE | 0.145256 | 0.359200 | 0.437773 | — | — | — |
| for_each.test | RUN | 0.206410 | 0.523110 | 0.668633 | 0.001243 | 0.001335 | 0.001326 |
| front.test | COMPILE | 0.114466 | 0.281874 | 0.337728 | — | — | — |
| get_tag_def.test | COMPILE | 0.101346 | 0.249523 | 0.294993 | — | — | — |
| has_xxx.test | COMPILE | 0.105356 | 0.256885 | 0.331279 | — | — | — |
| identity.test | COMPILE | 0.114822 | 0.278310 | 0.328777 | — | — | — |
| if.test | COMPILE | 0.099290 | 0.235424 | 0.292914 | — | — | — |
| index_of.test | COMPILE | 0.126261 | 0.314672 | 0.368449 | — | — | — |
| inherit.test | COMPILE | 0.105357 | 0.248533 | 0.301540 | — | — | — |
| insert.test | COMPILE | 0.149715 | 0.377232 | 0.448127 | — | — | — |
| insert_range.test | COMPILE | 0.203127 | 0.508316 | 0.644075 | — | — | — |
| int.test | RUN | 0.104187 | 0.267491 | 0.325033 | 0.001294 | 0.001238 | 0.001136 |
| char.test | RUN | 0.107593 | 0.279891 | 0.320646 | 0.001122 | 0.001227 | 0.001076 |
| char_unsigned.test | RUN | 0.110221 | 0.271832 | 0.320466 | 0.001175 | 0.001280 | 0.001394 |
| integral_c.test | RUN | 0.123359 | 0.351128 | 0.404136 | 0.001393 | 0.001300 | 0.001442 |
| integral_c_unsigned.test | RUN | 0.120964 | 0.355799 | 0.395725 | 0.001303 | 0.001207 | 0.001360 |
| is_placeholder.test | COMPILE | 0.096904 | 0.241949 | 0.301186 | — | — | — |
| is_sequence.test | COMPILE | 0.123867 | 0.292873 | 0.358246 | — | — | — |
| iterator_tags.test | COMPILE | 0.104037 | 0.250822 | 0.308502 | — | — | — |
| joint_view.test | COMPILE | 0.135178 | 0.341904 | 0.413099 | — | — | — |
| lambda.test | COMPILE | 0.127206 | 0.315858 | 0.382175 | — | — | — |
| lambda_args.test | COMPILE | 0.119865 | 0.298871 | 0.376911 | — | — | — |
| list.test | COMPILE | 0.122022 | 0.313026 | 0.380223 | — | — | — |
| list_c.test | COMPILE | 0.123991 | 0.308150 | 0.383171 | — | — | — |
| logical.test | COMPILE | 0.102339 | 0.243344 | 0.310864 | — | — | — |
| lower_bound.test | COMPILE | 0.131964 | 0.321511 | 0.384030 | — | — | — |
| map.test | COMPILE | 0.156340 | 0.396812 | 0.488874 | — | — | — |
| max_element.test | COMPILE | 0.126185 | 0.294285 | 0.364525 | — | — | — |
| min_max.test | COMPILE | 0.104304 | 0.262947 | 0.316764 | — | — | — |
| multiset.test | COMPILE | 0.136184 | 0.347058 | 0.396873 | — | — | — |
| next.test | COMPILE | 0.100239 | 0.248876 | 0.298621 | — | — | — |
| no_has_xxx.test | COMPILE | 0.108818 | 0.261230 | 0.325854 | — | — | — |
| numeric_ops.test | COMPILE | 0.121527 | 0.316876 | 0.358356 | — | — | — |
| pair_view.test | COMPILE | 0.138973 | 0.347324 | 0.402847 | — | — | — |
| partition.test | COMPILE | 0.150857 | 0.375300 | 0.451540 | — | — | — |
| pop_front.test | COMPILE | 0.121111 | 0.303763 | 0.359085 | — | — | — |
| push_back.test | COMPILE | 0.106575 | 0.255116 | 0.315131 | — | — | — |
| push_front.test | COMPILE | 0.124065 | 0.329064 | 0.362824 | — | — | — |
| quote.test | COMPILE | 0.102307 | 0.246509 | 0.299208 | — | — | — |
| range_c.test | COMPILE | 0.130348 | 0.327276 | 0.377570 | — | — | — |
| remove.test | COMPILE | 0.137201 | 0.339858 | 0.403349 | — | — | — |
| remove_if.test | COMPILE | 0.139215 | 0.365143 | 0.413847 | — | — | — |
| replace.test | COMPILE | 0.148064 | 0.388473 | 0.444888 | — | — | — |
| replace_if.test | COMPILE | 0.154455 | 0.391298 | 0.456003 | — | — | — |
| reverse.test | COMPILE | 0.140722 | 0.363170 | 0.426028 | — | — | — |
| same_as.test | COMPILE | 0.108760 | 0.268014 | 0.321856 | — | — | — |
| set.test | COMPILE | 0.191253 | 0.512884 | 0.637691 | — | — | — |
| set_c.test | COMPILE | 0.140631 | 0.347643 | 0.433093 | — | — | — |
| single_view.test | COMPILE | 0.127283 | 0.324590 | 0.375826 | — | — | — |
| size.test | COMPILE | 0.123364 | 0.303198 | 0.353400 | — | — | — |
| size_t.test | RUN | 0.107844 | 0.290434 | 0.330213 | 0.001180 | 0.001284 | 0.001232 |
| sizeof.test | COMPILE | 0.099264 | 0.242730 | 0.293008 | — | — | — |
| sort.test | COMPILE | 0.158529 | 0.400590 | 0.474032 | — | — | — |
| stable_partition.test | COMPILE | 0.154259 | 0.383969 | 0.446513 | — | — | — |
| transform.test | COMPILE | 0.158237 | 0.405840 | 0.493727 | — | — | — |
| transform_view.test | COMPILE | 0.129376 | 0.328376 | 0.387457 | — | — | — |
| unique.test | COMPILE | 0.136615 | 0.346453 | 0.404072 | — | — | — |
| unpack_args.test | COMPILE | 0.123350 | 0.317477 | 0.375762 | — | — | — |
| upper_bound.test | COMPILE | 0.131194 | 0.313941 | 0.373001 | — | — | — |
| vector.test | COMPILE | 0.147492 | 0.385113 | 0.457414 | — | — | — |
| vector_c.test | COMPILE | 0.125368 | 0.312031 | 0.389795 | — | — | — |
| zip_view.test | COMPILE | 0.181656 | 0.474626 | 0.569349 | — | — | — |
| string.test | RUN | 0.292600 | 0.961101 | 0.823112 | 0.000931 | 0.000936 | 0.000954 |
| issue_69.test | RUN | 0.012696 | 0.036029 | 0.039146 | 0.000455 | 0.000526 | 0.001173 |
| issue_84.test | RUN | 0.024401 | 0.068825 | 0.070055 | 0.000380 | 0.000378 | 0.000909 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.987× | 0.982×, 0.991× | 1.018× |
| clang | 1.107× | 1.114×, 1.100× | 1.010× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| bool.test | 10 | 0.000820s | 0.000804s | 0.000830s | byte equality observed |
| char.test | 10 | 0.000840s | 0.000802s | 0.000835s | byte equality observed |
| char_unsigned.test | 10 | 0.000834s | 0.000813s | 0.000848s | byte equality observed |
| for_each.test | 10 | 0.000831s | 0.000844s | 0.000847s | byte equality observed |
| int.test | 10 | 0.000821s | 0.000841s | 0.000827s | byte equality observed |
| integral_c.test | 10 | 0.000837s | 0.000834s | 0.000821s | byte equality observed |
| integral_c_unsigned.test | 10 | 0.000826s | 0.000827s | 0.000816s | byte equality observed |
| issue_69.test | 10 | 0.000371s | 0.000384s | 0.000797s | byte equality observed |
| issue_84.test | 10 | 0.000370s | 0.000385s | 0.000801s | byte equality observed |
| size_t.test | 10 | 0.000823s | 0.000808s | 0.000806s | byte equality observed |
| string.test | 10 | 0.000849s | 0.000837s | 0.000850s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
