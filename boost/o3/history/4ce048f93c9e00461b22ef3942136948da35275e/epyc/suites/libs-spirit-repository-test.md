# libs/spirit/repository/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| qi_repo_advance.test | RUN | 1.393787 | 4.219731 | 3.831190 | 0.001756 | 0.002134 | 0.001728 |
| qi_repo_confix.test | RUN | 1.445486 | 5.387481 | 4.198318 | 0.001773 | 0.002272 | 0.001882 |
| qi_repo_distinct.test | RUN | 1.049561 | 2.923029 | 2.568366 | 0.002025 | 0.002044 | 0.001627 |
| qi_repo_subrule.test | RUN | 3.441250 | 15.232424 | 12.245425 | 0.002333 | 0.002305 | 0.001846 |
| qi_repo_keywords.test | RUN | 3.206988 | 13.129998 | 11.679124 | 0.001872 | 0.001797 | 0.001338 |
| qi_repo_seek.test | RUN | 1.171556 | 4.520850 | 3.076915 | 0.002032 | 0.002124 | 0.001587 |
| karma_repo_confix.test | RUN | 1.065762 | 4.397067 | 3.131458 | 0.002102 | 0.002048 | 0.001590 |
| karma_repo_subrule.test | RUN | 1.795561 | 8.797732 | 5.912968 | 0.001589 | 0.001497 | 0.001277 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.007× | 0.988×, 1.026× | 0.969× |
| clang | 0.992× | 1.000×, 0.984× | 1.037× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| karma_repo_confix.test | 10 | 0.000924s | 0.000954s | 0.000926s | byte equality observed |
| karma_repo_subrule.test | 10 | 0.000970s | 0.000962s | 0.000976s | byte equality observed |
| qi_repo_advance.test | 10 | 0.000918s | 0.000916s | 0.000921s | byte equality observed |
| qi_repo_confix.test | 10 | 0.001042s | 0.001059s | 0.001021s | byte equality observed |
| qi_repo_distinct.test | 10 | 0.000917s | 0.000907s | 0.000906s | byte equality observed |
| qi_repo_keywords.test | 10 | 0.001044s | 0.001040s | 0.001038s | byte equality observed |
| qi_repo_seek.test | 10 | 0.000916s | 0.000899s | 0.000940s | byte equality observed |
| qi_repo_subrule.test | 10 | 0.000991s | 0.001004s | 0.000993s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
