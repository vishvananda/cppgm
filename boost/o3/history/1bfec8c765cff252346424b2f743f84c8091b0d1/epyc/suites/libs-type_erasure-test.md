# libs/type_erasure/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| test_binding.test | RUN | 0.414708 | 1.599127 | 1.337068 | 0.003160 | 0.003336 | 0.002852 |
| test_increment.test | RUN | 0.409896 | 1.241248 | 1.120179 | 0.003181 | 0.003052 | 0.002654 |
| test_add.test | RUN | 0.520692 | 1.943926 | 1.653239 | 0.003306 | 0.003344 | 0.003177 |
| test_add_assign.test | RUN | 0.560076 | 2.064292 | 1.745919 | 0.003015 | 0.003562 | 0.003127 |
| test_callable.test | RUN | 0.876536 | 3.784811 | 3.889929 | 0.005205 | 0.005880 | 0.005026 |
| test_reference.test | RUN | 0.433620 | 1.461010 | 1.208223 | 0.003468 | 0.003319 | 0.003058 |
| test_construct.test | RUN | 1.780287 | 19.955148 | 11.781824 | 0.006794 | 0.006630 | 0.006384 |
| test_relaxed.test | RUN | 0.392446 | 1.121992 | 1.065514 | 0.003198 | 0.003171 | 0.002990 |
| test_assign.test | RUN | 4.537264 | 61.785977 | 42.557144 | 0.008705 | 0.006801 | 0.007141 |
| test_construct_ref.test | RUN | 0.525200 | 2.570737 | 1.760067 | 0.003929 | 0.004066 | 0.003995 |
| test_construct_cref.test | RUN | 0.580789 | 2.443866 | 2.082004 | 0.004959 | 0.004628 | 0.004460 |
| test_any_cast.test | RUN | 0.477156 | 2.416993 | 1.665319 | 0.004047 | 0.003976 | 0.003482 |
| test_binding_of.test | RUN | 0.398178 | 0.939390 | 1.032770 | 0.002881 | 0.002873 | 0.002748 |
| test_typeid_of.test | RUN | 0.422275 | 1.396789 | 1.178162 | 0.003566 | 0.003222 | 0.003139 |
| test_nested.test | RUN | 0.470153 | 1.352639 | 1.307325 | 0.003226 | 0.003129 | 0.002927 |
| test_less.test | RUN | 0.602137 | 2.614573 | 2.118658 | 0.004414 | 0.004023 | 0.004038 |
| test_equal.test | RUN | 0.582091 | 2.504075 | 1.854264 | 0.003845 | 0.003826 | 0.003790 |
| test_negate.test | RUN | 0.414565 | 0.979340 | 1.018339 | 0.002891 | 0.002845 | 0.002714 |
| test_dereference.test | RUN | 0.454101 | 1.271143 | 1.160288 | 0.003209 | 0.003371 | 0.002858 |
| test_subscript.test | RUN | 0.446012 | 1.378542 | 1.322501 | 0.003232 | 0.006546 | 0.003041 |
| test_forward_iterator.test | RUN | 0.511356 | 1.658972 | 1.399006 | 0.002839 | 0.003083 | 0.002713 |
| test_tuple.test | RUN | 0.471495 | 1.627940 | 1.356933 | 0.003198 | 0.003083 | 0.003048 |
| test_stream.test | RUN | 0.577356 | 2.682130 | 2.149313 | 0.003878 | 0.004145 | 0.004384 |
| test_deduced.test | RUN | 0.383466 | 0.985089 | 0.965709 | 0.002823 | 0.002887 | 0.002778 |
| test_same_type.test | RUN | 0.418146 | 1.287831 | 1.247038 | 0.002606 | 0.003117 | 0.003132 |
| test_member.test | RUN | 0.521610 | 2.642681 | 1.923071 | 0.004349 | 0.004791 | 0.004583 |
| test_null.test | RUN | 0.372576 | 1.296718 | 1.093548 | 0.002900 | 0.002893 | 0.003050 |
| test_free.test | RUN | 0.457254 | 2.123865 | 1.631188 | 0.003578 | 0.003987 | 0.003405 |
| test_is_empty.test | RUN | 0.360858 | 1.087966 | 1.072308 | 0.002621 | 0.003122 | 0.002922 |
| test_dynamic_any_cast.test | RUN | 0.723836 | 3.343390 | 2.913745 | 0.004358 | 0.004723 | 0.004351 |
| test_limits.test | RUN | 0.659011 | 2.300797 | 2.135485 | 0.003086 | 0.003247 | 0.002806 |
| test_param.test | COMPILE | 0.251540 | 0.609091 | 0.716193 | — | — | — |
| test_is_subconcept.test | COMPILE | 0.262475 | 0.475017 | 0.585599 | — | — | — |
| test_sfinae.test | COMPILE | 0.277140 | 0.487582 | 0.604226 | — | — | — |
| test_interface_order.test | COMPILE | 0.264229 | 0.457880 | 0.564148 | — | — | — |
| test_is_placeholder.test | COMPILE | 0.033857 | 0.048274 | 0.052312 | — | — | — |
| fail_default_construct.test | COMPILE_FAIL | 0.253107 | 0.446149 | 0.529130 | — | — | — |
| fail_construct_mismatch.test | COMPILE_FAIL | 0.252374 | 0.459962 | 0.529269 | — | — | — |
| fail_construct_mismatch_ref.test | COMPILE_FAIL | 0.252100 | 0.465344 | 0.550574 | — | — | — |
| fail_construct_mismatch_cref.test | COMPILE_FAIL | 0.253270 | 0.447291 | 0.547470 | — | — | — |
| fail_construct_mismatch_rref.test | COMPILE_FAIL | 0.249286 | 0.447060 | 0.501514 | — | — | — |
| fail_binding_convert_no_mapping.test | COMPILE_FAIL | 0.245486 | 0.454000 | 0.530500 | — | — | — |
| fail_increment_discard_const.test | COMPILE_FAIL | 0.255829 | 0.465925 | 0.544172 | — | — | — |
| fail_not_incrementable.test | COMPILE_FAIL | 0.272379 | 0.472580 | 0.516153 | — | — | — |
| fail_ref_assign.test | COMPILE_FAIL | 0.255652 | 0.449773 | 0.526775 | — | — | — |
| fail_cref_assign.test | COMPILE_FAIL | 0.256251 | 0.434195 | 0.534904 | — | — | — |
| fail_rref_assign.test | COMPILE_FAIL | 0.258001 | 0.440433 | 0.467929 | — | — | — |
| fail_ref_discard_const.test | COMPILE_FAIL | 0.252665 | 0.445940 | 0.546601 | — | — | — |
| fail_ref_discard_const_convert.test | COMPILE_FAIL | 0.243658 | 0.482023 | 0.551951 | — | — | — |
| fail_ref_discard_const_convert_ref.test | COMPILE_FAIL | 0.244730 | 0.482465 | 0.500788 | — | — | — |
| fail_ref_discard_const_convert_cref.test | COMPILE_FAIL | 0.244107 | 0.468792 | 0.562885 | — | — | — |
| fail_ref_discard_const_init.test | COMPILE_FAIL | 0.237921 | 0.488517 | 0.468011 | — | — | — |
| fail_any_cast_discard_const1.test | COMPILE_FAIL | 0.243499 | 0.518007 | 0.561599 | — | — | — |
| fail_any_cast_discard_const2.test | COMPILE_FAIL | 0.243715 | 0.485261 | 0.531053 | — | — | — |
| fail_any_cast_discard_const3.test | COMPILE_FAIL | 0.249665 | 0.457061 | 0.557849 | — | — | — |
| fail_any_cast_discard_const4.test | COMPILE_FAIL | 0.244667 | 0.471732 | 0.551549 | — | — | — |
| fail_any_cast_discard_const5.test | COMPILE_FAIL | 0.244549 | 0.437611 | 0.539331 | — | — | — |
| fail_any_cast_discard_const6.test | COMPILE_FAIL | 0.240571 | 0.468997 | 0.490218 | — | — | — |
| fail_any_cast_pointer_to_ref.test | COMPILE_FAIL | 0.230167 | 0.454483 | 0.543886 | — | — | — |
| fail_any_cast_pointer_to_val.test | COMPILE_FAIL | 0.213984 | 0.446799 | 0.374818 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.980× | 0.973×, 0.988× | 0.968× |
| clang | 0.919× | 0.912×, 0.926× | 0.994× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| test_add.test | 10 | 0.001845s | 0.001744s | 0.001869s | byte equality observed |
| test_add_assign.test | 10 | 0.001865s | 0.001711s | 0.001822s | byte equality observed |
| test_any_cast.test | 9 | 0.002116s | 0.001990s | 0.002129s | byte equality observed |
| test_assign.test | 4 | 0.005326s | 0.004354s | 0.005276s | byte equality observed |
| test_binding.test | 10 | 0.001770s | 0.001648s | 0.001780s | byte equality observed |
| test_binding_of.test | 10 | 0.001666s | 0.001502s | 0.001612s | byte equality observed |
| test_callable.test | 7 | 0.002733s | 0.002548s | 0.002673s | byte equality observed |
| test_construct.test | 5 | 0.003604s | 0.003236s | 0.003573s | byte equality observed |
| test_construct_cref.test | 8 | 0.002513s | 0.002278s | 0.002412s | byte equality observed |
| test_construct_ref.test | 9 | 0.002212s | 0.002056s | 0.002177s | byte equality observed |
| test_deduced.test | 10 | 0.001682s | 0.001514s | 0.001591s | byte equality observed |
| test_dereference.test | 10 | 0.001719s | 0.001657s | 0.001690s | byte equality observed |
| test_dynamic_any_cast.test | 8 | 0.002467s | 0.002290s | 0.002415s | byte equality observed |
| test_equal.test | 9 | 0.002063s | 0.001974s | 0.002029s | byte equality observed |
| test_forward_iterator.test | 10 | 0.001743s | 0.001695s | 0.001745s | byte equality observed |
| test_free.test | 9 | 0.002028s | 0.001965s | 0.002001s | byte equality observed |
| test_increment.test | 10 | 0.001721s | 0.001635s | 0.001693s | byte equality observed |
| test_is_empty.test | 10 | 0.001721s | 0.001608s | 0.001684s | byte equality observed |
| test_less.test | 9 | 0.002251s | 0.002132s | 0.002178s | byte equality observed |
| test_limits.test | 7 | 0.001916s | 0.001769s | 0.001819s | byte equality observed |
| test_member.test | 8 | 0.002497s | 0.002423s | 0.002499s | byte equality observed |
| test_negate.test | 10 | 0.001656s | 0.001543s | 0.001637s | byte equality observed |
| test_nested.test | 10 | 0.001769s | 0.001596s | 0.001655s | byte equality observed |
| test_null.test | 10 | 0.001742s | 0.001682s | 0.001705s | byte equality observed |
| test_reference.test | 10 | 0.001798s | 0.001742s | 0.001728s | byte equality observed |
| test_relaxed.test | 10 | 0.001658s | 0.001569s | 0.001620s | byte equality observed |
| test_same_type.test | 10 | 0.001706s | 0.001711s | 0.001728s | byte equality observed |
| test_stream.test | 8 | 0.002309s | 0.002235s | 0.002324s | byte equality observed |
| test_subscript.test | 10 | 0.001779s | 0.001676s | 0.001775s | byte equality observed |
| test_tuple.test | 10 | 0.001827s | 0.001674s | 0.001770s | byte equality observed |
| test_typeid_of.test | 10 | 0.001805s | 0.001704s | 0.001790s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
