# libs/spirit/repository/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| qi_repo_advance.test | RUN | 1.215748 | 3.591014 | 4.257232 | 0.001273 | 0.001282 | 0.001291 |
| qi_repo_confix.test | RUN | 1.276353 | 4.741655 | 4.628642 | 0.001337 | 0.001498 | 0.001358 |
| qi_repo_distinct.test | RUN | 0.913120 | 2.525577 | 2.893066 | 0.001367 | 0.001339 | 0.001105 |
| qi_repo_subrule.test | RUN | 2.993993 | 12.546676 | 11.800010 | 0.001324 | 0.001284 | 0.000896 |
| qi_repo_keywords.test | RUN | 2.745244 | 11.921438 | 11.908254 | 0.001112 | 0.000983 | 0.000983 |
| qi_repo_seek.test | RUN | 1.020978 | 3.961599 | 3.404624 | 0.001284 | 0.001308 | 0.001177 |
| karma_repo_confix.test | RUN | 0.941507 | 3.861534 | 3.419072 | 0.001268 | 0.001246 | 0.001329 |
| karma_repo_subrule.test | RUN | 1.606253 | 6.402496 | 7.180356 | 0.000953 | 0.000954 | 0.000844 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.978× | 0.985×, 0.971× | 0.988× |
| clang | 0.994× | 0.987×, 1.001× | 1.012× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| karma_repo_confix.test | 10 | 0.000860s | 0.000837s | 0.000828s | byte equality observed |
| karma_repo_subrule.test | 10 | 0.000872s | 0.000839s | 0.000854s | byte equality observed |
| qi_repo_advance.test | 10 | 0.000835s | 0.000839s | 0.000811s | byte equality observed |
| qi_repo_confix.test | 10 | 0.000875s | 0.000878s | 0.000892s | byte equality observed |
| qi_repo_distinct.test | 10 | 0.000838s | 0.000817s | 0.000837s | byte equality observed |
| qi_repo_keywords.test | 10 | 0.000955s | 0.000937s | 0.000931s | byte equality observed |
| qi_repo_seek.test | 10 | 0.000837s | 0.000820s | 0.000822s | byte equality observed |
| qi_repo_subrule.test | 10 | 0.000901s | 0.000873s | 0.000908s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47600946173).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
