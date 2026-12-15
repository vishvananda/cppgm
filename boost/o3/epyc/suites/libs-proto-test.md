# libs/proto/test

All original oracles passed for all three compilers. Seconds are child CPU, one clean campaign per compiler. Test execution includes startup and GDB; small timings need repeats.

| Test | Kind | Compile cppgm | GCC | Clang | Test cppgm | GCC | Clang |
|---|---|---:|---:|---:|---:|---:|---:|
| calculator.test | RUN | 0.544958 | 1.418941 | 1.210669 | 0.003300 | 0.003434 | 0.002649 |
| constrained_ops.test | RUN | 0.610762 | 1.459290 | 1.276281 | 0.003354 | 0.003341 | 0.002539 |
| cpp-next_bug.test | RUN | 0.624194 | 1.637497 | 1.334191 | 0.003116 | 0.003402 | 0.002605 |
| deep_copy.test | RUN | 0.544605 | 1.403927 | 1.198968 | 0.003185 | 0.003236 | 0.002570 |
| display_expr.test | RUN | 0.635727 | 1.729555 | 1.444810 | 0.003145 | 0.003346 | 0.002423 |
| deduce_domain.test | RUN | 0.519314 | 1.234891 | 1.087405 | 0.003251 | 0.003340 | 0.002625 |
| env_var.test | RUN | 0.666019 | 3.038518 | 1.757062 | 0.003647 | 0.003713 | 0.003443 |
| examples.test | RUN | 0.647343 | 1.986057 | 1.632408 | 0.003184 | 0.003553 | 0.002487 |
| external_transforms.test | RUN | 0.617697 | 1.632150 | 1.468157 | 0.003297 | 0.003462 | 0.002665 |
| lambda.test | RUN | 0.622729 | 1.708586 | 1.512330 | 0.003015 | 0.003738 | 0.002493 |
| make_expr.test | RUN | 0.612122 | 2.750192 | 1.585539 | 0.004053 | 0.004598 | 0.003624 |
| matches.test | RUN | 0.572440 | 1.368931 | 1.277054 | 0.002912 | 0.003639 | 0.002555 |
| flatten.test | RUN | 1.027009 | 4.002152 | 3.249314 | 0.003775 | 0.003637 | 0.002484 |
| switch.test | RUN | 0.545012 | 1.402473 | 1.215628 | 0.003360 | 0.003536 | 0.003020 |
| toy_spirit.test | RUN | 0.600972 | 1.773591 | 1.592212 | 0.003397 | 0.003669 | 0.002776 |
| toy_spirit2.test | RUN | 0.658161 | 1.876857 | 1.685252 | 0.003096 | 0.003291 | 0.002667 |
| make.test | RUN | 0.536362 | 1.762046 | 1.199365 | 0.003833 | 0.004155 | 0.003081 |
| mem_ptr.test | RUN | 0.680066 | 2.880398 | 1.718565 | 0.003901 | 0.004100 | 0.002815 |
| mpl.test | RUN | 0.607612 | 1.457753 | 1.286193 | 0.003385 | 0.003604 | 0.002776 |
| noinvoke.test | RUN | 0.530904 | 1.219822 | 1.057469 | 0.003318 | 0.003474 | 0.002732 |
| pack_expansion.test | RUN | 0.637664 | 1.716490 | 1.434893 | 0.002918 | 0.003009 | 0.002913 |
| protect.test | RUN | 0.498164 | 1.338328 | 0.889292 | 0.002827 | 0.002833 | 0.002048 |
| bug2407.test | COMPILE | 0.359142 | 0.832551 | 0.692005 | — | — | — |

## Native runtime replay

Child CPU of successful native tests, with process startup included; GDB and expected-failure executions are correctness-only. Two warmups per compiler, four A/A observations per reference and mirrored ABBA/BAAB blocks. Short tests repeat up to ten times, identically across compilers; CPU is divided by repetitions before summing tests. Executable hashes and output checks stay outside process timers. All runs must pass their original native oracle. Output hashes record equality or variation across the complete campaign; test reports may print times or addresses.

| Reference | CPU speedup ↑ | Paired blocks | A/A speedup |
|---|---:|---|---:|
| gcc | 0.977× | 0.992×, 0.962× | 0.968× |
| clang | 0.970×† | 0.972×, 0.969× | 1.098× |

† A/A drift or paired-block spread exceeds 5%; small differences are unresolved. 1375 native tests in the full cohort; 1364 have byte-identical output throughout. [Raw replay evidence in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

| Test | Repeats | CPU cppgm | GCC | Clang | Output check |
|---|---:|---:|---:|---:|---|
| calculator.test | 9 | 0.001576s | 0.001606s | 0.001524s | byte equality observed |
| constrained_ops.test | 8 | 0.001554s | 0.001561s | 0.001478s | byte equality observed |
| cpp-next_bug.test | 9 | 0.001521s | 0.001546s | 0.001492s | byte equality observed |
| deduce_domain.test | 8 | 0.001523s | 0.001549s | 0.001472s | byte equality observed |
| deep_copy.test | 10 | 0.001542s | 0.001530s | 0.001500s | byte equality observed |
| display_expr.test | 10 | 0.001556s | 0.001548s | 0.001499s | byte equality observed |
| env_var.test | 10 | 0.001805s | 0.001808s | 0.001741s | byte equality observed |
| examples.test | 10 | 0.001565s | 0.001577s | 0.001482s | byte equality observed |
| external_transforms.test | 10 | 0.001592s | 0.001601s | 0.001512s | byte equality observed |
| flatten.test | 10 | 0.001582s | 0.001652s | 0.001541s | byte equality observed |
| lambda.test | 10 | 0.001539s | 0.001538s | 0.001524s | byte equality observed |
| make.test | 10 | 0.001707s | 0.001668s | 0.001625s | byte equality observed |
| make_expr.test | 9 | 0.001901s | 0.001873s | 0.001848s | byte equality observed |
| matches.test | 10 | 0.001525s | 0.001511s | 0.001487s | byte equality observed |
| mem_ptr.test | 9 | 0.001821s | 0.001772s | 0.001749s | byte equality observed |
| mpl.test | 10 | 0.001551s | 0.001479s | 0.001471s | byte equality observed |
| noinvoke.test | 10 | 0.001554s | 0.001505s | 0.001460s | byte equality observed |
| pack_expansion.test | 10 | 0.001598s | 0.001578s | 0.001487s | byte equality observed |
| protect.test | 10 | 0.001564s | 0.001628s | 0.001533s | byte equality observed |
| switch.test | 10 | 0.001526s | 0.001520s | 0.001489s | byte equality observed |
| toy_spirit.test | 10 | 0.001527s | 0.001525s | 0.001465s | byte equality observed |
| toy_spirit2.test | 10 | 0.001561s | 0.001541s | 0.001542s | byte equality observed |

[Raw outcomes, commands and timing observations in CI artifacts](https://github.com/vishvananda/cppgm/actions/runs/49480305238).

[Comparison records](../results.json) · [Host and toolchains](../metadata.json)
