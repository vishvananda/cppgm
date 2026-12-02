# libs/type_erasure/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| test_binding.test | RUN | 0.415942 | 1.777692 | 1.502981 | 0.002363 | 0.002144 | 0.002213 |
| test_increment.test | RUN | 0.402304 | 1.347595 | 1.291609 | 0.002176 | 0.002101 | 0.002272 |
| test_add.test | RUN | 0.512010 | 2.145910 | 1.940143 | 0.002370 | 0.002244 | 0.002133 |
| test_add_assign.test | RUN | 0.547684 | 2.312497 | 2.020510 | 0.002513 | 0.002257 | 0.002351 |
| test_callable.test | RUN | 0.895157 | 4.003245 | 4.506982 | 0.003348 | 0.003125 | 0.003252 |
| test_reference.test | RUN | 0.425994 | 1.636912 | 1.356577 | 0.002220 | 0.002249 | 0.002410 |
| test_construct.test | RUN | 2.060361 | 19.083629 | 13.694364 | 0.004257 | 0.004250 | 0.003948 |
| test_relaxed.test | RUN | 0.402368 | 1.134932 | 1.220473 | 0.002148 | 0.002237 | 0.002091 |
| test_assign.test | RUN | 5.286984 | 63.535262 | 49.591383 | 0.006916 | 0.003957 | 0.004505 |
| test_construct_ref.test | RUN | 0.525402 | 2.823033 | 1.967707 | 0.002708 | 0.002617 | 0.002432 |
| test_construct_cref.test | RUN | 0.584274 | 2.648829 | 2.572182 | 0.003021 | 0.003100 | 0.002830 |
| test_any_cast.test | RUN | 0.493466 | 2.728654 | 1.909700 | 0.002947 | 0.002709 | 0.002624 |
| test_binding_of.test | RUN | 0.373751 | 1.058391 | 1.149021 | 0.002073 | 0.002032 | 0.002102 |
| test_typeid_of.test | RUN | 0.408181 | 1.464705 | 1.340990 | 0.002366 | 0.002314 | 0.002293 |
| test_nested.test | RUN | 0.466177 | 1.467052 | 1.492917 | 0.002073 | 0.002125 | 0.002098 |
| test_less.test | RUN | 0.582970 | 2.927084 | 2.471217 | 0.002774 | 0.002592 | 0.002671 |
| test_equal.test | RUN | 0.540184 | 2.844655 | 2.044081 | 0.002574 | 0.002691 | 0.002658 |
| test_negate.test | RUN | 0.402699 | 1.107036 | 1.185807 | 0.002189 | 0.002271 | 0.002137 |
| test_dereference.test | RUN | 0.426879 | 1.484946 | 1.355322 | 0.002408 | 0.002538 | 0.002317 |
| test_subscript.test | RUN | 0.446820 | 1.674869 | 1.514255 | 0.002441 | 0.002545 | 0.002435 |
| test_forward_iterator.test | RUN | 0.542063 | 1.885216 | 1.649304 | 0.002578 | 0.002345 | 0.002012 |
| test_tuple.test | RUN | 0.463772 | 1.882207 | 1.577083 | 0.002328 | 0.002534 | 0.002312 |
| test_stream.test | RUN | 0.618514 | 3.148569 | 2.497616 | 0.002968 | 0.002919 | 0.002937 |
| test_deduced.test | RUN | 0.404413 | 1.112467 | 1.160187 | 0.002326 | 0.002409 | 0.002347 |
| test_same_type.test | RUN | 0.439424 | 1.447913 | 1.455743 | 0.002296 | 0.002276 | 0.002412 |
| test_member.test | RUN | 0.574868 | 3.035685 | 2.307916 | 0.003003 | 0.003005 | 0.003134 |
| test_null.test | RUN | 0.417136 | 1.438701 | 1.249308 | 0.002214 | 0.002298 | 0.002270 |
| test_free.test | RUN | 0.491630 | 2.493725 | 1.777827 | 0.002490 | 0.002450 | 0.002643 |
| test_is_empty.test | RUN | 0.383869 | 1.224710 | 1.176902 | 0.002137 | 0.002188 | 0.002429 |
| test_dynamic_any_cast.test | RUN | 0.746140 | 3.638296 | 3.387742 | 0.002737 | 0.003078 | 0.003003 |
| test_limits.test | RUN | 0.650226 | 2.501446 | 2.386427 | 0.002248 | 0.002308 | 0.002655 |
| test_param.test | COMPILE | 0.253887 | 0.674477 | 0.748711 | — | — | — |
| test_is_subconcept.test | COMPILE | 0.245762 | 0.506320 | 0.651018 | — | — | — |
| test_sfinae.test | COMPILE | 0.249358 | 0.525861 | 0.673451 | — | — | — |
| test_interface_order.test | COMPILE | 0.240491 | 0.509278 | 0.645244 | — | — | — |
| test_is_placeholder.test | COMPILE | 0.028184 | 0.047862 | 0.055987 | — | — | — |
| fail_default_construct.test | COMPILE_FAIL | 0.237994 | 0.494321 | 0.609159 | — | — | — |
| fail_construct_mismatch.test | COMPILE_FAIL | 0.236108 | 0.506020 | 0.580263 | — | — | — |
| fail_construct_mismatch_ref.test | COMPILE_FAIL | 0.230369 | 0.495825 | 0.609706 | — | — | — |
| fail_construct_mismatch_cref.test | COMPILE_FAIL | 0.229990 | 0.502790 | 0.621415 | — | — | — |
| fail_construct_mismatch_rref.test | COMPILE_FAIL | 0.237569 | 0.494545 | 0.569968 | — | — | — |
| fail_binding_convert_no_mapping.test | COMPILE_FAIL | 0.228242 | 0.491864 | 0.590258 | — | — | — |
| fail_increment_discard_const.test | COMPILE_FAIL | 0.235156 | 0.495906 | 0.604195 | — | — | — |
| fail_not_incrementable.test | COMPILE_FAIL | 0.240581 | 0.511408 | 0.605224 | — | — | — |
| fail_ref_assign.test | COMPILE_FAIL | 0.234989 | 0.481185 | 0.596626 | — | — | — |
| fail_cref_assign.test | COMPILE_FAIL | 0.232246 | 0.469214 | 0.612254 | — | — | — |
| fail_rref_assign.test | COMPILE_FAIL | 0.233155 | 0.486624 | 0.569227 | — | — | — |
| fail_ref_discard_const.test | COMPILE_FAIL | 0.226923 | 0.500724 | 0.624772 | — | — | — |
| fail_ref_discard_const_convert.test | COMPILE_FAIL | 0.236306 | 0.528894 | 0.618918 | — | — | — |
| fail_ref_discard_const_convert_ref.test | COMPILE_FAIL | 0.234692 | 0.526452 | 0.629075 | — | — | — |
| fail_ref_discard_const_convert_cref.test | COMPILE_FAIL | 0.238693 | 0.526758 | 0.636198 | — | — | — |
| fail_ref_discard_const_init.test | COMPILE_FAIL | 0.229093 | 0.512332 | 0.589391 | — | — | — |
| fail_any_cast_discard_const1.test | COMPILE_FAIL | 0.236019 | 0.513343 | 0.595197 | — | — | — |
| fail_any_cast_discard_const2.test | COMPILE_FAIL | 0.235429 | 0.509813 | 0.629509 | — | — | — |
| fail_any_cast_discard_const3.test | COMPILE_FAIL | 0.232101 | 0.516417 | 0.631470 | — | — | — |
| fail_any_cast_discard_const4.test | COMPILE_FAIL | 0.234627 | 0.508985 | 0.629041 | — | — | — |
| fail_any_cast_discard_const5.test | COMPILE_FAIL | 0.237743 | 0.510361 | 0.636366 | — | — | — |
| fail_any_cast_discard_const6.test | COMPILE_FAIL | 0.237256 | 0.513909 | 0.627986 | — | — | — |
| fail_any_cast_pointer_to_ref.test | COMPILE_FAIL | 0.198382 | 0.338869 | 0.602014 | — | — | — |
| fail_any_cast_pointer_to_val.test | COMPILE_FAIL | 0.183887 | 0.461160 | 0.512831 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.971× | 0.977×, 0.965× | 0.999× |
| clang | 0.967× | 0.978×, 0.957× | 1.005× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| test_add.test | 10 | 0.001405s | 0.001374s | 0.001330s | byte equality observed |
| test_add_assign.test | 10 | 0.001381s | 0.001340s | 0.001338s | byte equality observed |
| test_any_cast.test | 10 | 0.001510s | 0.001450s | 0.001459s | byte equality observed |
| test_assign.test | 5 | 0.003934s | 0.003282s | 0.003727s | byte equality observed |
| test_binding.test | 10 | 0.001302s | 0.001285s | 0.001258s | byte equality observed |
| test_binding_of.test | 9 | 0.001264s | 0.001246s | 0.001225s | byte equality observed |
| test_callable.test | 9 | 0.001743s | 0.001713s | 0.001723s | byte equality observed |
| test_construct.test | 8 | 0.002230s | 0.002183s | 0.002158s | byte equality observed |
| test_construct_cref.test | 10 | 0.001654s | 0.001610s | 0.001608s | byte equality observed |
| test_construct_ref.test | 10 | 0.001492s | 0.001496s | 0.001478s | byte equality observed |
| test_deduced.test | 10 | 0.001296s | 0.001242s | 0.001227s | byte equality observed |
| test_dereference.test | 10 | 0.001322s | 0.001271s | 0.001274s | byte equality observed |
| test_dynamic_any_cast.test | 10 | 0.001646s | 0.001588s | 0.001598s | byte equality observed |
| test_equal.test | 10 | 0.001453s | 0.001444s | 0.001407s | byte equality observed |
| test_forward_iterator.test | 10 | 0.001332s | 0.001297s | 0.001279s | byte equality observed |
| test_free.test | 10 | 0.001443s | 0.001384s | 0.001402s | byte equality observed |
| test_increment.test | 10 | 0.001302s | 0.001292s | 0.001244s | byte equality observed |
| test_is_empty.test | 10 | 0.001284s | 0.001259s | 0.001270s | byte equality observed |
| test_less.test | 10 | 0.001526s | 0.001519s | 0.001471s | byte equality observed |
| test_limits.test | 10 | 0.001384s | 0.001356s | 0.001355s | byte equality observed |
| test_member.test | 10 | 0.001656s | 0.001609s | 0.001584s | byte equality observed |
| test_negate.test | 10 | 0.001268s | 0.001249s | 0.001275s | byte equality observed |
| test_nested.test | 10 | 0.001285s | 0.001263s | 0.001251s | byte equality observed |
| test_null.test | 10 | 0.001314s | 0.001327s | 0.001274s | byte equality observed |
| test_reference.test | 10 | 0.001330s | 0.001319s | 0.001291s | byte equality observed |
| test_relaxed.test | 10 | 0.001336s | 0.001272s | 0.001264s | byte equality observed |
| test_same_type.test | 10 | 0.001323s | 0.001305s | 0.001293s | byte equality observed |
| test_stream.test | 10 | 0.001570s | 0.001537s | 0.001519s | byte equality observed |
| test_subscript.test | 10 | 0.001361s | 0.001291s | 0.001335s | byte equality observed |
| test_tuple.test | 10 | 0.001312s | 0.001324s | 0.001341s | byte equality observed |
| test_typeid_of.test | 10 | 0.001317s | 0.001324s | 0.001315s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
