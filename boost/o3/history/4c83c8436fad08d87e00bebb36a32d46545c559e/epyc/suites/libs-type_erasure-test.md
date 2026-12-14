# libs/type_erasure/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| test_binding.test | RUN | 0.710239 | 2.770915 | 2.845833 | 0.003269 | 0.003537 | 0.004013 |
| test_increment.test | RUN | 0.667085 | 2.099541 | 2.473714 | 0.003817 | 0.003558 | 0.004045 |
| test_add.test | RUN | 0.844556 | 3.314145 | 3.515184 | 0.003979 | 0.004219 | 0.004449 |
| test_add_assign.test | RUN | 0.929020 | 3.518403 | 3.702397 | 0.004517 | 0.004465 | 0.004509 |
| test_callable.test | RUN | 1.409876 | 6.026269 | 7.776699 | 0.007796 | 0.006794 | 0.007873 |
| test_reference.test | RUN | 0.709443 | 2.468987 | 2.539087 | 0.004058 | 0.004601 | 0.004262 |
| test_construct.test | RUN | 3.078471 | 28.187451 | 22.412902 | 0.009410 | 0.009272 | 0.010585 |
| test_relaxed.test | RUN | 0.636208 | 1.745420 | 2.321880 | 0.003747 | 0.003572 | 0.003773 |
| test_assign.test | RUN | 7.509454 | 87.167025 | 72.764675 | 0.014051 | 0.007991 | 0.008722 |
| test_construct_ref.test | RUN | 0.851174 | 4.283787 | 3.567546 | 0.005451 | 0.005937 | 0.005959 |
| test_construct_cref.test | RUN | 0.978213 | 4.184880 | 4.519897 | 0.006081 | 0.006791 | 0.006961 |
| test_any_cast.test | RUN | 0.817443 | 4.125158 | 3.477414 | 0.005010 | 0.004899 | 0.005304 |
| test_binding_of.test | RUN | 0.657645 | 1.707380 | 2.252453 | 0.003650 | 0.003473 | 0.003752 |
| test_typeid_of.test | RUN | 0.673758 | 2.293063 | 2.413092 | 0.004098 | 0.004117 | 0.004323 |
| test_nested.test | RUN | 0.748160 | 2.259304 | 2.858471 | 0.003887 | 0.003744 | 0.003976 |
| test_less.test | RUN | 0.971375 | 4.451396 | 4.431753 | 0.005681 | 0.005781 | 0.005958 |
| test_equal.test | RUN | 0.880507 | 4.209323 | 3.647545 | 0.004988 | 0.005137 | 0.005378 |
| test_negate.test | RUN | 0.639979 | 1.652077 | 2.219201 | 0.003774 | 0.003388 | 0.003329 |
| test_dereference.test | RUN | 0.703558 | 2.115590 | 2.715362 | 0.003788 | 0.003703 | 0.004262 |
| test_subscript.test | RUN | 0.726728 | 2.417118 | 2.656474 | 0.003723 | 0.004152 | 0.004582 |
| test_forward_iterator.test | RUN | 0.851574 | 2.694361 | 2.965676 | 0.003778 | 0.004145 | 0.003656 |
| test_tuple.test | RUN | 0.784611 | 2.700441 | 2.873507 | 0.004244 | 0.004037 | 0.003627 |
| test_stream.test | RUN | 0.998363 | 4.341517 | 4.229893 | 0.005664 | 0.005248 | 0.005015 |
| test_deduced.test | RUN | 0.632748 | 1.609775 | 2.275295 | 0.003475 | 0.003349 | 0.003729 |
| test_same_type.test | RUN | 0.710744 | 2.203457 | 2.686386 | 0.003872 | 0.004180 | 0.003829 |
| test_member.test | RUN | 0.934491 | 4.500725 | 3.810354 | 0.005990 | 0.005887 | 0.006148 |
| test_null.test | RUN | 0.671584 | 2.129761 | 2.361823 | 0.003735 | 0.003537 | 0.004108 |
| test_free.test | RUN | 0.814163 | 3.747721 | 3.300211 | 0.005156 | 0.004730 | 0.004857 |
| test_is_empty.test | RUN | 0.628045 | 1.772903 | 2.247140 | 0.004076 | 0.003355 | 0.003888 |
| test_dynamic_any_cast.test | RUN | 1.172374 | 5.270350 | 6.203625 | 0.006184 | 0.006609 | 0.006435 |
| test_limits.test | RUN | 1.119972 | 3.674224 | 3.908526 | 0.003846 | 0.003864 | 0.004121 |
| test_param.test | COMPILE | 0.435436 | 0.990672 | 1.459073 | — | — | — |
| test_is_subconcept.test | COMPILE | 0.425177 | 0.814366 | 1.316539 | — | — | — |
| test_sfinae.test | COMPILE | 0.425050 | 0.813075 | 1.134925 | — | — | — |
| test_interface_order.test | COMPILE | 0.420140 | 0.792221 | 1.279215 | — | — | — |
| test_is_placeholder.test | COMPILE | 0.052071 | 0.080485 | 0.083544 | — | — | — |
| fail_default_construct.test | COMPILE_FAIL | 0.411435 | 0.763307 | 1.049691 | — | — | — |
| fail_construct_mismatch.test | COMPILE_FAIL | 0.415375 | 0.810877 | 1.181031 | — | — | — |
| fail_construct_mismatch_ref.test | COMPILE_FAIL | 0.401747 | 0.699769 | 1.200204 | — | — | — |
| fail_construct_mismatch_cref.test | COMPILE_FAIL | 0.404119 | 0.786067 | 1.154305 | — | — | — |
| fail_construct_mismatch_rref.test | COMPILE_FAIL | 0.402649 | 0.801601 | 1.219834 | — | — | — |
| fail_binding_convert_no_mapping.test | COMPILE_FAIL | 0.395083 | 0.735197 | 1.092618 | — | — | — |
| fail_increment_discard_const.test | COMPILE_FAIL | 0.399206 | 0.812415 | 1.066267 | — | — | — |
| fail_not_incrementable.test | COMPILE_FAIL | 0.424615 | 0.837663 | 1.231880 | — | — | — |
| fail_ref_assign.test | COMPILE_FAIL | 0.401512 | 0.745021 | 1.173169 | — | — | — |
| fail_cref_assign.test | COMPILE_FAIL | 0.406120 | 0.796567 | 1.106752 | — | — | — |
| fail_rref_assign.test | COMPILE_FAIL | 0.406611 | 0.796335 | 1.209471 | — | — | — |
| fail_ref_discard_const.test | COMPILE_FAIL | 0.394922 | 0.791434 | 1.231901 | — | — | — |
| fail_ref_discard_const_convert.test | COMPILE_FAIL | 0.407338 | 0.848226 | 1.179127 | — | — | — |
| fail_ref_discard_const_convert_ref.test | COMPILE_FAIL | 0.423397 | 0.843713 | 1.267321 | — | — | — |
| fail_ref_discard_const_convert_cref.test | COMPILE_FAIL | 0.408136 | 0.865965 | 1.272765 | — | — | — |
| fail_ref_discard_const_init.test | COMPILE_FAIL | 0.402845 | 0.780994 | 1.008341 | — | — | — |
| fail_any_cast_discard_const1.test | COMPILE_FAIL | 0.409608 | 0.823863 | 1.268062 | — | — | — |
| fail_any_cast_discard_const2.test | COMPILE_FAIL | 0.416637 | 0.793694 | 1.088004 | — | — | — |
| fail_any_cast_discard_const3.test | COMPILE_FAIL | 0.409979 | 0.820019 | 1.249373 | — | — | — |
| fail_any_cast_discard_const4.test | COMPILE_FAIL | 0.413468 | 0.759175 | 1.253765 | — | — | — |
| fail_any_cast_discard_const5.test | COMPILE_FAIL | 0.413495 | 0.829861 | 1.097351 | — | — | — |
| fail_any_cast_discard_const6.test | COMPILE_FAIL | 0.360983 | 0.817841 | 1.258999 | — | — | — |
| fail_any_cast_pointer_to_ref.test | COMPILE_FAIL | 0.313297 | 0.792740 | 0.987037 | — | — | — |
| fail_any_cast_pointer_to_val.test | COMPILE_FAIL | 0.294590 | 0.663404 | 0.981720 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.967× | 0.964×, 0.971× | 1.003× |
| clang | 0.963× | 0.958×, 0.968× | 0.995× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1359 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| test_add.test | 8 | 0.002883s | 0.002852s | 0.002823s | byte equality observed |
| test_add_assign.test | 8 | 0.002892s | 0.002787s | 0.002763s | byte equality observed |
| test_any_cast.test | 7 | 0.003393s | 0.003293s | 0.003191s | byte equality observed |
| test_assign.test | 3 | 0.010397s | 0.008341s | 0.009530s | byte equality observed |
| test_binding.test | 9 | 0.002702s | 0.002637s | 0.002593s | byte equality observed |
| test_binding_of.test | 6 | 0.002485s | 0.002478s | 0.002472s | byte equality observed |
| test_callable.test | 6 | 0.004384s | 0.004323s | 0.004342s | byte equality observed |
| test_construct.test | 5 | 0.005600s | 0.005628s | 0.005577s | byte equality observed |
| test_construct_cref.test | 6 | 0.003876s | 0.003878s | 0.003904s | byte equality observed |
| test_construct_ref.test | 7 | 0.003500s | 0.003483s | 0.003426s | byte equality observed |
| test_deduced.test | 9 | 0.002527s | 0.002453s | 0.002450s | byte equality observed |
| test_dereference.test | 8 | 0.002724s | 0.002671s | 0.002671s | byte equality observed |
| test_dynamic_any_cast.test | 6 | 0.003919s | 0.003857s | 0.003748s | byte equality observed |
| test_equal.test | 7 | 0.003247s | 0.003246s | 0.003205s | byte equality observed |
| test_forward_iterator.test | 8 | 0.002711s | 0.002643s | 0.002617s | byte equality observed |
| test_free.test | 7 | 0.003310s | 0.003248s | 0.003139s | byte equality observed |
| test_increment.test | 8 | 0.002679s | 0.002586s | 0.002513s | byte equality observed |
| test_is_empty.test | 8 | 0.002686s | 0.002566s | 0.002547s | byte equality observed |
| test_less.test | 7 | 0.003550s | 0.003521s | 0.003447s | byte equality observed |
| test_limits.test | 8 | 0.002880s | 0.002753s | 0.002739s | byte equality observed |
| test_member.test | 6 | 0.004127s | 0.003972s | 0.003838s | byte equality observed |
| test_negate.test | 8 | 0.002566s | 0.002442s | 0.002447s | byte equality observed |
| test_nested.test | 9 | 0.002600s | 0.002564s | 0.002546s | byte equality observed |
| test_null.test | 8 | 0.002693s | 0.002698s | 0.002641s | byte equality observed |
| test_reference.test | 8 | 0.002808s | 0.002789s | 0.002657s | byte equality observed |
| test_relaxed.test | 9 | 0.002597s | 0.002531s | 0.002488s | byte equality observed |
| test_same_type.test | 9 | 0.002726s | 0.002677s | 0.002674s | byte equality observed |
| test_stream.test | 6 | 0.003772s | 0.003684s | 0.003603s | byte equality observed |
| test_subscript.test | 8 | 0.002831s | 0.002740s | 0.002757s | byte equality observed |
| test_tuple.test | 8 | 0.002823s | 0.002727s | 0.002759s | byte equality observed |
| test_typeid_of.test | 8 | 0.002787s | 0.002823s | 0.002766s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
