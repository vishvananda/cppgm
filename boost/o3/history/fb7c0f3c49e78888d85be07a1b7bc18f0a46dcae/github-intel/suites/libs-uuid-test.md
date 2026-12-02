# libs/uuid/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| test_include1.test | RUN | 0.336146 | 0.787065 | 1.074840 | 0.000502 | 0.000493 | 0.001171 |
| test_uuid.test | RUN | 0.208876 | 0.658965 | 0.772421 | 0.001270 | 0.001212 | 0.001268 |
| test_uuid_no_simd.test | RUN | 0.212810 | 0.630519 | 0.693995 | 0.001225 | 0.001245 | 0.001208 |
| test_uuid_2.test | RUN | 0.150975 | 0.481092 | 0.515242 | 0.001305 | 0.001236 | 0.001195 |
| test_uuid_3.test | RUN | 0.124305 | 0.335319 | 0.418224 | 0.001211 | 0.001350 | 0.001186 |
| test_alignment.test | RUN | 0.115589 | 0.298772 | 0.359574 | 0.001271 | 0.001242 | 0.001166 |
| test_alignment_2.test | RUN | 0.111824 | 0.290122 | 0.384459 | 0.001157 | 0.001214 | 0.001514 |
| test_attribute_packed.test | RUN | 0.116726 | 0.293468 | 0.382535 | 0.001168 | 0.001298 | 0.001124 |
| test_pragma_pack.test | RUN | 0.115273 | 0.295129 | 0.376058 | 0.001314 | 0.001342 | 0.001145 |
| test_data.test | RUN | 0.136632 | 0.555851 | 0.538407 | 0.001278 | 0.001287 | 0.001321 |
| test_comparison.test | RUN | 0.194324 | 0.637942 | 0.719664 | 0.001211 | 0.001275 | 0.001209 |
| test_comparison_no_simd.test | RUN | 0.196781 | 0.724987 | 0.653008 | 0.001243 | 0.001256 | 0.001379 |
| test_io.test | RUN | 0.257270 | 1.240040 | 1.093249 | 0.001280 | 0.001410 | 0.001397 |
| test_io_no_simd.test | RUN | 0.251087 | 1.228016 | 1.048362 | 0.001147 | 0.001436 | 0.001302 |
| test_io_2.test | RUN | 0.201311 | 1.283250 | 0.772589 | 0.001360 | 0.001540 | 0.001352 |
| test_io_2_no_simd.test | RUN | 0.180560 | 1.216988 | 0.700123 | 0.001328 | 0.001394 | 0.001418 |
| test_to_chars.test | RUN | 0.182417 | 0.801202 | 0.715535 | 0.001319 | 0.001483 | 0.001345 |
| test_to_chars_no_simd.test | RUN | 0.178651 | 0.809247 | 0.687913 | 0.001434 | 0.001368 | 0.001354 |
| test_to_chars_2.test | RUN | 0.223925 | 1.489237 | 0.848822 | 0.001310 | 0.001404 | 0.001232 |
| test_to_chars_2_no_simd.test | RUN | 0.235181 | 1.562075 | 0.773936 | 0.001180 | 0.001341 | 0.001190 |
| test_to_chars_3.test | RUN | 0.149241 | 0.513621 | 0.506693 | 0.001099 | 0.001282 | 0.001189 |
| test_from_chars.test | RUN | 0.163522 | 0.745610 | 0.582659 | 0.001219 | 0.001223 | 0.001412 |
| test_from_chars_no_simd.test | RUN | 0.132557 | 0.594565 | 0.479595 | 0.001184 | 0.001247 | 0.001241 |
| test_from_chars_2.test | RUN | 0.161910 | 0.700781 | 0.572797 | 0.001156 | 0.001195 | 0.001162 |
| test_from_chars_2_no_simd.test | RUN | 0.129920 | 0.524657 | 0.469139 | 0.001212 | 0.001279 | 0.001124 |
| test_uuid_from_string.test | RUN | 0.189254 | 0.782189 | 0.700711 | 0.001276 | 0.001270 | 0.001235 |
| test_uuid_from_string_2.test | RUN | 0.170282 | 0.702533 | 0.586296 | 0.001707 | 0.001592 | 0.001415 |
| test_uuid_from_string_3.test | RUN | 0.167810 | 0.703445 | 0.613232 | 0.001272 | 0.001337 | 0.001351 |
| test_uuid_clock.test | RUN | 0.104116 | 0.279889 | 0.355851 | 0.001118 | 0.001419 | 0.001093 |
| test_nil_generator.test | RUN | 0.121202 | 0.333324 | 0.422576 | 0.001144 | 0.001195 | 0.001290 |
| test_string_generator.test | RUN | 0.161249 | 0.561699 | 0.582315 | 0.001295 | 0.001454 | 0.001324 |
| test_string_generator_2.test | RUN | 0.204126 | 0.785375 | 0.657806 | 0.001247 | 0.001296 | 0.001250 |
| test_random_generator.test | RUN | 0.272786 | 1.510115 | 0.998129 | 0.004204 | 0.004345 | 0.004207 |
| test_random_generator_2.test | RUN | 0.191307 | 0.576964 | 0.663232 | 0.001227 | 0.001249 | 0.001305 |
| test_name_generator.test | RUN | 0.177048 | 1.984580 | 0.722643 | 0.001199 | 0.001425 | 0.001187 |
| test_namespaces.test | RUN | 0.142365 | 0.415525 | 0.479716 | 0.001138 | 0.001406 | 0.001079 |
| test_name_generator_md5.test | RUN | 0.183375 | 0.938093 | 0.698577 | 0.001420 | 0.001324 | 0.001210 |
| test_name_generator_sha1.test | RUN | 0.174831 | 2.917237 | 0.687321 | 0.001159 | 0.001301 | 0.001276 |
| test_time_generator.test | RUN | 0.179853 | 0.575870 | 0.649876 | 0.001238 | 0.001486 | 0.001320 |
| test_time_generator_v1.test | RUN | 0.203649 | 0.636616 | 0.723806 | 0.001544 | 0.001684 | 0.001807 |
| test_time_generator_v1_2.test | RUN | 0.200117 | 0.599703 | 0.678897 | 0.001573 | 0.001645 | 0.001601 |
| test_time_generator_v1_3.test | RUN | 0.216224 | 0.627889 | 0.757855 | 0.003856 | 0.003747 | 0.004532 |
| test_time_generator_v6.test | RUN | 0.200844 | 0.637118 | 0.716997 | 0.001812 | 0.001688 | 0.001626 |
| test_time_generator_v6_2.test | RUN | 0.202691 | 0.598844 | 0.692985 | 0.001453 | 0.001659 | 0.001582 |
| test_time_generator_v6_3.test | RUN | 0.223668 | 0.635732 | 0.762591 | 0.004528 | 0.003296 | 0.005240 |
| test_time_generator_v7.test | RUN | 0.196051 | 0.634894 | 0.699920 | 0.001458 | 0.001434 | 0.001399 |
| test_time_generator_v7_2.test | RUN | 0.183527 | 0.546449 | 0.636295 | 0.001412 | 0.001380 | 0.001261 |
| test_time_generator_v7_3.test | RUN | 0.186616 | 0.710570 | 0.658683 | 0.002653 | 0.002743 | 0.002661 |
| test_serialization.test | RUN | 0.330390 | 1.104423 | 1.198266 | 0.001434 | 0.001371 | 0.001390 |
| test_tagging.test | RUN | 0.189473 | 0.668993 | 0.653220 | 0.001265 | 0.001239 | 0.001192 |
| test_uuid_class.test | RUN | 0.192825 | 0.599961 | 0.687899 | 0.001236 | 0.001198 | 0.001117 |
| test_uuid_in_map.test | RUN | 0.212327 | 0.688522 | 0.754171 | 0.001173 | 0.001261 | 0.001165 |
| test_hash.test | RUN | 0.191726 | 0.616928 | 0.695308 | 0.001255 | 0.001308 | 0.001198 |
| test_hash_value.test | RUN | 0.154590 | 0.431841 | 0.512167 | 0.004208 | 0.004332 | 0.004168 |
| test_std_unordered.test | RUN | 0.202619 | 0.699325 | 0.716840 | 0.001211 | 0.001417 | 0.001270 |
| test_boost_unordered.test | RUN | 0.280457 | 0.911270 | 0.924197 | 0.001352 | 0.001277 | 0.001276 |
| test_detail_md5.test | RUN | 0.132094 | 0.433705 | 0.500609 | 0.001404 | 0.001260 | 0.001193 |
| test_detail_sha1.test | RUN | 0.124574 | 0.556456 | 0.457727 | 0.008154 | 0.008084 | 0.007093 |
| test_detail_endian.test | RUN | 0.097706 | 0.314001 | 0.348212 | 0.001223 | 0.001400 | 0.001181 |
| test_detail_chacha20.test | RUN | 0.112013 | 0.392543 | 0.351861 | 0.001286 | 0.001227 | 0.001130 |
| random_provider_no_copy_ctor.test | COMPILE_FAIL | 0.092930 | 0.214281 | 0.285311 | — | — | — |
| random_provider_no_copy_assign.test | COMPILE_FAIL | 0.094331 | 0.218399 | 0.284128 | — | — | — |
| test_msvc_simd_bug981648.test | RUN | 0.162727 | 0.435592 | 0.504301 | 0.001318 | 0.001259 | 0.001212 |
| test_bench_random.test | RUN | 0.182380 | 0.574976 | 0.675601 | 0.016491 | 0.016419 | 0.016180 |
| test_entropy_error.test | RUN | 0.090045 | 0.256995 | 0.308814 | 0.001309 | 0.001416 | 0.001133 |
| test_detail_random_provider.test | RUN | 0.174708 | 0.448606 | 0.583397 | 0.001270 | 0.001208 | 0.001183 |
| test_constants.test | RUN | 0.138366 | 0.416957 | 0.468586 | 0.001153 | 0.001233 | 0.001235 |
| test_uuid_cx.test | COMPILE | 0.077105 | 0.190050 | 0.238623 | — | — | — |
| test_uuid_cx2.test | RUN | 0.148416 | 0.477976 | 0.508830 | 0.001178 | 0.001333 | 0.001178 |
| test_uuid_cx3.test | RUN | 0.124822 | 0.369807 | 0.466645 | 0.001186 | 0.001274 | 0.001200 |
| test_uuid_cx3_no_simd.test | RUN | 0.120542 | 0.347176 | 0.404570 | 0.001112 | 0.001261 | 0.001191 |
| test_hash_value_cx.test | RUN | 0.118125 | 0.330713 | 0.414023 | 0.001218 | 0.001412 | 0.001063 |
| test_string_generator_cx.test | RUN | 0.141170 | 0.422962 | 0.468061 | 0.001323 | 0.001289 | 0.001144 |
| test_string_generator_cx2.test | RUN | 0.177743 | 0.510532 | 0.553145 | 0.001110 | 0.001452 | 0.001163 |
| test_constants_cx.test | RUN | 0.112061 | 0.286397 | 0.370973 | 0.001374 | 0.001218 | 0.001144 |
| test_from_chars_cx.test | RUN | 0.145349 | 0.558428 | 0.518044 | 0.001129 | 0.001363 | 0.001148 |
| test_from_chars_cx2.test | RUN | 0.153163 | 0.687611 | 0.560108 | 0.001293 | 0.001176 | 0.001365 |
| test_to_chars_cx.test | RUN | 0.156652 | 0.640778 | 0.615658 | 0.000912 | 0.001369 | 0.000870 |
| test_uuid_from_string_cx.test | RUN | 0.159341 | 0.642618 | 0.582627 | 0.000874 | 0.000937 | 0.000819 |
| quick.test | RUN | 0.179626 | 0.485906 | 0.511583 | 0.000911 | 0.000896 | 0.000844 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.004× | 1.004×, 1.004× | 0.988× |
| clang | 1.016× | 1.027×, 1.004× | 1.003× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| quick.test | 10 | 0.000819s | 0.000812s | 0.000826s | byte equality observed |
| test_alignment.test | 10 | 0.000802s | 0.000819s | 0.000824s | byte equality observed |
| test_alignment_2.test | 10 | 0.000814s | 0.000835s | 0.000823s | byte equality observed |
| test_attribute_packed.test | 10 | 0.000754s | 0.000776s | 0.000776s | byte equality observed |
| test_bench_random.test | 2 | 0.015815s | 0.015812s | 0.015774s | native test oracle; output varies |
| test_boost_unordered.test | 10 | 0.000809s | 0.000805s | 0.000805s | byte equality observed |
| test_comparison.test | 10 | 0.000772s | 0.000774s | 0.000767s | byte equality observed |
| test_comparison_no_simd.test | 10 | 0.000819s | 0.000807s | 0.000837s | byte equality observed |
| test_constants.test | 10 | 0.000837s | 0.000793s | 0.000827s | byte equality observed |
| test_constants_cx.test | 10 | 0.000812s | 0.000766s | 0.000786s | byte equality observed |
| test_data.test | 10 | 0.000831s | 0.000808s | 0.000830s | byte equality observed |
| test_detail_chacha20.test | 10 | 0.000830s | 0.000817s | 0.000804s | byte equality observed |
| test_detail_endian.test | 10 | 0.000799s | 0.000820s | 0.000829s | byte equality observed |
| test_detail_md5.test | 10 | 0.000831s | 0.000824s | 0.000818s | byte equality observed |
| test_detail_random_provider.test | 10 | 0.000813s | 0.000830s | 0.000832s | byte equality observed |
| test_detail_sha1.test | 3 | 0.005601s | 0.006379s | 0.005755s | byte equality observed |
| test_entropy_error.test | 10 | 0.000759s | 0.000758s | 0.000758s | byte equality observed |
| test_from_chars.test | 10 | 0.000784s | 0.000781s | 0.000792s | byte equality observed |
| test_from_chars_2.test | 10 | 0.000840s | 0.000820s | 0.000829s | byte equality observed |
| test_from_chars_2_no_simd.test | 10 | 0.000822s | 0.000838s | 0.000823s | byte equality observed |
| test_from_chars_cx.test | 10 | 0.000817s | 0.000810s | 0.000817s | byte equality observed |
| test_from_chars_cx2.test | 10 | 0.000837s | 0.000840s | 0.000828s | byte equality observed |
| test_from_chars_no_simd.test | 10 | 0.000843s | 0.000818s | 0.000832s | byte equality observed |
| test_hash.test | 10 | 0.000817s | 0.000815s | 0.000785s | byte equality observed |
| test_hash_value.test | 6 | 0.003259s | 0.003236s | 0.003163s | byte equality observed |
| test_hash_value_cx.test | 10 | 0.000752s | 0.000758s | 0.000768s | byte equality observed |
| test_include1.test | 10 | 0.000352s | 0.000342s | 0.000801s | byte equality observed |
| test_io.test | 10 | 0.000872s | 0.000851s | 0.000872s | byte equality observed |
| test_io_2.test | 10 | 0.000921s | 0.000899s | 0.000907s | byte equality observed |
| test_io_2_no_simd.test | 10 | 0.000908s | 0.000902s | 0.000909s | byte equality observed |
| test_io_no_simd.test | 10 | 0.000906s | 0.000876s | 0.000847s | byte equality observed |
| test_msvc_simd_bug981648.test | 10 | 0.000833s | 0.000846s | 0.000845s | native test oracle; output varies |
| test_name_generator.test | 10 | 0.000842s | 0.000837s | 0.000865s | byte equality observed |
| test_name_generator_md5.test | 10 | 0.000849s | 0.000851s | 0.000844s | byte equality observed |
| test_name_generator_sha1.test | 10 | 0.000851s | 0.000857s | 0.000837s | byte equality observed |
| test_namespaces.test | 10 | 0.000820s | 0.000850s | 0.000825s | byte equality observed |
| test_nil_generator.test | 10 | 0.000821s | 0.000818s | 0.000840s | byte equality observed |
| test_pragma_pack.test | 10 | 0.000765s | 0.000757s | 0.000801s | byte equality observed |
| test_random_generator.test | 5 | 0.003747s | 0.003740s | 0.003749s | native test oracle; output varies |
| test_random_generator_2.test | 10 | 0.000763s | 0.000771s | 0.000761s | byte equality observed |
| test_serialization.test | 10 | 0.000872s | 0.000900s | 0.000856s | byte equality observed |
| test_std_unordered.test | 10 | 0.000869s | 0.000849s | 0.000898s | byte equality observed |
| test_string_generator.test | 10 | 0.000890s | 0.000889s | 0.000891s | byte equality observed |
| test_string_generator_2.test | 10 | 0.000834s | 0.000826s | 0.000837s | byte equality observed |
| test_string_generator_cx.test | 10 | 0.000811s | 0.000822s | 0.000830s | byte equality observed |
| test_string_generator_cx2.test | 10 | 0.000826s | 0.000822s | 0.000825s | byte equality observed |
| test_tagging.test | 10 | 0.000828s | 0.000832s | 0.000848s | byte equality observed |
| test_time_generator.test | 10 | 0.000839s | 0.000831s | 0.000841s | byte equality observed |
| test_time_generator_v1.test | 10 | 0.001124s | 0.001219s | 0.001268s | byte equality observed |
| test_time_generator_v1_2.test | 10 | 0.001012s | 0.001034s | 0.001079s | byte equality observed |
| test_time_generator_v1_3.test | 4 | 0.004345s | 0.004040s | 0.004628s | byte equality observed |
| test_time_generator_v6.test | 10 | 0.001172s | 0.001253s | 0.001280s | byte equality observed |
| test_time_generator_v6_2.test | 10 | 0.001042s | 0.001071s | 0.001080s | byte equality observed |
| test_time_generator_v6_3.test | 4 | 0.004591s | 0.004568s | 0.004694s | byte equality observed |
| test_time_generator_v7.test | 10 | 0.001017s | 0.001049s | 0.001062s | byte equality observed |
| test_time_generator_v7_2.test | 10 | 0.000875s | 0.000869s | 0.000861s | byte equality observed |
| test_time_generator_v7_3.test | 8 | 0.002322s | 0.002318s | 0.002325s | byte equality observed |
| test_to_chars.test | 10 | 0.000827s | 0.000826s | 0.000833s | byte equality observed |
| test_to_chars_2.test | 10 | 0.000810s | 0.000820s | 0.000804s | byte equality observed |
| test_to_chars_2_no_simd.test | 10 | 0.000851s | 0.000858s | 0.000841s | byte equality observed |
| test_to_chars_3.test | 10 | 0.000846s | 0.000822s | 0.000858s | byte equality observed |
| test_to_chars_cx.test | 10 | 0.000824s | 0.000828s | 0.000842s | byte equality observed |
| test_to_chars_no_simd.test | 10 | 0.000865s | 0.000875s | 0.000862s | byte equality observed |
| test_uuid.test | 10 | 0.000810s | 0.000797s | 0.000805s | byte equality observed |
| test_uuid_2.test | 10 | 0.000814s | 0.000846s | 0.000813s | byte equality observed |
| test_uuid_3.test | 10 | 0.000831s | 0.000835s | 0.000847s | byte equality observed |
| test_uuid_class.test | 10 | 0.000827s | 0.000836s | 0.000825s | byte equality observed |
| test_uuid_clock.test | 10 | 0.000826s | 0.000825s | 0.000844s | byte equality observed |
| test_uuid_cx2.test | 10 | 0.000844s | 0.000817s | 0.000829s | byte equality observed |
| test_uuid_cx3.test | 10 | 0.000822s | 0.000796s | 0.000833s | byte equality observed |
| test_uuid_cx3_no_simd.test | 10 | 0.000809s | 0.000836s | 0.000812s | byte equality observed |
| test_uuid_from_string.test | 10 | 0.000823s | 0.000798s | 0.000837s | byte equality observed |
| test_uuid_from_string_2.test | 10 | 0.000976s | 0.000964s | 0.001018s | byte equality observed |
| test_uuid_from_string_3.test | 10 | 0.000871s | 0.000873s | 0.000883s | byte equality observed |
| test_uuid_from_string_cx.test | 10 | 0.000806s | 0.000808s | 0.000811s | byte equality observed |
| test_uuid_in_map.test | 10 | 0.000818s | 0.000804s | 0.000844s | byte equality observed |
| test_uuid_no_simd.test | 10 | 0.000850s | 0.000815s | 0.000860s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
