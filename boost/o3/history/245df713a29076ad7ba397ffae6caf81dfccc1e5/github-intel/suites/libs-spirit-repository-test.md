# libs/spirit/repository/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| qi_repo_advance.test | RUN | 1.236774 | 3.765449 | 4.404609 | 0.001365 | 0.001368 | 0.001366 |
| qi_repo_confix.test | RUN | 1.289988 | 4.956245 | 4.785739 | 0.001315 | 0.001614 | 0.001443 |
| qi_repo_distinct.test | RUN | 0.933024 | 2.633565 | 2.961471 | 0.001242 | 0.001461 | 0.001362 |
| qi_repo_subrule.test | RUN | 3.105699 | 12.507224 | 14.124788 | 0.001447 | 0.001053 | 0.001278 |
| qi_repo_keywords.test | RUN | 2.985687 | 12.191830 | 11.160008 | 0.001024 | 0.001098 | 0.001003 |
| qi_repo_seek.test | RUN | 1.056598 | 4.091455 | 3.523298 | 0.001294 | 0.001598 | 0.001241 |
| karma_repo_confix.test | RUN | 0.965141 | 3.996463 | 3.524859 | 0.001277 | 0.001473 | 0.001380 |
| karma_repo_subrule.test | RUN | 1.561270 | 7.771165 | 8.268006 | 0.000973 | 0.001031 | 0.000880 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.001× | 1.001×, 1.001× | 1.019× |
| clang | 0.990× | 0.971×, 1.010× | 0.999× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| karma_repo_confix.test | 10 | 0.000836s | 0.000835s | 0.000819s | byte equality observed |
| karma_repo_subrule.test | 10 | 0.000853s | 0.000856s | 0.000851s | byte equality observed |
| qi_repo_advance.test | 10 | 0.000818s | 0.000843s | 0.000799s | byte equality observed |
| qi_repo_confix.test | 10 | 0.000844s | 0.000858s | 0.000861s | byte equality observed |
| qi_repo_distinct.test | 10 | 0.000778s | 0.000852s | 0.000809s | byte equality observed |
| qi_repo_keywords.test | 10 | 0.000932s | 0.000922s | 0.000894s | byte equality observed |
| qi_repo_seek.test | 10 | 0.000811s | 0.000796s | 0.000776s | byte equality observed |
| qi_repo_subrule.test | 10 | 0.000870s | 0.000850s | 0.000853s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49129567560).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
