# libs/uuid/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| test_include1.test | RUN | 0.339193 | 0.815476 | 1.086808 | 0.000591 | 0.000665 | 0.001221 |
| test_uuid.test | RUN | 0.217365 | 0.675226 | 0.784392 | 0.001366 | 0.001452 | 0.001374 |
| test_uuid_no_simd.test | RUN | 0.215237 | 0.650555 | 0.718025 | 0.001454 | 0.001252 | 0.001354 |
| test_uuid_2.test | RUN | 0.152865 | 0.493200 | 0.513252 | 0.001268 | 0.001372 | 0.001224 |
| test_uuid_3.test | RUN | 0.124897 | 0.340100 | 0.418080 | 0.001473 | 0.001490 | 0.001207 |
| test_alignment.test | RUN | 0.116326 | 0.304235 | 0.375657 | 0.001338 | 0.001221 | 0.001241 |
| test_alignment_2.test | RUN | 0.114883 | 0.295016 | 0.371346 | 0.001240 | 0.001289 | 0.001131 |
| test_attribute_packed.test | RUN | 0.118678 | 0.301869 | 0.374516 | 0.001479 | 0.001480 | 0.001143 |
| test_pragma_pack.test | RUN | 0.113848 | 0.307382 | 0.391128 | 0.001630 | 0.001462 | 0.001273 |
| test_data.test | RUN | 0.137663 | 0.571329 | 0.536063 | 0.001326 | 0.001286 | 0.001321 |
| test_comparison.test | RUN | 0.197472 | 0.662117 | 0.720237 | 0.001426 | 0.001649 | 0.001204 |
| test_comparison_no_simd.test | RUN | 0.193907 | 0.740226 | 0.658702 | 0.001276 | 0.001432 | 0.001289 |
| test_io.test | RUN | 0.257003 | 1.281443 | 1.150068 | 0.001520 | 0.001625 | 0.001403 |
| test_io_no_simd.test | RUN | 0.255739 | 1.263872 | 1.071520 | 0.001317 | 0.001410 | 0.001563 |
| test_io_2.test | RUN | 0.204258 | 1.320088 | 0.796606 | 0.001320 | 0.001668 | 0.001380 |
| test_io_2_no_simd.test | RUN | 0.183836 | 1.236905 | 0.706387 | 0.001382 | 0.001507 | 0.001459 |
| test_to_chars.test | RUN | 0.186420 | 0.828955 | 0.746466 | 0.001731 | 0.001660 | 0.001359 |
| test_to_chars_no_simd.test | RUN | 0.179982 | 0.836419 | 0.693249 | 0.001667 | 0.001528 | 0.001478 |
| test_to_chars_2.test | RUN | 0.232135 | 1.530073 | 0.876144 | 0.001388 | 0.001527 | 0.001394 |
| test_to_chars_2_no_simd.test | RUN | 0.236731 | 1.600270 | 0.794736 | 0.001073 | 0.001471 | 0.001229 |
| test_to_chars_3.test | RUN | 0.150481 | 0.530458 | 0.515565 | 0.001523 | 0.001669 | 0.001354 |
| test_from_chars.test | RUN | 0.168656 | 0.770700 | 0.592329 | 0.001183 | 0.001396 | 0.001269 |
| test_from_chars_no_simd.test | RUN | 0.136718 | 0.610025 | 0.499525 | 0.001312 | 0.001276 | 0.001196 |
| test_from_chars_2.test | RUN | 0.162814 | 0.713709 | 0.578708 | 0.001496 | 0.001350 | 0.001352 |
| test_from_chars_2_no_simd.test | RUN | 0.133633 | 0.540267 | 0.478007 | 0.001488 | 0.001488 | 0.001292 |
| test_uuid_from_string.test | RUN | 0.193197 | 0.780709 | 0.706562 | 0.001547 | 0.001336 | 0.001276 |
| test_uuid_from_string_2.test | RUN | 0.169292 | 0.716355 | 0.595558 | 0.001612 | 0.001607 | 0.001590 |
| test_uuid_from_string_3.test | RUN | 0.168047 | 0.716478 | 0.641064 | 0.001411 | 0.001618 | 0.001363 |
| test_uuid_clock.test | RUN | 0.105242 | 0.286652 | 0.363828 | 0.001237 | 0.001560 | 0.001281 |
| test_nil_generator.test | RUN | 0.123027 | 0.345874 | 0.429203 | 0.001505 | 0.001554 | 0.001293 |
| test_string_generator.test | RUN | 0.163869 | 0.571089 | 0.594239 | 0.001376 | 0.001639 | 0.001527 |
| test_string_generator_2.test | RUN | 0.206690 | 0.808189 | 0.661368 | 0.001382 | 0.001363 | 0.001386 |
| test_random_generator.test | RUN | 0.274477 | 1.554539 | 1.003713 | 0.004095 | 0.004477 | 0.004296 |
| test_random_generator_2.test | RUN | 0.194082 | 0.594789 | 0.680379 | 0.001375 | 0.001641 | 0.001196 |
| test_name_generator.test | RUN | 0.177375 | 2.065491 | 0.727792 | 0.001208 | 0.001634 | 0.001291 |
| test_namespaces.test | RUN | 0.146421 | 0.428488 | 0.482405 | 0.001198 | 0.001431 | 0.001285 |
| test_name_generator_md5.test | RUN | 0.186056 | 0.962954 | 0.706753 | 0.001418 | 0.001569 | 0.001532 |
| test_name_generator_sha1.test | RUN | 0.175704 | 3.022460 | 0.691733 | 0.001434 | 0.001523 | 0.001400 |
| test_time_generator.test | RUN | 0.187047 | 0.595323 | 0.666440 | 0.001606 | 0.001456 | 0.001241 |
| test_time_generator_v1.test | RUN | 0.204626 | 0.663108 | 0.740480 | 0.001676 | 0.001454 | 0.001868 |
| test_time_generator_v1_2.test | RUN | 0.206407 | 0.625846 | 0.692190 | 0.001670 | 0.001767 | 0.001743 |
| test_time_generator_v1_3.test | RUN | 0.226492 | 0.646403 | 0.781168 | 0.004312 | 0.003860 | 0.003409 |
| test_time_generator_v6.test | RUN | 0.213225 | 0.647536 | 0.735901 | 0.001818 | 0.001776 | 0.001706 |
| test_time_generator_v6_2.test | RUN | 0.206127 | 0.627262 | 0.711969 | 0.001454 | 0.001890 | 0.001501 |
| test_time_generator_v6_3.test | RUN | 0.229446 | 0.650360 | 0.784468 | 0.003382 | 0.003697 | 0.004724 |
| test_time_generator_v7.test | RUN | 0.197556 | 0.654295 | 0.702119 | 0.001348 | 0.001542 | 0.001711 |
| test_time_generator_v7_2.test | RUN | 0.182557 | 0.575008 | 0.657911 | 0.001350 | 0.001673 | 0.001304 |
| test_time_generator_v7_3.test | RUN | 0.184252 | 0.737823 | 0.663963 | 0.002699 | 0.002956 | 0.002808 |
| test_serialization.test | RUN | 0.337576 | 1.116612 | 1.235525 | 0.001428 | 0.001898 | 0.001320 |
| test_tagging.test | RUN | 0.185057 | 0.682428 | 0.653438 | 0.001354 | 0.001384 | 0.001226 |
| test_uuid_class.test | RUN | 0.193765 | 0.618279 | 0.703801 | 0.001328 | 0.001293 | 0.001177 |
| test_uuid_in_map.test | RUN | 0.219084 | 0.714050 | 0.771049 | 0.001257 | 0.001318 | 0.001224 |
| test_hash.test | RUN | 0.217210 | 0.628947 | 0.729277 | 0.001179 | 0.001480 | 0.001225 |
| test_hash_value.test | RUN | 0.153554 | 0.450008 | 0.521121 | 0.004532 | 0.004317 | 0.004223 |
| test_std_unordered.test | RUN | 0.201675 | 0.729685 | 0.711996 | 0.001270 | 0.001598 | 0.001385 |
| test_boost_unordered.test | RUN | 0.284259 | 0.929349 | 0.940398 | 0.001474 | 0.001251 | 0.001172 |
| test_detail_md5.test | RUN | 0.132070 | 0.448702 | 0.509329 | 0.001389 | 0.001470 | 0.001644 |
| test_detail_sha1.test | RUN | 0.126212 | 0.566613 | 0.482580 | 0.008145 | 0.008512 | 0.006809 |
| test_detail_endian.test | RUN | 0.095964 | 0.324916 | 0.331049 | 0.001234 | 0.001205 | 0.001324 |
| test_detail_chacha20.test | RUN | 0.107949 | 0.400728 | 0.377211 | 0.001277 | 0.001343 | 0.001156 |
| random_provider_no_copy_ctor.test | COMPILE_FAIL | 0.094256 | 0.225032 | 0.288008 | — | — | — |
| random_provider_no_copy_assign.test | COMPILE_FAIL | 0.094199 | 0.224856 | 0.289595 | — | — | — |
| test_msvc_simd_bug981648.test | RUN | 0.165454 | 0.431294 | 0.506820 | 0.001398 | 0.001405 | 0.001262 |
| test_bench_random.test | RUN | 0.179666 | 0.593689 | 0.679522 | 0.016204 | 0.016407 | 0.016156 |
| test_entropy_error.test | RUN | 0.092170 | 0.259402 | 0.316243 | 0.001247 | 0.001126 | 0.001180 |
| test_detail_random_provider.test | RUN | 0.179667 | 0.457063 | 0.589042 | 0.001294 | 0.001598 | 0.000978 |
| test_constants.test | RUN | 0.139893 | 0.428695 | 0.483653 | 0.001149 | 0.001368 | 0.001321 |
| test_uuid_cx.test | COMPILE | 0.081320 | 0.187121 | 0.247174 | — | — | — |
| test_uuid_cx2.test | RUN | 0.148893 | 0.488249 | 0.531834 | 0.001219 | 0.001338 | 0.001245 |
| test_uuid_cx3.test | RUN | 0.125262 | 0.380558 | 0.465758 | 0.001120 | 0.001354 | 0.001111 |
| test_uuid_cx3_no_simd.test | RUN | 0.123326 | 0.359233 | 0.413033 | 0.001131 | 0.001410 | 0.001301 |
| test_hash_value_cx.test | RUN | 0.119647 | 0.338993 | 0.410547 | 0.001029 | 0.001602 | 0.001290 |
| test_string_generator_cx.test | RUN | 0.143061 | 0.428666 | 0.489214 | 0.001283 | 0.001354 | 0.001400 |
| test_string_generator_cx2.test | RUN | 0.183257 | 0.528033 | 0.560947 | 0.001155 | 0.001466 | 0.001116 |
| test_constants_cx.test | RUN | 0.115080 | 0.288984 | 0.382797 | 0.001293 | 0.001229 | 0.001234 |
| test_from_chars_cx.test | RUN | 0.145339 | 0.570931 | 0.519709 | 0.001211 | 0.001482 | 0.001052 |
| test_from_chars_cx2.test | RUN | 0.157521 | 0.706390 | 0.584076 | 0.001333 | 0.001724 | 0.001409 |
| test_to_chars_cx.test | RUN | 0.157951 | 0.657904 | 0.619416 | 0.000998 | 0.001580 | 0.000915 |
| test_uuid_from_string_cx.test | RUN | 0.161050 | 0.659679 | 0.602252 | 0.000999 | 0.001076 | 0.000866 |
| quick.test | RUN | 0.182168 | 0.510248 | 0.602776 | 0.000904 | 0.001012 | 0.000949 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.010× | 1.007×, 1.012× | 1.003× |
| clang | 1.010× | 1.016×, 1.003× | 0.998× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| quick.test | 10 | 0.000829s | 0.000813s | 0.000823s | byte equality observed |
| test_alignment.test | 10 | 0.000817s | 0.000823s | 0.000814s | byte equality observed |
| test_alignment_2.test | 10 | 0.000833s | 0.000827s | 0.000856s | byte equality observed |
| test_attribute_packed.test | 9 | 0.000766s | 0.000741s | 0.000784s | byte equality observed |
| test_bench_random.test | 2 | 0.015587s | 0.015555s | 0.015582s | native test oracle; output varies |
| test_boost_unordered.test | 10 | 0.000812s | 0.000787s | 0.000821s | byte equality observed |
| test_comparison.test | 10 | 0.000773s | 0.000763s | 0.000765s | byte equality observed |
| test_comparison_no_simd.test | 10 | 0.000829s | 0.000821s | 0.000826s | byte equality observed |
| test_constants.test | 10 | 0.000836s | 0.000831s | 0.000857s | byte equality observed |
| test_constants_cx.test | 10 | 0.000804s | 0.000819s | 0.000800s | byte equality observed |
| test_data.test | 10 | 0.000817s | 0.000809s | 0.000842s | byte equality observed |
| test_detail_chacha20.test | 10 | 0.000826s | 0.000846s | 0.000834s | byte equality observed |
| test_detail_endian.test | 10 | 0.000811s | 0.000827s | 0.000821s | byte equality observed |
| test_detail_md5.test | 10 | 0.000848s | 0.000853s | 0.000856s | byte equality observed |
| test_detail_random_provider.test | 10 | 0.000841s | 0.000810s | 0.000842s | byte equality observed |
| test_detail_sha1.test | 4 | 0.005602s | 0.006541s | 0.005636s | byte equality observed |
| test_entropy_error.test | 10 | 0.000765s | 0.000743s | 0.000781s | byte equality observed |
| test_from_chars.test | 10 | 0.000755s | 0.000736s | 0.000797s | byte equality observed |
| test_from_chars_2.test | 10 | 0.000839s | 0.000803s | 0.000856s | byte equality observed |
| test_from_chars_2_no_simd.test | 10 | 0.000861s | 0.000841s | 0.000860s | byte equality observed |
| test_from_chars_cx.test | 10 | 0.000862s | 0.000834s | 0.000838s | byte equality observed |
| test_from_chars_cx2.test | 10 | 0.000843s | 0.000825s | 0.000836s | byte equality observed |
| test_from_chars_no_simd.test | 10 | 0.000862s | 0.000812s | 0.000858s | byte equality observed |
| test_hash.test | 10 | 0.000819s | 0.000816s | 0.000865s | byte equality observed |
| test_hash_value.test | 6 | 0.003278s | 0.003251s | 0.003160s | byte equality observed |
| test_hash_value_cx.test | 10 | 0.000775s | 0.000767s | 0.000782s | byte equality observed |
| test_include1.test | 10 | 0.000363s | 0.000365s | 0.000763s | byte equality observed |
| test_io.test | 10 | 0.000877s | 0.000869s | 0.000911s | byte equality observed |
| test_io_2.test | 10 | 0.000946s | 0.000908s | 0.000942s | byte equality observed |
| test_io_2_no_simd.test | 10 | 0.000928s | 0.000900s | 0.000937s | byte equality observed |
| test_io_no_simd.test | 10 | 0.000888s | 0.000877s | 0.000897s | byte equality observed |
| test_msvc_simd_bug981648.test | 10 | 0.000856s | 0.000847s | 0.000834s | native test oracle; output varies |
| test_name_generator.test | 10 | 0.000860s | 0.000844s | 0.000878s | byte equality observed |
| test_name_generator_md5.test | 10 | 0.000850s | 0.000847s | 0.000865s | byte equality observed |
| test_name_generator_sha1.test | 10 | 0.000885s | 0.000852s | 0.000880s | byte equality observed |
| test_namespaces.test | 10 | 0.000853s | 0.000844s | 0.000847s | byte equality observed |
| test_nil_generator.test | 10 | 0.000827s | 0.000820s | 0.000849s | byte equality observed |
| test_pragma_pack.test | 10 | 0.000798s | 0.000777s | 0.000817s | byte equality observed |
| test_random_generator.test | 6 | 0.003692s | 0.003704s | 0.003703s | native test oracle; output varies |
| test_random_generator_2.test | 10 | 0.000797s | 0.000778s | 0.000793s | byte equality observed |
| test_serialization.test | 10 | 0.000887s | 0.000856s | 0.000910s | byte equality observed |
| test_std_unordered.test | 10 | 0.000900s | 0.000881s | 0.000905s | byte equality observed |
| test_string_generator.test | 10 | 0.000908s | 0.000923s | 0.000918s | byte equality observed |
| test_string_generator_2.test | 10 | 0.000838s | 0.000849s | 0.000852s | byte equality observed |
| test_string_generator_cx.test | 10 | 0.000832s | 0.000844s | 0.000840s | byte equality observed |
| test_string_generator_cx2.test | 10 | 0.000842s | 0.000838s | 0.000869s | byte equality observed |
| test_tagging.test | 10 | 0.000863s | 0.000849s | 0.000852s | byte equality observed |
| test_time_generator.test | 10 | 0.000871s | 0.000863s | 0.000874s | byte equality observed |
| test_time_generator_v1.test | 10 | 0.001161s | 0.001232s | 0.001275s | byte equality observed |
| test_time_generator_v1_2.test | 10 | 0.001031s | 0.001049s | 0.001098s | byte equality observed |
| test_time_generator_v1_3.test | 5 | 0.004407s | 0.004414s | 0.004603s | byte equality observed |
| test_time_generator_v6.test | 10 | 0.001186s | 0.001254s | 0.001307s | byte equality observed |
| test_time_generator_v6_2.test | 10 | 0.001053s | 0.001062s | 0.001062s | byte equality observed |
| test_time_generator_v6_3.test | 4 | 0.004539s | 0.004620s | 0.004588s | byte equality observed |
| test_time_generator_v7.test | 10 | 0.000999s | 0.001075s | 0.001095s | byte equality observed |
| test_time_generator_v7_2.test | 10 | 0.000881s | 0.000878s | 0.000879s | byte equality observed |
| test_time_generator_v7_3.test | 7 | 0.002305s | 0.002313s | 0.002309s | byte equality observed |
| test_to_chars.test | 10 | 0.000844s | 0.000838s | 0.000832s | byte equality observed |
| test_to_chars_2.test | 10 | 0.000817s | 0.000828s | 0.000830s | byte equality observed |
| test_to_chars_2_no_simd.test | 10 | 0.000844s | 0.000829s | 0.000849s | byte equality observed |
| test_to_chars_3.test | 10 | 0.000856s | 0.000843s | 0.000813s | byte equality observed |
| test_to_chars_cx.test | 10 | 0.000841s | 0.000874s | 0.000844s | byte equality observed |
| test_to_chars_no_simd.test | 10 | 0.000874s | 0.000862s | 0.000878s | byte equality observed |
| test_uuid.test | 10 | 0.000835s | 0.000834s | 0.000867s | byte equality observed |
| test_uuid_2.test | 10 | 0.000830s | 0.000860s | 0.000842s | byte equality observed |
| test_uuid_3.test | 10 | 0.000810s | 0.000853s | 0.000863s | byte equality observed |
| test_uuid_class.test | 10 | 0.000824s | 0.000847s | 0.000852s | byte equality observed |
| test_uuid_clock.test | 10 | 0.000823s | 0.000836s | 0.000819s | byte equality observed |
| test_uuid_cx2.test | 10 | 0.000833s | 0.000856s | 0.000856s | byte equality observed |
| test_uuid_cx3.test | 10 | 0.000824s | 0.000812s | 0.000844s | byte equality observed |
| test_uuid_cx3_no_simd.test | 10 | 0.000831s | 0.000845s | 0.000832s | byte equality observed |
| test_uuid_from_string.test | 10 | 0.000834s | 0.000854s | 0.000865s | byte equality observed |
| test_uuid_from_string_2.test | 10 | 0.000984s | 0.001009s | 0.001002s | byte equality observed |
| test_uuid_from_string_3.test | 10 | 0.000905s | 0.000901s | 0.000887s | byte equality observed |
| test_uuid_from_string_cx.test | 10 | 0.000840s | 0.000859s | 0.000837s | byte equality observed |
| test_uuid_in_map.test | 10 | 0.000856s | 0.000859s | 0.000843s | byte equality observed |
| test_uuid_no_simd.test | 10 | 0.000841s | 0.000821s | 0.000838s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
