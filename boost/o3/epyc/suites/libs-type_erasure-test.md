# libs/type_erasure/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| test_binding.test | RUN | 0.732467 | 2.763203 | 2.818293 | 0.003576 | 0.004218 | 0.003877 |
| test_increment.test | RUN | 0.693468 | 2.080929 | 2.466013 | 0.003908 | 0.003732 | 0.003860 |
| test_add.test | RUN | 0.913272 | 3.334388 | 3.535005 | 0.004167 | 0.004161 | 0.004443 |
| test_add_assign.test | RUN | 0.899404 | 3.582320 | 3.776800 | 0.003912 | 0.004482 | 0.004608 |
| test_callable.test | RUN | 1.462680 | 6.027638 | 7.901980 | 0.007399 | 0.007687 | 0.007709 |
| test_reference.test | RUN | 0.715272 | 2.458854 | 2.538487 | 0.003848 | 0.004473 | 0.004370 |
| test_construct.test | RUN | 3.163924 | 27.751569 | 22.394620 | 0.009597 | 0.009869 | 0.009740 |
| test_relaxed.test | RUN | 0.651546 | 1.798523 | 2.292683 | 0.003848 | 0.003485 | 0.003851 |
| test_assign.test | RUN | 7.558755 | 85.629206 | 73.256028 | 0.014192 | 0.008235 | 0.008610 |
| test_construct_ref.test | RUN | 0.851557 | 4.235520 | 3.684523 | 0.005541 | 0.005287 | 0.005958 |
| test_construct_cref.test | RUN | 0.941180 | 3.942932 | 4.516700 | 0.006037 | 0.005926 | 0.006873 |
| test_any_cast.test | RUN | 0.807483 | 4.192310 | 3.605877 | 0.005103 | 0.005040 | 0.005423 |
| test_binding_of.test | RUN | 0.664775 | 1.682122 | 2.152108 | 0.003503 | 0.003531 | 0.003293 |
| test_typeid_of.test | RUN | 0.688331 | 2.296958 | 2.569658 | 0.004194 | 0.003839 | 0.004252 |
| test_nested.test | RUN | 0.764954 | 2.309380 | 2.727359 | 0.003853 | 0.003688 | 0.003899 |
| test_less.test | RUN | 0.966833 | 4.446886 | 4.546781 | 0.005671 | 0.005086 | 0.005088 |
| test_equal.test | RUN | 0.872086 | 4.274123 | 3.550375 | 0.004677 | 0.004563 | 0.005097 |
| test_negate.test | RUN | 0.644617 | 1.743367 | 2.113487 | 0.003487 | 0.003460 | 0.003463 |
| test_dereference.test | RUN | 0.720260 | 2.301660 | 2.567298 | 0.003861 | 0.003980 | 0.003230 |
| test_subscript.test | RUN | 0.744881 | 2.573035 | 2.730641 | 0.004202 | 0.003803 | 0.004400 |
| test_forward_iterator.test | RUN | 0.883175 | 2.863864 | 2.807025 | 0.003814 | 0.003860 | 0.003721 |
| test_tuple.test | RUN | 0.779318 | 2.907180 | 2.886961 | 0.003786 | 0.003705 | 0.004466 |
| test_stream.test | RUN | 0.997443 | 4.384722 | 4.443710 | 0.005222 | 0.005627 | 0.005609 |
| test_deduced.test | RUN | 0.644562 | 1.542763 | 2.022900 | 0.003418 | 0.003378 | 0.003141 |
| test_same_type.test | RUN | 0.696827 | 2.254282 | 2.719690 | 0.003753 | 0.003856 | 0.003755 |
| test_member.test | RUN | 0.933226 | 4.413006 | 3.867923 | 0.006325 | 0.006664 | 0.005648 |
| test_null.test | RUN | 0.661464 | 2.217258 | 2.152539 | 0.003794 | 0.003703 | 0.004087 |
| test_free.test | RUN | 0.807262 | 3.568387 | 3.310628 | 0.004782 | 0.005200 | 0.005463 |
| test_is_empty.test | RUN | 0.648063 | 1.848141 | 2.190825 | 0.003736 | 0.003976 | 0.004047 |
| test_dynamic_any_cast.test | RUN | 1.217509 | 5.054632 | 5.829384 | 0.005846 | 0.005549 | 0.005498 |
| test_limits.test | RUN | 1.126496 | 3.681713 | 4.064156 | 0.004104 | 0.003932 | 0.003569 |
| test_param.test | COMPILE | 0.441808 | 1.105375 | 1.487085 | — | — | — |
| test_is_subconcept.test | COMPILE | 0.427102 | 0.831831 | 1.314597 | — | — | — |
| test_sfinae.test | COMPILE | 0.426879 | 0.841556 | 1.268115 | — | — | — |
| test_interface_order.test | COMPILE | 0.427683 | 0.818303 | 1.164208 | — | — | — |
| test_is_placeholder.test | COMPILE | 0.052432 | 0.069824 | 0.085830 | — | — | — |
| fail_default_construct.test | COMPILE_FAIL | 0.421338 | 0.704420 | 1.030044 | — | — | — |
| fail_construct_mismatch.test | COMPILE_FAIL | 0.416381 | 0.779238 | 1.214200 | — | — | — |
| fail_construct_mismatch_ref.test | COMPILE_FAIL | 0.405045 | 0.794830 | 1.224265 | — | — | — |
| fail_construct_mismatch_cref.test | COMPILE_FAIL | 0.423567 | 0.744882 | 1.027589 | — | — | — |
| fail_construct_mismatch_rref.test | COMPILE_FAIL | 0.407610 | 0.790795 | 1.189599 | — | — | — |
| fail_binding_convert_no_mapping.test | COMPILE_FAIL | 0.394267 | 0.778788 | 1.191867 | — | — | — |
| fail_increment_discard_const.test | COMPILE_FAIL | 0.413009 | 0.801104 | 1.116548 | — | — | — |
| fail_not_incrementable.test | COMPILE_FAIL | 0.438652 | 0.814000 | 1.284636 | — | — | — |
| fail_ref_assign.test | COMPILE_FAIL | 0.405883 | 0.782025 | 1.186089 | — | — | — |
| fail_cref_assign.test | COMPILE_FAIL | 0.429460 | 0.800937 | 1.030481 | — | — | — |
| fail_rref_assign.test | COMPILE_FAIL | 0.405393 | 0.767362 | 1.207030 | — | — | — |
| fail_ref_discard_const.test | COMPILE_FAIL | 0.407280 | 0.799811 | 1.235260 | — | — | — |
| fail_ref_discard_const_convert.test | COMPILE_FAIL | 0.412541 | 0.856537 | 1.126865 | — | — | — |
| fail_ref_discard_const_convert_ref.test | COMPILE_FAIL | 0.410234 | 0.775763 | 1.279517 | — | — | — |
| fail_ref_discard_const_convert_cref.test | COMPILE_FAIL | 0.405522 | 0.838850 | 1.242504 | — | — | — |
| fail_ref_discard_const_init.test | COMPILE_FAIL | 0.398523 | 0.826160 | 1.048154 | — | — | — |
| fail_any_cast_discard_const1.test | COMPILE_FAIL | 0.408862 | 0.762613 | 1.263927 | — | — | — |
| fail_any_cast_discard_const2.test | COMPILE_FAIL | 0.417054 | 0.806741 | 1.100451 | — | — | — |
| fail_any_cast_discard_const3.test | COMPILE_FAIL | 0.414847 | 0.829608 | 1.275329 | — | — | — |
| fail_any_cast_discard_const4.test | COMPILE_FAIL | 0.417592 | 0.796672 | 1.068780 | — | — | — |
| fail_any_cast_discard_const5.test | COMPILE_FAIL | 0.418388 | 0.807288 | 1.258732 | — | — | — |
| fail_any_cast_discard_const6.test | COMPILE_FAIL | 0.418104 | 0.835070 | 1.256173 | — | — | — |
| fail_any_cast_pointer_to_ref.test | COMPILE_FAIL | 0.330654 | 0.776068 | 1.063886 | — | — | — |
| fail_any_cast_pointer_to_val.test | COMPILE_FAIL | 0.262286 | 0.540311 | 0.752657 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.967× | 0.964×, 0.969× | 1.006× |
| clang | 0.963× | 0.963×, 0.963× | 0.990× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| test_add.test | 8 | 0.002882s | 0.002812s | 0.002758s | byte equality observed |
| test_add_assign.test | 8 | 0.002829s | 0.002728s | 0.002771s | byte equality observed |
| test_any_cast.test | 7 | 0.003306s | 0.003234s | 0.003197s | byte equality observed |
| test_assign.test | 3 | 0.010153s | 0.008378s | 0.009284s | byte equality observed |
| test_binding.test | 9 | 0.002686s | 0.002647s | 0.002564s | byte equality observed |
| test_binding_of.test | 8 | 0.002476s | 0.002460s | 0.002430s | byte equality observed |
| test_callable.test | 6 | 0.004272s | 0.004139s | 0.004188s | byte equality observed |
| test_construct.test | 5 | 0.005710s | 0.005587s | 0.005383s | byte equality observed |
| test_construct_cref.test | 7 | 0.003839s | 0.003933s | 0.003815s | byte equality observed |
| test_construct_ref.test | 7 | 0.003432s | 0.003457s | 0.003310s | byte equality observed |
| test_deduced.test | 9 | 0.002500s | 0.002444s | 0.002383s | byte equality observed |
| test_dereference.test | 8 | 0.002684s | 0.002608s | 0.002573s | byte equality observed |
| test_dynamic_any_cast.test | 7 | 0.003854s | 0.003829s | 0.003740s | byte equality observed |
| test_equal.test | 7 | 0.003165s | 0.003099s | 0.003133s | byte equality observed |
| test_forward_iterator.test | 8 | 0.002719s | 0.002620s | 0.002557s | byte equality observed |
| test_free.test | 7 | 0.003211s | 0.003157s | 0.003124s | byte equality observed |
| test_increment.test | 9 | 0.002585s | 0.002552s | 0.002445s | byte equality observed |
| test_is_empty.test | 8 | 0.002637s | 0.002609s | 0.002483s | byte equality observed |
| test_less.test | 7 | 0.003423s | 0.003451s | 0.003439s | byte equality observed |
| test_limits.test | 8 | 0.002802s | 0.002784s | 0.002712s | byte equality observed |
| test_member.test | 6 | 0.004072s | 0.003823s | 0.003908s | byte equality observed |
| test_negate.test | 8 | 0.002515s | 0.002505s | 0.002450s | byte equality observed |
| test_nested.test | 7 | 0.002562s | 0.002593s | 0.002519s | byte equality observed |
| test_null.test | 7 | 0.002696s | 0.002671s | 0.002620s | byte equality observed |
| test_reference.test | 8 | 0.002762s | 0.002682s | 0.002649s | byte equality observed |
| test_relaxed.test | 9 | 0.002550s | 0.002415s | 0.002459s | byte equality observed |
| test_same_type.test | 9 | 0.002696s | 0.002612s | 0.002524s | byte equality observed |
| test_stream.test | 6 | 0.003734s | 0.003692s | 0.003526s | byte equality observed |
| test_subscript.test | 7 | 0.002794s | 0.002697s | 0.002565s | byte equality observed |
| test_tuple.test | 8 | 0.002780s | 0.002703s | 0.002708s | byte equality observed |
| test_typeid_of.test | 8 | 0.002725s | 0.002708s | 0.002613s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
