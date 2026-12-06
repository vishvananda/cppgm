# libs/uuid/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| test_include1.test | RUN | 0.329177 | 0.776502 | 1.065406 | 0.000494 | 0.000489 | 0.001087 |
| test_uuid.test | RUN | 0.210478 | 0.658306 | 0.754403 | 0.001304 | 0.001240 | 0.001128 |
| test_uuid_no_simd.test | RUN | 0.207788 | 0.628173 | 0.687307 | 0.001425 | 0.001310 | 0.001120 |
| test_uuid_2.test | RUN | 0.147364 | 0.474982 | 0.505103 | 0.001264 | 0.001214 | 0.001161 |
| test_uuid_3.test | RUN | 0.122384 | 0.327614 | 0.401028 | 0.001183 | 0.001330 | 0.001057 |
| test_alignment.test | RUN | 0.113730 | 0.296840 | 0.359467 | 0.001201 | 0.001376 | 0.001047 |
| test_alignment_2.test | RUN | 0.110334 | 0.285995 | 0.358271 | 0.001209 | 0.001332 | 0.001164 |
| test_attribute_packed.test | RUN | 0.114794 | 0.292601 | 0.369111 | 0.001241 | 0.001207 | 0.001189 |
| test_pragma_pack.test | RUN | 0.110753 | 0.297086 | 0.365641 | 0.001238 | 0.001260 | 0.001064 |
| test_data.test | RUN | 0.134571 | 0.545510 | 0.512042 | 0.001207 | 0.001234 | 0.001078 |
| test_comparison.test | RUN | 0.193233 | 0.629457 | 0.729154 | 0.001194 | 0.001311 | 0.001152 |
| test_comparison_no_simd.test | RUN | 0.192896 | 0.714175 | 0.635677 | 0.001269 | 0.001334 | 0.001156 |
| test_io.test | RUN | 0.256018 | 1.248757 | 1.105376 | 0.001192 | 0.001546 | 0.001348 |
| test_io_no_simd.test | RUN | 0.249804 | 1.232445 | 1.034408 | 0.001298 | 0.001232 | 0.001140 |
| test_io_2.test | RUN | 0.195715 | 1.269801 | 0.762778 | 0.001395 | 0.001288 | 0.001236 |
| test_io_2_no_simd.test | RUN | 0.182280 | 1.199880 | 0.708635 | 0.001610 | 0.001572 | 0.001290 |
| test_to_chars.test | RUN | 0.180078 | 0.798168 | 0.711213 | 0.001230 | 0.001367 | 0.001175 |
| test_to_chars_no_simd.test | RUN | 0.179164 | 0.816658 | 0.689263 | 0.001295 | 0.001410 | 0.001125 |
| test_to_chars_2.test | RUN | 0.220372 | 1.469228 | 0.839315 | 0.001214 | 0.001399 | 0.001127 |
| test_to_chars_2_no_simd.test | RUN | 0.237210 | 1.568796 | 0.780440 | 0.001154 | 0.001418 | 0.001069 |
| test_to_chars_3.test | RUN | 0.149367 | 0.511051 | 0.516310 | 0.001235 | 0.001296 | 0.001143 |
| test_from_chars.test | RUN | 0.165613 | 0.749329 | 0.580082 | 0.001236 | 0.001108 | 0.001024 |
| test_from_chars_no_simd.test | RUN | 0.136859 | 0.583932 | 0.480823 | 0.001157 | 0.001261 | 0.001033 |
| test_from_chars_2.test | RUN | 0.157020 | 0.696654 | 0.568395 | 0.001122 | 0.001212 | 0.001081 |
| test_from_chars_2_no_simd.test | RUN | 0.130751 | 0.524305 | 0.465888 | 0.001068 | 0.001268 | 0.001257 |
| test_uuid_from_string.test | RUN | 0.181848 | 0.771164 | 0.690893 | 0.001308 | 0.001289 | 0.001023 |
| test_uuid_from_string_2.test | RUN | 0.164030 | 0.701684 | 0.586936 | 0.001575 | 0.001514 | 0.001397 |
| test_uuid_from_string_3.test | RUN | 0.166312 | 0.699579 | 0.605838 | 0.001164 | 0.001436 | 0.001182 |
| test_uuid_clock.test | RUN | 0.102112 | 0.282880 | 0.352911 | 0.000954 | 0.001350 | 0.001089 |
| test_nil_generator.test | RUN | 0.117424 | 0.327306 | 0.413341 | 0.001185 | 0.001235 | 0.001131 |
| test_string_generator.test | RUN | 0.158668 | 0.557294 | 0.581195 | 0.001228 | 0.001336 | 0.001224 |
| test_string_generator_2.test | RUN | 0.201050 | 0.790309 | 0.643391 | 0.001244 | 0.001237 | 0.001084 |
| test_random_generator.test | RUN | 0.268202 | 1.510446 | 0.977888 | 0.004249 | 0.004240 | 0.004216 |
| test_random_generator_2.test | RUN | 0.194149 | 0.574604 | 0.657326 | 0.001135 | 0.001357 | 0.001221 |
| test_name_generator.test | RUN | 0.171490 | 1.991434 | 0.713982 | 0.001137 | 0.001382 | 0.001177 |
| test_namespaces.test | RUN | 0.138140 | 0.413721 | 0.471239 | 0.001044 | 0.001225 | 0.001071 |
| test_name_generator_md5.test | RUN | 0.178831 | 0.933937 | 0.708904 | 0.001341 | 0.001395 | 0.001185 |
| test_name_generator_sha1.test | RUN | 0.170382 | 2.895955 | 0.686841 | 0.001219 | 0.001423 | 0.001182 |
| test_time_generator.test | RUN | 0.176159 | 0.579417 | 0.647202 | 0.001170 | 0.001323 | 0.001190 |
| test_time_generator_v1.test | RUN | 0.199876 | 0.638323 | 0.718304 | 0.001588 | 0.001804 | 0.001626 |
| test_time_generator_v1_2.test | RUN | 0.196422 | 0.594527 | 0.688306 | 0.001466 | 0.001578 | 0.001527 |
| test_time_generator_v1_3.test | RUN | 0.214897 | 0.624800 | 0.753580 | 0.003722 | 0.003718 | 0.003579 |
| test_time_generator_v6.test | RUN | 0.199319 | 0.633574 | 0.715270 | 0.001308 | 0.001735 | 0.001718 |
| test_time_generator_v6_2.test | RUN | 0.204162 | 0.592940 | 0.686039 | 0.001387 | 0.001502 | 0.001433 |
| test_time_generator_v6_3.test | RUN | 0.215881 | 0.631080 | 0.766680 | 0.004375 | 0.003618 | 0.003426 |
| test_time_generator_v7.test | RUN | 0.190653 | 0.626538 | 0.693898 | 0.001331 | 0.001460 | 0.001446 |
| test_time_generator_v7_2.test | RUN | 0.181876 | 0.556360 | 0.635420 | 0.001211 | 0.001304 | 0.001049 |
| test_time_generator_v7_3.test | RUN | 0.183276 | 0.700890 | 0.641828 | 0.002643 | 0.002785 | 0.002577 |
| test_serialization.test | RUN | 0.325340 | 1.079314 | 1.213388 | 0.001385 | 0.001483 | 0.001101 |
| test_tagging.test | RUN | 0.184150 | 0.676388 | 0.645857 | 0.001296 | 0.001273 | 0.001253 |
| test_uuid_class.test | RUN | 0.188805 | 0.593184 | 0.695924 | 0.001156 | 0.001139 | 0.001056 |
| test_uuid_in_map.test | RUN | 0.207406 | 0.680566 | 0.755810 | 0.001187 | 0.001160 | 0.001044 |
| test_hash.test | RUN | 0.205259 | 0.614540 | 0.691473 | 0.001294 | 0.001293 | 0.001131 |
| test_hash_value.test | RUN | 0.151916 | 0.427473 | 0.509392 | 0.004068 | 0.004206 | 0.003930 |
| test_std_unordered.test | RUN | 0.201728 | 0.697453 | 0.713303 | 0.001169 | 0.001338 | 0.001263 |
| test_boost_unordered.test | RUN | 0.277728 | 0.889124 | 0.921555 | 0.001262 | 0.001320 | 0.001016 |
| test_detail_md5.test | RUN | 0.132786 | 0.430141 | 0.495627 | 0.001165 | 0.001298 | 0.001135 |
| test_detail_sha1.test | RUN | 0.125494 | 0.560940 | 0.457653 | 0.008125 | 0.008324 | 0.006776 |
| test_detail_endian.test | RUN | 0.094789 | 0.318863 | 0.342204 | 0.001126 | 0.001077 | 0.001098 |
| test_detail_chacha20.test | RUN | 0.107212 | 0.392333 | 0.352776 | 0.001196 | 0.001204 | 0.001089 |
| random_provider_no_copy_ctor.test | COMPILE_FAIL | 0.088794 | 0.215231 | 0.276395 | — | — | — |
| random_provider_no_copy_assign.test | COMPILE_FAIL | 0.095191 | 0.218196 | 0.279456 | — | — | — |
| test_msvc_simd_bug981648.test | RUN | 0.156443 | 0.434890 | 0.491108 | 0.001254 | 0.001167 | 0.001114 |
| test_bench_random.test | RUN | 0.178620 | 0.577235 | 0.664473 | 0.016595 | 0.016687 | 0.016550 |
| test_entropy_error.test | RUN | 0.093072 | 0.264350 | 0.305633 | 0.001215 | 0.001313 | 0.001096 |
| test_detail_random_provider.test | RUN | 0.175326 | 0.443997 | 0.576373 | 0.001229 | 0.001119 | 0.001095 |
| test_constants.test | RUN | 0.138203 | 0.416662 | 0.464467 | 0.001126 | 0.001241 | 0.001083 |
| test_uuid_cx.test | COMPILE | 0.076504 | 0.182230 | 0.223799 | — | — | — |
| test_uuid_cx2.test | RUN | 0.148821 | 0.474405 | 0.515533 | 0.001301 | 0.001191 | 0.001100 |
| test_uuid_cx3.test | RUN | 0.127302 | 0.370511 | 0.450689 | 0.001137 | 0.001372 | 0.001116 |
| test_uuid_cx3_no_simd.test | RUN | 0.120481 | 0.345389 | 0.403436 | 0.001120 | 0.001181 | 0.001079 |
| test_hash_value_cx.test | RUN | 0.120533 | 0.326836 | 0.396963 | 0.001094 | 0.001137 | 0.001026 |
| test_string_generator_cx.test | RUN | 0.138736 | 0.409453 | 0.465086 | 0.001487 | 0.001189 | 0.001223 |
| test_string_generator_cx2.test | RUN | 0.179739 | 0.515917 | 0.543101 | 0.001246 | 0.001224 | 0.001105 |
| test_constants_cx.test | RUN | 0.113152 | 0.276986 | 0.375209 | 0.001450 | 0.001262 | 0.001092 |
| test_from_chars_cx.test | RUN | 0.142050 | 0.543068 | 0.504408 | 0.001050 | 0.001230 | 0.001131 |
| test_from_chars_cx2.test | RUN | 0.149418 | 0.686773 | 0.561292 | 0.001348 | 0.001120 | 0.001118 |
| test_to_chars_cx.test | RUN | 0.155234 | 0.638813 | 0.596914 | 0.000849 | 0.001185 | 0.000881 |
| test_uuid_from_string_cx.test | RUN | 0.160089 | 0.635104 | 0.568393 | 0.000871 | 0.000915 | 0.000852 |
| quick.test | RUN | 0.172425 | 0.492048 | 0.535830 | 0.000819 | 0.000818 | 0.000725 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.008× | 1.004×, 1.012× | 0.999× |
| clang | 1.009× | 1.009×, 1.009× | 0.999× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| quick.test | 10 | 0.000819s | 0.000811s | 0.000820s | byte equality observed |
| test_alignment.test | 10 | 0.000810s | 0.000809s | 0.000842s | byte equality observed |
| test_alignment_2.test | 10 | 0.000821s | 0.000813s | 0.000813s | byte equality observed |
| test_attribute_packed.test | 10 | 0.000770s | 0.000760s | 0.000756s | byte equality observed |
| test_bench_random.test | 2 | 0.016237s | 0.016221s | 0.016177s | native test oracle; output varies |
| test_boost_unordered.test | 10 | 0.000806s | 0.000802s | 0.000811s | byte equality observed |
| test_comparison.test | 10 | 0.000767s | 0.000767s | 0.000771s | byte equality observed |
| test_comparison_no_simd.test | 10 | 0.000802s | 0.000815s | 0.000828s | byte equality observed |
| test_constants.test | 10 | 0.000836s | 0.000828s | 0.000824s | byte equality observed |
| test_constants_cx.test | 10 | 0.000817s | 0.000789s | 0.000779s | byte equality observed |
| test_data.test | 10 | 0.000819s | 0.000817s | 0.000816s | byte equality observed |
| test_detail_chacha20.test | 10 | 0.000823s | 0.000813s | 0.000837s | byte equality observed |
| test_detail_endian.test | 10 | 0.000824s | 0.000820s | 0.000827s | byte equality observed |
| test_detail_md5.test | 10 | 0.000858s | 0.000820s | 0.000834s | byte equality observed |
| test_detail_random_provider.test | 10 | 0.000834s | 0.000842s | 0.000812s | byte equality observed |
| test_detail_sha1.test | 4 | 0.005517s | 0.006331s | 0.005725s | byte equality observed |
| test_entropy_error.test | 10 | 0.000764s | 0.000766s | 0.000774s | byte equality observed |
| test_from_chars.test | 10 | 0.000784s | 0.000760s | 0.000771s | byte equality observed |
| test_from_chars_2.test | 10 | 0.000843s | 0.000825s | 0.000829s | byte equality observed |
| test_from_chars_2_no_simd.test | 10 | 0.000824s | 0.000800s | 0.000842s | byte equality observed |
| test_from_chars_cx.test | 10 | 0.000823s | 0.000827s | 0.000796s | byte equality observed |
| test_from_chars_cx2.test | 10 | 0.000811s | 0.000800s | 0.000818s | byte equality observed |
| test_from_chars_no_simd.test | 10 | 0.000840s | 0.000833s | 0.000814s | byte equality observed |
| test_hash.test | 10 | 0.000825s | 0.000823s | 0.000816s | byte equality observed |
| test_hash_value.test | 6 | 0.003240s | 0.003230s | 0.003184s | byte equality observed |
| test_hash_value_cx.test | 10 | 0.000779s | 0.000771s | 0.000759s | byte equality observed |
| test_include1.test | 10 | 0.000359s | 0.000341s | 0.000757s | byte equality observed |
| test_io.test | 10 | 0.000862s | 0.000863s | 0.000901s | byte equality observed |
| test_io_2.test | 10 | 0.000928s | 0.000913s | 0.000942s | byte equality observed |
| test_io_2_no_simd.test | 10 | 0.000920s | 0.000944s | 0.000933s | byte equality observed |
| test_io_no_simd.test | 10 | 0.000883s | 0.000905s | 0.000896s | byte equality observed |
| test_msvc_simd_bug981648.test | 10 | 0.000832s | 0.000796s | 0.000837s | native test oracle; output varies |
| test_name_generator.test | 10 | 0.000858s | 0.000831s | 0.000847s | byte equality observed |
| test_name_generator_md5.test | 10 | 0.000842s | 0.000815s | 0.000846s | byte equality observed |
| test_name_generator_sha1.test | 10 | 0.000843s | 0.000844s | 0.000846s | byte equality observed |
| test_namespaces.test | 10 | 0.000823s | 0.000829s | 0.000817s | byte equality observed |
| test_nil_generator.test | 10 | 0.000819s | 0.000830s | 0.000816s | byte equality observed |
| test_pragma_pack.test | 10 | 0.000769s | 0.000772s | 0.000767s | byte equality observed |
| test_random_generator.test | 5 | 0.003798s | 0.003815s | 0.003805s | native test oracle; output varies |
| test_random_generator_2.test | 10 | 0.000767s | 0.000764s | 0.000783s | byte equality observed |
| test_serialization.test | 10 | 0.000895s | 0.000869s | 0.000890s | byte equality observed |
| test_std_unordered.test | 10 | 0.000878s | 0.000883s | 0.000887s | byte equality observed |
| test_string_generator.test | 10 | 0.000891s | 0.000892s | 0.000887s | byte equality observed |
| test_string_generator_2.test | 10 | 0.000842s | 0.000829s | 0.000854s | byte equality observed |
| test_string_generator_cx.test | 10 | 0.000829s | 0.000818s | 0.000818s | byte equality observed |
| test_string_generator_cx2.test | 10 | 0.000837s | 0.000823s | 0.000823s | byte equality observed |
| test_tagging.test | 10 | 0.000845s | 0.000842s | 0.000830s | byte equality observed |
| test_time_generator.test | 10 | 0.000859s | 0.000859s | 0.000832s | byte equality observed |
| test_time_generator_v1.test | 10 | 0.001159s | 0.001221s | 0.001246s | byte equality observed |
| test_time_generator_v1_2.test | 10 | 0.001008s | 0.001050s | 0.001042s | byte equality observed |
| test_time_generator_v1_3.test | 4 | 0.004655s | 0.004435s | 0.004251s | byte equality observed |
| test_time_generator_v6.test | 10 | 0.001186s | 0.001268s | 0.001267s | byte equality observed |
| test_time_generator_v6_2.test | 10 | 0.001029s | 0.001080s | 0.001070s | byte equality observed |
| test_time_generator_v6_3.test | 4 | 0.004562s | 0.004497s | 0.005051s | byte equality observed |
| test_time_generator_v7.test | 10 | 0.001023s | 0.001049s | 0.001059s | byte equality observed |
| test_time_generator_v7_2.test | 10 | 0.000875s | 0.000894s | 0.000877s | byte equality observed |
| test_time_generator_v7_3.test | 8 | 0.002370s | 0.002371s | 0.002356s | byte equality observed |
| test_to_chars.test | 10 | 0.000842s | 0.000835s | 0.000825s | byte equality observed |
| test_to_chars_2.test | 10 | 0.000810s | 0.000827s | 0.000794s | byte equality observed |
| test_to_chars_2_no_simd.test | 10 | 0.000835s | 0.000866s | 0.000850s | byte equality observed |
| test_to_chars_3.test | 10 | 0.000836s | 0.000819s | 0.000852s | byte equality observed |
| test_to_chars_cx.test | 10 | 0.000829s | 0.000858s | 0.000847s | byte equality observed |
| test_to_chars_no_simd.test | 10 | 0.000877s | 0.000896s | 0.000864s | byte equality observed |
| test_uuid.test | 10 | 0.000822s | 0.000830s | 0.000846s | byte equality observed |
| test_uuid_2.test | 10 | 0.000829s | 0.000832s | 0.000843s | byte equality observed |
| test_uuid_3.test | 10 | 0.000805s | 0.000831s | 0.000843s | byte equality observed |
| test_uuid_class.test | 10 | 0.000855s | 0.000843s | 0.000869s | byte equality observed |
| test_uuid_clock.test | 10 | 0.000793s | 0.000826s | 0.000839s | byte equality observed |
| test_uuid_cx2.test | 10 | 0.000826s | 0.000819s | 0.000834s | byte equality observed |
| test_uuid_cx3.test | 10 | 0.000812s | 0.000839s | 0.000806s | byte equality observed |
| test_uuid_cx3_no_simd.test | 10 | 0.000829s | 0.000834s | 0.000828s | byte equality observed |
| test_uuid_from_string.test | 10 | 0.000831s | 0.000829s | 0.000823s | byte equality observed |
| test_uuid_from_string_2.test | 10 | 0.000978s | 0.000981s | 0.001008s | byte equality observed |
| test_uuid_from_string_3.test | 10 | 0.000911s | 0.000887s | 0.000900s | byte equality observed |
| test_uuid_from_string_cx.test | 10 | 0.000817s | 0.000848s | 0.000843s | byte equality observed |
| test_uuid_in_map.test | 10 | 0.000827s | 0.000847s | 0.000838s | byte equality observed |
| test_uuid_no_simd.test | 10 | 0.000843s | 0.000839s | 0.000835s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
