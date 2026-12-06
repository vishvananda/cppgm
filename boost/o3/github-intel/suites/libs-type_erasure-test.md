# libs/type_erasure/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| test_binding.test | RUN | 0.414521 | 1.762577 | 1.494800 | 0.002339 | 0.001985 | 0.001941 |
| test_increment.test | RUN | 0.397431 | 1.356994 | 1.256081 | 0.002189 | 0.002104 | 0.002083 |
| test_add.test | RUN | 0.525818 | 2.154119 | 1.896580 | 0.002317 | 0.002280 | 0.002074 |
| test_add_assign.test | RUN | 0.523128 | 2.326835 | 1.980953 | 0.002383 | 0.002359 | 0.001985 |
| test_callable.test | RUN | 0.861235 | 3.984377 | 4.333229 | 0.003248 | 0.003175 | 0.002974 |
| test_reference.test | RUN | 0.423811 | 1.632373 | 1.323555 | 0.002175 | 0.002480 | 0.002004 |
| test_construct.test | RUN | 2.030131 | 18.612587 | 13.331093 | 0.004034 | 0.003992 | 0.003765 |
| test_relaxed.test | RUN | 0.394102 | 1.129487 | 1.184096 | 0.001933 | 0.002252 | 0.002071 |
| test_assign.test | RUN | 5.289958 | 61.565906 | 45.060546 | 0.006602 | 0.003891 | 0.004273 |
| test_construct_ref.test | RUN | 0.497232 | 2.910026 | 1.937121 | 0.002778 | 0.002614 | 0.002413 |
| test_construct_cref.test | RUN | 0.582611 | 2.594642 | 2.486173 | 0.003301 | 0.003039 | 0.002742 |
| test_any_cast.test | RUN | 0.496871 | 2.760735 | 1.906658 | 0.002638 | 0.002538 | 0.002495 |
| test_binding_of.test | RUN | 0.367362 | 1.066947 | 1.101977 | 0.002182 | 0.002033 | 0.001841 |
| test_typeid_of.test | RUN | 0.409170 | 1.483479 | 1.300565 | 0.002272 | 0.002132 | 0.002264 |
| test_nested.test | RUN | 0.463374 | 1.475131 | 1.441394 | 0.002060 | 0.002064 | 0.001914 |
| test_less.test | RUN | 0.575066 | 2.890393 | 2.438755 | 0.002642 | 0.002580 | 0.002454 |
| test_equal.test | RUN | 0.532928 | 2.839559 | 1.961503 | 0.002611 | 0.002503 | 0.002337 |
| test_negate.test | RUN | 0.402161 | 1.131421 | 1.161920 | 0.002064 | 0.002129 | 0.001997 |
| test_dereference.test | RUN | 0.420254 | 1.485706 | 1.327372 | 0.002653 | 0.002366 | 0.001895 |
| test_subscript.test | RUN | 0.436850 | 1.650763 | 1.463497 | 0.002393 | 0.002313 | 0.002168 |
| test_forward_iterator.test | RUN | 0.513110 | 1.872858 | 1.587915 | 0.002392 | 0.002281 | 0.002121 |
| test_tuple.test | RUN | 0.465928 | 1.870798 | 1.526147 | 0.002367 | 0.002407 | 0.002176 |
| test_stream.test | RUN | 0.605260 | 3.155580 | 2.441090 | 0.002540 | 0.002827 | 0.002688 |
| test_deduced.test | RUN | 0.387003 | 1.100688 | 1.119336 | 0.002032 | 0.002171 | 0.001917 |
| test_same_type.test | RUN | 0.454198 | 1.419074 | 1.435491 | 0.002451 | 0.002267 | 0.002086 |
| test_member.test | RUN | 0.575991 | 3.025827 | 2.226097 | 0.003009 | 0.003028 | 0.002580 |
| test_null.test | RUN | 0.404083 | 1.426982 | 1.219857 | 0.002068 | 0.002286 | 0.002152 |
| test_free.test | RUN | 0.498283 | 2.461971 | 1.755550 | 0.002526 | 0.002534 | 0.002375 |
| test_is_empty.test | RUN | 0.375121 | 1.183622 | 1.154746 | 0.002206 | 0.002131 | 0.001981 |
| test_dynamic_any_cast.test | RUN | 0.729660 | 3.552546 | 3.297542 | 0.002800 | 0.002903 | 0.002910 |
| test_limits.test | RUN | 0.630239 | 2.471708 | 2.319602 | 0.002126 | 0.002299 | 0.002197 |
| test_param.test | COMPILE | 0.253666 | 0.663516 | 0.732928 | — | — | — |
| test_is_subconcept.test | COMPILE | 0.245452 | 0.512512 | 0.635734 | — | — | — |
| test_sfinae.test | COMPILE | 0.235869 | 0.503826 | 0.656709 | — | — | — |
| test_interface_order.test | COMPILE | 0.236841 | 0.505122 | 0.605641 | — | — | — |
| test_is_placeholder.test | COMPILE | 0.027581 | 0.048134 | 0.052010 | — | — | — |
| fail_default_construct.test | COMPILE_FAIL | 0.228789 | 0.493033 | 0.595878 | — | — | — |
| fail_construct_mismatch.test | COMPILE_FAIL | 0.234017 | 0.500662 | 0.604909 | — | — | — |
| fail_construct_mismatch_ref.test | COMPILE_FAIL | 0.230187 | 0.494484 | 0.566818 | — | — | — |
| fail_construct_mismatch_cref.test | COMPILE_FAIL | 0.228318 | 0.485143 | 0.594303 | — | — | — |
| fail_construct_mismatch_rref.test | COMPILE_FAIL | 0.231392 | 0.475364 | 0.598088 | — | — | — |
| fail_binding_convert_no_mapping.test | COMPILE_FAIL | 0.221342 | 0.483970 | 0.552044 | — | — | — |
| fail_increment_discard_const.test | COMPILE_FAIL | 0.230206 | 0.500083 | 0.595176 | — | — | — |
| fail_not_incrementable.test | COMPILE_FAIL | 0.239709 | 0.494148 | 0.622722 | — | — | — |
| fail_ref_assign.test | COMPILE_FAIL | 0.229927 | 0.483779 | 0.579252 | — | — | — |
| fail_cref_assign.test | COMPILE_FAIL | 0.225430 | 0.496228 | 0.591992 | — | — | — |
| fail_rref_assign.test | COMPILE_FAIL | 0.229548 | 0.489147 | 0.588682 | — | — | — |
| fail_ref_discard_const.test | COMPILE_FAIL | 0.228769 | 0.493778 | 0.564203 | — | — | — |
| fail_ref_discard_const_convert.test | COMPILE_FAIL | 0.233816 | 0.527798 | 0.611974 | — | — | — |
| fail_ref_discard_const_convert_ref.test | COMPILE_FAIL | 0.230446 | 0.514945 | 0.619676 | — | — | — |
| fail_ref_discard_const_convert_cref.test | COMPILE_FAIL | 0.233293 | 0.518601 | 0.602565 | — | — | — |
| fail_ref_discard_const_init.test | COMPILE_FAIL | 0.227741 | 0.502309 | 0.577913 | — | — | — |
| fail_any_cast_discard_const1.test | COMPILE_FAIL | 0.231375 | 0.503252 | 0.618268 | — | — | — |
| fail_any_cast_discard_const2.test | COMPILE_FAIL | 0.231064 | 0.499118 | 0.598448 | — | — | — |
| fail_any_cast_discard_const3.test | COMPILE_FAIL | 0.236078 | 0.510269 | 0.615968 | — | — | — |
| fail_any_cast_discard_const4.test | COMPILE_FAIL | 0.232598 | 0.501548 | 0.620920 | — | — | — |
| fail_any_cast_discard_const5.test | COMPILE_FAIL | 0.233484 | 0.501430 | 0.608045 | — | — | — |
| fail_any_cast_discard_const6.test | COMPILE_FAIL | 0.234513 | 0.507957 | 0.614336 | — | — | — |
| fail_any_cast_pointer_to_ref.test | COMPILE_FAIL | 0.184552 | 0.498977 | 0.591362 | — | — | — |
| fail_any_cast_pointer_to_val.test | COMPILE_FAIL | 0.175990 | 0.357432 | 0.527411 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.972× | 0.970×, 0.973× | 0.999× |
| clang | 0.961× | 0.957×, 0.966× | 0.998× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| test_add.test | 10 | 0.001411s | 0.001365s | 0.001363s | byte equality observed |
| test_add_assign.test | 10 | 0.001416s | 0.001387s | 0.001388s | byte equality observed |
| test_any_cast.test | 10 | 0.001496s | 0.001495s | 0.001447s | byte equality observed |
| test_assign.test | 5 | 0.003913s | 0.003351s | 0.003788s | byte equality observed |
| test_binding.test | 10 | 0.001326s | 0.001309s | 0.001250s | byte equality observed |
| test_binding_of.test | 10 | 0.001294s | 0.001242s | 0.001239s | byte equality observed |
| test_callable.test | 10 | 0.001753s | 0.001696s | 0.001679s | byte equality observed |
| test_construct.test | 8 | 0.002271s | 0.002196s | 0.002172s | byte equality observed |
| test_construct_cref.test | 10 | 0.001623s | 0.001628s | 0.001585s | byte equality observed |
| test_construct_ref.test | 10 | 0.001527s | 0.001521s | 0.001498s | byte equality observed |
| test_deduced.test | 10 | 0.001304s | 0.001291s | 0.001240s | byte equality observed |
| test_dereference.test | 10 | 0.001341s | 0.001286s | 0.001295s | byte equality observed |
| test_dynamic_any_cast.test | 10 | 0.001649s | 0.001597s | 0.001611s | byte equality observed |
| test_equal.test | 10 | 0.001489s | 0.001482s | 0.001423s | byte equality observed |
| test_forward_iterator.test | 10 | 0.001311s | 0.001300s | 0.001304s | byte equality observed |
| test_free.test | 10 | 0.001443s | 0.001456s | 0.001387s | byte equality observed |
| test_increment.test | 10 | 0.001334s | 0.001277s | 0.001267s | byte equality observed |
| test_is_empty.test | 7 | 0.001305s | 0.001254s | 0.001259s | byte equality observed |
| test_less.test | 10 | 0.001518s | 0.001485s | 0.001476s | byte equality observed |
| test_limits.test | 10 | 0.001417s | 0.001387s | 0.001339s | byte equality observed |
| test_member.test | 10 | 0.001657s | 0.001614s | 0.001583s | byte equality observed |
| test_negate.test | 10 | 0.001300s | 0.001264s | 0.001223s | byte equality observed |
| test_nested.test | 10 | 0.001349s | 0.001287s | 0.001271s | byte equality observed |
| test_null.test | 10 | 0.001343s | 0.001327s | 0.001257s | byte equality observed |
| test_reference.test | 10 | 0.001346s | 0.001312s | 0.001309s | byte equality observed |
| test_relaxed.test | 10 | 0.001324s | 0.001296s | 0.001249s | byte equality observed |
| test_same_type.test | 10 | 0.001345s | 0.001318s | 0.001278s | byte equality observed |
| test_stream.test | 10 | 0.001588s | 0.001552s | 0.001526s | byte equality observed |
| test_subscript.test | 10 | 0.001373s | 0.001308s | 0.001331s | byte equality observed |
| test_tuple.test | 10 | 0.001343s | 0.001327s | 0.001315s | byte equality observed |
| test_typeid_of.test | 10 | 0.001371s | 0.001339s | 0.001319s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
