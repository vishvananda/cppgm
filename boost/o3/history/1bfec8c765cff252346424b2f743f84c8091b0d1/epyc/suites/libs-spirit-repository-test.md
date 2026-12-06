# libs/spirit/repository/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| qi_repo_advance.test | RUN | 1.170042 | 3.409348 | 3.571353 | 0.001854 | 0.001752 | 0.001616 |
| qi_repo_confix.test | RUN | 1.212814 | 4.328908 | 3.935654 | 0.001690 | 0.001818 | 0.001676 |
| qi_repo_distinct.test | RUN | 0.884333 | 2.365005 | 2.429185 | 0.001835 | 0.001693 | 0.001473 |
| qi_repo_subrule.test | RUN | 2.928442 | 11.717563 | 11.620299 | 0.001972 | 0.001914 | 0.001775 |
| qi_repo_keywords.test | RUN | 2.747480 | 11.095913 | 10.797433 | 0.001575 | 0.001478 | 0.001190 |
| qi_repo_seek.test | RUN | 0.965061 | 3.542727 | 2.940622 | 0.001478 | 0.001780 | 0.001460 |
| karma_repo_confix.test | RUN | 0.879575 | 3.560907 | 2.964548 | 0.001728 | 0.001712 | 0.001649 |
| karma_repo_subrule.test | RUN | 1.460246 | 5.904663 | 5.640750 | 0.001422 | 0.001398 | 0.001257 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.978× | 0.995×, 0.961× | 0.993× |
| clang | 0.968× | 0.959×, 0.977× | 1.008× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1362 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| karma_repo_confix.test | 10 | 0.001003s | 0.000989s | 0.001006s | byte equality observed |
| karma_repo_subrule.test | 10 | 0.001064s | 0.000979s | 0.001046s | byte equality observed |
| qi_repo_advance.test | 10 | 0.000989s | 0.000971s | 0.000985s | byte equality observed |
| qi_repo_confix.test | 10 | 0.001103s | 0.001057s | 0.001108s | byte equality observed |
| qi_repo_distinct.test | 10 | 0.000985s | 0.000915s | 0.000976s | byte equality observed |
| qi_repo_keywords.test | 10 | 0.001148s | 0.001048s | 0.001120s | byte equality observed |
| qi_repo_seek.test | 10 | 0.000982s | 0.000964s | 0.000988s | byte equality observed |
| qi_repo_subrule.test | 10 | 0.001043s | 0.000985s | 0.001080s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47684285433).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
