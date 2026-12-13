# libs/uuid/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| test_include1.test | RUN | 0.341137 | 0.813711 | 1.084375 | 0.000481 | 0.000590 | 0.001262 |
| test_uuid.test | RUN | 0.213757 | 0.677248 | 0.770391 | 0.001247 | 0.001371 | 0.001140 |
| test_uuid_no_simd.test | RUN | 0.217286 | 0.655073 | 0.692723 | 0.001183 | 0.001246 | 0.001124 |
| test_uuid_2.test | RUN | 0.152506 | 0.494550 | 0.519710 | 0.001302 | 0.001332 | 0.001136 |
| test_uuid_3.test | RUN | 0.127718 | 0.348542 | 0.418063 | 0.001273 | 0.001354 | 0.001053 |
| test_alignment.test | RUN | 0.116862 | 0.303448 | 0.363707 | 0.001225 | 0.001229 | 0.001198 |
| test_alignment_2.test | RUN | 0.113589 | 0.295282 | 0.372879 | 0.001188 | 0.001123 | 0.001107 |
| test_attribute_packed.test | RUN | 0.119293 | 0.309808 | 0.368414 | 0.001397 | 0.001455 | 0.000957 |
| test_pragma_pack.test | RUN | 0.117302 | 0.305559 | 0.374692 | 0.001430 | 0.001400 | 0.001098 |
| test_data.test | RUN | 0.139445 | 0.573092 | 0.540578 | 0.001208 | 0.001334 | 0.001334 |
| test_comparison.test | RUN | 0.202185 | 0.655340 | 0.732807 | 0.001324 | 0.001496 | 0.001165 |
| test_comparison_no_simd.test | RUN | 0.201683 | 0.741228 | 0.661783 | 0.001259 | 0.001449 | 0.001127 |
| test_io.test | RUN | 0.263644 | 1.296735 | 1.116522 | 0.001406 | 0.001704 | 0.001379 |
| test_io_no_simd.test | RUN | 0.257038 | 1.278552 | 1.065866 | 0.001184 | 0.001272 | 0.001186 |
| test_io_2.test | RUN | 0.202422 | 1.319111 | 0.776184 | 0.001492 | 0.001393 | 0.001329 |
| test_io_2_no_simd.test | RUN | 0.189027 | 1.258776 | 0.713698 | 0.001432 | 0.001468 | 0.001020 |
| test_to_chars.test | RUN | 0.186746 | 0.842126 | 0.724364 | 0.001481 | 0.001607 | 0.001369 |
| test_to_chars_no_simd.test | RUN | 0.181006 | 0.840895 | 0.699049 | 0.001671 | 0.001617 | 0.001211 |
| test_to_chars_2.test | RUN | 0.232149 | 1.544578 | 0.856573 | 0.001564 | 0.001318 | 0.001236 |
| test_to_chars_2_no_simd.test | RUN | 0.234566 | 1.633699 | 0.784949 | 0.001314 | 0.001390 | 0.001197 |
| test_to_chars_3.test | RUN | 0.155722 | 0.534948 | 0.527625 | 0.001192 | 0.001339 | 0.001094 |
| test_from_chars.test | RUN | 0.169554 | 0.775861 | 0.594878 | 0.001285 | 0.001223 | 0.001300 |
| test_from_chars_no_simd.test | RUN | 0.138773 | 0.609737 | 0.491499 | 0.001212 | 0.001231 | 0.001200 |
| test_from_chars_2.test | RUN | 0.159640 | 0.724193 | 0.578553 | 0.001194 | 0.001262 | 0.001212 |
| test_from_chars_2_no_simd.test | RUN | 0.136709 | 0.545876 | 0.475238 | 0.001237 | 0.001275 | 0.001106 |
| test_uuid_from_string.test | RUN | 0.196468 | 0.800072 | 0.711904 | 0.001331 | 0.001409 | 0.001102 |
| test_uuid_from_string_2.test | RUN | 0.170358 | 0.725884 | 0.592055 | 0.001425 | 0.001833 | 0.001490 |
| test_uuid_from_string_3.test | RUN | 0.171592 | 0.720242 | 0.618204 | 0.001310 | 0.001504 | 0.001320 |
| test_uuid_clock.test | RUN | 0.106178 | 0.290026 | 0.362082 | 0.001290 | 0.001461 | 0.001372 |
| test_nil_generator.test | RUN | 0.125044 | 0.344946 | 0.426163 | 0.001313 | 0.001178 | 0.001200 |
| test_string_generator.test | RUN | 0.164298 | 0.569809 | 0.586306 | 0.001321 | 0.001464 | 0.001283 |
| test_string_generator_2.test | RUN | 0.205343 | 0.813515 | 0.657802 | 0.001295 | 0.001303 | 0.001160 |
| test_random_generator.test | RUN | 0.272850 | 1.573617 | 1.004605 | 0.004268 | 0.004523 | 0.004286 |
| test_random_generator_2.test | RUN | 0.194376 | 0.600563 | 0.668412 | 0.001312 | 0.001324 | 0.001166 |
| test_name_generator.test | RUN | 0.178627 | 2.075995 | 0.729673 | 0.001178 | 0.001434 | 0.001294 |
| test_namespaces.test | RUN | 0.144565 | 0.428662 | 0.485172 | 0.001334 | 0.001367 | 0.001163 |
| test_name_generator_md5.test | RUN | 0.182158 | 0.966951 | 0.699310 | 0.001277 | 0.001456 | 0.001169 |
| test_name_generator_sha1.test | RUN | 0.174182 | 3.026938 | 0.693671 | 0.001197 | 0.001337 | 0.001275 |
| test_time_generator.test | RUN | 0.189100 | 0.594460 | 0.649563 | 0.001170 | 0.001637 | 0.001178 |
| test_time_generator_v1.test | RUN | 0.207920 | 0.667579 | 0.725784 | 0.001620 | 0.001819 | 0.001755 |
| test_time_generator_v1_2.test | RUN | 0.204274 | 0.620715 | 0.691668 | 0.001460 | 0.001663 | 0.001470 |
| test_time_generator_v1_3.test | RUN | 0.226734 | 0.654766 | 0.758518 | 0.004178 | 0.004075 | 0.004372 |
| test_time_generator_v6.test | RUN | 0.210123 | 0.664407 | 0.734836 | 0.001593 | 0.001778 | 0.001670 |
| test_time_generator_v6_2.test | RUN | 0.202597 | 0.617941 | 0.689551 | 0.001390 | 0.001755 | 0.001461 |
| test_time_generator_v6_3.test | RUN | 0.222499 | 0.657178 | 0.774152 | 0.004036 | 0.003652 | 0.004066 |
| test_time_generator_v7.test | RUN | 0.199905 | 0.659432 | 0.716596 | 0.001457 | 0.001676 | 0.001352 |
| test_time_generator_v7_2.test | RUN | 0.189436 | 0.589103 | 0.661733 | 0.001344 | 0.001322 | 0.001231 |
| test_time_generator_v7_3.test | RUN | 0.184661 | 0.743167 | 0.658418 | 0.002709 | 0.003113 | 0.002736 |
| test_serialization.test | RUN | 0.338241 | 1.133560 | 1.229316 | 0.001594 | 0.001572 | 0.001240 |
| test_tagging.test | RUN | 0.191486 | 0.686908 | 0.662713 | 0.001222 | 0.001568 | 0.001199 |
| test_uuid_class.test | RUN | 0.197988 | 0.614879 | 0.699847 | 0.001202 | 0.001364 | 0.001131 |
| test_uuid_in_map.test | RUN | 0.223596 | 0.711462 | 0.759286 | 0.001238 | 0.001314 | 0.001144 |
| test_hash.test | RUN | 0.218580 | 0.635717 | 0.706379 | 0.001445 | 0.001370 | 0.001177 |
| test_hash_value.test | RUN | 0.159722 | 0.445421 | 0.533339 | 0.004305 | 0.004026 | 0.003740 |
| test_std_unordered.test | RUN | 0.206426 | 0.724607 | 0.722019 | 0.001536 | 0.001436 | 0.001321 |
| test_boost_unordered.test | RUN | 0.286773 | 0.932242 | 0.924256 | 0.001381 | 0.001472 | 0.001255 |
| test_detail_md5.test | RUN | 0.136296 | 0.449008 | 0.517929 | 0.001168 | 0.001230 | 0.001356 |
| test_detail_sha1.test | RUN | 0.129501 | 0.574212 | 0.461674 | 0.008292 | 0.008298 | 0.006904 |
| test_detail_endian.test | RUN | 0.099854 | 0.326819 | 0.352264 | 0.001190 | 0.000989 | 0.001156 |
| test_detail_chacha20.test | RUN | 0.111550 | 0.402387 | 0.360241 | 0.001522 | 0.001223 | 0.001208 |
| random_provider_no_copy_ctor.test | COMPILE_FAIL | 0.096244 | 0.226633 | 0.280912 | — | — | — |
| random_provider_no_copy_assign.test | COMPILE_FAIL | 0.096455 | 0.226182 | 0.288514 | — | — | — |
| test_msvc_simd_bug981648.test | RUN | 0.166362 | 0.443087 | 0.502875 | 0.001418 | 0.001288 | 0.001430 |
| test_bench_random.test | RUN | 0.191093 | 0.591079 | 0.677560 | 0.016881 | 0.017060 | 0.016801 |
| test_entropy_error.test | RUN | 0.092939 | 0.268282 | 0.318257 | 0.001027 | 0.001494 | 0.001152 |
| test_detail_random_provider.test | RUN | 0.184284 | 0.456812 | 0.595373 | 0.001229 | 0.001300 | 0.001208 |
| test_constants.test | RUN | 0.143152 | 0.424359 | 0.467422 | 0.001238 | 0.001426 | 0.001086 |
| test_uuid_cx.test | COMPILE | 0.079327 | 0.187562 | 0.233487 | — | — | — |
| test_uuid_cx2.test | RUN | 0.154828 | 0.492836 | 0.518797 | 0.001284 | 0.001152 | 0.001197 |
| test_uuid_cx3.test | RUN | 0.131196 | 0.374278 | 0.466799 | 0.001333 | 0.001215 | 0.001088 |
| test_uuid_cx3_no_simd.test | RUN | 0.126177 | 0.355805 | 0.414172 | 0.001125 | 0.001296 | 0.001290 |
| test_hash_value_cx.test | RUN | 0.129738 | 0.339627 | 0.403457 | 0.001211 | 0.001216 | 0.000917 |
| test_string_generator_cx.test | RUN | 0.145379 | 0.425601 | 0.482211 | 0.001220 | 0.001223 | 0.001230 |
| test_string_generator_cx2.test | RUN | 0.184033 | 0.533735 | 0.556534 | 0.001165 | 0.001316 | 0.001200 |
| test_constants_cx.test | RUN | 0.117774 | 0.292697 | 0.388158 | 0.001393 | 0.001342 | 0.001136 |
| test_from_chars_cx.test | RUN | 0.153029 | 0.566671 | 0.514269 | 0.001224 | 0.001518 | 0.001126 |
| test_from_chars_cx2.test | RUN | 0.158687 | 0.705031 | 0.568839 | 0.001185 | 0.000838 | 0.001142 |
| test_to_chars_cx.test | RUN | 0.159106 | 0.650276 | 0.619379 | 0.000860 | 0.001198 | 0.001050 |
| test_uuid_from_string_cx.test | RUN | 0.164254 | 0.667243 | 0.572239 | 0.001464 | 0.001011 | 0.000844 |
| quick.test | RUN | 0.185232 | 0.519810 | 0.561861 | 0.001201 | 0.000935 | 0.000835 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.007× | 1.004×, 1.010× | 1.005× |
| clang | 0.998× | 1.001×, 0.994× | 0.999× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| quick.test | 10 | 0.000792s | 0.000782s | 0.000770s | byte equality observed |
| test_alignment.test | 10 | 0.000790s | 0.000763s | 0.000782s | byte equality observed |
| test_alignment_2.test | 10 | 0.000796s | 0.000796s | 0.000819s | byte equality observed |
| test_attribute_packed.test | 10 | 0.000744s | 0.000731s | 0.000769s | byte equality observed |
| test_bench_random.test | 2 | 0.016419s | 0.016455s | 0.016425s | native test oracle; output varies |
| test_boost_unordered.test | 10 | 0.000792s | 0.000773s | 0.000786s | byte equality observed |
| test_comparison.test | 10 | 0.000736s | 0.000751s | 0.000741s | byte equality observed |
| test_comparison_no_simd.test | 10 | 0.000787s | 0.000769s | 0.000775s | byte equality observed |
| test_constants.test | 10 | 0.000809s | 0.000805s | 0.000805s | byte equality observed |
| test_constants_cx.test | 10 | 0.000798s | 0.000750s | 0.000783s | byte equality observed |
| test_data.test | 10 | 0.000812s | 0.000775s | 0.000788s | byte equality observed |
| test_detail_chacha20.test | 10 | 0.000825s | 0.000799s | 0.000817s | byte equality observed |
| test_detail_endian.test | 10 | 0.000805s | 0.000832s | 0.000802s | byte equality observed |
| test_detail_md5.test | 10 | 0.000821s | 0.000824s | 0.000832s | byte equality observed |
| test_detail_random_provider.test | 10 | 0.000796s | 0.000805s | 0.000776s | byte equality observed |
| test_detail_sha1.test | 4 | 0.005624s | 0.006375s | 0.005772s | byte equality observed |
| test_entropy_error.test | 10 | 0.000739s | 0.000749s | 0.000734s | byte equality observed |
| test_from_chars.test | 10 | 0.000751s | 0.000741s | 0.000738s | byte equality observed |
| test_from_chars_2.test | 10 | 0.000819s | 0.000794s | 0.000841s | byte equality observed |
| test_from_chars_2_no_simd.test | 10 | 0.000801s | 0.000842s | 0.000822s | byte equality observed |
| test_from_chars_cx.test | 10 | 0.000819s | 0.000829s | 0.000804s | byte equality observed |
| test_from_chars_cx2.test | 10 | 0.000844s | 0.000830s | 0.000795s | byte equality observed |
| test_from_chars_no_simd.test | 10 | 0.000800s | 0.000796s | 0.000795s | byte equality observed |
| test_hash.test | 10 | 0.000798s | 0.000804s | 0.000781s | byte equality observed |
| test_hash_value.test | 6 | 0.003225s | 0.003165s | 0.003115s | byte equality observed |
| test_hash_value_cx.test | 10 | 0.000753s | 0.000737s | 0.000754s | byte equality observed |
| test_include1.test | 10 | 0.000349s | 0.000346s | 0.000739s | byte equality observed |
| test_io.test | 10 | 0.000842s | 0.000844s | 0.000851s | byte equality observed |
| test_io_2.test | 10 | 0.000878s | 0.000893s | 0.000895s | byte equality observed |
| test_io_2_no_simd.test | 10 | 0.000898s | 0.000906s | 0.000877s | byte equality observed |
| test_io_no_simd.test | 10 | 0.000845s | 0.000879s | 0.000872s | byte equality observed |
| test_msvc_simd_bug981648.test | 10 | 0.000795s | 0.000791s | 0.000803s | native test oracle; output varies |
| test_name_generator.test | 10 | 0.000806s | 0.000818s | 0.000810s | byte equality observed |
| test_name_generator_md5.test | 10 | 0.000826s | 0.000847s | 0.000808s | byte equality observed |
| test_name_generator_sha1.test | 10 | 0.000821s | 0.000833s | 0.000831s | byte equality observed |
| test_namespaces.test | 10 | 0.000794s | 0.000820s | 0.000793s | byte equality observed |
| test_nil_generator.test | 10 | 0.000792s | 0.000797s | 0.000771s | byte equality observed |
| test_pragma_pack.test | 9 | 0.000759s | 0.000755s | 0.000745s | byte equality observed |
| test_random_generator.test | 5 | 0.003855s | 0.003826s | 0.003818s | native test oracle; output varies |
| test_random_generator_2.test | 10 | 0.000763s | 0.000743s | 0.000744s | byte equality observed |
| test_serialization.test | 10 | 0.000862s | 0.000855s | 0.000845s | byte equality observed |
| test_std_unordered.test | 10 | 0.000862s | 0.000867s | 0.000877s | byte equality observed |
| test_string_generator.test | 10 | 0.000877s | 0.000874s | 0.000879s | byte equality observed |
| test_string_generator_2.test | 10 | 0.000833s | 0.000825s | 0.000794s | byte equality observed |
| test_string_generator_cx.test | 10 | 0.000805s | 0.000811s | 0.000798s | byte equality observed |
| test_string_generator_cx2.test | 10 | 0.000815s | 0.000790s | 0.000804s | byte equality observed |
| test_tagging.test | 10 | 0.000839s | 0.000823s | 0.000789s | byte equality observed |
| test_time_generator.test | 10 | 0.000845s | 0.000814s | 0.000811s | byte equality observed |
| test_time_generator_v1.test | 10 | 0.001137s | 0.001195s | 0.001214s | byte equality observed |
| test_time_generator_v1_2.test | 10 | 0.001000s | 0.001026s | 0.001038s | byte equality observed |
| test_time_generator_v1_3.test | 5 | 0.004659s | 0.004573s | 0.004504s | byte equality observed |
| test_time_generator_v6.test | 10 | 0.001147s | 0.001237s | 0.001259s | byte equality observed |
| test_time_generator_v6_2.test | 10 | 0.001014s | 0.001030s | 0.001039s | byte equality observed |
| test_time_generator_v6_3.test | 4 | 0.004746s | 0.004579s | 0.004576s | byte equality observed |
| test_time_generator_v7.test | 10 | 0.000966s | 0.001034s | 0.001030s | byte equality observed |
| test_time_generator_v7_2.test | 10 | 0.000860s | 0.000846s | 0.000845s | byte equality observed |
| test_time_generator_v7_3.test | 8 | 0.002373s | 0.002377s | 0.002376s | byte equality observed |
| test_to_chars.test | 10 | 0.000812s | 0.000805s | 0.000800s | byte equality observed |
| test_to_chars_2.test | 10 | 0.000786s | 0.000778s | 0.000788s | byte equality observed |
| test_to_chars_2_no_simd.test | 10 | 0.000842s | 0.000799s | 0.000853s | byte equality observed |
| test_to_chars_3.test | 10 | 0.000816s | 0.000811s | 0.000848s | byte equality observed |
| test_to_chars_cx.test | 10 | 0.000803s | 0.000798s | 0.000814s | byte equality observed |
| test_to_chars_no_simd.test | 10 | 0.000838s | 0.000841s | 0.000835s | byte equality observed |
| test_uuid.test | 10 | 0.000801s | 0.000830s | 0.000781s | byte equality observed |
| test_uuid_2.test | 10 | 0.000811s | 0.000827s | 0.000795s | byte equality observed |
| test_uuid_3.test | 10 | 0.000778s | 0.000784s | 0.000779s | byte equality observed |
| test_uuid_class.test | 10 | 0.000835s | 0.000802s | 0.000785s | byte equality observed |
| test_uuid_clock.test | 10 | 0.000794s | 0.000769s | 0.000803s | byte equality observed |
| test_uuid_cx2.test | 10 | 0.000828s | 0.000818s | 0.000813s | byte equality observed |
| test_uuid_cx3.test | 10 | 0.000796s | 0.000824s | 0.000794s | byte equality observed |
| test_uuid_cx3_no_simd.test | 10 | 0.000804s | 0.000804s | 0.000796s | byte equality observed |
| test_uuid_from_string.test | 10 | 0.000801s | 0.000810s | 0.000806s | byte equality observed |
| test_uuid_from_string_2.test | 10 | 0.000955s | 0.000958s | 0.000964s | byte equality observed |
| test_uuid_from_string_3.test | 10 | 0.000842s | 0.000848s | 0.000874s | byte equality observed |
| test_uuid_from_string_cx.test | 10 | 0.000806s | 0.000805s | 0.000794s | byte equality observed |
| test_uuid_in_map.test | 10 | 0.000808s | 0.000806s | 0.000805s | byte equality observed |
| test_uuid_no_simd.test | 10 | 0.000794s | 0.000823s | 0.000813s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
