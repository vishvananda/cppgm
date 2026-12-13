# libs/json/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| array.test | RUN | 0.786298 | 4.432955 | 3.665047 | 0.002134 | 0.001463 | 0.001987 |
| basic_parser.test | RUN | 4.977378 | 109.868412 | 62.677131 | 0.407044 | 0.182691 | 0.593338 |
| conversion.test | RUN | 0.520990 | 1.608180 | 1.785544 | 0.001207 | 0.001415 | 0.001367 |
| doc_background.test | RUN | 0.527866 | 1.618825 | 1.761917 | 0.001202 | 0.001424 | 0.001260 |
| doc_forward_conversion.test | RUN | 0.578037 | 1.896087 | 2.028450 | 0.001442 | 0.001522 | 0.001300 |
| doc_parsing.test | RUN | 0.555644 | 1.767516 | 1.879314 | 0.001325 | 0.001516 | 0.001246 |
| doc_quick_look.test | RUN | 0.732745 | 2.104737 | 2.511772 | 0.001220 | 0.001242 | 0.001240 |
| doc_serializing.test | RUN | 0.512385 | 1.529412 | 1.691831 | 0.001247 | 0.001488 | 0.000956 |
| doc_storage_ptr.test | RUN | 0.507160 | 1.592832 | 1.744644 | 0.001199 | 0.001335 | 0.001266 |
| doc_uses_allocator.test | RUN | 0.531142 | 1.552266 | 1.730693 | 0.001485 | 0.001373 | 0.001211 |
| doc_using_numbers.test | RUN | 0.580209 | 1.626453 | 1.895239 | 0.001407 | 0.001500 | 0.001182 |
| double.test | RUN | 0.619795 | 2.797053 | 2.159995 | 1.235015 | 1.212105 | 1.287403 |
| error.test | RUN | 0.443705 | 1.567753 | 1.495603 | 0.001256 | 0.001558 | 0.001233 |
| fwd.test | RUN | 0.471874 | 1.571669 | 1.856118 | 0.001560 | 0.001555 | 0.001406 |
| json.test | RUN | 0.505056 | 1.762809 | 1.999800 | 0.001259 | 0.001408 | 0.001313 |
| kind.test | RUN | 0.368340 | 1.440680 | 1.386208 | 0.001283 | 0.001422 | 0.001229 |
| memory_resource.test | RUN | 0.546604 | 1.852590 | 1.922889 | 0.001209 | 0.001598 | 0.001227 |
| monotonic_resource.test | RUN | 0.485843 | 1.807415 | 1.772232 | 0.001966 | 0.001936 | 0.001790 |
| natvis.test | RUN | 0.517551 | 1.732252 | 1.748617 | 0.001396 | 0.001576 | 0.001428 |
| null_resource.test | RUN | 0.424433 | 1.403416 | 1.452354 | 0.001297 | 0.001615 | 0.001353 |
| object.test | RUN | 0.927380 | 5.239011 | 4.243226 | 0.005352 | 0.004594 | 0.004718 |
| parse.test | RUN | 0.567527 | 2.592818 | 2.120084 | 0.001709 | 0.002004 | 0.001839 |
| parser.test | RUN | 0.543503 | 2.205967 | 1.953364 | 0.001408 | 0.001490 | 0.001421 |
| pilfer.test | RUN | 0.291545 | 0.973769 | 0.962129 | 0.001260 | 0.001174 | 0.001336 |
| pointer.test | RUN | 0.649476 | 2.999766 | 2.505513 | 0.001548 | 0.001652 | 0.001580 |
| result_for.test | RUN | 0.519903 | 1.754779 | 1.854862 | 0.001174 | 0.001444 | 0.001181 |
| serialize.test | RUN | 0.530369 | 1.843066 | 1.785632 | 0.001434 | 0.001568 | 0.001384 |
| serializer.test | RUN | 0.881092 | 5.316860 | 4.271447 | 0.002311 | 0.002205 | 0.002080 |
| snippets.test | RUN | 1.409206 | 7.691306 | 6.126136 | 0.001668 | 0.001908 | 0.001819 |
| static_resource.test | RUN | 0.502946 | 1.655767 | 1.777505 | 0.001409 | 0.001520 | 0.001378 |
| storage_ptr.test | RUN | 0.535516 | 1.756679 | 1.849193 | 0.001578 | 0.001362 | 0.001248 |
| stream_parser.test | RUN | 0.656615 | 3.288461 | 2.720784 | 0.074063 | 0.072259 | 0.065239 |
| string.test | RUN | 1.293381 | 8.334923 | 6.749164 | 0.002202 | 0.002167 | 0.002365 |
| string_view.test | RUN | 0.308830 | 1.122387 | 1.025162 | 0.001229 | 0.001308 | 0.001398 |
| value.test | RUN | 1.177183 | 8.508534 | 5.617618 | 0.002208 | 0.002872 | 0.003367 |
| value_from.test | RUN | 1.076359 | 5.658887 | 4.861228 | 0.001515 | 0.001673 | 0.001437 |
| value_stack.test | RUN | 0.507542 | 1.558973 | 1.758307 | 0.001460 | 0.001244 | 0.001202 |
| value_to.test | RUN | 2.632919 | 16.982955 | 12.105476 | 0.002516 | 0.002303 | 0.002202 |
| value_ref.test | RUN | 0.585417 | 2.321246 | 2.228614 | 0.001294 | 0.001594 | 0.001314 |
| utf8.test | RUN | 0.431243 | 1.499107 | 1.509732 | 0.001485 | 0.001620 | 0.001224 |
| visit.test | RUN | 0.588114 | 2.439229 | 2.119842 | 0.001227 | 0.001463 | 0.001378 |
| d2s_intrinsics_test.test | RUN | 0.426294 | 1.391095 | 1.439238 | 0.001323 | 0.001211 | 0.001383 |
| d2s_table_test.test | RUN | 0.445591 | 1.538342 | 1.508847 | 0.001330 | 0.001407 | 0.001375 |
| d2s_test.test | RUN | 0.459560 | 1.885741 | 1.710368 | 0.001334 | 0.001492 | 0.001297 |
| parse_into.test | RUN | 17.559176 | 139.421970 | 83.361507 | 0.002587 | 0.002519 | 0.002230 |
| limits.test | RUN | 1.883352 | 12.288694 | 8.440779 | 0.001642 | 0.001693 | 0.001640 |
| header_only.test | RUN | 1.275026 | 9.099316 | 5.694483 | 0.001479 | 0.001457 | 0.001231 |
| no_exceptions.test | RUN | 1.810098 | 10.096825 | 7.711062 | 0.001294 | 0.001611 | 0.001319 |
| intrusive_macros.test | RUN | 1.507376 | 10.039845 | 6.523607 | 0.001133 | 0.001440 | 0.001368 |
| _gdb-printers.test | RUN | 0.234443 | 0.674975 | 0.800242 | 0.151000 | 0.257059 | 0.170836 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.898× | 0.894×, 0.901× | 1.007× |
| clang | 1.162× | 1.152×, 1.171× | 0.997× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| array.test | 10 | 0.001368s | 0.001259s | 0.001330s | byte equality observed |
| basic_parser.test | 1 | 0.286208s | 0.190832s | 0.432642s | native test oracle; output varies |
| conversion.test | 10 | 0.000747s | 0.000733s | 0.000727s | byte equality observed |
| d2s_intrinsics_test.test | 10 | 0.000750s | 0.000727s | 0.000722s | byte equality observed |
| d2s_table_test.test | 10 | 0.000752s | 0.000744s | 0.000743s | byte equality observed |
| d2s_test.test | 10 | 0.000797s | 0.000793s | 0.000766s | byte equality observed |
| doc_background.test | 10 | 0.000765s | 0.000722s | 0.000730s | byte equality observed |
| doc_forward_conversion.test | 10 | 0.000777s | 0.000759s | 0.000752s | byte equality observed |
| doc_parsing.test | 10 | 0.000790s | 0.000781s | 0.000771s | byte equality observed |
| doc_quick_look.test | 10 | 0.000756s | 0.000742s | 0.000740s | byte equality observed |
| doc_serializing.test | 10 | 0.000768s | 0.000717s | 0.000722s | byte equality observed |
| doc_storage_ptr.test | 10 | 0.000751s | 0.000744s | 0.000737s | byte equality observed |
| doc_uses_allocator.test | 10 | 0.000746s | 0.000726s | 0.000732s | byte equality observed |
| doc_using_numbers.test | 10 | 0.000752s | 0.000716s | 0.000718s | byte equality observed |
| double.test | 1 | 0.830921s | 0.812983s | 0.866174s | native test oracle; output varies |
| error.test | 10 | 0.000843s | 0.000824s | 0.000863s | byte equality observed |
| fwd.test | 10 | 0.000744s | 0.000752s | 0.000762s | byte equality observed |
| header_only.test | 10 | 0.000738s | 0.000733s | 0.000746s | byte equality observed |
| intrusive_macros.test | 10 | 0.000780s | 0.000767s | 0.000761s | byte equality observed |
| json.test | 10 | 0.000759s | 0.000765s | 0.000760s | byte equality observed |
| kind.test | 10 | 0.000777s | 0.000762s | 0.000771s | byte equality observed |
| limits.test | 10 | 0.000925s | 0.000898s | 0.000909s | byte equality observed |
| memory_resource.test | 10 | 0.000774s | 0.000774s | 0.000775s | byte equality observed |
| monotonic_resource.test | 10 | 0.001138s | 0.001140s | 0.001118s | byte equality observed |
| natvis.test | 10 | 0.000788s | 0.000782s | 0.000781s | byte equality observed |
| no_exceptions.test | 10 | 0.000760s | 0.000772s | 0.000772s | byte equality observed |
| null_resource.test | 10 | 0.000794s | 0.000788s | 0.000791s | byte equality observed |
| object.test | 6 | 0.003348s | 0.002821s | 0.003313s | native test oracle; output varies |
| parse.test | 10 | 0.001088s | 0.001092s | 0.001109s | byte equality observed |
| parse_into.test | 8 | 0.001896s | 0.001793s | 0.001768s | native test oracle; output varies |
| parser.test | 10 | 0.000873s | 0.000855s | 0.000850s | byte equality observed |
| pilfer.test | 10 | 0.000758s | 0.000740s | 0.000733s | byte equality observed |
| pointer.test | 10 | 0.000911s | 0.000899s | 0.000898s | byte equality observed |
| result_for.test | 10 | 0.000760s | 0.000749s | 0.000735s | byte equality observed |
| serialize.test | 10 | 0.000795s | 0.000797s | 0.000768s | byte equality observed |
| serializer.test | 10 | 0.001360s | 0.001363s | 0.001347s | byte equality observed |
| snippets.test | 10 | 0.000915s | 0.000888s | 0.000893s | byte equality observed |
| static_resource.test | 10 | 0.000809s | 0.000803s | 0.000801s | byte equality observed |
| storage_ptr.test | 10 | 0.000798s | 0.000789s | 0.000786s | byte equality observed |
| stream_parser.test | 1 | 0.042874s | 0.040254s | 0.042973s | native test oracle; output varies |
| string.test | 10 | 0.001345s | 0.001149s | 0.001348s | byte equality observed |
| string_view.test | 10 | 0.000764s | 0.000746s | 0.000736s | byte equality observed |
| utf8.test | 10 | 0.000754s | 0.000728s | 0.000744s | byte equality observed |
| value.test | 10 | 0.001689s | 0.001593s | 0.001969s | native test oracle; output varies |
| value_from.test | 10 | 0.000897s | 0.000874s | 0.000873s | byte equality observed |
| value_ref.test | 10 | 0.000808s | 0.000798s | 0.000793s | byte equality observed |
| value_stack.test | 10 | 0.000792s | 0.000788s | 0.000779s | byte equality observed |
| value_to.test | 10 | 0.001429s | 0.001430s | 0.001428s | byte equality observed |
| visit.test | 10 | 0.000776s | 0.000787s | 0.000779s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
