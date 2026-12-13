# libs/type_erasure/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| test_binding.test | RUN | 0.424181 | 1.850143 | 1.465094 | 0.002602 | 0.002366 | 0.002025 |
| test_increment.test | RUN | 0.422114 | 1.389467 | 1.275790 | 0.002646 | 0.002314 | 0.001807 |
| test_add.test | RUN | 0.519061 | 2.259580 | 1.907114 | 0.002215 | 0.002329 | 0.002132 |
| test_add_assign.test | RUN | 0.538044 | 2.407933 | 1.961746 | 0.001927 | 0.002438 | 0.002077 |
| test_callable.test | RUN | 0.925952 | 4.185834 | 4.347314 | 0.003252 | 0.003466 | 0.002789 |
| test_reference.test | RUN | 0.411691 | 1.684064 | 1.356951 | 0.001988 | 0.002473 | 0.002134 |
| test_construct.test | RUN | 1.970046 | 20.946262 | 13.354343 | 0.004227 | 0.004127 | 0.003907 |
| test_relaxed.test | RUN | 0.410347 | 1.177575 | 1.181417 | 0.002072 | 0.002324 | 0.002003 |
| test_assign.test | RUN | 5.498410 | 67.758822 | 45.841289 | 0.006820 | 0.004052 | 0.004204 |
| test_construct_ref.test | RUN | 0.516366 | 2.929524 | 1.961527 | 0.002577 | 0.002946 | 0.002495 |
| test_construct_cref.test | RUN | 0.587947 | 2.764912 | 2.491928 | 0.003015 | 0.003266 | 0.002758 |
| test_any_cast.test | RUN | 0.489984 | 2.889931 | 1.906834 | 0.002557 | 0.002787 | 0.002382 |
| test_binding_of.test | RUN | 0.394052 | 1.084672 | 1.117341 | 0.002069 | 0.002381 | 0.001946 |
| test_typeid_of.test | RUN | 0.411794 | 1.592157 | 1.303691 | 0.002194 | 0.002577 | 0.002121 |
| test_nested.test | RUN | 0.470797 | 1.555337 | 1.464102 | 0.002445 | 0.002459 | 0.001827 |
| test_less.test | RUN | 0.585785 | 3.061848 | 2.442409 | 0.002788 | 0.002970 | 0.002633 |
| test_equal.test | RUN | 0.543424 | 2.908828 | 2.058461 | 0.002453 | 0.002655 | 0.002389 |
| test_negate.test | RUN | 0.418495 | 1.149980 | 1.179430 | 0.002036 | 0.002272 | 0.001965 |
| test_dereference.test | RUN | 0.426462 | 1.533053 | 1.358239 | 0.002646 | 0.002374 | 0.002067 |
| test_subscript.test | RUN | 0.447090 | 1.722979 | 1.463430 | 0.002329 | 0.002479 | 0.002075 |
| test_forward_iterator.test | RUN | 0.534821 | 1.942674 | 1.612830 | 0.002656 | 0.002483 | 0.002210 |
| test_tuple.test | RUN | 0.484955 | 1.955434 | 1.545033 | 0.002681 | 0.002500 | 0.002046 |
| test_stream.test | RUN | 0.638522 | 3.278454 | 2.431190 | 0.003225 | 0.002960 | 0.002767 |
| test_deduced.test | RUN | 0.395948 | 1.153220 | 1.149219 | 0.002258 | 0.002492 | 0.001989 |
| test_same_type.test | RUN | 0.448577 | 1.581046 | 1.444557 | 0.002470 | 0.002245 | 0.002076 |
| test_member.test | RUN | 0.640467 | 3.148992 | 2.281388 | 0.003294 | 0.003004 | 0.002680 |
| test_null.test | RUN | 0.402976 | 1.503706 | 1.232482 | 0.002316 | 0.002416 | 0.002087 |
| test_free.test | RUN | 0.507824 | 2.555543 | 1.758840 | 0.002458 | 0.003025 | 0.002394 |
| test_is_empty.test | RUN | 0.405502 | 1.250832 | 1.159441 | 0.002276 | 0.002474 | 0.001919 |
| test_dynamic_any_cast.test | RUN | 0.752547 | 3.747433 | 3.327228 | 0.002878 | 0.003173 | 0.002697 |
| test_limits.test | RUN | 0.677299 | 2.556193 | 2.301140 | 0.002352 | 0.002626 | 0.002110 |
| test_param.test | COMPILE | 0.259156 | 0.687068 | 0.730832 | — | — | — |
| test_is_subconcept.test | COMPILE | 0.250160 | 0.516731 | 0.631569 | — | — | — |
| test_sfinae.test | COMPILE | 0.261321 | 0.529482 | 0.658577 | — | — | — |
| test_interface_order.test | COMPILE | 0.247406 | 0.516344 | 0.636758 | — | — | — |
| test_is_placeholder.test | COMPILE | 0.028733 | 0.049086 | 0.054306 | — | — | — |
| fail_default_construct.test | COMPILE_FAIL | 0.238174 | 0.511832 | 0.591675 | — | — | — |
| fail_construct_mismatch.test | COMPILE_FAIL | 0.237508 | 0.513969 | 0.578158 | — | — | — |
| fail_construct_mismatch_ref.test | COMPILE_FAIL | 0.238688 | 0.505879 | 0.593158 | — | — | — |
| fail_construct_mismatch_cref.test | COMPILE_FAIL | 0.238077 | 0.507179 | 0.604113 | — | — | — |
| fail_construct_mismatch_rref.test | COMPILE_FAIL | 0.233739 | 0.503837 | 0.568626 | — | — | — |
| fail_binding_convert_no_mapping.test | COMPILE_FAIL | 0.228513 | 0.495707 | 0.586505 | — | — | — |
| fail_increment_discard_const.test | COMPILE_FAIL | 0.237588 | 0.508131 | 0.594560 | — | — | — |
| fail_not_incrementable.test | COMPILE_FAIL | 0.248066 | 0.527475 | 0.601101 | — | — | — |
| fail_ref_assign.test | COMPILE_FAIL | 0.236840 | 0.498675 | 0.585849 | — | — | — |
| fail_cref_assign.test | COMPILE_FAIL | 0.235117 | 0.493734 | 0.593145 | — | — | — |
| fail_rref_assign.test | COMPILE_FAIL | 0.236671 | 0.502066 | 0.597053 | — | — | — |
| fail_ref_discard_const.test | COMPILE_FAIL | 0.233527 | 0.518843 | 0.603227 | — | — | — |
| fail_ref_discard_const_convert.test | COMPILE_FAIL | 0.236212 | 0.520208 | 0.611969 | — | — | — |
| fail_ref_discard_const_convert_ref.test | COMPILE_FAIL | 0.238818 | 0.537175 | 0.589766 | — | — | — |
| fail_ref_discard_const_convert_cref.test | COMPILE_FAIL | 0.243594 | 0.543292 | 0.620189 | — | — | — |
| fail_ref_discard_const_init.test | COMPILE_FAIL | 0.236929 | 0.495556 | 0.575167 | — | — | — |
| fail_any_cast_discard_const1.test | COMPILE_FAIL | 0.237461 | 0.517807 | 0.609660 | — | — | — |
| fail_any_cast_discard_const2.test | COMPILE_FAIL | 0.239111 | 0.531684 | 0.617033 | — | — | — |
| fail_any_cast_discard_const3.test | COMPILE_FAIL | 0.242874 | 0.514690 | 0.618014 | — | — | — |
| fail_any_cast_discard_const4.test | COMPILE_FAIL | 0.244561 | 0.521843 | 0.603136 | — | — | — |
| fail_any_cast_discard_const5.test | COMPILE_FAIL | 0.239649 | 0.525202 | 0.618359 | — | — | — |
| fail_any_cast_discard_const6.test | COMPILE_FAIL | 0.239541 | 0.515502 | 0.617734 | — | — | — |
| fail_any_cast_pointer_to_ref.test | COMPILE_FAIL | 0.217990 | 0.449023 | 0.612673 | — | — | — |
| fail_any_cast_pointer_to_val.test | COMPILE_FAIL | 0.208005 | 0.383466 | 0.518002 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.968× | 0.959×, 0.977× | 1.003× |
| clang | 0.963× | 0.964×, 0.962× | 0.996× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| test_add.test | 10 | 0.001378s | 0.001331s | 0.001334s | byte equality observed |
| test_add_assign.test | 10 | 0.001388s | 0.001343s | 0.001352s | byte equality observed |
| test_any_cast.test | 10 | 0.001485s | 0.001436s | 0.001424s | byte equality observed |
| test_assign.test | 5 | 0.003935s | 0.003239s | 0.003754s | byte equality observed |
| test_binding.test | 10 | 0.001277s | 0.001270s | 0.001242s | byte equality observed |
| test_binding_of.test | 10 | 0.001264s | 0.001216s | 0.001211s | byte equality observed |
| test_callable.test | 10 | 0.001721s | 0.001692s | 0.001656s | byte equality observed |
| test_construct.test | 8 | 0.002237s | 0.002185s | 0.002136s | byte equality observed |
| test_construct_cref.test | 10 | 0.001625s | 0.001583s | 0.001571s | byte equality observed |
| test_construct_ref.test | 10 | 0.001480s | 0.001467s | 0.001474s | byte equality observed |
| test_deduced.test | 10 | 0.001264s | 0.001234s | 0.001207s | byte equality observed |
| test_dereference.test | 10 | 0.001295s | 0.001264s | 0.001274s | byte equality observed |
| test_dynamic_any_cast.test | 10 | 0.001613s | 0.001568s | 0.001589s | byte equality observed |
| test_equal.test | 10 | 0.001442s | 0.001427s | 0.001379s | byte equality observed |
| test_forward_iterator.test | 10 | 0.001327s | 0.001287s | 0.001229s | byte equality observed |
| test_free.test | 10 | 0.001416s | 0.001414s | 0.001391s | byte equality observed |
| test_increment.test | 10 | 0.001297s | 0.001227s | 0.001231s | byte equality observed |
| test_is_empty.test | 10 | 0.001294s | 0.001249s | 0.001218s | byte equality observed |
| test_less.test | 10 | 0.001504s | 0.001465s | 0.001452s | byte equality observed |
| test_limits.test | 10 | 0.001352s | 0.001351s | 0.001327s | byte equality observed |
| test_member.test | 10 | 0.001645s | 0.001609s | 0.001569s | byte equality observed |
| test_negate.test | 10 | 0.001260s | 0.001249s | 0.001246s | byte equality observed |
| test_nested.test | 10 | 0.001277s | 0.001262s | 0.001195s | byte equality observed |
| test_null.test | 10 | 0.001277s | 0.001285s | 0.001259s | byte equality observed |
| test_reference.test | 10 | 0.001315s | 0.001305s | 0.001249s | byte equality observed |
| test_relaxed.test | 10 | 0.001266s | 0.001277s | 0.001262s | byte equality observed |
| test_same_type.test | 10 | 0.001301s | 0.001278s | 0.001243s | byte equality observed |
| test_stream.test | 10 | 0.001564s | 0.001562s | 0.001507s | byte equality observed |
| test_subscript.test | 10 | 0.001346s | 0.001299s | 0.001274s | byte equality observed |
| test_tuple.test | 10 | 0.001314s | 0.001296s | 0.001266s | byte equality observed |
| test_typeid_of.test | 10 | 0.001308s | 0.001296s | 0.001267s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
