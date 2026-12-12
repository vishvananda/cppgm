# libs/proto/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| calculator.test | RUN | 0.745968 | 1.946541 | 2.523182 | 0.003282 | 0.003936 | 0.003679 |
| constrained_ops.test | RUN | 0.857694 | 2.074613 | 2.782899 | 0.003409 | 0.003073 | 0.003785 |
| cpp-next_bug.test | RUN | 0.855639 | 2.166401 | 2.969271 | 0.003296 | 0.003745 | 0.003503 |
| deep_copy.test | RUN | 0.722097 | 1.880219 | 2.517089 | 0.003329 | 0.003579 | 0.003718 |
| display_expr.test | RUN | 0.880325 | 2.333656 | 3.048593 | 0.003698 | 0.003241 | 0.003723 |
| deduce_domain.test | RUN | 0.712247 | 1.667683 | 2.294801 | 0.003324 | 0.003236 | 0.003773 |
| env_var.test | RUN | 0.932538 | 4.017708 | 3.501518 | 0.004432 | 0.004357 | 0.004402 |
| examples.test | RUN | 0.883893 | 2.567171 | 3.433140 | 0.003674 | 0.003209 | 0.003500 |
| external_transforms.test | RUN | 0.874946 | 2.254407 | 3.091720 | 0.003455 | 0.003434 | 0.003875 |
| lambda.test | RUN | 0.856343 | 2.279873 | 3.095719 | 0.002977 | 0.003918 | 0.003642 |
| make_expr.test | RUN | 0.860057 | 3.701652 | 3.231366 | 0.004721 | 0.004866 | 0.005233 |
| matches.test | RUN | 0.773362 | 1.877962 | 2.668452 | 0.003566 | 0.003040 | 0.003888 |
| flatten.test | RUN | 1.491163 | 5.268272 | 6.433988 | 0.003755 | 0.003963 | 0.003788 |
| switch.test | RUN | 0.761818 | 1.843337 | 2.592046 | 0.003191 | 0.003547 | 0.003663 |
| toy_spirit.test | RUN | 0.829873 | 2.450744 | 3.218897 | 0.003471 | 0.003737 | 0.003777 |
| toy_spirit2.test | RUN | 0.935136 | 2.470646 | 3.395037 | 0.003348 | 0.003792 | 0.003696 |
| make.test | RUN | 0.765595 | 2.331871 | 2.531371 | 0.004177 | 0.004353 | 0.004163 |
| mem_ptr.test | RUN | 0.948613 | 3.836704 | 3.553267 | 0.004150 | 0.004187 | 0.003759 |
| mpl.test | RUN | 0.831796 | 1.947288 | 2.757984 | 0.003192 | 0.003361 | 0.003718 |
| noinvoke.test | RUN | 0.729272 | 1.665147 | 2.306472 | 0.003511 | 0.003497 | 0.003120 |
| pack_expansion.test | RUN | 0.787369 | 2.320044 | 2.982431 | 0.003681 | 0.002573 | 0.003660 |
| protect.test | RUN | 0.672549 | 1.803582 | 1.763720 | 0.002698 | 0.002600 | 0.002651 |
| bug2407.test | COMPILE | 0.562080 | 1.193451 | 1.300368 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.976× | 0.979×, 0.973× | 1.007× |
| clang | 0.973× | 0.972×, 0.975× | 0.985× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| calculator.test | 10 | 0.002011s | 0.002019s | 0.001910s | byte equality observed |
| constrained_ops.test | 9 | 0.001919s | 0.001959s | 0.001943s | byte equality observed |
| cpp-next_bug.test | 9 | 0.001954s | 0.001953s | 0.001893s | byte equality observed |
| deduce_domain.test | 8 | 0.001933s | 0.001926s | 0.001940s | byte equality observed |
| deep_copy.test | 10 | 0.001997s | 0.002032s | 0.001897s | byte equality observed |
| display_expr.test | 9 | 0.001962s | 0.002019s | 0.001870s | byte equality observed |
| env_var.test | 8 | 0.002307s | 0.002372s | 0.002218s | byte equality observed |
| examples.test | 9 | 0.002027s | 0.001930s | 0.001976s | byte equality observed |
| external_transforms.test | 9 | 0.002036s | 0.002029s | 0.001910s | byte equality observed |
| flatten.test | 8 | 0.002118s | 0.002029s | 0.001940s | byte equality observed |
| lambda.test | 9 | 0.001946s | 0.001912s | 0.001979s | byte equality observed |
| make.test | 8 | 0.002150s | 0.002190s | 0.002111s | byte equality observed |
| make_expr.test | 8 | 0.002463s | 0.002462s | 0.002344s | byte equality observed |
| matches.test | 9 | 0.001925s | 0.001957s | 0.001938s | byte equality observed |
| mem_ptr.test | 8 | 0.002301s | 0.002243s | 0.002196s | byte equality observed |
| mpl.test | 9 | 0.001989s | 0.002003s | 0.001910s | byte equality observed |
| noinvoke.test | 9 | 0.002051s | 0.001943s | 0.001945s | byte equality observed |
| pack_expansion.test | 9 | 0.002111s | 0.002069s | 0.001965s | byte equality observed |
| protect.test | 9 | 0.002105s | 0.001969s | 0.001939s | byte equality observed |
| switch.test | 9 | 0.002001s | 0.001915s | 0.001928s | byte equality observed |
| toy_spirit.test | 8 | 0.002033s | 0.001898s | 0.001955s | byte equality observed |
| toy_spirit2.test | 9 | 0.002006s | 0.001929s | 0.001974s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
