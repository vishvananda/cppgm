# libs/spirit/repository/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| qi_repo_advance.test | RUN | 1.282349 | 3.692666 | 4.362601 | 0.001503 | 0.001406 | 0.001242 |
| qi_repo_confix.test | RUN | 1.329948 | 4.849046 | 4.804572 | 0.001496 | 0.001595 | 0.001382 |
| qi_repo_distinct.test | RUN | 0.957060 | 2.568323 | 2.955577 | 0.001460 | 0.001525 | 0.001315 |
| qi_repo_subrule.test | RUN | 3.027408 | 13.269975 | 13.238757 | 0.001568 | 0.001481 | 0.001036 |
| qi_repo_keywords.test | RUN | 2.978931 | 11.286976 | 12.296120 | 0.001217 | 0.001109 | 0.001076 |
| qi_repo_seek.test | RUN | 1.063058 | 4.011259 | 3.532766 | 0.001268 | 0.001455 | 0.001279 |
| karma_repo_confix.test | RUN | 0.969018 | 4.006886 | 3.519386 | 0.001358 | 0.001491 | 0.001375 |
| karma_repo_subrule.test | RUN | 1.698981 | 7.919271 | 7.916327 | 0.001097 | 0.001084 | 0.001077 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.991× | 0.991×, 0.990× | 0.990× |
| clang | 0.985× | 0.987×, 0.984× | 0.989× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| karma_repo_confix.test | 10 | 0.000867s | 0.000827s | 0.000874s | byte equality observed |
| karma_repo_subrule.test | 10 | 0.000874s | 0.000882s | 0.000898s | byte equality observed |
| qi_repo_advance.test | 10 | 0.000844s | 0.000835s | 0.000815s | byte equality observed |
| qi_repo_confix.test | 10 | 0.000864s | 0.000893s | 0.000858s | byte equality observed |
| qi_repo_distinct.test | 10 | 0.000827s | 0.000839s | 0.000800s | byte equality observed |
| qi_repo_keywords.test | 10 | 0.000938s | 0.000911s | 0.000911s | byte equality observed |
| qi_repo_seek.test | 10 | 0.000836s | 0.000828s | 0.000814s | byte equality observed |
| qi_repo_subrule.test | 10 | 0.000890s | 0.000863s | 0.000878s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47722202433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
