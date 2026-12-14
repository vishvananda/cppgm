# libs/type_erasure/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| test_binding.test | RUN | 0.424178 | 1.821364 | 1.493947 | 0.002304 | 0.002148 | 0.001975 |
| test_increment.test | RUN | 0.417283 | 1.358794 | 1.279109 | 0.002388 | 0.002092 | 0.002059 |
| test_add.test | RUN | 0.559475 | 2.213722 | 1.895197 | 0.002669 | 0.002518 | 0.002296 |
| test_add_assign.test | RUN | 0.551064 | 2.379842 | 2.034038 | 0.002364 | 0.002365 | 0.002287 |
| test_callable.test | RUN | 0.920513 | 4.082921 | 4.400262 | 0.002946 | 0.003226 | 0.003167 |
| test_reference.test | RUN | 0.446071 | 1.661202 | 1.391337 | 0.002482 | 0.002356 | 0.002146 |
| test_construct.test | RUN | 2.133974 | 19.712603 | 13.764931 | 0.004457 | 0.004027 | 0.004048 |
| test_relaxed.test | RUN | 0.415311 | 1.160776 | 1.226313 | 0.002354 | 0.002293 | 0.002135 |
| test_assign.test | RUN | 5.677620 | 64.515271 | 49.585300 | 0.006705 | 0.003946 | 0.004396 |
| test_construct_ref.test | RUN | 0.553463 | 2.891795 | 2.031013 | 0.002832 | 0.002824 | 0.002586 |
| test_construct_cref.test | RUN | 0.610354 | 2.685216 | 2.472993 | 0.003226 | 0.002940 | 0.002913 |
| test_any_cast.test | RUN | 0.499161 | 2.818248 | 2.006484 | 0.002814 | 0.002506 | 0.002572 |
| test_binding_of.test | RUN | 0.400205 | 1.068497 | 1.172490 | 0.002229 | 0.002334 | 0.002302 |
| test_typeid_of.test | RUN | 0.434260 | 1.486442 | 1.314892 | 0.002848 | 0.002250 | 0.002299 |
| test_nested.test | RUN | 0.458570 | 1.527043 | 1.528895 | 0.002369 | 0.002055 | 0.001954 |
| test_less.test | RUN | 0.614139 | 2.946967 | 2.492475 | 0.002784 | 0.002713 | 0.002549 |
| test_equal.test | RUN | 0.597188 | 2.890891 | 2.063074 | 0.002724 | 0.002323 | 0.002551 |
| test_negate.test | RUN | 0.400289 | 1.132239 | 1.243045 | 0.002715 | 0.002235 | 0.002266 |
| test_dereference.test | RUN | 0.440792 | 1.500661 | 1.427281 | 0.002630 | 0.002264 | 0.002123 |
| test_subscript.test | RUN | 0.472313 | 1.666027 | 1.389959 | 0.002329 | 0.002301 | 0.001883 |
| test_forward_iterator.test | RUN | 0.571871 | 1.892427 | 1.829209 | 0.003367 | 0.002271 | 0.002244 |
| test_tuple.test | RUN | 0.469766 | 1.909765 | 1.481799 | 0.002688 | 0.002134 | 0.002298 |
| test_stream.test | RUN | 0.616834 | 3.136426 | 2.462467 | 0.003185 | 0.002683 | 0.002873 |
| test_deduced.test | RUN | 0.401950 | 1.119292 | 1.168362 | 0.002170 | 0.002481 | 0.001994 |
| test_same_type.test | RUN | 0.484386 | 1.544472 | 1.420156 | 0.002781 | 0.002168 | 0.002164 |
| test_member.test | RUN | 0.590606 | 3.066292 | 2.366734 | 0.002944 | 0.003179 | 0.002882 |
| test_null.test | RUN | 0.407731 | 1.453536 | 1.237618 | 0.002310 | 0.002346 | 0.002221 |
| test_free.test | RUN | 0.542462 | 2.480124 | 1.697608 | 0.003133 | 0.002615 | 0.002496 |
| test_is_empty.test | RUN | 0.389392 | 1.223055 | 1.171613 | 0.002118 | 0.002196 | 0.002242 |
| test_dynamic_any_cast.test | RUN | 0.776686 | 3.685374 | 3.421862 | 0.003022 | 0.003077 | 0.002960 |
| test_limits.test | RUN | 0.689544 | 2.521527 | 2.387593 | 0.002449 | 0.002247 | 0.002236 |
| test_param.test | COMPILE | 0.269135 | 0.687766 | 0.738858 | — | — | — |
| test_is_subconcept.test | COMPILE | 0.259608 | 0.520860 | 0.654909 | — | — | — |
| test_sfinae.test | COMPILE | 0.255275 | 0.533620 | 0.659522 | — | — | — |
| test_interface_order.test | COMPILE | 0.249105 | 0.520168 | 0.654204 | — | — | — |
| test_is_placeholder.test | COMPILE | 0.031829 | 0.046996 | 0.054565 | — | — | — |
| fail_default_construct.test | COMPILE_FAIL | 0.245188 | 0.497201 | 0.602251 | — | — | — |
| fail_construct_mismatch.test | COMPILE_FAIL | 0.242105 | 0.506758 | 0.621714 | — | — | — |
| fail_construct_mismatch_ref.test | COMPILE_FAIL | 0.243725 | 0.499067 | 0.584498 | — | — | — |
| fail_construct_mismatch_cref.test | COMPILE_FAIL | 0.236276 | 0.499019 | 0.601939 | — | — | — |
| fail_construct_mismatch_rref.test | COMPILE_FAIL | 0.238949 | 0.489332 | 0.610957 | — | — | — |
| fail_binding_convert_no_mapping.test | COMPILE_FAIL | 0.232246 | 0.493708 | 0.565162 | — | — | — |
| fail_increment_discard_const.test | COMPILE_FAIL | 0.243494 | 0.505516 | 0.605564 | — | — | — |
| fail_not_incrementable.test | COMPILE_FAIL | 0.250457 | 0.497619 | 0.646681 | — | — | — |
| fail_ref_assign.test | COMPILE_FAIL | 0.239756 | 0.496475 | 0.566258 | — | — | — |
| fail_cref_assign.test | COMPILE_FAIL | 0.235656 | 0.498056 | 0.613714 | — | — | — |
| fail_rref_assign.test | COMPILE_FAIL | 0.242784 | 0.502857 | 0.617299 | — | — | — |
| fail_ref_discard_const.test | COMPILE_FAIL | 0.235936 | 0.508843 | 0.622488 | — | — | — |
| fail_ref_discard_const_convert.test | COMPILE_FAIL | 0.239617 | 0.543164 | 0.629972 | — | — | — |
| fail_ref_discard_const_convert_ref.test | COMPILE_FAIL | 0.244823 | 0.528430 | 0.640949 | — | — | — |
| fail_ref_discard_const_convert_cref.test | COMPILE_FAIL | 0.246929 | 0.532235 | 0.610976 | — | — | — |
| fail_ref_discard_const_init.test | COMPILE_FAIL | 0.237011 | 0.493322 | 0.595108 | — | — | — |
| fail_any_cast_discard_const1.test | COMPILE_FAIL | 0.242140 | 0.510767 | 0.641186 | — | — | — |
| fail_any_cast_discard_const2.test | COMPILE_FAIL | 0.243264 | 0.515318 | 0.632495 | — | — | — |
| fail_any_cast_discard_const3.test | COMPILE_FAIL | 0.248424 | 0.520074 | 0.641198 | — | — | — |
| fail_any_cast_discard_const4.test | COMPILE_FAIL | 0.243134 | 0.507469 | 0.650631 | — | — | — |
| fail_any_cast_discard_const5.test | COMPILE_FAIL | 0.243427 | 0.505337 | 0.618319 | — | — | — |
| fail_any_cast_discard_const6.test | COMPILE_FAIL | 0.239558 | 0.513752 | 0.632790 | — | — | — |
| fail_any_cast_pointer_to_ref.test | COMPILE_FAIL | 0.216828 | 0.513475 | 0.525529 | — | — | — |
| fail_any_cast_pointer_to_val.test | COMPILE_FAIL | 0.186117 | 0.415411 | 0.587628 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.973× | 0.972×, 0.975× | 0.999× |
| clang | 0.966× | 0.971×, 0.961× | 1.003× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| test_add.test | 10 | 0.001360s | 0.001346s | 0.001325s | byte equality observed |
| test_add_assign.test | 10 | 0.001373s | 0.001369s | 0.001295s | byte equality observed |
| test_any_cast.test | 10 | 0.001468s | 0.001431s | 0.001459s | byte equality observed |
| test_assign.test | 5 | 0.003900s | 0.003274s | 0.003734s | byte equality observed |
| test_binding.test | 10 | 0.001303s | 0.001276s | 0.001257s | byte equality observed |
| test_binding_of.test | 10 | 0.001265s | 0.001236s | 0.001227s | byte equality observed |
| test_callable.test | 10 | 0.001723s | 0.001715s | 0.001657s | byte equality observed |
| test_construct.test | 8 | 0.002238s | 0.002174s | 0.002119s | byte equality observed |
| test_construct_cref.test | 10 | 0.001642s | 0.001636s | 0.001598s | byte equality observed |
| test_construct_ref.test | 10 | 0.001513s | 0.001511s | 0.001464s | byte equality observed |
| test_deduced.test | 10 | 0.001282s | 0.001244s | 0.001226s | byte equality observed |
| test_dereference.test | 10 | 0.001312s | 0.001294s | 0.001270s | byte equality observed |
| test_dynamic_any_cast.test | 10 | 0.001608s | 0.001643s | 0.001607s | byte equality observed |
| test_equal.test | 10 | 0.001470s | 0.001407s | 0.001431s | byte equality observed |
| test_forward_iterator.test | 10 | 0.001305s | 0.001299s | 0.001251s | byte equality observed |
| test_free.test | 10 | 0.001437s | 0.001402s | 0.001397s | byte equality observed |
| test_increment.test | 10 | 0.001292s | 0.001271s | 0.001257s | byte equality observed |
| test_is_empty.test | 10 | 0.001296s | 0.001269s | 0.001229s | byte equality observed |
| test_less.test | 10 | 0.001503s | 0.001500s | 0.001483s | byte equality observed |
| test_limits.test | 10 | 0.001349s | 0.001351s | 0.001309s | byte equality observed |
| test_member.test | 9 | 0.001621s | 0.001593s | 0.001548s | byte equality observed |
| test_negate.test | 10 | 0.001281s | 0.001253s | 0.001238s | byte equality observed |
| test_nested.test | 10 | 0.001273s | 0.001282s | 0.001216s | byte equality observed |
| test_null.test | 10 | 0.001299s | 0.001281s | 0.001247s | byte equality observed |
| test_reference.test | 10 | 0.001314s | 0.001316s | 0.001276s | byte equality observed |
| test_relaxed.test | 10 | 0.001302s | 0.001284s | 0.001260s | byte equality observed |
| test_same_type.test | 10 | 0.001298s | 0.001278s | 0.001277s | byte equality observed |
| test_stream.test | 10 | 0.001558s | 0.001544s | 0.001524s | byte equality observed |
| test_subscript.test | 10 | 0.001345s | 0.001308s | 0.001292s | byte equality observed |
| test_tuple.test | 10 | 0.001311s | 0.001303s | 0.001292s | byte equality observed |
| test_typeid_of.test | 10 | 0.001322s | 0.001316s | 0.001289s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
