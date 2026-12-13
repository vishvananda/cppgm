# libs/spirit/repository/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| qi_repo_advance.test | RUN | 1.196382 | 3.552492 | 4.195536 | 0.001245 | 0.001363 | 0.001089 |
| qi_repo_confix.test | RUN | 1.247755 | 4.698158 | 4.619787 | 0.001144 | 0.001419 | 0.001254 |
| qi_repo_distinct.test | RUN | 0.898679 | 2.508199 | 2.825696 | 0.001194 | 0.001370 | 0.001090 |
| qi_repo_subrule.test | RUN | 2.928312 | 12.732569 | 13.002066 | 0.001364 | 0.001304 | 0.001256 |
| qi_repo_keywords.test | RUN | 2.702002 | 10.617121 | 12.304707 | 0.001001 | 0.000962 | 0.000906 |
| qi_repo_seek.test | RUN | 1.001156 | 3.893860 | 3.375015 | 0.001146 | 0.001278 | 0.001112 |
| karma_repo_confix.test | RUN | 0.908720 | 3.847589 | 3.408064 | 0.001376 | 0.001357 | 0.001221 |
| karma_repo_subrule.test | RUN | 1.559468 | 7.512425 | 6.159347 | 0.000880 | 0.000905 | 0.000862 |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 1.007× | 1.014×, 1.000× | 0.989× |
| clang | 0.983× | 1.002×, 0.965× | 0.987× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| karma_repo_confix.test | 10 | 0.000819s | 0.000843s | 0.000822s | byte equality observed |
| karma_repo_subrule.test | 10 | 0.000862s | 0.000873s | 0.000852s | byte equality observed |
| qi_repo_advance.test | 10 | 0.000820s | 0.000802s | 0.000797s | byte equality observed |
| qi_repo_confix.test | 10 | 0.000863s | 0.000844s | 0.000831s | byte equality observed |
| qi_repo_distinct.test | 10 | 0.000781s | 0.000800s | 0.000785s | byte equality observed |
| qi_repo_keywords.test | 10 | 0.000936s | 0.000908s | 0.000889s | byte equality observed |
| qi_repo_seek.test | 10 | 0.000801s | 0.000824s | 0.000819s | byte equality observed |
| qi_repo_subrule.test | 10 | 0.000857s | 0.000854s | 0.000868s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49037886003).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
