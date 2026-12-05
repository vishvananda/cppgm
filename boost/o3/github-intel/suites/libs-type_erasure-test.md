# libs/type_erasure/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| test_binding.test | RUN | 0.407864 | 1.758191 | 1.425618 | 0.002290 | 0.001963 | 0.001825 |
| test_increment.test | RUN | 0.391751 | 1.331590 | 1.259884 | 0.002019 | 0.002135 | 0.002087 |
| test_add.test | RUN | 0.492685 | 2.145009 | 1.880333 | 0.002242 | 0.002280 | 0.002033 |
| test_add_assign.test | RUN | 0.534551 | 2.318956 | 1.916985 | 0.001972 | 0.002222 | 0.002037 |
| test_callable.test | RUN | 0.856266 | 3.881745 | 4.178726 | 0.003085 | 0.003132 | 0.002982 |
| test_reference.test | RUN | 0.407939 | 1.613439 | 1.341979 | 0.002004 | 0.002368 | 0.001999 |
| test_construct.test | RUN | 2.014887 | 18.564069 | 13.019568 | 0.003922 | 0.003618 | 0.003705 |
| test_relaxed.test | RUN | 0.384565 | 1.126576 | 1.151526 | 0.001884 | 0.002050 | 0.002013 |
| test_assign.test | RUN | 5.263995 | 60.544925 | 44.270027 | 0.006235 | 0.003791 | 0.004173 |
| test_construct_ref.test | RUN | 0.500115 | 2.786695 | 1.918064 | 0.002724 | 0.002288 | 0.002442 |
| test_construct_cref.test | RUN | 0.579501 | 2.604989 | 2.417229 | 0.002692 | 0.002792 | 0.002761 |
| test_any_cast.test | RUN | 0.497958 | 2.737998 | 1.853016 | 0.002497 | 0.002598 | 0.002388 |
| test_binding_of.test | RUN | 0.361788 | 1.026623 | 1.074953 | 0.002129 | 0.002063 | 0.001977 |
| test_typeid_of.test | RUN | 0.397122 | 1.515196 | 1.244953 | 0.002321 | 0.002122 | 0.001990 |
| test_nested.test | RUN | 0.431261 | 1.465929 | 1.409825 | 0.002115 | 0.002078 | 0.002005 |
| test_less.test | RUN | 0.605771 | 2.878772 | 2.375540 | 0.002579 | 0.002744 | 0.002403 |
| test_equal.test | RUN | 0.521073 | 2.727429 | 1.966091 | 0.002615 | 0.002344 | 0.002284 |
| test_negate.test | RUN | 0.371450 | 1.106453 | 1.139300 | 0.002113 | 0.001738 | 0.001835 |
| test_dereference.test | RUN | 0.413603 | 1.447184 | 1.347886 | 0.002134 | 0.002006 | 0.001965 |
| test_subscript.test | RUN | 0.458965 | 1.623479 | 1.437040 | 0.002274 | 0.002148 | 0.002050 |
| test_forward_iterator.test | RUN | 0.513671 | 1.830305 | 1.755253 | 0.002298 | 0.002096 | 0.002009 |
| test_tuple.test | RUN | 0.471524 | 1.821845 | 1.535400 | 0.002522 | 0.002112 | 0.002080 |
| test_stream.test | RUN | 0.585213 | 3.100692 | 2.305986 | 0.002714 | 0.002642 | 0.002517 |
| test_deduced.test | RUN | 0.379432 | 1.092470 | 1.121855 | 0.001860 | 0.002080 | 0.001828 |
| test_same_type.test | RUN | 0.448264 | 1.489060 | 1.366878 | 0.002679 | 0.002273 | 0.001884 |
| test_member.test | RUN | 0.555172 | 2.961703 | 2.272584 | 0.002714 | 0.002902 | 0.002824 |
| test_null.test | RUN | 0.385688 | 1.404141 | 1.148981 | 0.002150 | 0.002235 | 0.001900 |
| test_free.test | RUN | 0.503364 | 2.418918 | 1.668136 | 0.002413 | 0.002336 | 0.002121 |
| test_is_empty.test | RUN | 0.365177 | 1.191361 | 1.085282 | 0.002041 | 0.002014 | 0.001892 |
| test_dynamic_any_cast.test | RUN | 0.717923 | 3.489948 | 3.291620 | 0.002695 | 0.002886 | 0.002607 |
| test_limits.test | RUN | 0.635424 | 2.412833 | 2.167465 | 0.001551 | 0.002090 | 0.002098 |
| test_param.test | COMPILE | 0.249460 | 0.668953 | 0.718835 | — | — | — |
| test_is_subconcept.test | COMPILE | 0.245462 | 0.511784 | 0.617604 | — | — | — |
| test_sfinae.test | COMPILE | 0.240482 | 0.520511 | 0.669479 | — | — | — |
| test_interface_order.test | COMPILE | 0.242761 | 0.494342 | 0.621718 | — | — | — |
| test_is_placeholder.test | COMPILE | 0.028474 | 0.046915 | 0.050434 | — | — | — |
| fail_default_construct.test | COMPILE_FAIL | 0.229043 | 0.484743 | 0.563451 | — | — | — |
| fail_construct_mismatch.test | COMPILE_FAIL | 0.222251 | 0.492093 | 0.572479 | — | — | — |
| fail_construct_mismatch_ref.test | COMPILE_FAIL | 0.228331 | 0.491391 | 0.564046 | — | — | — |
| fail_construct_mismatch_cref.test | COMPILE_FAIL | 0.228031 | 0.491862 | 0.572018 | — | — | — |
| fail_construct_mismatch_rref.test | COMPILE_FAIL | 0.225901 | 0.486167 | 0.585253 | — | — | — |
| fail_binding_convert_no_mapping.test | COMPILE_FAIL | 0.218997 | 0.481671 | 0.568405 | — | — | — |
| fail_increment_discard_const.test | COMPILE_FAIL | 0.225210 | 0.492845 | 0.555657 | — | — | — |
| fail_not_incrementable.test | COMPILE_FAIL | 0.238970 | 0.487385 | 0.597692 | — | — | — |
| fail_ref_assign.test | COMPILE_FAIL | 0.223974 | 0.483171 | 0.565529 | — | — | — |
| fail_cref_assign.test | COMPILE_FAIL | 0.224829 | 0.488892 | 0.590600 | — | — | — |
| fail_rref_assign.test | COMPILE_FAIL | 0.225921 | 0.486284 | 0.566712 | — | — | — |
| fail_ref_discard_const.test | COMPILE_FAIL | 0.227036 | 0.494762 | 0.586486 | — | — | — |
| fail_ref_discard_const_convert.test | COMPILE_FAIL | 0.229574 | 0.518499 | 0.578769 | — | — | — |
| fail_ref_discard_const_convert_ref.test | COMPILE_FAIL | 0.229626 | 0.509680 | 0.592808 | — | — | — |
| fail_ref_discard_const_convert_cref.test | COMPILE_FAIL | 0.233461 | 0.516888 | 0.599800 | — | — | — |
| fail_ref_discard_const_init.test | COMPILE_FAIL | 0.225563 | 0.498617 | 0.569759 | — | — | — |
| fail_any_cast_discard_const1.test | COMPILE_FAIL | 0.229930 | 0.497025 | 0.585478 | — | — | — |
| fail_any_cast_discard_const2.test | COMPILE_FAIL | 0.229422 | 0.502313 | 0.600818 | — | — | — |
| fail_any_cast_discard_const3.test | COMPILE_FAIL | 0.233412 | 0.499420 | 0.577143 | — | — | — |
| fail_any_cast_discard_const4.test | COMPILE_FAIL | 0.231526 | 0.489145 | 0.591035 | — | — | — |
| fail_any_cast_discard_const5.test | COMPILE_FAIL | 0.230468 | 0.496503 | 0.624738 | — | — | — |
| fail_any_cast_discard_const6.test | COMPILE_FAIL | 0.230266 | 0.497995 | 0.603859 | — | — | — |
| fail_any_cast_pointer_to_ref.test | COMPILE_FAIL | 0.187870 | 0.485696 | 0.506002 | — | — | — |
| fail_any_cast_pointer_to_val.test | COMPILE_FAIL | 0.191664 | 0.453048 | 0.433651 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.969× | 0.968×, 0.970× | 1.001× |
| clang | 0.965× | 0.966×, 0.964× | 0.994× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1363 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| test_add.test | 10 | 0.001386s | 0.001355s | 0.001324s | byte equality observed |
| test_add_assign.test | 10 | 0.001395s | 0.001367s | 0.001311s | byte equality observed |
| test_any_cast.test | 10 | 0.001473s | 0.001432s | 0.001458s | byte equality observed |
| test_assign.test | 5 | 0.003891s | 0.003185s | 0.003762s | byte equality observed |
| test_binding.test | 10 | 0.001301s | 0.001293s | 0.001235s | byte equality observed |
| test_binding_of.test | 10 | 0.001280s | 0.001249s | 0.001239s | byte equality observed |
| test_callable.test | 10 | 0.001735s | 0.001690s | 0.001665s | byte equality observed |
| test_construct.test | 8 | 0.002248s | 0.002164s | 0.002133s | byte equality observed |
| test_construct_cref.test | 10 | 0.001629s | 0.001606s | 0.001597s | byte equality observed |
| test_construct_ref.test | 10 | 0.001508s | 0.001493s | 0.001466s | byte equality observed |
| test_deduced.test | 10 | 0.001289s | 0.001250s | 0.001266s | byte equality observed |
| test_dereference.test | 10 | 0.001327s | 0.001300s | 0.001269s | byte equality observed |
| test_dynamic_any_cast.test | 10 | 0.001638s | 0.001590s | 0.001585s | byte equality observed |
| test_equal.test | 10 | 0.001446s | 0.001459s | 0.001416s | byte equality observed |
| test_forward_iterator.test | 10 | 0.001346s | 0.001282s | 0.001271s | byte equality observed |
| test_free.test | 10 | 0.001415s | 0.001424s | 0.001412s | byte equality observed |
| test_increment.test | 10 | 0.001339s | 0.001290s | 0.001248s | byte equality observed |
| test_is_empty.test | 10 | 0.001315s | 0.001253s | 0.001243s | byte equality observed |
| test_less.test | 10 | 0.001494s | 0.001508s | 0.001474s | byte equality observed |
| test_limits.test | 10 | 0.001400s | 0.001308s | 0.001339s | byte equality observed |
| test_member.test | 10 | 0.001615s | 0.001640s | 0.001580s | byte equality observed |
| test_negate.test | 10 | 0.001296s | 0.001248s | 0.001246s | byte equality observed |
| test_nested.test | 10 | 0.001311s | 0.001273s | 0.001216s | byte equality observed |
| test_null.test | 10 | 0.001318s | 0.001285s | 0.001238s | byte equality observed |
| test_reference.test | 10 | 0.001337s | 0.001300s | 0.001264s | byte equality observed |
| test_relaxed.test | 10 | 0.001305s | 0.001261s | 0.001251s | byte equality observed |
| test_same_type.test | 10 | 0.001316s | 0.001307s | 0.001274s | byte equality observed |
| test_stream.test | 10 | 0.001555s | 0.001553s | 0.001531s | byte equality observed |
| test_subscript.test | 10 | 0.001362s | 0.001337s | 0.001309s | byte equality observed |
| test_tuple.test | 10 | 0.001335s | 0.001261s | 0.001317s | byte equality observed |
| test_typeid_of.test | 10 | 0.001342s | 0.001308s | 0.001310s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
