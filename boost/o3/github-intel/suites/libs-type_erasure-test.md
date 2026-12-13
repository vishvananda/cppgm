# libs/type_erasure/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| test_binding.test | RUN | 0.404059 | 1.779634 | 1.441314 | 0.002109 | 0.001952 | 0.001846 |
| test_increment.test | RUN | 0.402589 | 1.340046 | 1.237455 | 0.002146 | 0.002321 | 0.001870 |
| test_add.test | RUN | 0.493601 | 2.163466 | 1.867957 | 0.002079 | 0.002286 | 0.001968 |
| test_add_assign.test | RUN | 0.506606 | 2.311787 | 1.948464 | 0.002133 | 0.002223 | 0.002009 |
| test_callable.test | RUN | 0.876100 | 3.916290 | 4.243031 | 0.003020 | 0.003123 | 0.002915 |
| test_reference.test | RUN | 0.387426 | 1.622134 | 1.309544 | 0.002044 | 0.002305 | 0.001956 |
| test_construct.test | RUN | 1.955307 | 18.318030 | 13.121012 | 0.003838 | 0.003709 | 0.003699 |
| test_relaxed.test | RUN | 0.384645 | 1.126597 | 1.164950 | 0.001828 | 0.002130 | 0.001946 |
| test_assign.test | RUN | 5.191200 | 60.866390 | 43.679640 | 0.006416 | 0.003783 | 0.004150 |
| test_construct_ref.test | RUN | 0.503439 | 2.899979 | 1.915681 | 0.002434 | 0.002535 | 0.002343 |
| test_construct_cref.test | RUN | 0.563850 | 2.575030 | 2.442116 | 0.002796 | 0.002816 | 0.002616 |
| test_any_cast.test | RUN | 0.468604 | 2.735895 | 1.876483 | 0.002414 | 0.002518 | 0.002308 |
| test_binding_of.test | RUN | 0.378058 | 1.057059 | 1.097015 | 0.002038 | 0.002035 | 0.001759 |
| test_typeid_of.test | RUN | 0.393479 | 1.475829 | 1.284335 | 0.001923 | 0.002209 | 0.002012 |
| test_nested.test | RUN | 0.428874 | 1.480978 | 1.435189 | 0.002230 | 0.002175 | 0.001856 |
| test_less.test | RUN | 0.608492 | 2.916830 | 2.396536 | 0.002621 | 0.002481 | 0.002486 |
| test_equal.test | RUN | 0.523888 | 2.784690 | 1.959550 | 0.002190 | 0.002432 | 0.002256 |
| test_negate.test | RUN | 0.369717 | 1.100132 | 1.149123 | 0.002061 | 0.002066 | 0.002014 |
| test_dereference.test | RUN | 0.435390 | 1.483376 | 1.300869 | 0.002048 | 0.002274 | 0.001982 |
| test_subscript.test | RUN | 0.425439 | 1.665409 | 1.451088 | 0.001975 | 0.002334 | 0.002084 |
| test_forward_iterator.test | RUN | 0.499901 | 1.855048 | 1.585988 | 0.001906 | 0.002293 | 0.001828 |
| test_tuple.test | RUN | 0.446881 | 1.895183 | 1.520038 | 0.002151 | 0.002064 | 0.002122 |
| test_stream.test | RUN | 0.627305 | 3.149148 | 2.406731 | 0.002982 | 0.002464 | 0.002636 |
| test_deduced.test | RUN | 0.370853 | 1.121815 | 1.084803 | 0.001918 | 0.002090 | 0.001777 |
| test_same_type.test | RUN | 0.420072 | 1.522906 | 1.402587 | 0.002104 | 0.002021 | 0.002043 |
| test_member.test | RUN | 0.600496 | 2.951026 | 2.159971 | 0.002779 | 0.002699 | 0.002553 |
| test_null.test | RUN | 0.375570 | 1.426159 | 1.216393 | 0.002182 | 0.002122 | 0.002191 |
| test_free.test | RUN | 0.464294 | 2.455533 | 1.719493 | 0.002387 | 0.002484 | 0.002188 |
| test_is_empty.test | RUN | 0.363063 | 1.194792 | 1.140499 | 0.002037 | 0.002098 | 0.001787 |
| test_dynamic_any_cast.test | RUN | 0.738925 | 3.535633 | 3.194552 | 0.002555 | 0.002866 | 0.002662 |
| test_limits.test | RUN | 0.616378 | 2.453968 | 2.239760 | 0.001891 | 0.002333 | 0.002040 |
| test_param.test | COMPILE | 0.250872 | 0.671017 | 0.731415 | — | — | — |
| test_is_subconcept.test | COMPILE | 0.231783 | 0.507460 | 0.630150 | — | — | — |
| test_sfinae.test | COMPILE | 0.236486 | 0.520062 | 0.646509 | — | — | — |
| test_interface_order.test | COMPILE | 0.227817 | 0.499577 | 0.595655 | — | — | — |
| test_is_placeholder.test | COMPILE | 0.028066 | 0.047510 | 0.047223 | — | — | — |
| fail_default_construct.test | COMPILE_FAIL | 0.222130 | 0.486658 | 0.586843 | — | — | — |
| fail_construct_mismatch.test | COMPILE_FAIL | 0.227431 | 0.496744 | 0.590178 | — | — | — |
| fail_construct_mismatch_ref.test | COMPILE_FAIL | 0.223995 | 0.486867 | 0.553212 | — | — | — |
| fail_construct_mismatch_cref.test | COMPILE_FAIL | 0.219614 | 0.493643 | 0.589269 | — | — | — |
| fail_construct_mismatch_rref.test | COMPILE_FAIL | 0.219878 | 0.475875 | 0.586890 | — | — | — |
| fail_binding_convert_no_mapping.test | COMPILE_FAIL | 0.216219 | 0.478651 | 0.570037 | — | — | — |
| fail_increment_discard_const.test | COMPILE_FAIL | 0.223235 | 0.496799 | 0.591959 | — | — | — |
| fail_not_incrementable.test | COMPILE_FAIL | 0.231317 | 0.485981 | 0.614172 | — | — | — |
| fail_ref_assign.test | COMPILE_FAIL | 0.221703 | 0.476365 | 0.542862 | — | — | — |
| fail_cref_assign.test | COMPILE_FAIL | 0.223847 | 0.493387 | 0.588460 | — | — | — |
| fail_rref_assign.test | COMPILE_FAIL | 0.225254 | 0.484965 | 0.581504 | — | — | — |
| fail_ref_discard_const.test | COMPILE_FAIL | 0.220015 | 0.493844 | 0.579401 | — | — | — |
| fail_ref_discard_const_convert.test | COMPILE_FAIL | 0.225167 | 0.516293 | 0.607991 | — | — | — |
| fail_ref_discard_const_convert_ref.test | COMPILE_FAIL | 0.229561 | 0.514486 | 0.611656 | — | — | — |
| fail_ref_discard_const_convert_cref.test | COMPILE_FAIL | 0.228767 | 0.512983 | 0.577753 | — | — | — |
| fail_ref_discard_const_init.test | COMPILE_FAIL | 0.222017 | 0.500769 | 0.576289 | — | — | — |
| fail_any_cast_discard_const1.test | COMPILE_FAIL | 0.223902 | 0.499410 | 0.607742 | — | — | — |
| fail_any_cast_discard_const2.test | COMPILE_FAIL | 0.228075 | 0.499623 | 0.607007 | — | — | — |
| fail_any_cast_discard_const3.test | COMPILE_FAIL | 0.230134 | 0.502032 | 0.620964 | — | — | — |
| fail_any_cast_discard_const4.test | COMPILE_FAIL | 0.224265 | 0.496315 | 0.622943 | — | — | — |
| fail_any_cast_discard_const5.test | COMPILE_FAIL | 0.227364 | 0.500066 | 0.577147 | — | — | — |
| fail_any_cast_discard_const6.test | COMPILE_FAIL | 0.220557 | 0.507274 | 0.613578 | — | — | — |
| fail_any_cast_pointer_to_ref.test | COMPILE_FAIL | 0.226465 | 0.506917 | 0.598828 | — | — | — |
| fail_any_cast_pointer_to_val.test | COMPILE_FAIL | 0.179741 | 0.344723 | 0.502633 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.969× | 0.962×, 0.975× | 0.995× |
| clang | 0.967× | 0.966×, 0.969× | 1.002× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| test_add.test | 10 | 0.001370s | 0.001328s | 0.001319s | byte equality observed |
| test_add_assign.test | 10 | 0.001356s | 0.001337s | 0.001293s | byte equality observed |
| test_any_cast.test | 10 | 0.001479s | 0.001424s | 0.001431s | byte equality observed |
| test_assign.test | 5 | 0.003846s | 0.003303s | 0.003798s | byte equality observed |
| test_binding.test | 10 | 0.001310s | 0.001267s | 0.001230s | byte equality observed |
| test_binding_of.test | 10 | 0.001261s | 0.001230s | 0.001213s | byte equality observed |
| test_callable.test | 10 | 0.001711s | 0.001689s | 0.001661s | byte equality observed |
| test_construct.test | 8 | 0.002193s | 0.002166s | 0.002136s | byte equality observed |
| test_construct_cref.test | 10 | 0.001626s | 0.001577s | 0.001587s | byte equality observed |
| test_construct_ref.test | 10 | 0.001492s | 0.001444s | 0.001455s | byte equality observed |
| test_deduced.test | 10 | 0.001254s | 0.001225s | 0.001227s | byte equality observed |
| test_dereference.test | 10 | 0.001307s | 0.001254s | 0.001275s | byte equality observed |
| test_dynamic_any_cast.test | 10 | 0.001618s | 0.001567s | 0.001544s | byte equality observed |
| test_equal.test | 10 | 0.001436s | 0.001444s | 0.001404s | byte equality observed |
| test_forward_iterator.test | 10 | 0.001288s | 0.001324s | 0.001263s | byte equality observed |
| test_free.test | 10 | 0.001430s | 0.001375s | 0.001373s | byte equality observed |
| test_increment.test | 10 | 0.001288s | 0.001255s | 0.001252s | byte equality observed |
| test_is_empty.test | 10 | 0.001277s | 0.001250s | 0.001238s | byte equality observed |
| test_less.test | 10 | 0.001505s | 0.001470s | 0.001443s | byte equality observed |
| test_limits.test | 10 | 0.001361s | 0.001352s | 0.001328s | byte equality observed |
| test_member.test | 10 | 0.001609s | 0.001579s | 0.001600s | byte equality observed |
| test_negate.test | 10 | 0.001276s | 0.001224s | 0.001219s | byte equality observed |
| test_nested.test | 10 | 0.001279s | 0.001241s | 0.001219s | byte equality observed |
| test_null.test | 10 | 0.001310s | 0.001268s | 0.001258s | byte equality observed |
| test_reference.test | 10 | 0.001306s | 0.001281s | 0.001276s | byte equality observed |
| test_relaxed.test | 10 | 0.001295s | 0.001256s | 0.001266s | byte equality observed |
| test_same_type.test | 10 | 0.001298s | 0.001274s | 0.001264s | byte equality observed |
| test_stream.test | 10 | 0.001578s | 0.001550s | 0.001494s | byte equality observed |
| test_subscript.test | 10 | 0.001352s | 0.001293s | 0.001292s | byte equality observed |
| test_tuple.test | 10 | 0.001329s | 0.001288s | 0.001273s | byte equality observed |
| test_typeid_of.test | 10 | 0.001331s | 0.001302s | 0.001270s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
