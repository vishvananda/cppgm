# libs/spirit/repository/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| qi_repo_advance.test | RUN | 1.222099 | 3.560492 | 4.336455 | 0.001408 | 0.001363 | 0.001279 |
| qi_repo_confix.test | RUN | 1.272998 | 4.758066 | 4.672137 | 0.001360 | 0.001465 | 0.001298 |
| qi_repo_distinct.test | RUN | 0.927727 | 2.495450 | 2.929865 | 0.001309 | 0.001370 | 0.001356 |
| qi_repo_subrule.test | RUN | 2.908866 | 12.613832 | 13.557471 | 0.001020 | 0.001457 | 0.001499 |
| qi_repo_keywords.test | RUN | 2.888833 | 12.058788 | 12.940992 | 0.001043 | 0.001029 | 0.001094 |
| qi_repo_seek.test | RUN | 1.024338 | 3.916491 | 3.425259 | 0.001352 | 0.001256 | 0.001379 |
| karma_repo_confix.test | RUN | 0.938777 | 3.897258 | 3.447948 | 0.001411 | 0.001301 | 0.001409 |
| karma_repo_subrule.test | RUN | 1.606862 | 6.499127 | 6.360401 | 0.000920 | 0.000981 | 0.001039 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.989× | 0.998×, 0.980× | 0.993× |
| clang | 0.991× | 0.993×, 0.990× | 0.987× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| karma_repo_confix.test | 10 | 0.000853s | 0.000818s | 0.000848s | byte equality observed |
| karma_repo_subrule.test | 10 | 0.000884s | 0.000882s | 0.000875s | byte equality observed |
| qi_repo_advance.test | 10 | 0.000821s | 0.000832s | 0.000818s | byte equality observed |
| qi_repo_confix.test | 10 | 0.000894s | 0.000881s | 0.000848s | byte equality observed |
| qi_repo_distinct.test | 10 | 0.000825s | 0.000831s | 0.000801s | byte equality observed |
| qi_repo_keywords.test | 10 | 0.000945s | 0.000905s | 0.000936s | byte equality observed |
| qi_repo_seek.test | 10 | 0.000817s | 0.000836s | 0.000836s | byte equality observed |
| qi_repo_subrule.test | 10 | 0.000897s | 0.000855s | 0.000896s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/46805935872).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
