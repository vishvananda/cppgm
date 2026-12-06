# libs/mpl/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| increased_arity.test | COMPILE | 0.272661 | 0.783676 | 0.705276 | — | — | — |
| largest_int.test | COMPILE | 0.103835 | 0.223519 | 0.232561 | — | — | — |
| msvc_is_class.test | COMPILE | 0.014194 | 0.031728 | 0.030849 | — | — | — |
| template_arity.test | COMPILE | 0.103374 | 0.219228 | 0.240400 | — | — | — |
| is_seq.test | COMPILE | 0.004878 | 0.012141 | 0.022437 | — | — | — |
| token_equal.test | COMPILE | 0.004610 | 0.012203 | 0.022621 | — | — | — |
| advance.test | COMPILE | 0.118899 | 0.250089 | 0.282860 | — | — | — |
| always.test | COMPILE | 0.124015 | 0.251944 | 0.291327 | — | — | — |
| apply.test | COMPILE | 0.128880 | 0.258703 | 0.292892 | — | — | — |
| apply_wrap.test | COMPILE | 0.111138 | 0.225754 | 0.262774 | — | — | — |
| arithmetic.test | COMPILE | 0.118937 | 0.254992 | 0.290104 | — | — | — |
| as_sequence.test | COMPILE | 0.127984 | 0.275434 | 0.286997 | — | — | — |
| assert.test | COMPILE | 0.030725 | 0.057903 | 0.062494 | — | — | — |
| at.test | COMPILE | 0.122393 | 0.267939 | 0.309790 | — | — | — |
| back.test | COMPILE | 0.113628 | 0.257354 | 0.290175 | — | — | — |
| bind.test | COMPILE | 0.110945 | 0.246312 | 0.284492 | — | — | — |
| bitwise.test | COMPILE | 0.112432 | 0.254320 | 0.288867 | — | — | — |
| bool.test | RUN | 0.103486 | 0.225725 | 0.262346 | 0.001533 | 0.001666 | 0.001450 |
| comparison.test | COMPILE | 0.109148 | 0.279003 | 0.283335 | — | — | — |
| contains.test | COMPILE | 0.129679 | 0.337185 | 0.340881 | — | — | — |
| copy.test | COMPILE | 0.159662 | 0.394426 | 0.407070 | — | — | — |
| copy_if.test | COMPILE | 0.141016 | 0.316100 | 0.363018 | — | — | — |
| count.test | COMPILE | 0.137392 | 0.295869 | 0.341984 | — | — | — |
| count_if.test | COMPILE | 0.143594 | 0.317334 | 0.357638 | — | — | — |
| deque.test | COMPILE | 0.136698 | 0.306703 | 0.338434 | — | — | — |
| distance.test | COMPILE | 0.126722 | 0.277042 | 0.310165 | — | — | — |
| empty.test | COMPILE | 0.111388 | 0.249826 | 0.270881 | — | — | — |
| equal.test | COMPILE | 0.137662 | 0.283430 | 0.327559 | — | — | — |
| erase.test | COMPILE | 0.163978 | 0.333981 | 0.385831 | — | — | — |
| erase_range.test | COMPILE | 0.149078 | 0.313300 | 0.352472 | — | — | — |
| eval_if.test | COMPILE | 0.111282 | 0.228779 | 0.263747 | — | — | — |
| filter_view.test | COMPILE | 0.153569 | 0.317410 | 0.358668 | — | — | — |
| find.test | COMPILE | 0.145636 | 0.311268 | 0.340150 | — | — | — |
| find_if.test | COMPILE | 0.151838 | 0.308329 | 0.354834 | — | — | — |
| fold.test | COMPILE | 0.153693 | 0.320087 | 0.373968 | — | — | — |
| for_each.test | RUN | 0.222172 | 0.468318 | 0.576016 | 0.001752 | 0.001604 | 0.001601 |
| front.test | COMPILE | 0.121675 | 0.256548 | 0.284936 | — | — | — |
| get_tag_def.test | COMPILE | 0.107819 | 0.229564 | 0.252616 | — | — | — |
| has_xxx.test | COMPILE | 0.117095 | 0.235898 | 0.286296 | — | — | — |
| identity.test | COMPILE | 0.123341 | 0.257991 | 0.283224 | — | — | — |
| if.test | COMPILE | 0.112810 | 0.223889 | 0.261370 | — | — | — |
| index_of.test | COMPILE | 0.135674 | 0.300915 | 0.326121 | — | — | — |
| inherit.test | COMPILE | 0.112367 | 0.233770 | 0.265395 | — | — | — |
| insert.test | COMPILE | 0.157001 | 0.344590 | 0.380559 | — | — | — |
| insert_range.test | COMPILE | 0.204633 | 0.455618 | 0.556111 | — | — | — |
| int.test | RUN | 0.108717 | 0.256576 | 0.283070 | 0.001802 | 0.001622 | 0.001534 |
| char.test | RUN | 0.111947 | 0.260587 | 0.287374 | 0.001504 | 0.001634 | 0.001306 |
| char_unsigned.test | RUN | 0.108786 | 0.253111 | 0.282046 | 0.001439 | 0.001864 | 0.001499 |
| integral_c.test | RUN | 0.122041 | 0.325436 | 0.338326 | 0.001816 | 0.001677 | 0.001592 |
| integral_c_unsigned.test | RUN | 0.120634 | 0.323467 | 0.327838 | 0.001508 | 0.001673 | 0.001422 |
| is_placeholder.test | COMPILE | 0.108001 | 0.227034 | 0.252314 | — | — | — |
| is_sequence.test | COMPILE | 0.129197 | 0.276931 | 0.299711 | — | — | — |
| iterator_tags.test | COMPILE | 0.110551 | 0.237754 | 0.252014 | — | — | — |
| joint_view.test | COMPILE | 0.137560 | 0.312080 | 0.345089 | — | — | — |
| lambda.test | COMPILE | 0.131834 | 0.293411 | 0.308864 | — | — | — |
| lambda_args.test | COMPILE | 0.124373 | 0.268741 | 0.325429 | — | — | — |
| list.test | COMPILE | 0.129669 | 0.289584 | 0.318992 | — | — | — |
| list_c.test | COMPILE | 0.132079 | 0.287390 | 0.330062 | — | — | — |
| logical.test | COMPILE | 0.108040 | 0.230250 | 0.255427 | — | — | — |
| lower_bound.test | COMPILE | 0.137941 | 0.289210 | 0.323673 | — | — | — |
| map.test | COMPILE | 0.160148 | 0.362806 | 0.399321 | — | — | — |
| max_element.test | COMPILE | 0.130479 | 0.284228 | 0.309377 | — | — | — |
| min_max.test | COMPILE | 0.112560 | 0.241852 | 0.258502 | — | — | — |
| multiset.test | COMPILE | 0.142049 | 0.312749 | 0.337658 | — | — | — |
| next.test | COMPILE | 0.109677 | 0.230136 | 0.249098 | — | — | — |
| no_has_xxx.test | COMPILE | 0.120299 | 0.240824 | 0.277700 | — | — | — |
| numeric_ops.test | COMPILE | 0.130304 | 0.278572 | 0.305808 | — | — | — |
| pair_view.test | COMPILE | 0.140196 | 0.317520 | 0.350055 | — | — | — |
| partition.test | COMPILE | 0.156975 | 0.343995 | 0.395167 | — | — | — |
| pop_front.test | COMPILE | 0.132506 | 0.271160 | 0.316260 | — | — | — |
| push_back.test | COMPILE | 0.108244 | 0.239847 | 0.270870 | — | — | — |
| push_front.test | COMPILE | 0.133180 | 0.275237 | 0.323283 | — | — | — |
| quote.test | COMPILE | 0.110480 | 0.221676 | 0.266293 | — | — | — |
| range_c.test | COMPILE | 0.136347 | 0.298849 | 0.334110 | — | — | — |
| remove.test | COMPILE | 0.140528 | 0.314258 | 0.345559 | — | — | — |
| remove_if.test | COMPILE | 0.145414 | 0.315711 | 0.360469 | — | — | — |
| replace.test | COMPILE | 0.152327 | 0.346776 | 0.386434 | — | — | — |
| replace_if.test | COMPILE | 0.149082 | 0.353028 | 0.400678 | — | — | — |
| reverse.test | COMPILE | 0.145716 | 0.330409 | 0.368719 | — | — | — |
| same_as.test | COMPILE | 0.112343 | 0.233160 | 0.289012 | — | — | — |
| set.test | COMPILE | 0.188408 | 0.439067 | 0.540895 | — | — | — |
| set_c.test | COMPILE | 0.141765 | 0.314686 | 0.379063 | — | — | — |
| single_view.test | COMPILE | 0.128996 | 0.286775 | 0.338214 | — | — | — |
| size.test | COMPILE | 0.123611 | 0.266880 | 0.307786 | — | — | — |
| size_t.test | RUN | 0.109292 | 0.247236 | 0.272418 | 0.001551 | 0.001750 | 0.001576 |
| sizeof.test | COMPILE | 0.101503 | 0.220660 | 0.247281 | — | — | — |
| sort.test | COMPILE | 0.158956 | 0.360899 | 0.397511 | — | — | — |
| stable_partition.test | COMPILE | 0.150183 | 0.338159 | 0.385819 | — | — | — |
| transform.test | COMPILE | 0.153040 | 0.362997 | 0.412551 | — | — | — |
| transform_view.test | COMPILE | 0.131358 | 0.291788 | 0.320060 | — | — | — |
| unique.test | COMPILE | 0.141054 | 0.316948 | 0.341739 | — | — | — |
| unpack_args.test | COMPILE | 0.130237 | 0.294208 | 0.320446 | — | — | — |
| upper_bound.test | COMPILE | 0.137220 | 0.285583 | 0.326100 | — | — | — |
| vector.test | COMPILE | 0.160111 | 0.340200 | 0.385378 | — | — | — |
| vector_c.test | COMPILE | 0.136699 | 0.288805 | 0.351568 | — | — | — |
| zip_view.test | COMPILE | 0.193289 | 0.434016 | 0.487363 | — | — | — |
| string.test | RUN | 0.282251 | 0.895596 | 0.795872 | 0.001405 | 0.001211 | 0.001157 |
| issue_69.test | RUN | 0.015733 | 0.037262 | 0.042056 | 0.000665 | 0.000725 | 0.001393 |
| issue_84.test | RUN | 0.031386 | 0.072881 | 0.068497 | 0.000672 | 0.000523 | 0.002982 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.981× | 0.980×, 0.982× | 1.000× |
| clang | 1.092× | 1.075×, 1.110× | 0.988× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| bool.test | 10 | 0.000978s | 0.000913s | 0.000997s | byte equality observed |
| char.test | 10 | 0.000985s | 0.000905s | 0.001013s | byte equality observed |
| char_unsigned.test | 10 | 0.000982s | 0.000931s | 0.001020s | byte equality observed |
| for_each.test | 10 | 0.000980s | 0.000936s | 0.001004s | byte equality observed |
| int.test | 10 | 0.000977s | 0.000944s | 0.000985s | byte equality observed |
| integral_c.test | 10 | 0.000993s | 0.000921s | 0.000974s | byte equality observed |
| integral_c_unsigned.test | 10 | 0.000975s | 0.000964s | 0.001002s | byte equality observed |
| issue_69.test | 10 | 0.000461s | 0.000454s | 0.000971s | byte equality observed |
| issue_84.test | 10 | 0.000452s | 0.000451s | 0.000963s | byte equality observed |
| size_t.test | 10 | 0.000981s | 0.000959s | 0.000990s | byte equality observed |
| string.test | 10 | 0.000976s | 0.000959s | 0.000982s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
