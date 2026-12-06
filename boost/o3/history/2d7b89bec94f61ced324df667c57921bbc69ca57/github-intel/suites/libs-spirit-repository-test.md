# libs/spirit/repository/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| qi_repo_advance.test | RUN | 1.250422 | 3.630369 | 4.347279 | 0.001612 | 0.001302 | 0.001285 |
| qi_repo_confix.test | RUN | 1.316328 | 4.818986 | 4.733368 | 0.001407 | 0.001402 | 0.001491 |
| qi_repo_distinct.test | RUN | 0.944562 | 2.513948 | 2.932081 | 0.001462 | 0.001288 | 0.001506 |
| qi_repo_subrule.test | RUN | 3.119394 | 12.033371 | 14.070562 | 0.001419 | 0.001115 | 0.000989 |
| qi_repo_keywords.test | RUN | 2.844749 | 11.915239 | 11.114222 | 0.001210 | 0.001093 | 0.001008 |
| qi_repo_seek.test | RUN | 1.044377 | 3.955702 | 3.463828 | 0.001294 | 0.001292 | 0.001176 |
| karma_repo_confix.test | RUN | 0.949042 | 3.922892 | 3.474418 | 0.001603 | 0.001290 | 0.001222 |
| karma_repo_subrule.test | RUN | 1.725484 | 7.206364 | 8.379697 | 0.001007 | 0.000956 | 0.000955 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.992× | 0.984×, 0.999× | 1.000× |
| clang | 1.002× | 0.995×, 1.009× | 1.006× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| karma_repo_confix.test | 10 | 0.000862s | 0.000845s | 0.000893s | byte equality observed |
| karma_repo_subrule.test | 10 | 0.000892s | 0.000869s | 0.000875s | byte equality observed |
| qi_repo_advance.test | 10 | 0.000838s | 0.000863s | 0.000833s | byte equality observed |
| qi_repo_confix.test | 10 | 0.000877s | 0.000891s | 0.000891s | byte equality observed |
| qi_repo_distinct.test | 10 | 0.000828s | 0.000818s | 0.000837s | byte equality observed |
| qi_repo_keywords.test | 10 | 0.000983s | 0.000922s | 0.000958s | byte equality observed |
| qi_repo_seek.test | 10 | 0.000829s | 0.000850s | 0.000847s | byte equality observed |
| qi_repo_subrule.test | 10 | 0.000891s | 0.000898s | 0.000898s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47613967975).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
