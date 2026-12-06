# libs/json/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| array.test | RUN | 0.770294 | 4.313473 | 3.631173 | 0.001948 | 0.001778 | 0.002098 |
| basic_parser.test | RUN | 4.923193 | 103.776253 | 61.483495 | 0.406405 | 0.180708 | 0.596126 |
| conversion.test | RUN | 0.515372 | 1.583048 | 1.771783 | 0.001322 | 0.001254 | 0.001181 |
| doc_background.test | RUN | 0.515109 | 1.534227 | 1.750197 | 0.001246 | 0.001288 | 0.001153 |
| doc_forward_conversion.test | RUN | 0.567255 | 1.818177 | 1.993680 | 0.001326 | 0.001326 | 0.001233 |
| doc_parsing.test | RUN | 0.567680 | 1.708313 | 1.844049 | 0.001358 | 0.001274 | 0.001084 |
| doc_quick_look.test | RUN | 0.721564 | 2.083685 | 2.459078 | 0.001305 | 0.001308 | 0.001171 |
| doc_serializing.test | RUN | 0.508062 | 1.514754 | 1.684763 | 0.001208 | 0.001408 | 0.001212 |
| doc_storage_ptr.test | RUN | 0.498866 | 1.543853 | 1.713770 | 0.001296 | 0.001304 | 0.001280 |
| doc_uses_allocator.test | RUN | 0.503810 | 1.531146 | 1.694887 | 0.001509 | 0.001222 | 0.001173 |
| doc_using_numbers.test | RUN | 0.562366 | 1.580218 | 1.849439 | 0.001290 | 0.001383 | 0.001314 |
| double.test | RUN | 0.592429 | 2.740447 | 2.235291 | 1.221856 | 1.209027 | 1.294273 |
| error.test | RUN | 0.437476 | 1.549260 | 1.305119 | 0.001325 | 0.001539 | 0.001284 |
| fwd.test | RUN | 0.472641 | 1.477770 | 1.625038 | 0.001378 | 0.001149 | 0.001216 |
| json.test | RUN | 0.502530 | 1.734879 | 1.993426 | 0.001310 | 0.001482 | 0.001207 |
| kind.test | RUN | 0.370759 | 1.395893 | 1.357716 | 0.001349 | 0.001491 | 0.001422 |
| memory_resource.test | RUN | 0.541533 | 1.813291 | 1.871529 | 0.001166 | 0.001410 | 0.001328 |
| monotonic_resource.test | RUN | 0.483892 | 1.750644 | 1.765135 | 0.002088 | 0.001802 | 0.001732 |
| natvis.test | RUN | 0.517065 | 1.638544 | 1.758109 | 0.001418 | 0.001203 | 0.001297 |
| null_resource.test | RUN | 0.421086 | 1.416628 | 1.397411 | 0.001438 | 0.001495 | 0.001438 |
| object.test | RUN | 0.915632 | 5.075186 | 4.386467 | 0.005238 | 0.003896 | 0.004802 |
| parse.test | RUN | 0.556142 | 2.536738 | 1.989278 | 0.001648 | 0.001931 | 0.001768 |
| parser.test | RUN | 0.538524 | 2.147631 | 1.908341 | 0.001359 | 0.001582 | 0.001372 |
| pilfer.test | RUN | 0.289788 | 0.952550 | 0.908765 | 0.001202 | 0.001324 | 0.001281 |
| pointer.test | RUN | 0.637931 | 2.940008 | 2.453541 | 0.001637 | 0.001686 | 0.001417 |
| result_for.test | RUN | 0.511225 | 1.722550 | 1.836124 | 0.001240 | 0.001416 | 0.001206 |
| serialize.test | RUN | 0.512905 | 1.797928 | 1.806920 | 0.001300 | 0.001561 | 0.001289 |
| serializer.test | RUN | 0.851231 | 5.175918 | 4.133085 | 0.002192 | 0.002283 | 0.002106 |
| snippets.test | RUN | 1.388200 | 7.653091 | 6.153814 | 0.001522 | 0.001728 | 0.001534 |
| static_resource.test | RUN | 0.499714 | 1.565772 | 1.703889 | 0.001366 | 0.001366 | 0.001337 |
| storage_ptr.test | RUN | 0.522911 | 1.720547 | 1.815395 | 0.001279 | 0.001472 | 0.001256 |
| stream_parser.test | RUN | 0.636408 | 3.240997 | 2.649682 | 0.072748 | 0.063747 | 0.066430 |
| string.test | RUN | 1.262850 | 8.151735 | 6.387653 | 0.002247 | 0.002208 | 0.001947 |
| string_view.test | RUN | 0.300240 | 1.092639 | 1.043154 | 0.001173 | 0.001632 | 0.001191 |
| value.test | RUN | 1.173785 | 8.273498 | 5.539958 | 0.002808 | 0.002650 | 0.003132 |
| value_from.test | RUN | 1.092487 | 5.494202 | 4.697760 | 0.001528 | 0.001638 | 0.001422 |
| value_stack.test | RUN | 0.492161 | 1.552003 | 1.690227 | 0.001311 | 0.001416 | 0.001339 |
| value_to.test | RUN | 2.565889 | 16.447363 | 11.978171 | 0.002514 | 0.002455 | 0.002178 |
| value_ref.test | RUN | 0.575137 | 2.259040 | 2.161116 | 0.001315 | 0.001441 | 0.001326 |
| utf8.test | RUN | 0.425523 | 1.487358 | 1.398818 | 0.001308 | 0.001298 | 0.001232 |
| visit.test | RUN | 0.574977 | 2.342047 | 2.048451 | 0.001297 | 0.001411 | 0.001230 |
| d2s_intrinsics_test.test | RUN | 0.418894 | 1.311501 | 1.399536 | 0.001426 | 0.001412 | 0.001217 |
| d2s_table_test.test | RUN | 0.430969 | 1.561933 | 1.475504 | 0.001349 | 0.001446 | 0.001262 |
| d2s_test.test | RUN | 0.451042 | 1.898439 | 1.672645 | 0.001547 | 0.001398 | 0.001358 |
| parse_into.test | RUN | 17.431108 | 134.777616 | 81.205213 | 0.002562 | 0.002274 | 0.002042 |
| limits.test | RUN | 1.863153 | 12.347042 | 8.279829 | 0.001499 | 0.001498 | 0.001411 |
| header_only.test | RUN | 1.264468 | 8.918630 | 5.679389 | 0.001259 | 0.001254 | 0.001239 |
| no_exceptions.test | RUN | 1.799138 | 10.103088 | 7.608857 | 0.001352 | 0.001431 | 0.001232 |
| intrusive_macros.test | RUN | 1.491365 | 9.807849 | 6.458638 | 0.001314 | 0.001485 | 0.001325 |
| _gdb-printers.test | RUN | 0.230452 | 0.663085 | 0.818380 | 0.152829 | 0.176266 | 0.170878 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.906× | 0.908×, 0.904× | 0.997× |
| clang | 1.147× | 1.149×, 1.145× | 1.006× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| array.test | 10 | 0.001398s | 0.001252s | 0.001358s | byte equality observed |
| basic_parser.test | 1 | 0.284448s | 0.189567s | 0.427515s | native test oracle; output varies |
| conversion.test | 10 | 0.000746s | 0.000747s | 0.000749s | byte equality observed |
| d2s_intrinsics_test.test | 10 | 0.000748s | 0.000752s | 0.000764s | byte equality observed |
| d2s_table_test.test | 10 | 0.000770s | 0.000764s | 0.000777s | byte equality observed |
| d2s_test.test | 10 | 0.000808s | 0.000815s | 0.000786s | byte equality observed |
| doc_background.test | 10 | 0.000774s | 0.000746s | 0.000755s | byte equality observed |
| doc_forward_conversion.test | 10 | 0.000790s | 0.000781s | 0.000783s | byte equality observed |
| doc_parsing.test | 10 | 0.000806s | 0.000804s | 0.000787s | byte equality observed |
| doc_quick_look.test | 10 | 0.000780s | 0.000765s | 0.000773s | byte equality observed |
| doc_serializing.test | 10 | 0.000765s | 0.000750s | 0.000756s | byte equality observed |
| doc_storage_ptr.test | 10 | 0.000772s | 0.000768s | 0.000775s | byte equality observed |
| doc_uses_allocator.test | 10 | 0.000786s | 0.000753s | 0.000755s | byte equality observed |
| doc_using_numbers.test | 10 | 0.000788s | 0.000747s | 0.000769s | byte equality observed |
| double.test | 1 | 0.826105s | 0.813299s | 0.859858s | native test oracle; output varies |
| error.test | 10 | 0.000811s | 0.000795s | 0.000864s | byte equality observed |
| fwd.test | 10 | 0.000767s | 0.000759s | 0.000770s | byte equality observed |
| header_only.test | 10 | 0.000756s | 0.000732s | 0.000744s | byte equality observed |
| intrusive_macros.test | 10 | 0.000798s | 0.000773s | 0.000772s | byte equality observed |
| json.test | 10 | 0.000779s | 0.000762s | 0.000775s | byte equality observed |
| kind.test | 10 | 0.000797s | 0.000787s | 0.000795s | byte equality observed |
| limits.test | 10 | 0.000952s | 0.000916s | 0.000934s | byte equality observed |
| memory_resource.test | 10 | 0.000790s | 0.000785s | 0.000788s | byte equality observed |
| monotonic_resource.test | 10 | 0.001190s | 0.001138s | 0.001175s | byte equality observed |
| natvis.test | 10 | 0.000812s | 0.000793s | 0.000796s | byte equality observed |
| no_exceptions.test | 10 | 0.000799s | 0.000764s | 0.000793s | byte equality observed |
| null_resource.test | 10 | 0.000818s | 0.000798s | 0.000805s | byte equality observed |
| object.test | 6 | 0.003375s | 0.002833s | 0.003300s | native test oracle; output varies |
| parse.test | 10 | 0.001113s | 0.001096s | 0.001100s | byte equality observed |
| parse_into.test | 8 | 0.001908s | 0.001845s | 0.001737s | native test oracle; output varies |
| parser.test | 10 | 0.000892s | 0.000865s | 0.000882s | byte equality observed |
| pilfer.test | 10 | 0.000761s | 0.000751s | 0.000770s | byte equality observed |
| pointer.test | 10 | 0.000932s | 0.000913s | 0.000926s | byte equality observed |
| result_for.test | 10 | 0.000773s | 0.000752s | 0.000766s | byte equality observed |
| serialize.test | 10 | 0.000808s | 0.000803s | 0.000798s | byte equality observed |
| serializer.test | 10 | 0.001372s | 0.001377s | 0.001358s | byte equality observed |
| snippets.test | 10 | 0.000936s | 0.000910s | 0.000916s | byte equality observed |
| static_resource.test | 10 | 0.000834s | 0.000833s | 0.000809s | byte equality observed |
| storage_ptr.test | 10 | 0.000807s | 0.000805s | 0.000804s | byte equality observed |
| stream_parser.test | 1 | 0.042724s | 0.039893s | 0.042930s | native test oracle; output varies |
| string.test | 10 | 0.001339s | 0.001155s | 0.001329s | byte equality observed |
| string_view.test | 10 | 0.000764s | 0.000760s | 0.000763s | byte equality observed |
| utf8.test | 10 | 0.000767s | 0.000752s | 0.000767s | byte equality observed |
| value.test | 10 | 0.001716s | 0.001598s | 0.001991s | native test oracle; output varies |
| value_from.test | 10 | 0.000911s | 0.000895s | 0.000905s | byte equality observed |
| value_ref.test | 10 | 0.000815s | 0.000802s | 0.000812s | byte equality observed |
| value_stack.test | 10 | 0.000803s | 0.000785s | 0.000791s | byte equality observed |
| value_to.test | 10 | 0.001457s | 0.001442s | 0.001447s | byte equality observed |
| visit.test | 10 | 0.000796s | 0.000788s | 0.000788s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
