# libs/spirit/repository/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| qi_repo_advance.test | RUN | 1.940631 | 5.404754 | 7.567449 | 0.001934 | 0.002050 | 0.002106 |
| qi_repo_confix.test | RUN | 2.049386 | 7.136777 | 8.166899 | 0.002139 | 0.002186 | 0.002098 |
| qi_repo_distinct.test | RUN | 1.492786 | 3.810778 | 5.258015 | 0.002608 | 0.002146 | 0.001974 |
| qi_repo_subrule.test | RUN | 4.708528 | 17.848807 | 20.008217 | 0.001960 | 0.002142 | 0.001575 |
| qi_repo_keywords.test | RUN | 4.345038 | 15.664807 | 19.910875 | 0.001742 | 0.001660 | 0.001630 |
| qi_repo_seek.test | RUN | 1.688791 | 6.066728 | 6.317127 | 0.002112 | 0.002107 | 0.001961 |
| karma_repo_confix.test | RUN | 1.580457 | 5.963148 | 6.259807 | 0.001888 | 0.002155 | 0.001983 |
| karma_repo_subrule.test | RUN | 2.369803 | 10.369986 | 11.926551 | 0.001592 | 0.001473 | 0.001358 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.995× | 0.998×, 0.992× | 1.004× |
| clang | 1.010× | 1.010×, 1.011× | 1.000× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1360 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| karma_repo_confix.test | 10 | 0.001459s | 0.001488s | 0.001472s | byte equality observed |
| karma_repo_subrule.test | 10 | 0.001487s | 0.001507s | 0.001462s | byte equality observed |
| qi_repo_advance.test | 10 | 0.001445s | 0.001439s | 0.001446s | byte equality observed |
| qi_repo_confix.test | 10 | 0.001620s | 0.001644s | 0.001595s | byte equality observed |
| qi_repo_distinct.test | 10 | 0.001445s | 0.001430s | 0.001447s | byte equality observed |
| qi_repo_keywords.test | 10 | 0.001637s | 0.001634s | 0.001655s | byte equality observed |
| qi_repo_seek.test | 10 | 0.001423s | 0.001439s | 0.001440s | byte equality observed |
| qi_repo_subrule.test | 10 | 0.001537s | 0.001501s | 0.001533s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49020109664).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
