# libs/spirit/repository/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| qi_repo_advance.test | RUN | 1.249258 | 5.881654 | 5.480214 | 0.001201 | 0.003902 | 0.002883 |
| qi_repo_confix.test | RUN | 1.313984 | 7.400842 | 5.859444 | 0.001429 | 0.004282 | 0.001656 |
| qi_repo_distinct.test | RUN | 0.943894 | 3.832067 | 3.454568 | 0.001404 | 0.004788 | 0.001503 |
| qi_repo_subrule.test | RUN | 3.044119 | 24.666298 | 17.339488 | 0.001181 | 0.003277 | 0.003167 |
| qi_repo_keywords.test | RUN | 3.069383 | 22.611790 | 16.484747 | 0.001314 | 0.002854 | 0.002775 |
| qi_repo_seek.test | RUN | 1.095649 | 6.696449 | 4.065854 | 0.001226 | 0.004337 | 0.001764 |
| karma_repo_confix.test | RUN | 1.009945 | 6.738057 | 4.013570 | 0.001228 | 0.004582 | 0.002748 |
| karma_repo_subrule.test | RUN | 1.787597 | 11.355196 | 8.202837 | 0.001156 | 0.002199 | 0.001251 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.930×† | 1.038×, 0.822× | 1.012× |
| clang | 1.008× | 1.012×, 1.003× | 0.985× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| karma_repo_confix.test | 10 | 0.000883s | 0.000967s | 0.000857s | byte equality observed |
| karma_repo_subrule.test | 10 | 0.000916s | 0.000981s | 0.000898s | byte equality observed |
| qi_repo_advance.test | 10 | 0.000874s | 0.000919s | 0.000844s | byte equality observed |
| qi_repo_confix.test | 10 | 0.000913s | 0.000987s | 0.000896s | byte equality observed |
| qi_repo_distinct.test | 10 | 0.000866s | 0.000925s | 0.000830s | byte equality observed |
| qi_repo_keywords.test | 10 | 0.000990s | 0.001053s | 0.000913s | byte equality observed |
| qi_repo_seek.test | 10 | 0.000857s | 0.000920s | 0.000828s | byte equality observed |
| qi_repo_subrule.test | 10 | 0.000936s | 0.000991s | 0.000938s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49005890949).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
