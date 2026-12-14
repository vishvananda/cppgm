# libs/spirit/repository/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| qi_repo_advance.test | RUN | 1.954048 | 5.465992 | 7.763843 | 0.001997 | 0.001937 | 0.002049 |
| qi_repo_confix.test | RUN | 2.007656 | 7.111951 | 8.310405 | 0.002118 | 0.002152 | 0.002158 |
| qi_repo_distinct.test | RUN | 1.487672 | 3.867002 | 5.296891 | 0.002072 | 0.001945 | 0.002052 |
| qi_repo_subrule.test | RUN | 4.541523 | 18.229230 | 22.789635 | 0.002176 | 0.002143 | 0.002157 |
| qi_repo_keywords.test | RUN | 4.288160 | 16.603152 | 20.947206 | 0.001584 | 0.001582 | 0.001582 |
| qi_repo_seek.test | RUN | 1.710316 | 6.029181 | 6.244861 | 0.001857 | 0.002058 | 0.002016 |
| karma_repo_confix.test | RUN | 1.566196 | 5.933048 | 6.180969 | 0.002016 | 0.001915 | 0.001813 |
| karma_repo_subrule.test | RUN | 2.310228 | 9.897881 | 9.879606 | 0.001591 | 0.001609 | 0.001440 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.993× | 0.995×, 0.992× | 1.006× |
| clang | 1.001× | 0.984×, 1.018× | 1.012× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1359 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| karma_repo_confix.test | 10 | 0.001467s | 0.001502s | 0.001463s | byte equality observed |
| karma_repo_subrule.test | 10 | 0.001501s | 0.001506s | 0.001533s | byte equality observed |
| qi_repo_advance.test | 10 | 0.001438s | 0.001432s | 0.001454s | byte equality observed |
| qi_repo_confix.test | 10 | 0.001642s | 0.001639s | 0.001638s | byte equality observed |
| qi_repo_distinct.test | 10 | 0.001463s | 0.001454s | 0.001433s | byte equality observed |
| qi_repo_keywords.test | 10 | 0.001634s | 0.001636s | 0.001606s | byte equality observed |
| qi_repo_seek.test | 10 | 0.001450s | 0.001445s | 0.001464s | byte equality observed |
| qi_repo_subrule.test | 10 | 0.001571s | 0.001518s | 0.001550s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49199086349).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
