# libs/type_erasure/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| test_binding.test | RUN | 0.428910 | 1.821788 | 1.512208 | 0.002391 | 0.002449 | 0.002244 |
| test_increment.test | RUN | 0.414142 | 1.367830 | 1.313080 | 0.002346 | 0.002490 | 0.002577 |
| test_add.test | RUN | 0.526577 | 2.233096 | 1.998315 | 0.002495 | 0.002655 | 0.002743 |
| test_add_assign.test | RUN | 0.563145 | 2.368453 | 2.044777 | 0.002545 | 0.002435 | 0.002427 |
| test_callable.test | RUN | 0.916618 | 4.181810 | 4.618493 | 0.003270 | 0.003637 | 0.003465 |
| test_reference.test | RUN | 0.431821 | 1.685731 | 1.432516 | 0.002316 | 0.002659 | 0.002507 |
| test_construct.test | RUN | 2.112206 | 20.791728 | 13.690372 | 0.004483 | 0.004485 | 0.004248 |
| test_relaxed.test | RUN | 0.409586 | 1.190686 | 1.226941 | 0.002054 | 0.002615 | 0.002440 |
| test_assign.test | RUN | 5.495740 | 67.579165 | 50.368018 | 0.006885 | 0.004066 | 0.004581 |
| test_construct_ref.test | RUN | 0.544616 | 2.920588 | 2.034365 | 0.003074 | 0.002923 | 0.002638 |
| test_construct_cref.test | RUN | 0.593410 | 2.744897 | 2.539934 | 0.003265 | 0.003120 | 0.002915 |
| test_any_cast.test | RUN | 0.513804 | 2.849816 | 1.950765 | 0.002859 | 0.003234 | 0.002756 |
| test_binding_of.test | RUN | 0.408501 | 1.081819 | 1.138890 | 0.002099 | 0.002252 | 0.002151 |
| test_typeid_of.test | RUN | 0.434304 | 1.609775 | 1.311281 | 0.002617 | 0.002540 | 0.002297 |
| test_nested.test | RUN | 0.461803 | 1.556205 | 1.518416 | 0.002374 | 0.002295 | 0.002438 |
| test_less.test | RUN | 0.630494 | 3.026490 | 2.501741 | 0.002853 | 0.002928 | 0.002759 |
| test_equal.test | RUN | 0.555675 | 2.901940 | 2.099067 | 0.002784 | 0.002881 | 0.002569 |
| test_negate.test | RUN | 0.402475 | 1.132690 | 1.216093 | 0.002300 | 0.002460 | 0.002289 |
| test_dereference.test | RUN | 0.456955 | 1.461781 | 1.451686 | 0.002310 | 0.002772 | 0.002205 |
| test_subscript.test | RUN | 0.458519 | 1.674461 | 1.530725 | 0.002480 | 0.002247 | 0.002368 |
| test_forward_iterator.test | RUN | 0.540667 | 1.847816 | 1.850910 | 0.002513 | 0.002370 | 0.002336 |
| test_tuple.test | RUN | 0.480997 | 1.916066 | 1.581860 | 0.002666 | 0.002538 | 0.002389 |
| test_stream.test | RUN | 0.618564 | 3.175109 | 2.394728 | 0.003411 | 0.002889 | 0.002964 |
| test_deduced.test | RUN | 0.400340 | 1.088832 | 1.175328 | 0.002141 | 0.003056 | 0.002243 |
| test_same_type.test | RUN | 0.465162 | 1.543941 | 1.457488 | 0.003429 | 0.002404 | 0.002437 |
| test_member.test | RUN | 0.586118 | 2.993191 | 2.436064 | 0.002994 | 0.003208 | 0.003402 |
| test_null.test | RUN | 0.402527 | 1.431187 | 1.174808 | 0.002269 | 0.002497 | 0.002575 |
| test_free.test | RUN | 0.529536 | 2.527015 | 1.794623 | 0.002879 | 0.002697 | 0.002275 |
| test_is_empty.test | RUN | 0.381626 | 1.246908 | 1.108923 | 0.002308 | 0.002232 | 0.002399 |
| test_dynamic_any_cast.test | RUN | 0.758719 | 3.712708 | 3.600476 | 0.003043 | 0.002971 | 0.003024 |
| test_limits.test | RUN | 0.666724 | 2.526786 | 2.346996 | 0.002312 | 0.002801 | 0.002392 |
| test_param.test | COMPILE | 0.259992 | 0.694782 | 0.759726 | — | — | — |
| test_is_subconcept.test | COMPILE | 0.250227 | 0.516808 | 0.658786 | — | — | — |
| test_sfinae.test | COMPILE | 0.255130 | 0.541465 | 0.706136 | — | — | — |
| test_interface_order.test | COMPILE | 0.246828 | 0.515268 | 0.687721 | — | — | — |
| test_is_placeholder.test | COMPILE | 0.029652 | 0.049486 | 0.055699 | — | — | — |
| fail_default_construct.test | COMPILE_FAIL | 0.238835 | 0.501555 | 0.630329 | — | — | — |
| fail_construct_mismatch.test | COMPILE_FAIL | 0.240854 | 0.510133 | 0.620067 | — | — | — |
| fail_construct_mismatch_ref.test | COMPILE_FAIL | 0.238166 | 0.503624 | 0.576826 | — | — | — |
| fail_construct_mismatch_cref.test | COMPILE_FAIL | 0.233718 | 0.505727 | 0.610139 | — | — | — |
| fail_construct_mismatch_rref.test | COMPILE_FAIL | 0.242488 | 0.503402 | 0.611003 | — | — | — |
| fail_binding_convert_no_mapping.test | COMPILE_FAIL | 0.230582 | 0.495417 | 0.560280 | — | — | — |
| fail_increment_discard_const.test | COMPILE_FAIL | 0.239116 | 0.510601 | 0.613615 | — | — | — |
| fail_not_incrementable.test | COMPILE_FAIL | 0.248658 | 0.508428 | 0.645511 | — | — | — |
| fail_ref_assign.test | COMPILE_FAIL | 0.236568 | 0.479419 | 0.562654 | — | — | — |
| fail_cref_assign.test | COMPILE_FAIL | 0.232865 | 0.503108 | 0.605038 | — | — | — |
| fail_rref_assign.test | COMPILE_FAIL | 0.235869 | 0.492802 | 0.570874 | — | — | — |
| fail_ref_discard_const.test | COMPILE_FAIL | 0.232096 | 0.487063 | 0.615297 | — | — | — |
| fail_ref_discard_const_convert.test | COMPILE_FAIL | 0.236756 | 0.531106 | 0.631929 | — | — | — |
| fail_ref_discard_const_convert_ref.test | COMPILE_FAIL | 0.239745 | 0.527327 | 0.635364 | — | — | — |
| fail_ref_discard_const_convert_cref.test | COMPILE_FAIL | 0.241575 | 0.536019 | 0.634713 | — | — | — |
| fail_ref_discard_const_init.test | COMPILE_FAIL | 0.233710 | 0.504782 | 0.597314 | — | — | — |
| fail_any_cast_discard_const1.test | COMPILE_FAIL | 0.238127 | 0.505941 | 0.601809 | — | — | — |
| fail_any_cast_discard_const2.test | COMPILE_FAIL | 0.237840 | 0.505086 | 0.642050 | — | — | — |
| fail_any_cast_discard_const3.test | COMPILE_FAIL | 0.243002 | 0.514445 | 0.649670 | — | — | — |
| fail_any_cast_discard_const4.test | COMPILE_FAIL | 0.241829 | 0.505948 | 0.631769 | — | — | — |
| fail_any_cast_discard_const5.test | COMPILE_FAIL | 0.238771 | 0.519145 | 0.644034 | — | — | — |
| fail_any_cast_discard_const6.test | COMPILE_FAIL | 0.239624 | 0.511077 | 0.644887 | — | — | — |
| fail_any_cast_pointer_to_ref.test | COMPILE_FAIL | 0.219937 | 0.397508 | 0.611306 | — | — | — |
| fail_any_cast_pointer_to_val.test | COMPILE_FAIL | 0.189272 | 0.450579 | 0.524550 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.965× | 0.967×, 0.963× | 0.993× |
| clang | 0.968× | 0.969×, 0.966× | 0.997× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| test_add.test | 10 | 0.001399s | 0.001369s | 0.001377s | byte equality observed |
| test_add_assign.test | 10 | 0.001384s | 0.001362s | 0.001332s | byte equality observed |
| test_any_cast.test | 10 | 0.001534s | 0.001435s | 0.001430s | byte equality observed |
| test_assign.test | 5 | 0.003949s | 0.003313s | 0.003846s | byte equality observed |
| test_binding.test | 10 | 0.001297s | 0.001281s | 0.001250s | byte equality observed |
| test_binding_of.test | 10 | 0.001259s | 0.001256s | 0.001237s | byte equality observed |
| test_callable.test | 10 | 0.001766s | 0.001735s | 0.001680s | byte equality observed |
| test_construct.test | 8 | 0.002247s | 0.002194s | 0.002195s | byte equality observed |
| test_construct_cref.test | 10 | 0.001641s | 0.001591s | 0.001620s | byte equality observed |
| test_construct_ref.test | 10 | 0.001534s | 0.001522s | 0.001476s | byte equality observed |
| test_deduced.test | 10 | 0.001281s | 0.001261s | 0.001237s | byte equality observed |
| test_dereference.test | 10 | 0.001331s | 0.001303s | 0.001280s | byte equality observed |
| test_dynamic_any_cast.test | 9 | 0.001618s | 0.001605s | 0.001576s | byte equality observed |
| test_equal.test | 9 | 0.001451s | 0.001427s | 0.001425s | byte equality observed |
| test_forward_iterator.test | 10 | 0.001322s | 0.001312s | 0.001268s | byte equality observed |
| test_free.test | 8 | 0.001452s | 0.001418s | 0.001433s | byte equality observed |
| test_increment.test | 10 | 0.001320s | 0.001330s | 0.001292s | byte equality observed |
| test_is_empty.test | 10 | 0.001303s | 0.001253s | 0.001270s | byte equality observed |
| test_less.test | 10 | 0.001540s | 0.001502s | 0.001465s | byte equality observed |
| test_limits.test | 10 | 0.001386s | 0.001355s | 0.001350s | byte equality observed |
| test_member.test | 10 | 0.001632s | 0.001611s | 0.001610s | byte equality observed |
| test_negate.test | 10 | 0.001296s | 0.001258s | 0.001232s | byte equality observed |
| test_nested.test | 10 | 0.001282s | 0.001279s | 0.001233s | byte equality observed |
| test_null.test | 10 | 0.001323s | 0.001278s | 0.001258s | byte equality observed |
| test_reference.test | 10 | 0.001333s | 0.001308s | 0.001272s | byte equality observed |
| test_relaxed.test | 10 | 0.001309s | 0.001278s | 0.001246s | byte equality observed |
| test_same_type.test | 10 | 0.001331s | 0.001301s | 0.001269s | byte equality observed |
| test_stream.test | 10 | 0.001581s | 0.001561s | 0.001533s | byte equality observed |
| test_subscript.test | 10 | 0.001366s | 0.001338s | 0.001325s | byte equality observed |
| test_tuple.test | 10 | 0.001356s | 0.001323s | 0.001281s | byte equality observed |
| test_typeid_of.test | 10 | 0.001351s | 0.001341s | 0.001308s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
