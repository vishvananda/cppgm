# Public benchmarks: AMD EPYC

Measured compiler: [`13680022d`](https://github.com/vishvananda/cppgm/commit/13680022d97de76de9626a3349e27dc47ab45b94) · [CI run](https://github.com/vishvananda/cppgm/actions/runs/49037886003) · [Raw program results](results.json)

81 of 81 programs built with cppgm and g++ and agreed. Each number is the reference over cppgm, so above 1× means cppgm is smaller or faster.

CPU: AMD EPYC 7763 64-Core Processor.

| Measure | vs g++ | Programs | vs clang++ | Programs |
| --- | ---: | ---: | ---: | ---: |
| Frontend CPU, `-fsyntax-only` | 2.18× | 79 | 3.16× | 79 |
| Compile CPU, `-O0` | 2.87× | 79 | 3.37× | 79 |
| Compile CPU, `-O3` | 4.04× | 81 | 4.13× | 81 |
| Compile peak RSS, `-O0` | 1.47× | 81 | 2.34× | 81 |
| Compile peak RSS, `-O3` | 1.75× | 81 | 2.47× | 81 |
| Executable size, `-O0` | 0.93× | 81 | 0.87× | 81 |
| Executable size, `-O3` | 0.97× | 81 | 0.93× | 81 |
| Run CPU, `-O0` | 1.18× | 81 | 1.23× | 81 |
| Run CPU, `-O3` | 1.01× | 80 | 1.02× | 80 |
| Run instructions, `-O3` | 1.05× | 43 | - | 0 |

O3 execution uses paired ABBA/BAAB blocks. GCC A/A CPU ratios ranged from 0.968 to 1.036; raw observations and block ratios are retained in the artifact.

## Slowest generated code, by run-time instructions

| Program | vs g++ |
| --- | ---: |
| tramp3d-v4 | 0.78× |
| bg/spectralnorm/1 | 0.83× |
| bg/nbody/2 | 0.86× |
| bg/nbody/3 | 0.87× |
| bg/mandelbrot/7 | 0.88× |
| bg/mandelbrot/9 | 0.89× |
| bg/mandelbrot/5 | 0.89× |
| CoyoteBench/fftbench | 0.89× |
| DOE/PENNANT | 0.90× |
| bg/mandelbrot/2 | 0.93× |

## Compile CPU times

Times are CPU seconds, excluding linking. Speed is reference time divided by cppgm time; higher is better. Every program is listed. Missing times show a dash. Ratios are omitted for failed programs or when either time is below 10 ms.

Compilation is measured once per compiler and level; the ABBA/BAAB repetitions apply to generated-program execution and self-built compiler speed.

### O0 compilation

| Program | cppgm (s) | GCC (s) | Speed vs GCC ↑ | Clang (s) | Speed vs Clang ↑ | Status |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Adobe-C++/functionobjects | 0.113 | 0.404 | 3.58× | 0.342 | 3.03× | ok |
| Adobe-C++/loop_unroll | 0.089 | 0.801 | 9.00× | 0.355 | 3.99× | ok |
| Adobe-C++/simple_types_constant_folding | 0.126 | 0.925 | 7.34× | 0.438 | 3.48× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.080 | 0.689 | 8.61× | 0.354 | 4.42× | ok |
| Adobe-C++/stepanov_abstraction | 0.071 | 0.253 | 3.56× | 0.299 | 4.21× | ok |
| Adobe-C++/stepanov_vector | 0.127 | 0.437 | 3.44× | 0.490 | 3.86× | ok |
| Bullet | 7.895 | 27.249 | 3.45× | 28.007 | 3.55× | ok |
| CLAMR | 3.610 | 13.449 | 3.73× | 14.847 | 4.11× | ok |
| CoyoteBench/almabench | 0.048 | 0.127 | 2.65× | 0.143 | 2.98× | ok |
| CoyoteBench/fftbench | 0.174 | 0.375 | 2.16× | 0.540 | 3.10× | ok |
| CoyoteBench/huffbench | 0.044 | 0.103 | 2.34× | 0.132 | 3.00× | ok |
| CoyoteBench/lpbench | 0.046 | 0.129 | 2.80× | 0.132 | 2.87× | ok |
| DOE/HACCKernels | 0.171 | 0.386 | 2.26× | 0.553 | 3.23× | ok |
| DOE/HPCCG | 1.270 | 2.464 | 1.94× | 4.606 | 3.63× | ok |
| DOE/PENNANT | 2.312 | 5.679 | 2.46× | 7.117 | 3.08× | ok |
| DOE/miniFE | 1.176 | 2.986 | 2.54× | 3.372 | 2.87× | ok |
| Misc-C++-EH/spirit | 0.752 | 3.522 | 4.68× | 3.548 | 4.72× | ok |
| Misc-C++-Large/ray | 0.156 | 0.431 | 2.76× | 0.713 | 4.57× | ok |
| Misc-C++-Large/sphereflake | 0.169 | 0.318 | 1.88× | 0.536 | 3.17× | ok |
| Misc-C++/bigfib | 0.184 | 0.528 | 2.87× | 0.873 | 4.74× | ok |
| Misc-C++/oopack_v1p8 | 0.061 | 0.155 | 2.54× | 0.151 | 2.48× | ok |
| Misc-C++/stepanov_container | 0.261 | 0.829 | 3.18× | 0.964 | 3.69× | ok |
| Misc-C++/stepanov_v1p2 | 0.047 | 0.167 | 3.55× | 0.166 | 3.53× | ok |
| PAQ8p | 0.101 | 0.626 | 6.20× | 0.365 | 3.61× | ok |
| Prolangs-C++/life | 0.006 | 0.041 | — | 0.039 | — | ok |
| Prolangs-C++/ocean | 0.018 | 0.094 | 5.22× | 0.068 | 3.78× | ok |
| Prolangs-C++/primes | 0.009 | 0.033 | — | 0.035 | — | ok |
| Shootout-C++-EH/except | 0.121 | 0.239 | 1.98× | 0.415 | 3.43× | ok |
| Shootout-C++/ackermann | 0.129 | 0.251 | 1.95× | 0.361 | 2.80× | ok |
| Shootout-C++/ary3 | 0.167 | 0.328 | 1.96× | 0.493 | 2.95× | ok |
| Shootout-C++/fibo | 0.124 | 0.228 | 1.84× | 0.344 | 2.77× | ok |
| Shootout-C++/hash | 0.162 | 0.399 | 2.46× | 0.535 | 3.30× | ok |
| Shootout-C++/hash2 | 0.162 | 0.453 | 2.80× | 0.536 | 3.31× | ok |
| Shootout-C++/heapsort | 0.137 | 0.281 | 2.05× | 0.485 | 3.54× | ok |
| Shootout-C++/lists | 0.169 | 0.299 | 1.77× | 0.428 | 2.53× | ok |
| Shootout-C++/lists1 | 0.138 | 0.350 | 2.54× | 0.456 | 3.30× | ok |
| Shootout-C++/matrix | 0.110 | 0.228 | 2.07× | 0.355 | 3.23× | ok |
| Shootout-C++/methcall | 0.108 | 0.232 | 2.15× | 0.354 | 3.28× | ok |
| Shootout-C++/moments | 0.153 | 0.380 | 2.48× | 0.474 | 3.10× | ok |
| Shootout-C++/random | 0.136 | 0.275 | 2.02× | 0.438 | 3.22× | ok |
| Shootout-C++/sieve | 0.139 | 0.315 | 2.27× | 0.517 | 3.72× | ok |
| SmallPT | 0.060 | 0.130 | 2.17× | 0.149 | 2.48× | ok |
| Stanford/Bubblesort | 0.014 | 0.040 | 2.86× | 0.045 | 3.21× | ok |
| Stanford/FloatMM | 0.015 | 0.041 | 2.73× | 0.045 | 3.00× | ok |
| Stanford/Puzzle | 0.016 | 0.051 | 3.19× | 0.053 | 3.31× | ok |
| Stanford/Treesort | 0.015 | 0.045 | 3.00× | 0.048 | 3.20× | ok |
| bg/binarytrees/2 | 0.111 | 0.243 | 2.19× | 0.359 | 3.23× | ok |
| bg/fannkuchredux/3 | 0.054 | 0.110 | 2.04× | 0.144 | 2.67× | ok |
| bg/fasta/1 | 0.084 | 0.180 | 2.14× | 0.238 | 2.83× | ok |
| bg/fasta/2 | 0.090 | 0.188 | 2.09× | 0.241 | 2.68× | ok |
| bg/fasta/3 | 0.141 | 0.277 | 1.96× | 0.408 | 2.89× | ok |
| bg/fasta/4 | 0.124 | 0.235 | 1.90× | 0.328 | 2.65× | ok |
| bg/fasta/6 | 0.222 | 0.568 | 2.56× | 0.886 | 3.99× | ok |
| bg/mandelbrot/0 | 0.239 | 0.649 | 2.72× | 0.789 | 3.30× | ok |
| bg/mandelbrot/2 | 0.147 | 0.373 | 2.54× | 0.470 | 3.20× | ok |
| bg/mandelbrot/3 | 0.149 | 0.307 | 2.06× | 0.475 | 3.19× | ok |
| bg/mandelbrot/5 | 0.067 | 0.163 | 2.43× | 0.217 | 3.24× | ok |
| bg/mandelbrot/7 | 0.074 | 0.189 | 2.55× | 0.230 | 3.11× | ok |
| bg/mandelbrot/9 | 0.068 | 0.166 | 2.44× | 0.208 | 3.06× | ok |
| bg/nbody/1 | 0.045 | 0.151 | 3.36× | 0.171 | 3.80× | ok |
| bg/nbody/2 | 0.043 | 0.098 | 2.28× | 0.137 | 3.19× | ok |
| bg/nbody/3 | 0.043 | 0.107 | 2.49× | 0.136 | 3.16× | ok |
| bg/nbody/6 | 0.046 | 0.141 | 3.07× | 0.157 | 3.41× | ok |
| bg/pidigits/4 | 0.177 | 0.520 | 2.94× | 0.710 | 4.01× | ok |
| bg/pidigits/5 | 0.117 | 0.302 | 2.58× | 0.389 | 3.32× | ok |
| bg/revcomp/1 | 0.131 | 0.354 | 2.70× | 0.498 | 3.80× | ok |
| bg/revcomp/5 | 0.131 | 0.315 | 2.40× | 0.453 | 3.46× | ok |
| bg/spectralnorm/1 | 0.175 | 0.383 | 2.19× | 0.543 | 3.10× | ok |
| box2d | 2.499 | 6.631 | 2.65× | 8.600 | 3.44× | ok |
| fmt | 0.770 | 3.629 | 4.71× | 3.014 | 3.91× | ok |
| hexxagon | 0.433 | 1.061 | 2.45× | 1.300 | 3.00× | ok |
| lambda | 0.097 | 0.426 | 4.39× | 0.376 | 3.88× | ok |
| minisat | 0.107 | 0.442 | 4.13× | 0.428 | 4.00× | ok |
| nlohmann-json | 0.724 | 2.811 | 3.88× | 3.414 | 4.72× | ok |
| pugixml | 0.401 | 1.712 | 4.27× | 1.919 | 4.79× | ok |
| pugixml-tests | 6.087 | 22.937 | 3.77× | 23.135 | 3.80× | ok |
| rapidjson | 0.203 | 0.710 | 3.50× | 0.692 | 3.41× | ok |
| re2 | 4.796 | 15.481 | 3.23× | 12.006 | 2.50× | ok |
| re2-test-re2 | 7.767 | 23.498 | 3.03× | 28.688 | 3.69× | ok |
| re2-test-search | 7.591 | 21.828 | 2.88× | 27.795 | 3.66× | ok |
| tramp3d-v4 | 1.016 | 11.852 | 11.67× | 4.458 | 4.39× | ok |

### O3 compilation

| Program | cppgm (s) | GCC (s) | Speed vs GCC ↑ | Clang (s) | Speed vs Clang ↑ | Status |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Adobe-C++/functionobjects | 0.193 | 1.284 | 6.65× | 0.758 | 3.93× | ok |
| Adobe-C++/loop_unroll | 0.638 | 7.725 | 12.11× | 7.300 | 11.44× | ok |
| Adobe-C++/simple_types_constant_folding | 0.374 | 3.711 | 9.92× | 3.327 | 8.90× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.324 | 3.105 | 9.58× | 2.588 | 7.99× | ok |
| Adobe-C++/stepanov_abstraction | 0.167 | 1.670 | 10.00× | 0.777 | 4.65× | ok |
| Adobe-C++/stepanov_vector | 0.200 | 2.109 | 10.54× | 1.047 | 5.23× | ok |
| Bullet | 9.723 | 53.197 | 5.47× | 47.598 | 4.90× | ok |
| CLAMR | 6.016 | 34.354 | 5.71× | 26.771 | 4.45× | ok |
| CoyoteBench/almabench | 0.053 | 0.235 | 4.43× | 0.185 | 3.49× | ok |
| CoyoteBench/fftbench | 0.231 | 0.627 | 2.71× | 0.982 | 4.25× | ok |
| CoyoteBench/huffbench | 0.056 | 0.307 | 5.48× | 0.214 | 3.82× | ok |
| CoyoteBench/lpbench | 0.056 | 0.251 | 4.48× | 0.277 | 4.95× | ok |
| DOE/HACCKernels | 0.184 | 0.533 | 2.90× | 0.632 | 3.43× | ok |
| DOE/HPCCG | 1.363 | 3.786 | 2.78× | 4.951 | 3.63× | ok |
| DOE/PENNANT | 2.690 | 8.545 | 3.18× | 9.520 | 3.54× | ok |
| DOE/miniFE | 1.357 | 5.817 | 4.29× | 5.531 | 4.08× | ok |
| Misc-C++-EH/spirit | 0.931 | 5.274 | 5.66× | 4.763 | 5.12× | ok |
| Misc-C++-Large/ray | 0.179 | 0.671 | 3.75× | 0.606 | 3.39× | ok |
| Misc-C++-Large/sphereflake | 0.201 | 1.238 | 6.16× | 0.710 | 3.53× | ok |
| Misc-C++/bigfib | 0.217 | 0.753 | 3.47× | 1.081 | 4.98× | ok |
| Misc-C++/oopack_v1p8 | 0.059 | 0.276 | 4.68× | 0.248 | 4.20× | ok |
| Misc-C++/stepanov_container | 0.333 | 1.282 | 3.85× | 1.776 | 5.33× | ok |
| Misc-C++/stepanov_v1p2 | 0.063 | 0.293 | 4.65× | 0.307 | 4.87× | ok |
| PAQ8p | 0.403 | 5.254 | 13.04× | 2.353 | 5.84× | ok |
| Prolangs-C++/life | 0.014 | 0.141 | 10.07× | 0.095 | 6.79× | ok |
| Prolangs-C++/ocean | 0.032 | 0.283 | 8.84× | 0.160 | 5.00× | ok |
| Prolangs-C++/primes | 0.011 | 0.048 | 4.36× | 0.046 | 4.18× | ok |
| Shootout-C++-EH/except | 0.122 | 0.282 | 2.31× | 0.435 | 3.57× | ok |
| Shootout-C++/ackermann | 0.113 | 0.311 | 2.75× | 0.479 | 4.24× | ok |
| Shootout-C++/ary3 | 0.147 | 0.359 | 2.44× | 0.606 | 4.12× | ok |
| Shootout-C++/fibo | 0.141 | 0.326 | 2.31× | 0.355 | 2.52× | ok |
| Shootout-C++/hash | 0.183 | 0.553 | 3.02× | 0.886 | 4.84× | ok |
| Shootout-C++/hash2 | 0.185 | 0.623 | 3.37× | 0.794 | 4.29× | ok |
| Shootout-C++/heapsort | 0.140 | 0.332 | 2.37× | 0.433 | 3.09× | ok |
| Shootout-C++/lists | 0.135 | 0.335 | 2.48× | 0.628 | 4.65× | ok |
| Shootout-C++/lists1 | 0.147 | 0.412 | 2.80× | 0.505 | 3.44× | ok |
| Shootout-C++/matrix | 0.121 | 0.306 | 2.53× | 0.484 | 4.00× | ok |
| Shootout-C++/methcall | 0.116 | 0.274 | 2.36× | 0.375 | 3.23× | ok |
| Shootout-C++/moments | 0.169 | 0.461 | 2.73× | 0.566 | 3.35× | ok |
| Shootout-C++/random | 0.140 | 0.309 | 2.21× | 0.446 | 3.19× | ok |
| Shootout-C++/sieve | 0.150 | 0.370 | 2.47× | 0.518 | 3.45× | ok |
| SmallPT | 0.058 | 0.408 | 7.03× | 0.266 | 4.59× | ok |
| Stanford/Bubblesort | 0.017 | 0.076 | 4.47× | 0.068 | 4.00× | ok |
| Stanford/FloatMM | 0.019 | 0.088 | 4.63× | 0.094 | 4.95× | ok |
| Stanford/Puzzle | 0.032 | 0.171 | 5.34× | 0.174 | 5.44× | ok |
| Stanford/Treesort | 0.022 | 0.119 | 5.41× | 0.076 | 3.45× | ok |
| bg/binarytrees/2 | 0.116 | 0.604 | 5.21× | 0.381 | 3.28× | ok |
| bg/fannkuchredux/3 | 0.060 | 0.175 | 2.92× | 0.181 | 3.02× | ok |
| bg/fasta/1 | 0.091 | 0.230 | 2.53× | 0.291 | 3.20× | ok |
| bg/fasta/2 | 0.092 | 0.240 | 2.61× | 0.292 | 3.17× | ok |
| bg/fasta/3 | 0.137 | 0.336 | 2.45× | 0.466 | 3.40× | ok |
| bg/fasta/4 | 0.126 | 0.280 | 2.22× | 0.379 | 3.01× | ok |
| bg/fasta/6 | 0.234 | 0.687 | 2.94× | 0.868 | 3.71× | ok |
| bg/mandelbrot/0 | 0.265 | 0.964 | 3.64× | 1.071 | 4.04× | ok |
| bg/mandelbrot/2 | 0.145 | 0.387 | 2.67× | 0.526 | 3.63× | ok |
| bg/mandelbrot/3 | 0.152 | 0.368 | 2.42× | 0.485 | 3.19× | ok |
| bg/mandelbrot/5 | 0.072 | 0.219 | 3.04× | 0.251 | 3.49× | ok |
| bg/mandelbrot/7 | 0.087 | 0.281 | 3.23× | 0.282 | 3.24× | ok |
| bg/mandelbrot/9 | 0.080 | 0.264 | 3.30× | 0.281 | 3.51× | ok |
| bg/nbody/1 | 0.062 | 0.226 | 3.65× | 0.253 | 4.08× | ok |
| bg/nbody/2 | 0.064 | 0.189 | 2.95× | 0.269 | 4.20× | ok |
| bg/nbody/3 | 0.048 | 0.182 | 3.79× | 0.214 | 4.46× | ok |
| bg/nbody/6 | 0.068 | 0.221 | 3.25× | 0.312 | 4.59× | ok |
| bg/pidigits/4 | 0.235 | 0.586 | 2.49× | 0.765 | 3.26× | ok |
| bg/pidigits/5 | 0.153 | 0.325 | 2.12× | 0.425 | 2.78× | ok |
| bg/revcomp/1 | 0.182 | 0.389 | 2.14× | 0.472 | 2.59× | ok |
| bg/revcomp/5 | 0.152 | 0.333 | 2.19× | 0.564 | 3.71× | ok |
| bg/spectralnorm/1 | 0.183 | 0.515 | 2.81× | 0.880 | 4.81× | ok |
| box2d | 3.145 | 11.604 | 3.69× | 12.475 | 3.97× | ok |
| fmt | 1.305 | 7.652 | 5.86× | 5.557 | 4.26× | ok |
| hexxagon | 0.544 | 1.500 | 2.76× | 1.881 | 3.46× | ok |
| lambda | 0.179 | 1.433 | 8.01× | 0.889 | 4.97× | ok |
| minisat | 0.203 | 1.601 | 7.89× | 1.053 | 5.19× | ok |
| nlohmann-json | 1.099 | 5.030 | 4.58× | 5.231 | 4.76× | ok |
| pugixml | 0.900 | 6.752 | 7.50× | 5.755 | 6.39× | ok |
| pugixml-tests | 8.093 | 51.666 | 6.38× | 40.114 | 4.96× | ok |
| rapidjson | 0.363 | 1.842 | 5.07× | 1.212 | 3.34× | ok |
| re2 | 4.941 | 25.627 | 5.19× | 16.518 | 3.34× | ok |
| re2-test-re2 | 9.621 | 40.623 | 4.22× | 37.617 | 3.91× | ok |
| re2-test-search | 8.997 | 36.341 | 4.04× | 36.096 | 4.01× | ok |
| tramp3d-v4 | 3.159 | 27.883 | 8.83× | 19.653 | 6.22× | ok |

### Frontend only: -fsyntax-only

| Program | cppgm (s) | GCC (s) | Speed vs GCC ↑ | Clang (s) | Speed vs Clang ↑ | Status |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Adobe-C++/functionobjects | 0.108 | 0.230 | 2.13× | 0.305 | 2.82× | ok |
| Adobe-C++/loop_unroll | 0.060 | 0.168 | 2.80× | 0.208 | 3.47× | ok |
| Adobe-C++/simple_types_constant_folding | 0.074 | 0.189 | 2.55× | 0.224 | 3.03× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.058 | 0.157 | 2.71× | 0.199 | 3.43× | ok |
| Adobe-C++/stepanov_abstraction | 0.062 | 0.106 | 1.71× | 0.233 | 3.76× | ok |
| Adobe-C++/stepanov_vector | 0.094 | 0.207 | 2.20× | 0.343 | 3.65× | ok |
| Bullet | 7.022 | 18.148 | 2.58× | 24.441 | 3.48× | ok |
| CLAMR | 3.372 | 8.081 | 2.40× | 11.082 | 3.29× | ok |
| CoyoteBench/almabench | 0.048 | 0.110 | 2.29× | 0.138 | 2.88× | ok |
| CoyoteBench/fftbench | 0.172 | 0.336 | 1.95× | 0.504 | 2.93× | ok |
| CoyoteBench/huffbench | 0.045 | 0.090 | 2.00× | 0.129 | 2.87× | ok |
| CoyoteBench/lpbench | 0.046 | 0.119 | 2.59× | 0.127 | 2.76× | ok |
| DOE/HACCKernels | 0.167 | 0.345 | 2.07× | 0.509 | 3.05× | ok |
| DOE/HPCCG | 1.267 | 2.156 | 1.70× | 4.322 | 3.41× | ok |
| DOE/PENNANT | 2.320 | 4.917 | 2.12× | 6.407 | 2.76× | ok |
| DOE/miniFE | 0.996 | 2.256 | 2.27× | 2.917 | 2.93× | ok |
| Misc-C++-EH/spirit | 0.498 | 1.355 | 2.72× | 2.328 | 4.67× | ok |
| Misc-C++-Large/ray | 0.151 | 0.367 | 2.43× | 0.668 | 4.42× | ok |
| Misc-C++-Large/sphereflake | 0.158 | 0.286 | 1.81× | 0.480 | 3.04× | ok |
| Misc-C++/bigfib | 0.167 | 0.363 | 2.17× | 0.766 | 4.59× | ok |
| Misc-C++/oopack_v1p8 | 0.059 | 0.125 | 2.12× | 0.138 | 2.34× | ok |
| Misc-C++/stepanov_container | 0.238 | 0.513 | 2.16× | 0.816 | 3.43× | ok |
| Misc-C++/stepanov_v1p2 | 0.044 | 0.097 | 2.20× | 0.141 | 3.20× | ok |
| PAQ8p | 0.070 | 0.179 | 2.56× | 0.222 | 3.17× | ok |
| Prolangs-C++/life | 0.005 | 0.013 | — | 0.028 | — | ok |
| Prolangs-C++/ocean | 0.015 | 0.037 | 2.47× | 0.046 | 3.07× | ok |
| Prolangs-C++/primes | 0.009 | 0.024 | — | 0.032 | — | ok |
| Shootout-C++-EH/except | 0.119 | 0.238 | 2.00× | 0.400 | 3.36× | ok |
| Shootout-C++/ackermann | 0.140 | 0.257 | 1.84× | 0.347 | 2.48× | ok |
| Shootout-C++/ary3 | 0.166 | 0.265 | 1.60× | 0.468 | 2.82× | ok |
| Shootout-C++/fibo | 0.124 | 0.235 | 1.90× | 0.335 | 2.70× | ok |
| Shootout-C++/hash | 0.156 | 0.314 | 2.01× | 0.469 | 3.01× | ok |
| Shootout-C++/hash2 | 0.151 | 0.338 | 2.24× | 0.480 | 3.18× | ok |
| Shootout-C++/heapsort | 0.138 | 0.325 | 2.36× | 0.443 | 3.21× | ok |
| Shootout-C++/lists | 0.155 | 0.255 | 1.65× | 0.386 | 2.49× | ok |
| Shootout-C++/lists1 | 0.132 | 0.293 | 2.22× | 0.408 | 3.09× | ok |
| Shootout-C++/matrix | 0.109 | 0.236 | 2.17× | 0.349 | 3.20× | ok |
| Shootout-C++/methcall | 0.108 | 0.232 | 2.15× | 0.337 | 3.12× | ok |
| Shootout-C++/moments | 0.149 | 0.309 | 2.07× | 0.630 | 4.23× | ok |
| Shootout-C++/random | 0.137 | 0.280 | 2.04× | 0.423 | 3.09× | ok |
| Shootout-C++/sieve | 0.132 | 0.264 | 2.00× | 0.433 | 3.28× | ok |
| SmallPT | 0.056 | 0.087 | 1.55× | 0.139 | 2.48× | ok |
| Stanford/Bubblesort | 0.014 | 0.036 | 2.57× | 0.044 | 3.14× | ok |
| Stanford/FloatMM | 0.015 | 0.037 | 2.47× | 0.044 | 2.93× | ok |
| Stanford/Puzzle | 0.015 | 0.037 | 2.47× | 0.048 | 3.20× | ok |
| Stanford/Treesort | 0.015 | 0.037 | 2.47× | 0.047 | 3.13× | ok |
| bg/binarytrees/2 | 0.110 | 0.243 | 2.21× | 0.353 | 3.21× | ok |
| bg/fannkuchredux/3 | 0.054 | 0.098 | 1.81× | 0.140 | 2.59× | ok |
| bg/fasta/1 | 0.083 | 0.148 | 1.78× | 0.220 | 2.65× | ok |
| bg/fasta/2 | 0.085 | 0.154 | 1.81× | 0.218 | 2.56× | ok |
| bg/fasta/3 | 0.134 | 0.263 | 1.96× | 0.406 | 3.03× | ok |
| bg/fasta/4 | 0.120 | 0.232 | 1.93× | 0.320 | 2.67× | ok |
| bg/fasta/6 | 0.198 | 0.415 | 2.10× | 0.726 | 3.67× | ok |
| bg/mandelbrot/0 | 0.216 | 0.502 | 2.32× | 0.700 | 3.24× | ok |
| bg/mandelbrot/2 | 0.134 | 0.341 | 2.54× | 0.453 | 3.38× | ok |
| bg/mandelbrot/3 | 0.146 | 0.304 | 2.08× | 0.460 | 3.15× | ok |
| bg/mandelbrot/5 | 0.064 | 0.137 | 2.14× | 0.200 | 3.12× | ok |
| bg/mandelbrot/7 | 0.070 | 0.143 | 2.04× | 0.206 | 2.94× | ok |
| bg/mandelbrot/9 | 0.064 | 0.125 | 1.95× | 0.189 | 2.95× | ok |
| bg/nbody/1 | 0.043 | 0.092 | 2.14× | 0.130 | 3.02× | ok |
| bg/nbody/2 | 0.043 | 0.083 | 1.93× | 0.131 | 3.05× | ok |
| bg/nbody/3 | 0.043 | 0.088 | 2.05× | 0.126 | 2.93× | ok |
| bg/nbody/6 | 0.044 | 0.086 | 1.95× | 0.134 | 3.05× | ok |
| bg/pidigits/4 | 0.224 | 0.422 | 1.88× | 0.705 | 3.15× | ok |
| bg/pidigits/5 | 0.115 | 0.273 | 2.37× | 0.380 | 3.30× | ok |
| bg/revcomp/1 | 0.125 | 0.300 | 2.40× | 0.460 | 3.68× | ok |
| bg/revcomp/5 | 0.126 | 0.256 | 2.03× | 0.385 | 3.06× | ok |
| bg/spectralnorm/1 | 0.215 | 0.355 | 1.65× | 0.518 | 2.41× | ok |
| box2d | 2.437 | 4.933 | 2.02× | 6.994 | 2.87× | ok |
| fmt | 0.741 | 1.644 | 2.22× | 2.418 | 3.26× | ok |
| hexxagon | 0.454 | 1.067 | 2.35× | 1.211 | 2.67× | ok |
| lambda | 0.077 | 0.222 | 2.88× | 0.287 | 3.73× | ok |
| minisat | 0.091 | 0.211 | 2.32× | 0.316 | 3.47× | ok |
| nlohmann-json | 0.545 | 1.370 | 2.51× | 2.413 | 4.43× | ok |
| pugixml | 0.307 | 0.707 | 2.30× | 1.306 | 4.25× | ok |
| pugixml-tests | 5.227 | 11.894 | 2.28× | 18.920 | 3.62× | ok |
| rapidjson | 0.171 | 0.393 | 2.30× | 0.552 | 3.23× | ok |
| re2 | 4.960 | 9.894 | 1.99× | 10.511 | 2.12× | ok |
| re2-test-re2 | 7.446 | 16.486 | 2.21× | 24.478 | 3.29× | ok |
| re2-test-search | 6.913 | 15.763 | 2.28× | 25.512 | 3.69× | ok |
| tramp3d-v4 | 0.614 | 3.513 | 5.72× | 2.653 | 4.32× | ok |


## Toolchains

- **gcc**: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- **clang**: Ubuntu clang version 21.1.8 (6ubuntu1)
- **valgrind**: valgrind-3.26.0

[Compiler build and codegen results](self-build.md) have their own measured revision.
