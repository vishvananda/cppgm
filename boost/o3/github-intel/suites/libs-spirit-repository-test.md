# libs/spirit/repository/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| qi_repo_advance.test | RUN | 1.274581 | 3.681592 | 4.276814 | 0.001582 | 0.001317 | 0.001173 |
| qi_repo_confix.test | RUN | 1.333002 | 4.903021 | 4.681771 | 0.001381 | 0.001596 | 0.001250 |
| qi_repo_distinct.test | RUN | 0.953472 | 2.588451 | 2.899776 | 0.001517 | 0.001426 | 0.001196 |
| qi_repo_subrule.test | RUN | 3.144971 | 13.354232 | 12.096224 | 0.001585 | 0.001530 | 0.000975 |
| qi_repo_keywords.test | RUN | 3.050775 | 11.158192 | 12.109147 | 0.001094 | 0.001094 | 0.001008 |
| qi_repo_seek.test | RUN | 1.061388 | 4.052705 | 3.448047 | 0.001282 | 0.001431 | 0.001051 |
| karma_repo_confix.test | RUN | 0.965271 | 3.960832 | 3.412324 | 0.001618 | 0.001467 | 0.001420 |
| karma_repo_subrule.test | RUN | 1.591107 | 7.998795 | 7.508097 | 0.001066 | 0.001008 | 0.000864 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.993× | 0.997×, 0.989× | 1.009× |
| clang | 0.991× | 0.989×, 0.993× | 0.998× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| karma_repo_confix.test | 10 | 0.000836s | 0.000842s | 0.000862s | byte equality observed |
| karma_repo_subrule.test | 10 | 0.000863s | 0.000853s | 0.000842s | byte equality observed |
| qi_repo_advance.test | 10 | 0.000844s | 0.000841s | 0.000824s | byte equality observed |
| qi_repo_confix.test | 10 | 0.000855s | 0.000877s | 0.000850s | byte equality observed |
| qi_repo_distinct.test | 10 | 0.000815s | 0.000799s | 0.000796s | byte equality observed |
| qi_repo_keywords.test | 10 | 0.000930s | 0.000926s | 0.000894s | byte equality observed |
| qi_repo_seek.test | 10 | 0.000823s | 0.000829s | 0.000823s | byte equality observed |
| qi_repo_subrule.test | 10 | 0.000881s | 0.000861s | 0.000863s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49226094049).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
