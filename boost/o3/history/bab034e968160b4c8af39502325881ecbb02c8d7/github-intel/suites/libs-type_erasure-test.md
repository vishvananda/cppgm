# libs/type_erasure/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| test_binding.test | RUN | 0.436023 | 2.331386 | 2.761937 | 0.002471 | 0.005881 | 0.006493 |
| test_increment.test | RUN | 0.411385 | 1.906515 | 1.638250 | 0.002397 | 0.004749 | 0.003131 |
| test_add.test | RUN | 0.568618 | 3.078477 | 2.471982 | 0.002772 | 0.005242 | 0.002713 |
| test_add_assign.test | RUN | 0.563470 | 3.200291 | 2.607140 | 0.002671 | 0.005806 | 0.003491 |
| test_callable.test | RUN | 0.937022 | 6.235648 | 5.698821 | 0.003340 | 0.007452 | 0.004255 |
| test_reference.test | RUN | 0.433704 | 2.382439 | 1.684179 | 0.002416 | 0.005227 | 0.003224 |
| test_construct.test | RUN | 2.225017 | 43.298220 | 17.983286 | 0.004336 | 0.007077 | 0.006045 |
| test_relaxed.test | RUN | 0.435350 | 1.646709 | 1.423161 | 0.002271 | 0.004528 | 0.003157 |
| test_assign.test | RUN | 5.967476 | 121.215104 | 66.134455 | 0.007746 | 0.004429 | 0.004823 |
| test_construct_ref.test | RUN | 0.543377 | 4.069148 | 2.481876 | 0.002876 | 0.005335 | 0.004052 |
| test_construct_cref.test | RUN | 0.629254 | 4.063592 | 3.344775 | 0.003099 | 0.006967 | 0.004608 |
| test_any_cast.test | RUN | 0.511991 | 4.047356 | 2.953026 | 0.002990 | 0.004955 | 0.003595 |
| test_binding_of.test | RUN | 0.399649 | 1.635026 | 1.397301 | 0.002278 | 0.007375 | 0.003735 |
| test_typeid_of.test | RUN | 0.443687 | 2.041603 | 1.527761 | 0.002512 | 0.004377 | 0.005387 |
| test_nested.test | RUN | 0.479563 | 2.032606 | 1.834892 | 0.002400 | 0.004302 | 0.003854 |
| test_less.test | RUN | 0.640076 | 4.130849 | 3.134206 | 0.002892 | 0.005263 | 0.003811 |
| test_equal.test | RUN | 0.612915 | 3.905887 | 2.618675 | 0.003631 | 0.004998 | 0.004209 |
| test_negate.test | RUN | 0.416496 | 1.669753 | 1.497206 | 0.002379 | 0.005456 | 0.003300 |
| test_dereference.test | RUN | 0.492188 | 2.424863 | 1.806232 | 0.002387 | 0.004939 | 0.002866 |
| test_subscript.test | RUN | 0.513275 | 3.002614 | 1.791273 | 0.002789 | 0.006319 | 0.002531 |
| test_forward_iterator.test | RUN | 0.563295 | 2.672296 | 2.115971 | 0.002327 | 0.005609 | 0.002440 |
| test_tuple.test | RUN | 0.521112 | 2.645004 | 1.688486 | 0.002539 | 0.006050 | 0.003048 |
| test_stream.test | RUN | 0.702085 | 4.892224 | 3.268768 | 0.003098 | 0.005490 | 0.004682 |
| test_deduced.test | RUN | 0.417545 | 1.583756 | 1.497714 | 0.002192 | 0.005707 | 0.003420 |
| test_same_type.test | RUN | 0.462156 | 2.220592 | 1.848708 | 0.002486 | 0.004986 | 0.004028 |
| test_member.test | RUN | 0.598288 | 4.402921 | 3.088712 | 0.003570 | 0.006208 | 0.004101 |
| test_null.test | RUN | 0.421900 | 1.948350 | 1.498188 | 0.002764 | 0.005803 | 0.003656 |
| test_free.test | RUN | 0.588090 | 3.445070 | 2.188825 | 0.002663 | 0.004975 | 0.003270 |
| test_is_empty.test | RUN | 0.411721 | 1.700462 | 1.339229 | 0.002596 | 0.004126 | 0.003385 |
| test_dynamic_any_cast.test | RUN | 0.846911 | 5.272023 | 4.035620 | 0.004008 | 0.006032 | 0.004955 |
| test_limits.test | RUN | 0.807600 | 3.529809 | 2.699914 | 0.002430 | 0.004551 | 0.003953 |
| test_param.test | COMPILE | 0.324112 | 0.887653 | 0.796904 | — | — | — |
| test_is_subconcept.test | COMPILE | 0.267384 | 0.726686 | 0.670555 | — | — | — |
| test_sfinae.test | COMPILE | 0.261786 | 0.736995 | 0.735400 | — | — | — |
| test_interface_order.test | COMPILE | 0.253011 | 0.680802 | 0.857124 | — | — | — |
| test_is_placeholder.test | COMPILE | 0.030763 | 0.060406 | 0.069900 | — | — | — |
| fail_default_construct.test | COMPILE_FAIL | 0.244198 | 0.690293 | 0.716889 | — | — | — |
| fail_construct_mismatch.test | COMPILE_FAIL | 0.244559 | 0.701261 | 0.685420 | — | — | — |
| fail_construct_mismatch_ref.test | COMPILE_FAIL | 0.243801 | 0.697108 | 0.644179 | — | — | — |
| fail_construct_mismatch_cref.test | COMPILE_FAIL | 0.243864 | 0.685787 | 0.707869 | — | — | — |
| fail_construct_mismatch_rref.test | COMPILE_FAIL | 0.244589 | 0.724664 | 0.733644 | — | — | — |
| fail_binding_convert_no_mapping.test | COMPILE_FAIL | 0.238374 | 0.668887 | 0.709943 | — | — | — |
| fail_increment_discard_const.test | COMPILE_FAIL | 0.249560 | 0.708612 | 0.715337 | — | — | — |
| fail_not_incrementable.test | COMPILE_FAIL | 0.262551 | 0.760395 | 0.757439 | — | — | — |
| fail_ref_assign.test | COMPILE_FAIL | 0.249272 | 0.718406 | 0.653821 | — | — | — |
| fail_cref_assign.test | COMPILE_FAIL | 0.245273 | 0.763613 | 0.710377 | — | — | — |
| fail_rref_assign.test | COMPILE_FAIL | 0.247788 | 0.743663 | 0.685671 | — | — | — |
| fail_ref_discard_const.test | COMPILE_FAIL | 0.248670 | 0.766832 | 0.692974 | — | — | — |
| fail_ref_discard_const_convert.test | COMPILE_FAIL | 0.252013 | 0.846319 | 0.684380 | — | — | — |
| fail_ref_discard_const_convert_ref.test | COMPILE_FAIL | 0.252074 | 0.845701 | 0.689431 | — | — | — |
| fail_ref_discard_const_convert_cref.test | COMPILE_FAIL | 0.250016 | 0.779258 | 0.643876 | — | — | — |
| fail_ref_discard_const_init.test | COMPILE_FAIL | 0.244721 | 0.705399 | 0.644823 | — | — | — |
| fail_any_cast_discard_const1.test | COMPILE_FAIL | 0.251330 | 0.718625 | 0.704662 | — | — | — |
| fail_any_cast_discard_const2.test | COMPILE_FAIL | 0.244686 | 0.723068 | 0.668455 | — | — | — |
| fail_any_cast_discard_const3.test | COMPILE_FAIL | 0.246778 | 0.705676 | 0.694024 | — | — | — |
| fail_any_cast_discard_const4.test | COMPILE_FAIL | 0.247579 | 0.704481 | 0.677051 | — | — | — |
| fail_any_cast_discard_const5.test | COMPILE_FAIL | 0.249959 | 0.695473 | 0.705006 | — | — | — |
| fail_any_cast_discard_const6.test | COMPILE_FAIL | 0.246811 | 0.689758 | 0.710156 | — | — | — |
| fail_any_cast_pointer_to_ref.test | COMPILE_FAIL | 0.239565 | 0.653750 | 0.620873 | — | — | — |
| fail_any_cast_pointer_to_val.test | COMPILE_FAIL | 0.233448 | 0.563231 | 0.662730 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.895×† | 1.010×, 0.780× | 1.147× |
| clang | 0.978× | 0.963×, 0.994× | 1.032× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| test_add.test | 8 | 0.001559s | 0.001711s | 0.001464s | byte equality observed |
| test_add_assign.test | 8 | 0.001492s | 0.001690s | 0.001392s | byte equality observed |
| test_any_cast.test | 8 | 0.001636s | 0.001752s | 0.001537s | byte equality observed |
| test_assign.test | 3 | 0.004691s | 0.004616s | 0.004164s | byte equality observed |
| test_binding.test | 10 | 0.001430s | 0.001594s | 0.001332s | byte equality observed |
| test_binding_of.test | 10 | 0.001388s | 0.001542s | 0.001245s | byte equality observed |
| test_callable.test | 7 | 0.001893s | 0.002001s | 0.001758s | byte equality observed |
| test_construct.test | 5 | 0.002377s | 0.002649s | 0.002228s | byte equality observed |
| test_construct_cref.test | 8 | 0.001788s | 0.001872s | 0.001667s | byte equality observed |
| test_construct_ref.test | 8 | 0.001673s | 0.001788s | 0.001573s | byte equality observed |
| test_deduced.test | 10 | 0.001392s | 0.001465s | 0.001294s | byte equality observed |
| test_dereference.test | 10 | 0.001445s | 0.001485s | 0.001365s | byte equality observed |
| test_dynamic_any_cast.test | 8 | 0.001801s | 0.001907s | 0.001716s | byte equality observed |
| test_equal.test | 9 | 0.001598s | 0.001651s | 0.001494s | byte equality observed |
| test_forward_iterator.test | 9 | 0.001501s | 0.001522s | 0.001317s | byte equality observed |
| test_free.test | 8 | 0.001587s | 0.001653s | 0.001475s | byte equality observed |
| test_increment.test | 9 | 0.001423s | 0.001573s | 0.001305s | byte equality observed |
| test_is_empty.test | 8 | 0.001433s | 0.001545s | 0.001283s | byte equality observed |
| test_less.test | 8 | 0.001648s | 0.001847s | 0.001503s | byte equality observed |
| test_limits.test | 9 | 0.001477s | 0.001654s | 0.001412s | byte equality observed |
| test_member.test | 9 | 0.001772s | 0.001919s | 0.001659s | byte equality observed |
| test_negate.test | 8 | 0.001402s | 0.001498s | 0.001272s | byte equality observed |
| test_nested.test | 9 | 0.001438s | 0.001536s | 0.001303s | byte equality observed |
| test_null.test | 9 | 0.001443s | 0.001528s | 0.001321s | byte equality observed |
| test_reference.test | 9 | 0.001401s | 0.001624s | 0.001326s | byte equality observed |
| test_relaxed.test | 9 | 0.001412s | 0.001568s | 0.001325s | byte equality observed |
| test_same_type.test | 9 | 0.001454s | 0.001533s | 0.001321s | byte equality observed |
| test_stream.test | 8 | 0.001731s | 0.001849s | 0.001599s | byte equality observed |
| test_subscript.test | 6 | 0.001537s | 0.001639s | 0.001379s | byte equality observed |
| test_tuple.test | 8 | 0.001509s | 0.001545s | 0.001354s | byte equality observed |
| test_typeid_of.test | 9 | 0.001574s | 0.001624s | 0.001388s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
