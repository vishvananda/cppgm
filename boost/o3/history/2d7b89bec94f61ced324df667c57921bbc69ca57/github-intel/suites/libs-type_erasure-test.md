# libs/type_erasure/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| test_binding.test | RUN | 0.416732 | 1.786888 | 1.500200 | 0.002516 | 0.002238 | 0.002161 |
| test_increment.test | RUN | 0.412490 | 1.356753 | 1.299640 | 0.002286 | 0.002362 | 0.002108 |
| test_add.test | RUN | 0.542110 | 2.202628 | 1.942893 | 0.002600 | 0.002326 | 0.002196 |
| test_add_assign.test | RUN | 0.542518 | 2.362239 | 2.009713 | 0.002506 | 0.002282 | 0.002080 |
| test_callable.test | RUN | 0.916257 | 4.116145 | 4.436773 | 0.003261 | 0.003404 | 0.003211 |
| test_reference.test | RUN | 0.438894 | 1.636533 | 1.338257 | 0.002282 | 0.002582 | 0.002272 |
| test_construct.test | RUN | 2.111072 | 20.387533 | 13.671199 | 0.004373 | 0.004373 | 0.003941 |
| test_relaxed.test | RUN | 0.408673 | 1.164599 | 1.193345 | 0.002387 | 0.002061 | 0.001986 |
| test_assign.test | RUN | 5.581379 | 69.872307 | 48.985416 | 0.006942 | 0.004697 | 0.004493 |
| test_construct_ref.test | RUN | 0.518109 | 2.869762 | 1.952250 | 0.002858 | 0.002861 | 0.002617 |
| test_construct_cref.test | RUN | 0.601461 | 2.685184 | 2.525957 | 0.003076 | 0.003330 | 0.002899 |
| test_any_cast.test | RUN | 0.493049 | 2.823060 | 1.909926 | 0.003114 | 0.002667 | 0.002496 |
| test_binding_of.test | RUN | 0.385813 | 1.075573 | 1.120287 | 0.002095 | 0.002290 | 0.002012 |
| test_typeid_of.test | RUN | 0.425707 | 1.550680 | 1.335688 | 0.002838 | 0.002504 | 0.002306 |
| test_nested.test | RUN | 0.449289 | 1.509835 | 1.512456 | 0.002535 | 0.002252 | 0.002154 |
| test_less.test | RUN | 0.602977 | 3.021473 | 2.485858 | 0.002893 | 0.003022 | 0.002657 |
| test_equal.test | RUN | 0.586292 | 2.851861 | 2.027305 | 0.002614 | 0.002631 | 0.002440 |
| test_negate.test | RUN | 0.391142 | 1.121833 | 1.176123 | 0.002144 | 0.002122 | 0.002070 |
| test_dereference.test | RUN | 0.450518 | 1.498485 | 1.322717 | 0.002361 | 0.002494 | 0.002196 |
| test_subscript.test | RUN | 0.441146 | 1.648501 | 1.484131 | 0.002366 | 0.002410 | 0.002092 |
| test_forward_iterator.test | RUN | 0.529829 | 1.878168 | 1.620787 | 0.002396 | 0.002524 | 0.002120 |
| test_tuple.test | RUN | 0.479195 | 1.861564 | 1.546428 | 0.002674 | 0.002309 | 0.002290 |
| test_stream.test | RUN | 0.606387 | 3.145989 | 2.484966 | 0.002753 | 0.002828 | 0.002373 |
| test_deduced.test | RUN | 0.392777 | 1.086789 | 1.115406 | 0.002085 | 0.002289 | 0.002133 |
| test_same_type.test | RUN | 0.474253 | 1.514813 | 1.441025 | 0.002774 | 0.002064 | 0.002297 |
| test_member.test | RUN | 0.584317 | 3.033292 | 2.229092 | 0.003177 | 0.003179 | 0.002743 |
| test_null.test | RUN | 0.398260 | 1.368530 | 1.247773 | 0.002371 | 0.002411 | 0.002223 |
| test_free.test | RUN | 0.533342 | 2.500229 | 1.779408 | 0.003078 | 0.002755 | 0.002505 |
| test_is_empty.test | RUN | 0.379933 | 1.209782 | 1.181921 | 0.002751 | 0.002392 | 0.002194 |
| test_dynamic_any_cast.test | RUN | 0.755713 | 3.637426 | 3.380949 | 0.003234 | 0.003156 | 0.002968 |
| test_limits.test | RUN | 0.680129 | 2.503095 | 2.406101 | 0.002704 | 0.002330 | 0.002417 |
| test_param.test | COMPILE | 0.261374 | 0.682810 | 0.735876 | — | — | — |
| test_is_subconcept.test | COMPILE | 0.248524 | 0.509689 | 0.657096 | — | — | — |
| test_sfinae.test | COMPILE | 0.255537 | 0.525112 | 0.662362 | — | — | — |
| test_interface_order.test | COMPILE | 0.248445 | 0.518328 | 0.656582 | — | — | — |
| test_is_placeholder.test | COMPILE | 0.028329 | 0.049647 | 0.053540 | — | — | — |
| fail_default_construct.test | COMPILE_FAIL | 0.239740 | 0.503782 | 0.566114 | — | — | — |
| fail_construct_mismatch.test | COMPILE_FAIL | 0.239427 | 0.501637 | 0.610516 | — | — | — |
| fail_construct_mismatch_ref.test | COMPILE_FAIL | 0.239113 | 0.493760 | 0.615561 | — | — | — |
| fail_construct_mismatch_cref.test | COMPILE_FAIL | 0.235433 | 0.496756 | 0.569255 | — | — | — |
| fail_construct_mismatch_rref.test | COMPILE_FAIL | 0.238130 | 0.490522 | 0.613684 | — | — | — |
| fail_binding_convert_no_mapping.test | COMPILE_FAIL | 0.231034 | 0.486129 | 0.592906 | — | — | — |
| fail_increment_discard_const.test | COMPILE_FAIL | 0.237314 | 0.482784 | 0.571914 | — | — | — |
| fail_not_incrementable.test | COMPILE_FAIL | 0.249829 | 0.515474 | 0.645781 | — | — | — |
| fail_ref_assign.test | COMPILE_FAIL | 0.235101 | 0.482738 | 0.599806 | — | — | — |
| fail_cref_assign.test | COMPILE_FAIL | 0.236647 | 0.480790 | 0.593801 | — | — | — |
| fail_rref_assign.test | COMPILE_FAIL | 0.239455 | 0.486608 | 0.604768 | — | — | — |
| fail_ref_discard_const.test | COMPILE_FAIL | 0.235270 | 0.473305 | 0.617583 | — | — | — |
| fail_ref_discard_const_convert.test | COMPILE_FAIL | 0.238948 | 0.517351 | 0.590740 | — | — | — |
| fail_ref_discard_const_convert_ref.test | COMPILE_FAIL | 0.239736 | 0.520213 | 0.637133 | — | — | — |
| fail_ref_discard_const_convert_cref.test | COMPILE_FAIL | 0.242112 | 0.532806 | 0.641338 | — | — | — |
| fail_ref_discard_const_init.test | COMPILE_FAIL | 0.235620 | 0.498889 | 0.556514 | — | — | — |
| fail_any_cast_discard_const1.test | COMPILE_FAIL | 0.233724 | 0.506294 | 0.638486 | — | — | — |
| fail_any_cast_discard_const2.test | COMPILE_FAIL | 0.239182 | 0.509618 | 0.643249 | — | — | — |
| fail_any_cast_discard_const3.test | COMPILE_FAIL | 0.239591 | 0.508241 | 0.614495 | — | — | — |
| fail_any_cast_discard_const4.test | COMPILE_FAIL | 0.239079 | 0.504484 | 0.635675 | — | — | — |
| fail_any_cast_discard_const5.test | COMPILE_FAIL | 0.245165 | 0.518692 | 0.640093 | — | — | — |
| fail_any_cast_discard_const6.test | COMPILE_FAIL | 0.231503 | 0.508825 | 0.614243 | — | — | — |
| fail_any_cast_pointer_to_ref.test | COMPILE_FAIL | 0.200534 | 0.412189 | 0.452782 | — | — | — |
| fail_any_cast_pointer_to_val.test | COMPILE_FAIL | 0.182115 | 0.433448 | 0.526079 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.970× | 0.969×, 0.971× | 0.999× |
| clang | 0.965× | 0.968×, 0.962× | 0.998× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| test_add.test | 10 | 0.001405s | 0.001371s | 0.001336s | byte equality observed |
| test_add_assign.test | 10 | 0.001396s | 0.001371s | 0.001374s | byte equality observed |
| test_any_cast.test | 10 | 0.001512s | 0.001480s | 0.001462s | byte equality observed |
| test_assign.test | 5 | 0.003983s | 0.003281s | 0.003747s | byte equality observed |
| test_binding.test | 10 | 0.001329s | 0.001323s | 0.001260s | byte equality observed |
| test_binding_of.test | 10 | 0.001296s | 0.001278s | 0.001239s | byte equality observed |
| test_callable.test | 9 | 0.001751s | 0.001710s | 0.001694s | byte equality observed |
| test_construct.test | 7 | 0.002289s | 0.002237s | 0.002143s | byte equality observed |
| test_construct_cref.test | 10 | 0.001664s | 0.001633s | 0.001625s | byte equality observed |
| test_construct_ref.test | 10 | 0.001558s | 0.001490s | 0.001475s | byte equality observed |
| test_deduced.test | 10 | 0.001301s | 0.001280s | 0.001254s | byte equality observed |
| test_dereference.test | 10 | 0.001350s | 0.001272s | 0.001293s | byte equality observed |
| test_dynamic_any_cast.test | 10 | 0.001649s | 0.001613s | 0.001578s | byte equality observed |
| test_equal.test | 10 | 0.001454s | 0.001476s | 0.001459s | byte equality observed |
| test_forward_iterator.test | 10 | 0.001315s | 0.001335s | 0.001303s | byte equality observed |
| test_free.test | 10 | 0.001435s | 0.001437s | 0.001411s | byte equality observed |
| test_increment.test | 10 | 0.001294s | 0.001281s | 0.001282s | byte equality observed |
| test_is_empty.test | 10 | 0.001308s | 0.001248s | 0.001272s | byte equality observed |
| test_less.test | 10 | 0.001537s | 0.001538s | 0.001500s | byte equality observed |
| test_limits.test | 10 | 0.001407s | 0.001347s | 0.001338s | byte equality observed |
| test_member.test | 10 | 0.001653s | 0.001625s | 0.001605s | byte equality observed |
| test_negate.test | 10 | 0.001283s | 0.001267s | 0.001256s | byte equality observed |
| test_nested.test | 10 | 0.001323s | 0.001293s | 0.001262s | byte equality observed |
| test_null.test | 10 | 0.001306s | 0.001311s | 0.001279s | byte equality observed |
| test_reference.test | 10 | 0.001337s | 0.001327s | 0.001286s | byte equality observed |
| test_relaxed.test | 10 | 0.001335s | 0.001239s | 0.001275s | byte equality observed |
| test_same_type.test | 10 | 0.001321s | 0.001333s | 0.001285s | byte equality observed |
| test_stream.test | 10 | 0.001590s | 0.001571s | 0.001534s | byte equality observed |
| test_subscript.test | 10 | 0.001375s | 0.001319s | 0.001328s | byte equality observed |
| test_tuple.test | 10 | 0.001370s | 0.001301s | 0.001325s | byte equality observed |
| test_typeid_of.test | 10 | 0.001368s | 0.001336s | 0.001323s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
