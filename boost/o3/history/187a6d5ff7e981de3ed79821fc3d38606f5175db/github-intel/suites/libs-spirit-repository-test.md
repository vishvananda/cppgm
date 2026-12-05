# libs/spirit/repository/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| qi_repo_advance.test | RUN | 1.202557 | 3.535763 | 4.176885 | 0.001164 | 0.001173 | 0.001219 |
| qi_repo_confix.test | RUN | 1.244788 | 4.693973 | 4.488481 | 0.001252 | 0.001317 | 0.001138 |
| qi_repo_distinct.test | RUN | 0.904078 | 2.470094 | 2.791736 | 0.001376 | 0.001250 | 0.001109 |
| qi_repo_subrule.test | RUN | 2.958468 | 12.529540 | 13.331337 | 0.001278 | 0.001320 | 0.001181 |
| qi_repo_keywords.test | RUN | 2.738708 | 11.398396 | 10.379260 | 0.001022 | 0.001024 | 0.000852 |
| qi_repo_seek.test | RUN | 1.012522 | 3.908981 | 3.338533 | 0.001102 | 0.001280 | 0.001183 |
| karma_repo_confix.test | RUN | 0.918280 | 3.766973 | 3.314509 | 0.001230 | 0.001264 | 0.001160 |
| karma_repo_subrule.test | RUN | 1.590041 | 6.501155 | 7.857015 | 0.000990 | 0.000905 | 0.000859 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.003× | 1.009×, 0.997× | 0.970× |
| clang | 1.011× | 1.002×, 1.020× | 0.999× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1363 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| karma_repo_confix.test | 10 | 0.000821s | 0.000836s | 0.000859s | byte equality observed |
| karma_repo_subrule.test | 10 | 0.000863s | 0.000895s | 0.000907s | byte equality observed |
| qi_repo_advance.test | 10 | 0.000806s | 0.000798s | 0.000848s | byte equality observed |
| qi_repo_confix.test | 10 | 0.000863s | 0.000867s | 0.000876s | byte equality observed |
| qi_repo_distinct.test | 10 | 0.000796s | 0.000803s | 0.000820s | byte equality observed |
| qi_repo_keywords.test | 10 | 0.000943s | 0.000921s | 0.000921s | byte equality observed |
| qi_repo_seek.test | 10 | 0.000827s | 0.000802s | 0.000826s | byte equality observed |
| qi_repo_subrule.test | 10 | 0.000873s | 0.000867s | 0.000890s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/47459030361).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
