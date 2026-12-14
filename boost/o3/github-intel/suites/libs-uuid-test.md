# libs/uuid/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| test_include1.test | RUN | 0.350230 | 0.795931 | 1.089034 | 0.000569 | 0.000465 | 0.001296 |
| test_uuid.test | RUN | 0.217800 | 0.670022 | 0.776420 | 0.001328 | 0.001327 | 0.001355 |
| test_uuid_no_simd.test | RUN | 0.219761 | 0.639477 | 0.718856 | 0.001360 | 0.001159 | 0.001131 |
| test_uuid_2.test | RUN | 0.159021 | 0.487190 | 0.514126 | 0.001291 | 0.001268 | 0.001296 |
| test_uuid_3.test | RUN | 0.130400 | 0.341052 | 0.425556 | 0.001407 | 0.001163 | 0.001156 |
| test_alignment.test | RUN | 0.120991 | 0.298999 | 0.372005 | 0.001446 | 0.001233 | 0.001292 |
| test_alignment_2.test | RUN | 0.119326 | 0.292263 | 0.382163 | 0.001241 | 0.001132 | 0.001350 |
| test_attribute_packed.test | RUN | 0.121753 | 0.304904 | 0.382949 | 0.001471 | 0.001352 | 0.001156 |
| test_pragma_pack.test | RUN | 0.121314 | 0.303272 | 0.372388 | 0.001404 | 0.001362 | 0.001192 |
| test_data.test | RUN | 0.143610 | 0.561579 | 0.524197 | 0.001193 | 0.001322 | 0.001392 |
| test_comparison.test | RUN | 0.204007 | 0.644323 | 0.722826 | 0.001382 | 0.001383 | 0.001194 |
| test_comparison_no_simd.test | RUN | 0.204349 | 0.744167 | 0.672875 | 0.001217 | 0.001244 | 0.001268 |
| test_io.test | RUN | 0.269041 | 1.247649 | 1.135739 | 0.001476 | 0.001397 | 0.001332 |
| test_io_no_simd.test | RUN | 0.268075 | 1.253600 | 1.076651 | 0.001372 | 0.001492 | 0.001300 |
| test_io_2.test | RUN | 0.208615 | 1.315333 | 0.782951 | 0.001444 | 0.001451 | 0.001388 |
| test_io_2_no_simd.test | RUN | 0.191332 | 1.225796 | 0.714169 | 0.001309 | 0.001350 | 0.001377 |
| test_to_chars.test | RUN | 0.192932 | 0.820083 | 0.737210 | 0.001443 | 0.001498 | 0.001396 |
| test_to_chars_no_simd.test | RUN | 0.190496 | 0.821326 | 0.698881 | 0.001332 | 0.001450 | 0.001402 |
| test_to_chars_2.test | RUN | 0.233633 | 1.526002 | 0.857578 | 0.001212 | 0.001514 | 0.001227 |
| test_to_chars_2_no_simd.test | RUN | 0.242100 | 1.596030 | 0.792788 | 0.001228 | 0.001288 | 0.001275 |
| test_to_chars_3.test | RUN | 0.158916 | 0.522949 | 0.533467 | 0.001254 | 0.001368 | 0.001310 |
| test_from_chars.test | RUN | 0.174979 | 0.757655 | 0.598740 | 0.001165 | 0.001356 | 0.001331 |
| test_from_chars_no_simd.test | RUN | 0.138667 | 0.602333 | 0.493400 | 0.001385 | 0.001261 | 0.001244 |
| test_from_chars_2.test | RUN | 0.165776 | 0.705473 | 0.588155 | 0.001158 | 0.001266 | 0.001147 |
| test_from_chars_2_no_simd.test | RUN | 0.137687 | 0.543455 | 0.480153 | 0.001266 | 0.001276 | 0.001080 |
| test_uuid_from_string.test | RUN | 0.195609 | 0.778041 | 0.713034 | 0.001108 | 0.001272 | 0.001089 |
| test_uuid_from_string_2.test | RUN | 0.174490 | 0.702003 | 0.606710 | 0.001482 | 0.001682 | 0.001602 |
| test_uuid_from_string_3.test | RUN | 0.175846 | 0.719435 | 0.623017 | 0.001307 | 0.001299 | 0.001255 |
| test_uuid_clock.test | RUN | 0.106265 | 0.282883 | 0.362182 | 0.001236 | 0.001297 | 0.001251 |
| test_nil_generator.test | RUN | 0.126373 | 0.340200 | 0.418161 | 0.001488 | 0.001340 | 0.001145 |
| test_string_generator.test | RUN | 0.165340 | 0.569997 | 0.594389 | 0.001234 | 0.001298 | 0.001313 |
| test_string_generator_2.test | RUN | 0.208743 | 0.799274 | 0.657212 | 0.001302 | 0.001204 | 0.001222 |
| test_random_generator.test | RUN | 0.277747 | 1.534480 | 0.999572 | 0.004006 | 0.004072 | 0.004000 |
| test_random_generator_2.test | RUN | 0.201174 | 0.577944 | 0.667936 | 0.001268 | 0.001393 | 0.001105 |
| test_name_generator.test | RUN | 0.182913 | 2.005032 | 0.722024 | 0.001174 | 0.001355 | 0.001079 |
| test_namespaces.test | RUN | 0.143766 | 0.421878 | 0.473210 | 0.001328 | 0.001238 | 0.001225 |
| test_name_generator_md5.test | RUN | 0.187492 | 0.941855 | 0.717567 | 0.001519 | 0.001488 | 0.001197 |
| test_name_generator_sha1.test | RUN | 0.178655 | 2.971893 | 0.691048 | 0.001441 | 0.001475 | 0.001370 |
| test_time_generator.test | RUN | 0.189969 | 0.589699 | 0.661011 | 0.001284 | 0.001351 | 0.001138 |
| test_time_generator_v1.test | RUN | 0.217915 | 0.638672 | 0.733880 | 0.001791 | 0.001597 | 0.001667 |
| test_time_generator_v1_2.test | RUN | 0.210258 | 0.608760 | 0.708750 | 0.001499 | 0.001662 | 0.001704 |
| test_time_generator_v1_3.test | RUN | 0.228436 | 0.630630 | 0.773944 | 0.003984 | 0.003910 | 0.003378 |
| test_time_generator_v6.test | RUN | 0.212182 | 0.639498 | 0.735891 | 0.001919 | 0.001927 | 0.001264 |
| test_time_generator_v6_2.test | RUN | 0.208747 | 0.606248 | 0.700206 | 0.001551 | 0.001470 | 0.001338 |
| test_time_generator_v6_3.test | RUN | 0.232563 | 0.651964 | 0.788608 | 0.003634 | 0.004272 | 0.003802 |
| test_time_generator_v7.test | RUN | 0.207131 | 0.637899 | 0.717860 | 0.001592 | 0.001236 | 0.001562 |
| test_time_generator_v7_2.test | RUN | 0.189259 | 0.564413 | 0.649387 | 0.001361 | 0.001340 | 0.001328 |
| test_time_generator_v7_3.test | RUN | 0.192908 | 0.724277 | 0.666700 | 0.002568 | 0.002737 | 0.002576 |
| test_serialization.test | RUN | 0.356524 | 1.105974 | 1.244574 | 0.001484 | 0.001332 | 0.001356 |
| test_tagging.test | RUN | 0.189908 | 0.678176 | 0.673869 | 0.001232 | 0.001162 | 0.001363 |
| test_uuid_class.test | RUN | 0.195897 | 0.609156 | 0.710718 | 0.001316 | 0.001183 | 0.001237 |
| test_uuid_in_map.test | RUN | 0.224813 | 0.695281 | 0.764136 | 0.001237 | 0.001312 | 0.001232 |
| test_hash.test | RUN | 0.215347 | 0.617316 | 0.718611 | 0.001303 | 0.001148 | 0.001149 |
| test_hash_value.test | RUN | 0.161378 | 0.436337 | 0.517091 | 0.004312 | 0.004278 | 0.004041 |
| test_std_unordered.test | RUN | 0.202950 | 0.710904 | 0.732379 | 0.001205 | 0.001508 | 0.001264 |
| test_boost_unordered.test | RUN | 0.290291 | 0.915797 | 0.953221 | 0.001172 | 0.001144 | 0.001211 |
| test_detail_md5.test | RUN | 0.136661 | 0.443560 | 0.506665 | 0.001329 | 0.001239 | 0.001190 |
| test_detail_sha1.test | RUN | 0.129147 | 0.566537 | 0.463517 | 0.008145 | 0.008607 | 0.007068 |
| test_detail_endian.test | RUN | 0.100288 | 0.322579 | 0.350314 | 0.001364 | 0.001104 | 0.001295 |
| test_detail_chacha20.test | RUN | 0.112613 | 0.405015 | 0.358854 | 0.001320 | 0.001171 | 0.001120 |
| random_provider_no_copy_ctor.test | COMPILE_FAIL | 0.096308 | 0.221563 | 0.282509 | — | — | — |
| random_provider_no_copy_assign.test | COMPILE_FAIL | 0.099999 | 0.221975 | 0.278180 | — | — | — |
| test_msvc_simd_bug981648.test | RUN | 0.163156 | 0.441253 | 0.522727 | 0.001335 | 0.001196 | 0.001157 |
| test_bench_random.test | RUN | 0.183200 | 0.580315 | 0.687624 | 0.015706 | 0.015724 | 0.015637 |
| test_entropy_error.test | RUN | 0.093297 | 0.261716 | 0.315467 | 0.001179 | 0.001286 | 0.001139 |
| test_detail_random_provider.test | RUN | 0.181146 | 0.454162 | 0.595309 | 0.001310 | 0.001344 | 0.001171 |
| test_constants.test | RUN | 0.137172 | 0.422474 | 0.465096 | 0.001058 | 0.001392 | 0.001113 |
| test_uuid_cx.test | COMPILE | 0.081688 | 0.193618 | 0.232056 | — | — | — |
| test_uuid_cx2.test | RUN | 0.153708 | 0.488185 | 0.526611 | 0.001338 | 0.001234 | 0.001149 |
| test_uuid_cx3.test | RUN | 0.133511 | 0.369090 | 0.465316 | 0.001253 | 0.001201 | 0.001041 |
| test_uuid_cx3_no_simd.test | RUN | 0.122898 | 0.349997 | 0.414945 | 0.001286 | 0.001210 | 0.001146 |
| test_hash_value_cx.test | RUN | 0.122048 | 0.338005 | 0.411329 | 0.001136 | 0.001372 | 0.001183 |
| test_string_generator_cx.test | RUN | 0.144888 | 0.422799 | 0.487677 | 0.001189 | 0.001174 | 0.001155 |
| test_string_generator_cx2.test | RUN | 0.186800 | 0.524980 | 0.556764 | 0.001144 | 0.001237 | 0.001101 |
| test_constants_cx.test | RUN | 0.116661 | 0.287229 | 0.385465 | 0.001314 | 0.001231 | 0.001153 |
| test_from_chars_cx.test | RUN | 0.148409 | 0.557322 | 0.514349 | 0.001194 | 0.001224 | 0.001146 |
| test_from_chars_cx2.test | RUN | 0.159798 | 0.692611 | 0.575068 | 0.001208 | 0.001286 | 0.001277 |
| test_to_chars_cx.test | RUN | 0.158952 | 0.648889 | 0.618039 | 0.001019 | 0.001157 | 0.001180 |
| test_uuid_from_string_cx.test | RUN | 0.163551 | 0.662290 | 0.574783 | 0.000934 | 0.000893 | 0.000869 |
| quick.test | RUN | 0.182972 | 0.482790 | 0.584957 | 0.000860 | 0.000902 | 0.000819 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.008× | 1.006×, 1.009× | 1.000× |
| clang | 0.993× | 0.990×, 0.995× | 1.000× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| quick.test | 10 | 0.000813s | 0.000794s | 0.000783s | byte equality observed |
| test_alignment.test | 10 | 0.000790s | 0.000823s | 0.000777s | byte equality observed |
| test_alignment_2.test | 10 | 0.000812s | 0.000818s | 0.000775s | byte equality observed |
| test_attribute_packed.test | 10 | 0.000756s | 0.000743s | 0.000744s | byte equality observed |
| test_bench_random.test | 2 | 0.015150s | 0.015206s | 0.015123s | native test oracle; output varies |
| test_boost_unordered.test | 10 | 0.000794s | 0.000776s | 0.000772s | byte equality observed |
| test_comparison.test | 10 | 0.000759s | 0.000729s | 0.000735s | byte equality observed |
| test_comparison_no_simd.test | 10 | 0.000838s | 0.000769s | 0.000811s | byte equality observed |
| test_constants.test | 10 | 0.000820s | 0.000806s | 0.000840s | byte equality observed |
| test_constants_cx.test | 10 | 0.000823s | 0.000789s | 0.000794s | byte equality observed |
| test_data.test | 10 | 0.000809s | 0.000824s | 0.000806s | byte equality observed |
| test_detail_chacha20.test | 10 | 0.000832s | 0.000804s | 0.000819s | byte equality observed |
| test_detail_endian.test | 10 | 0.000834s | 0.000831s | 0.000781s | byte equality observed |
| test_detail_md5.test | 10 | 0.000834s | 0.000830s | 0.000835s | byte equality observed |
| test_detail_random_provider.test | 10 | 0.000834s | 0.000816s | 0.000830s | byte equality observed |
| test_detail_sha1.test | 4 | 0.005544s | 0.006431s | 0.005670s | byte equality observed |
| test_entropy_error.test | 10 | 0.000749s | 0.000745s | 0.000747s | byte equality observed |
| test_from_chars.test | 10 | 0.000741s | 0.000753s | 0.000753s | byte equality observed |
| test_from_chars_2.test | 10 | 0.000799s | 0.000774s | 0.000801s | byte equality observed |
| test_from_chars_2_no_simd.test | 10 | 0.000815s | 0.000812s | 0.000811s | byte equality observed |
| test_from_chars_cx.test | 10 | 0.000793s | 0.000824s | 0.000808s | byte equality observed |
| test_from_chars_cx2.test | 10 | 0.000836s | 0.000809s | 0.000834s | byte equality observed |
| test_from_chars_no_simd.test | 10 | 0.000835s | 0.000823s | 0.000805s | byte equality observed |
| test_hash.test | 10 | 0.000831s | 0.000810s | 0.000799s | byte equality observed |
| test_hash_value.test | 6 | 0.003239s | 0.003171s | 0.003157s | byte equality observed |
| test_hash_value_cx.test | 10 | 0.000755s | 0.000759s | 0.000747s | byte equality observed |
| test_include1.test | 10 | 0.000356s | 0.000351s | 0.000743s | byte equality observed |
| test_io.test | 10 | 0.000841s | 0.000865s | 0.000849s | byte equality observed |
| test_io_2.test | 10 | 0.000885s | 0.000915s | 0.000880s | byte equality observed |
| test_io_2_no_simd.test | 10 | 0.000890s | 0.000929s | 0.000900s | byte equality observed |
| test_io_no_simd.test | 10 | 0.000866s | 0.000886s | 0.000866s | byte equality observed |
| test_msvc_simd_bug981648.test | 10 | 0.000803s | 0.000806s | 0.000790s | native test oracle; output varies |
| test_name_generator.test | 10 | 0.000835s | 0.000832s | 0.000827s | byte equality observed |
| test_name_generator_md5.test | 10 | 0.000828s | 0.000851s | 0.000830s | byte equality observed |
| test_name_generator_sha1.test | 10 | 0.000850s | 0.000811s | 0.000865s | byte equality observed |
| test_namespaces.test | 10 | 0.000819s | 0.000801s | 0.000791s | byte equality observed |
| test_nil_generator.test | 10 | 0.000798s | 0.000805s | 0.000781s | byte equality observed |
| test_pragma_pack.test | 10 | 0.000773s | 0.000765s | 0.000747s | byte equality observed |
| test_random_generator.test | 6 | 0.003589s | 0.003570s | 0.003588s | native test oracle; output varies |
| test_random_generator_2.test | 10 | 0.000772s | 0.000763s | 0.000738s | byte equality observed |
| test_serialization.test | 10 | 0.000860s | 0.000884s | 0.000872s | byte equality observed |
| test_std_unordered.test | 10 | 0.000857s | 0.000895s | 0.000849s | byte equality observed |
| test_string_generator.test | 10 | 0.000871s | 0.000891s | 0.000874s | byte equality observed |
| test_string_generator_2.test | 10 | 0.000841s | 0.000822s | 0.000790s | byte equality observed |
| test_string_generator_cx.test | 10 | 0.000832s | 0.000817s | 0.000791s | byte equality observed |
| test_string_generator_cx2.test | 10 | 0.000827s | 0.000837s | 0.000786s | byte equality observed |
| test_tagging.test | 10 | 0.000838s | 0.000827s | 0.000796s | byte equality observed |
| test_time_generator.test | 10 | 0.000844s | 0.000811s | 0.000817s | byte equality observed |
| test_time_generator_v1.test | 10 | 0.001128s | 0.001230s | 0.001233s | byte equality observed |
| test_time_generator_v1_2.test | 10 | 0.000995s | 0.001037s | 0.001047s | byte equality observed |
| test_time_generator_v1_3.test | 5 | 0.004462s | 0.004254s | 0.004247s | byte equality observed |
| test_time_generator_v6.test | 10 | 0.001162s | 0.001233s | 0.001266s | byte equality observed |
| test_time_generator_v6_2.test | 10 | 0.001008s | 0.001060s | 0.001040s | byte equality observed |
| test_time_generator_v6_3.test | 4 | 0.004794s | 0.004553s | 0.004207s | byte equality observed |
| test_time_generator_v7.test | 10 | 0.001004s | 0.001026s | 0.001034s | byte equality observed |
| test_time_generator_v7_2.test | 10 | 0.000872s | 0.000866s | 0.000844s | byte equality observed |
| test_time_generator_v7_3.test | 8 | 0.002237s | 0.002237s | 0.002248s | byte equality observed |
| test_to_chars.test | 10 | 0.000821s | 0.000820s | 0.000810s | byte equality observed |
| test_to_chars_2.test | 10 | 0.000798s | 0.000809s | 0.000798s | byte equality observed |
| test_to_chars_2_no_simd.test | 10 | 0.000829s | 0.000836s | 0.000818s | byte equality observed |
| test_to_chars_3.test | 10 | 0.000820s | 0.000785s | 0.000772s | byte equality observed |
| test_to_chars_cx.test | 10 | 0.000843s | 0.000808s | 0.000813s | byte equality observed |
| test_to_chars_no_simd.test | 10 | 0.000852s | 0.000865s | 0.000861s | byte equality observed |
| test_uuid.test | 10 | 0.000830s | 0.000834s | 0.000796s | byte equality observed |
| test_uuid_2.test | 10 | 0.000807s | 0.000801s | 0.000788s | byte equality observed |
| test_uuid_3.test | 10 | 0.000817s | 0.000789s | 0.000802s | byte equality observed |
| test_uuid_class.test | 10 | 0.000825s | 0.000837s | 0.000825s | byte equality observed |
| test_uuid_clock.test | 10 | 0.000819s | 0.000823s | 0.000808s | byte equality observed |
| test_uuid_cx2.test | 10 | 0.000804s | 0.000819s | 0.000835s | byte equality observed |
| test_uuid_cx3.test | 10 | 0.000796s | 0.000835s | 0.000778s | byte equality observed |
| test_uuid_cx3_no_simd.test | 10 | 0.000809s | 0.000813s | 0.000795s | byte equality observed |
| test_uuid_from_string.test | 10 | 0.000827s | 0.000821s | 0.000824s | byte equality observed |
| test_uuid_from_string_2.test | 10 | 0.000961s | 0.000950s | 0.000966s | byte equality observed |
| test_uuid_from_string_3.test | 10 | 0.000854s | 0.000864s | 0.000866s | byte equality observed |
| test_uuid_from_string_cx.test | 10 | 0.000798s | 0.000785s | 0.000788s | byte equality observed |
| test_uuid_in_map.test | 10 | 0.000818s | 0.000806s | 0.000821s | byte equality observed |
| test_uuid_no_simd.test | 10 | 0.000790s | 0.000829s | 0.000789s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
