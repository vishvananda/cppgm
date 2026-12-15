# libs/type_erasure/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| test_binding.test | RUN | 0.523705 | 1.950365 | 1.340914 | 0.003766 | 0.003530 | 0.002908 |
| test_increment.test | RUN | 0.501091 | 1.500785 | 1.176119 | 0.003721 | 0.003746 | 0.002595 |
| test_add.test | RUN | 0.634261 | 2.393939 | 1.746031 | 0.003731 | 0.003866 | 0.003170 |
| test_add_assign.test | RUN | 0.695326 | 2.527073 | 1.800474 | 0.003964 | 0.004108 | 0.003044 |
| test_callable.test | RUN | 1.076620 | 4.619999 | 3.976937 | 0.006278 | 0.006250 | 0.004964 |
| test_reference.test | RUN | 0.532692 | 1.825118 | 1.203827 | 0.004007 | 0.003590 | 0.003052 |
| test_construct.test | RUN | 2.255467 | 27.709478 | 11.920139 | 0.008183 | 0.007569 | 0.006702 |
| test_relaxed.test | RUN | 0.492913 | 1.299407 | 1.021997 | 0.003876 | 0.003206 | 0.002757 |
| test_assign.test | RUN | 5.659709 | 89.930539 | 44.984557 | 0.011104 | 0.007468 | 0.006440 |
| test_construct_ref.test | RUN | 0.628473 | 3.183387 | 1.781541 | 0.004504 | 0.004569 | 0.003957 |
| test_construct_cref.test | RUN | 0.707352 | 2.904859 | 2.193218 | 0.005770 | 0.005839 | 0.004334 |
| test_any_cast.test | RUN | 0.615049 | 2.990089 | 1.618388 | 0.004424 | 0.004427 | 0.003662 |
| test_binding_of.test | RUN | 0.462142 | 1.267673 | 1.009818 | 0.003577 | 0.003409 | 0.002699 |
| test_typeid_of.test | RUN | 0.533625 | 1.806432 | 1.133410 | 0.004063 | 0.004000 | 0.003104 |
| test_nested.test | RUN | 0.588120 | 1.596028 | 1.277285 | 0.003924 | 0.003345 | 0.002761 |
| test_less.test | RUN | 0.750179 | 3.380520 | 2.191373 | 0.005214 | 0.004968 | 0.003863 |
| test_equal.test | RUN | 0.681684 | 3.093020 | 1.763488 | 0.004840 | 0.004891 | 0.003485 |
| test_negate.test | RUN | 0.503286 | 1.268531 | 0.996995 | 0.003288 | 0.003053 | 0.002615 |
| test_dereference.test | RUN | 0.525639 | 1.611232 | 1.199265 | 0.003977 | 0.003621 | 0.002780 |
| test_subscript.test | RUN | 0.570673 | 1.751823 | 1.373442 | 0.003941 | 0.003882 | 0.003225 |
| test_forward_iterator.test | RUN | 0.676929 | 2.037318 | 1.507098 | 0.003902 | 0.003859 | 0.002932 |
| test_tuple.test | RUN | 0.592439 | 1.984561 | 1.287777 | 0.004021 | 0.003441 | 0.002983 |
| test_stream.test | RUN | 0.755281 | 3.488301 | 2.127337 | 0.004772 | 0.005401 | 0.004252 |
| test_deduced.test | RUN | 0.499864 | 1.257373 | 1.042836 | 0.003493 | 0.003514 | 0.002795 |
| test_same_type.test | RUN | 0.545169 | 1.613611 | 1.280658 | 0.003870 | 0.003596 | 0.002948 |
| test_member.test | RUN | 0.684573 | 3.267603 | 1.902957 | 0.005233 | 0.005448 | 0.004382 |
| test_null.test | RUN | 0.485419 | 1.471025 | 1.077523 | 0.003652 | 0.003435 | 0.002895 |
| test_free.test | RUN | 0.615631 | 2.506869 | 1.624376 | 0.004436 | 0.004350 | 0.003772 |
| test_is_empty.test | RUN | 0.474993 | 1.331260 | 1.075782 | 0.003197 | 0.003443 | 0.002883 |
| test_dynamic_any_cast.test | RUN | 0.905535 | 4.137632 | 2.815610 | 0.004935 | 0.005804 | 0.004070 |
| test_limits.test | RUN | 0.785153 | 2.846817 | 2.132224 | 0.003831 | 0.004007 | 0.002730 |
| test_param.test | COMPILE | 0.318051 | 0.719951 | 0.704486 | — | — | — |
| test_is_subconcept.test | COMPILE | 0.320139 | 0.601822 | 0.558800 | — | — | — |
| test_sfinae.test | COMPILE | 0.327894 | 0.613629 | 0.594212 | — | — | — |
| test_interface_order.test | COMPILE | 0.308496 | 0.616250 | 0.567369 | — | — | — |
| test_is_placeholder.test | COMPILE | 0.040464 | 0.061497 | 0.053175 | — | — | — |
| fail_default_construct.test | COMPILE_FAIL | 0.299176 | 0.554717 | 0.503056 | — | — | — |
| fail_construct_mismatch.test | COMPILE_FAIL | 0.300912 | 0.587223 | 0.556460 | — | — | — |
| fail_construct_mismatch_ref.test | COMPILE_FAIL | 0.294939 | 0.555363 | 0.540559 | — | — | — |
| fail_construct_mismatch_cref.test | COMPILE_FAIL | 0.294153 | 0.581084 | 0.489110 | — | — | — |
| fail_construct_mismatch_rref.test | COMPILE_FAIL | 0.289586 | 0.590741 | 0.548620 | — | — | — |
| fail_binding_convert_no_mapping.test | COMPILE_FAIL | 0.286177 | 0.540620 | 0.512568 | — | — | — |
| fail_increment_discard_const.test | COMPILE_FAIL | 0.299513 | 0.572389 | 0.551603 | — | — | — |
| fail_not_incrementable.test | COMPILE_FAIL | 0.313916 | 0.608592 | 0.579720 | — | — | — |
| fail_ref_assign.test | COMPILE_FAIL | 0.295964 | 0.548866 | 0.472698 | — | — | — |
| fail_cref_assign.test | COMPILE_FAIL | 0.295340 | 0.570150 | 0.544683 | — | — | — |
| fail_rref_assign.test | COMPILE_FAIL | 0.298197 | 0.547945 | 0.552042 | — | — | — |
| fail_ref_discard_const.test | COMPILE_FAIL | 0.298369 | 0.594105 | 0.486214 | — | — | — |
| fail_ref_discard_const_convert.test | COMPILE_FAIL | 0.293421 | 0.604574 | 0.559882 | — | — | — |
| fail_ref_discard_const_convert_ref.test | COMPILE_FAIL | 0.296004 | 0.584251 | 0.568499 | — | — | — |
| fail_ref_discard_const_convert_cref.test | COMPILE_FAIL | 0.303689 | 0.628650 | 0.502361 | — | — | — |
| fail_ref_discard_const_init.test | COMPILE_FAIL | 0.295535 | 0.563276 | 0.533137 | — | — | — |
| fail_any_cast_discard_const1.test | COMPILE_FAIL | 0.296718 | 0.592914 | 0.551915 | — | — | — |
| fail_any_cast_discard_const2.test | COMPILE_FAIL | 0.294570 | 0.600009 | 0.484782 | — | — | — |
| fail_any_cast_discard_const3.test | COMPILE_FAIL | 0.302945 | 0.553997 | 0.555996 | — | — | — |
| fail_any_cast_discard_const4.test | COMPILE_FAIL | 0.305123 | 0.565168 | 0.560123 | — | — | — |
| fail_any_cast_discard_const5.test | COMPILE_FAIL | 0.302654 | 0.579165 | 0.484750 | — | — | — |
| fail_any_cast_discard_const6.test | COMPILE_FAIL | 0.304413 | 0.554708 | 0.574803 | — | — | — |
| fail_any_cast_pointer_to_ref.test | COMPILE_FAIL | 0.267690 | 0.530345 | 0.536825 | — | — | — |
| fail_any_cast_pointer_to_val.test | COMPILE_FAIL | 0.270864 | 0.550523 | 0.493268 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.006×† | 0.959×, 1.053× | 0.969× |
| clang | 0.969× | 0.952×, 0.985× | 1.038× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| test_add.test | 10 | 0.001824s | 0.001767s | 0.001734s | byte equality observed |
| test_add_assign.test | 8 | 0.001808s | 0.001771s | 0.001729s | byte equality observed |
| test_any_cast.test | 9 | 0.002031s | 0.001996s | 0.001936s | byte equality observed |
| test_assign.test | 4 | 0.005081s | 0.004576s | 0.004958s | byte equality observed |
| test_binding.test | 10 | 0.001659s | 0.001665s | 0.001615s | byte equality observed |
| test_binding_of.test | 10 | 0.001559s | 0.001537s | 0.001503s | byte equality observed |
| test_callable.test | 7 | 0.002586s | 0.002637s | 0.002543s | byte equality observed |
| test_construct.test | 6 | 0.003421s | 0.003390s | 0.003339s | byte equality observed |
| test_construct_cref.test | 7 | 0.002378s | 0.002417s | 0.002305s | byte equality observed |
| test_construct_ref.test | 8 | 0.002139s | 0.002158s | 0.002066s | byte equality observed |
| test_deduced.test | 10 | 0.001579s | 0.001594s | 0.001501s | byte equality observed |
| test_dereference.test | 10 | 0.001640s | 0.001665s | 0.001595s | byte equality observed |
| test_dynamic_any_cast.test | 8 | 0.002331s | 0.002301s | 0.002281s | byte equality observed |
| test_equal.test | 9 | 0.001985s | 0.001923s | 0.001882s | byte equality observed |
| test_forward_iterator.test | 10 | 0.001679s | 0.001649s | 0.001585s | byte equality observed |
| test_free.test | 9 | 0.001963s | 0.001956s | 0.001892s | byte equality observed |
| test_increment.test | 10 | 0.001610s | 0.001606s | 0.001531s | byte equality observed |
| test_is_empty.test | 10 | 0.001612s | 0.001638s | 0.001564s | byte equality observed |
| test_less.test | 9 | 0.002156s | 0.002068s | 0.002117s | byte equality observed |
| test_limits.test | 10 | 0.001737s | 0.001717s | 0.001678s | byte equality observed |
| test_member.test | 8 | 0.002415s | 0.002388s | 0.002313s | byte equality observed |
| test_negate.test | 10 | 0.001553s | 0.001522s | 0.001516s | byte equality observed |
| test_nested.test | 10 | 0.001623s | 0.001604s | 0.001583s | byte equality observed |
| test_null.test | 10 | 0.001657s | 0.001716s | 0.001627s | byte equality observed |
| test_reference.test | 10 | 0.001706s | 0.001693s | 0.001648s | byte equality observed |
| test_relaxed.test | 10 | 0.001565s | 0.001628s | 0.001526s | byte equality observed |
| test_same_type.test | 10 | 0.001671s | 0.001633s | 0.001582s | byte equality observed |
| test_stream.test | 8 | 0.002265s | 0.002247s | 0.002167s | byte equality observed |
| test_subscript.test | 10 | 0.001719s | 0.001691s | 0.001649s | byte equality observed |
| test_tuple.test | 10 | 0.001723s | 0.001679s | 0.001706s | byte equality observed |
| test_typeid_of.test | 10 | 0.001750s | 0.001714s | 0.001664s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
