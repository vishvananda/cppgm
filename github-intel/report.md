# Public benchmarks: Intel (GitHub)

Measured compiler: [`4ce048f93`](https://github.com/vishvananda/cppgm/commit/4ce048f93c9e00461b22ef3942136948da35275e) · [CI run](https://github.com/vishvananda/cppgm/actions/runs/49480305238) · [Raw program results](results.json)

81 of 81 programs built with cppgm and g++ and agreed. Each number is the reference over cppgm, so above 1× means cppgm is smaller or faster.

CPU: Intel(R) Xeon(R) 6975P-C.

| Measure | vs g++ | Programs | vs clang++ | Programs |
| --- | ---: | ---: | ---: | ---: |
| Frontend CPU, `-fsyntax-only` | 2.29× | 74 | 2.97× | 74 |
| Compile CPU, `-O0` | 3.27× | 75 | 3.22× | 75 |
| Compile CPU, `-O3` | 4.23× | 79 | 3.83× | 79 |
| Compile peak RSS, `-O0` | 1.42× | 81 | 2.15× | 81 |
| Compile peak RSS, `-O3` | 1.68× | 81 | 2.25× | 81 |
| Executable size, `-O0` | 0.93× | 81 | 0.87× | 81 |
| Executable size, `-O3` | 0.97× | 81 | 0.93× | 81 |
| Run CPU, `-O0` | 1.11× | 81 | 1.07× | 81 |
| Run CPU, `-O3` | 1.01× | 80 | 1.03× | 80 |
| Run instructions, `-O3` | 1.05× | 43 | - | 0 |

O3 execution uses paired ABBA/BAAB blocks. GCC A/A CPU ratios ranged from 0.887 to 1.094; raw observations and block ratios are retained in the artifact.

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
| Adobe-C++/functionobjects | 0.063 | 0.255 | 4.05× | 0.216 | 3.43× | ok |
| Adobe-C++/loop_unroll | 0.050 | 0.573 | 11.46× | 0.172 | 3.44× | ok |
| Adobe-C++/simple_types_constant_folding | 0.051 | 0.686 | 13.45× | 0.209 | 4.10× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.045 | 0.487 | 10.82× | 0.222 | 4.93× | ok |
| Adobe-C++/stepanov_abstraction | 0.039 | 0.169 | 4.33× | 0.122 | 3.13× | ok |
| Adobe-C++/stepanov_vector | 0.062 | 0.299 | 4.82× | 0.237 | 3.82× | ok |
| Bullet | 4.781 | 17.142 | 3.59× | 14.855 | 3.11× | ok |
| CLAMR | 2.348 | 9.639 | 4.11× | 7.058 | 3.01× | ok |
| CoyoteBench/almabench | 0.025 | 0.066 | 2.64× | 0.078 | 3.12× | ok |
| CoyoteBench/fftbench | 0.101 | 0.246 | 2.44× | 0.303 | 3.00× | ok |
| CoyoteBench/huffbench | 0.030 | 0.064 | 2.13× | 0.086 | 2.87× | ok |
| CoyoteBench/lpbench | 0.026 | 0.070 | 2.69× | 0.075 | 2.88× | ok |
| DOE/HACCKernels | 0.100 | 0.261 | 2.61× | 0.320 | 3.20× | ok |
| DOE/HPCCG | 0.655 | 1.733 | 2.65× | 2.253 | 3.44× | ok |
| DOE/PENNANT | 1.322 | 3.730 | 2.82× | 3.937 | 2.98× | ok |
| DOE/miniFE | 0.597 | 1.916 | 3.21× | 1.967 | 3.29× | ok |
| Misc-C++-EH/spirit | 0.376 | 2.749 | 7.31× | 1.877 | 4.99× | ok |
| Misc-C++-Large/ray | 0.093 | 0.279 | 3.00× | 0.271 | 2.91× | ok |
| Misc-C++-Large/sphereflake | 0.078 | 0.223 | 2.86× | 0.237 | 3.04× | ok |
| Misc-C++/bigfib | 0.106 | 0.338 | 3.19× | 0.329 | 3.10× | ok |
| Misc-C++/oopack_v1p8 | 0.029 | 0.081 | 2.79× | 0.097 | 3.34× | ok |
| Misc-C++/stepanov_container | 0.157 | 0.497 | 3.17× | 0.502 | 3.20× | ok |
| Misc-C++/stepanov_v1p2 | 0.028 | 0.117 | 4.18× | 0.084 | 3.00× | ok |
| PAQ8p | 0.060 | 0.409 | 6.82× | 0.203 | 3.38× | ok |
| Prolangs-C++/life | 0.004 | 0.028 | — | 0.024 | — | ok |
| Prolangs-C++/ocean | 0.010 | 0.063 | 6.30× | 0.046 | 4.60× | ok |
| Prolangs-C++/primes | 0.005 | 0.022 | — | 0.025 | — | ok |
| Shootout-C++-EH/except | 0.062 | 0.144 | 2.32× | 0.194 | 3.13× | ok |
| Shootout-C++/ackermann | 0.071 | 0.162 | 2.28× | 0.238 | 3.35× | ok |
| Shootout-C++/ary3 | 0.071 | 0.181 | 2.55× | 0.215 | 3.03× | ok |
| Shootout-C++/fibo | 0.068 | 0.159 | 2.34× | 0.223 | 3.28× | ok |
| Shootout-C++/hash | 0.090 | 0.290 | 3.22× | 0.279 | 3.10× | ok |
| Shootout-C++/hash2 | 0.108 | 0.304 | 2.81× | 0.305 | 2.82× | ok |
| Shootout-C++/heapsort | 0.074 | 0.167 | 2.26× | 0.223 | 3.01× | ok |
| Shootout-C++/lists | 0.086 | 0.234 | 2.72× | 0.219 | 2.55× | ok |
| Shootout-C++/lists1 | 0.082 | 0.212 | 2.59× | 0.261 | 3.18× | ok |
| Shootout-C++/matrix | 0.058 | 0.140 | 2.41× | 0.185 | 3.19× | ok |
| Shootout-C++/methcall | 0.063 | 0.148 | 2.35× | 0.241 | 3.83× | ok |
| Shootout-C++/moments | 0.085 | 0.230 | 2.71× | 0.310 | 3.65× | ok |
| Shootout-C++/random | 0.075 | 0.165 | 2.20× | 0.225 | 3.00× | ok |
| Shootout-C++/sieve | 0.078 | 0.215 | 2.76× | 0.244 | 3.13× | ok |
| SmallPT | 0.027 | 0.077 | 2.85× | 0.076 | 2.81× | ok |
| Stanford/Bubblesort | 0.008 | 0.024 | — | 0.028 | — | ok |
| Stanford/FloatMM | 0.008 | 0.025 | — | 0.029 | — | ok |
| Stanford/Puzzle | 0.009 | 0.031 | — | 0.030 | — | ok |
| Stanford/Treesort | 0.008 | 0.026 | — | 0.029 | — | ok |
| bg/binarytrees/2 | 0.061 | 0.146 | 2.39× | 0.200 | 3.28× | ok |
| bg/fannkuchredux/3 | 0.032 | 0.070 | 2.19× | 0.075 | 2.34× | ok |
| bg/fasta/1 | 0.045 | 0.112 | 2.49× | 0.132 | 2.93× | ok |
| bg/fasta/2 | 0.046 | 0.113 | 2.46× | 0.123 | 2.67× | ok |
| bg/fasta/3 | 0.083 | 0.179 | 2.16× | 0.215 | 2.59× | ok |
| bg/fasta/4 | 0.066 | 0.160 | 2.42× | 0.173 | 2.62× | ok |
| bg/fasta/6 | 0.120 | 0.353 | 2.94× | 0.414 | 3.45× | ok |
| bg/mandelbrot/0 | 0.131 | 0.406 | 3.10× | 0.396 | 3.02× | ok |
| bg/mandelbrot/2 | 0.091 | 0.194 | 2.13× | 0.247 | 2.71× | ok |
| bg/mandelbrot/3 | 0.086 | 0.187 | 2.17× | 0.252 | 2.93× | ok |
| bg/mandelbrot/5 | 0.039 | 0.101 | 2.59× | 0.124 | 3.18× | ok |
| bg/mandelbrot/7 | 0.047 | 0.111 | 2.36× | 0.126 | 2.68× | ok |
| bg/mandelbrot/9 | 0.040 | 0.108 | 2.70× | 0.121 | 3.02× | ok |
| bg/nbody/1 | 0.027 | 0.095 | 3.52× | 0.077 | 2.85× | ok |
| bg/nbody/2 | 0.025 | 0.062 | 2.48× | 0.074 | 2.96× | ok |
| bg/nbody/3 | 0.024 | 0.061 | 2.54× | 0.072 | 3.00× | ok |
| bg/nbody/6 | 0.027 | 0.090 | 3.33× | 0.083 | 3.07× | ok |
| bg/pidigits/4 | 0.108 | 0.283 | 2.62× | 0.360 | 3.33× | ok |
| bg/pidigits/5 | 0.068 | 0.161 | 2.37× | 0.211 | 3.10× | ok |
| bg/revcomp/1 | 0.088 | 0.205 | 2.33× | 0.221 | 2.51× | ok |
| bg/revcomp/5 | 0.072 | 0.187 | 2.60× | 0.250 | 3.47× | ok |
| bg/spectralnorm/1 | 0.102 | 0.246 | 2.41× | 0.360 | 3.53× | ok |
| box2d | 1.354 | 4.045 | 2.99× | 3.477 | 2.57× | ok |
| fmt | 0.436 | 2.248 | 5.16× | 2.021 | 4.64× | ok |
| hexxagon | 0.230 | 0.602 | 2.62× | 0.785 | 3.41× | ok |
| lambda | 0.050 | 0.297 | 5.94× | 0.205 | 4.10× | ok |
| minisat | 0.057 | 0.283 | 4.96× | 0.219 | 3.84× | ok |
| nlohmann-json | 0.384 | 1.901 | 4.95× | 1.793 | 4.67× | ok |
| pugixml | 0.264 | 1.254 | 4.75× | 0.961 | 3.64× | ok |
| pugixml-tests | 3.002 | 14.634 | 4.87× | 12.611 | 4.20× | ok |
| rapidjson | 0.115 | 0.477 | 4.15× | 0.381 | 3.31× | ok |
| re2 | 2.741 | 10.839 | 3.95× | 6.724 | 2.45× | ok |
| re2-test-re2 | 4.467 | 14.618 | 3.27× | 15.070 | 3.37× | ok |
| re2-test-search | 4.359 | 14.067 | 3.23× | 14.709 | 3.37× | ok |
| tramp3d-v4 | 0.710 | 7.576 | 10.67× | 2.574 | 3.63× | ok |

### O3 compilation

| Program | cppgm (s) | GCC (s) | Speed vs GCC ↑ | Clang (s) | Speed vs Clang ↑ | Status |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Adobe-C++/functionobjects | 0.108 | 0.801 | 7.42× | 0.482 | 4.46× | ok |
| Adobe-C++/loop_unroll | 0.442 | 5.281 | 11.95× | 3.981 | 9.01× | ok |
| Adobe-C++/simple_types_constant_folding | 0.252 | 2.934 | 11.64× | 2.637 | 10.46× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.249 | 2.154 | 8.65× | 1.762 | 7.08× | ok |
| Adobe-C++/stepanov_abstraction | 0.092 | 1.092 | 11.87× | 0.454 | 4.93× | ok |
| Adobe-C++/stepanov_vector | 0.114 | 1.183 | 10.38× | 0.633 | 5.55× | ok |
| Bullet | 6.109 | 35.818 | 5.86× | 26.523 | 4.34× | ok |
| CLAMR | 4.046 | 22.440 | 5.55× | 18.129 | 4.48× | ok |
| CoyoteBench/almabench | 0.031 | 0.148 | 4.77× | 0.109 | 3.52× | ok |
| CoyoteBench/fftbench | 0.129 | 0.407 | 3.16× | 0.415 | 3.22× | ok |
| CoyoteBench/huffbench | 0.041 | 0.200 | 4.88× | 0.140 | 3.41× | ok |
| CoyoteBench/lpbench | 0.035 | 0.170 | 4.86× | 0.181 | 5.17× | ok |
| DOE/HACCKernels | 0.110 | 0.352 | 3.20× | 0.374 | 3.40× | ok |
| DOE/HPCCG | 0.702 | 2.550 | 3.63× | 2.616 | 3.73× | ok |
| DOE/PENNANT | 1.712 | 5.871 | 3.43× | 5.671 | 3.31× | ok |
| DOE/miniFE | 0.832 | 4.076 | 4.90× | 3.567 | 4.29× | ok |
| Misc-C++-EH/spirit | 0.689 | 3.266 | 4.74× | 3.513 | 5.10× | ok |
| Misc-C++-Large/ray | 0.099 | 0.479 | 4.84× | 0.327 | 3.30× | ok |
| Misc-C++-Large/sphereflake | 0.096 | 0.686 | 7.15× | 0.343 | 3.57× | ok |
| Misc-C++/bigfib | 0.134 | 0.495 | 3.69× | 0.441 | 3.29× | ok |
| Misc-C++/oopack_v1p8 | 0.036 | 0.163 | 4.53× | 0.169 | 4.69× | ok |
| Misc-C++/stepanov_container | 0.214 | 0.891 | 4.16× | 0.780 | 3.64× | ok |
| Misc-C++/stepanov_v1p2 | 0.038 | 0.195 | 5.13× | 0.167 | 4.39× | ok |
| PAQ8p | 0.297 | 3.505 | 11.80× | 1.494 | 5.03× | ok |
| Prolangs-C++/life | 0.009 | 0.093 | — | 0.061 | — | ok |
| Prolangs-C++/ocean | 0.022 | 0.205 | 9.32× | 0.120 | 5.45× | ok |
| Prolangs-C++/primes | 0.008 | 0.035 | — | 0.037 | — | ok |
| Shootout-C++-EH/except | 0.065 | 0.172 | 2.65× | 0.208 | 3.20× | ok |
| Shootout-C++/ackermann | 0.076 | 0.202 | 2.66× | 0.238 | 3.13× | ok |
| Shootout-C++/ary3 | 0.074 | 0.218 | 2.95× | 0.290 | 3.92× | ok |
| Shootout-C++/fibo | 0.075 | 0.200 | 2.67× | 0.235 | 3.13× | ok |
| Shootout-C++/hash | 0.107 | 0.342 | 3.20× | 0.368 | 3.44× | ok |
| Shootout-C++/hash2 | 0.132 | 0.445 | 3.37× | 0.442 | 3.35× | ok |
| Shootout-C++/heapsort | 0.079 | 0.202 | 2.56× | 0.239 | 3.03× | ok |
| Shootout-C++/lists | 0.093 | 0.257 | 2.76× | 0.246 | 2.65× | ok |
| Shootout-C++/lists1 | 0.090 | 0.254 | 2.82× | 0.294 | 3.27× | ok |
| Shootout-C++/matrix | 0.069 | 0.191 | 2.77× | 0.276 | 4.00× | ok |
| Shootout-C++/methcall | 0.081 | 0.181 | 2.23× | 0.201 | 2.48× | ok |
| Shootout-C++/moments | 0.096 | 0.315 | 3.28× | 0.308 | 3.21× | ok |
| Shootout-C++/random | 0.080 | 0.191 | 2.39× | 0.238 | 2.97× | ok |
| Shootout-C++/sieve | 0.087 | 0.237 | 2.72× | 0.316 | 3.63× | ok |
| SmallPT | 0.037 | 0.281 | 7.59× | 0.162 | 4.38× | ok |
| Stanford/Bubblesort | 0.010 | 0.048 | 4.80× | 0.042 | 4.20× | ok |
| Stanford/FloatMM | 0.012 | 0.057 | 4.75× | 0.066 | 5.50× | ok |
| Stanford/Puzzle | 0.021 | 0.113 | 5.38× | 0.109 | 5.19× | ok |
| Stanford/Treesort | 0.014 | 0.078 | 5.57× | 0.050 | 3.57× | ok |
| bg/binarytrees/2 | 0.068 | 0.396 | 5.82× | 0.219 | 3.22× | ok |
| bg/fannkuchredux/3 | 0.035 | 0.120 | 3.43× | 0.106 | 3.03× | ok |
| bg/fasta/1 | 0.058 | 0.149 | 2.57× | 0.172 | 2.97× | ok |
| bg/fasta/2 | 0.054 | 0.151 | 2.80× | 0.160 | 2.96× | ok |
| bg/fasta/3 | 0.081 | 0.223 | 2.75× | 0.267 | 3.30× | ok |
| bg/fasta/4 | 0.085 | 0.176 | 2.07× | 0.205 | 2.41× | ok |
| bg/fasta/6 | 0.125 | 0.395 | 3.16× | 0.517 | 4.14× | ok |
| bg/mandelbrot/0 | 0.167 | 0.580 | 3.47× | 0.644 | 3.86× | ok |
| bg/mandelbrot/2 | 0.091 | 0.237 | 2.60× | 0.278 | 3.05× | ok |
| bg/mandelbrot/3 | 0.089 | 0.229 | 2.57× | 0.302 | 3.39× | ok |
| bg/mandelbrot/5 | 0.045 | 0.132 | 2.93× | 0.138 | 3.07× | ok |
| bg/mandelbrot/7 | 0.055 | 0.176 | 3.20× | 0.162 | 2.95× | ok |
| bg/mandelbrot/9 | 0.052 | 0.177 | 3.40× | 0.150 | 2.88× | ok |
| bg/nbody/1 | 0.041 | 0.154 | 3.76× | 0.169 | 4.12× | ok |
| bg/nbody/2 | 0.031 | 0.117 | 3.77× | 0.117 | 3.77× | ok |
| bg/nbody/3 | 0.030 | 0.111 | 3.70× | 0.105 | 3.50× | ok |
| bg/nbody/6 | 0.040 | 0.147 | 3.67× | 0.163 | 4.08× | ok |
| bg/pidigits/4 | 0.114 | 0.323 | 2.83× | 0.389 | 3.41× | ok |
| bg/pidigits/5 | 0.071 | 0.191 | 2.69× | 0.232 | 3.27× | ok |
| bg/revcomp/1 | 0.092 | 0.239 | 2.60× | 0.287 | 3.12× | ok |
| bg/revcomp/5 | 0.087 | 0.225 | 2.59× | 0.289 | 3.32× | ok |
| bg/spectralnorm/1 | 0.111 | 0.323 | 2.91× | 0.394 | 3.55× | ok |
| box2d | 1.707 | 7.316 | 4.29× | 5.881 | 3.45× | ok |
| fmt | 0.873 | 4.989 | 5.71× | 4.107 | 4.70× | ok |
| hexxagon | 0.269 | 1.038 | 3.86× | 1.042 | 3.87× | ok |
| lambda | 0.120 | 1.110 | 9.25× | 0.556 | 4.63× | ok |
| minisat | 0.141 | 0.981 | 6.96× | 0.617 | 4.38× | ok |
| nlohmann-json | 0.808 | 3.222 | 3.99× | 3.011 | 3.73× | ok |
| pugixml | 0.664 | 5.252 | 7.91× | 3.735 | 5.62× | ok |
| pugixml-tests | 4.729 | 33.644 | 7.11× | 24.929 | 5.27× | ok |
| rapidjson | 0.223 | 1.197 | 5.37× | 0.684 | 3.07× | ok |
| re2 | 2.930 | 18.554 | 6.33× | 10.017 | 3.42× | ok |
| re2-test-re2 | 5.637 | 26.212 | 4.65× | 21.525 | 3.82× | ok |
| re2-test-search | 5.569 | 23.348 | 4.19× | 20.846 | 3.74× | ok |
| tramp3d-v4 | 3.400 | 17.042 | 5.01× | 14.151 | 4.16× | ok |

### Frontend only: -fsyntax-only

| Program | cppgm (s) | GCC (s) | Speed vs GCC ↑ | Clang (s) | Speed vs Clang ↑ | Status |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Adobe-C++/functionobjects | 0.058 | 0.141 | 2.43× | 0.183 | 3.16× | ok |
| Adobe-C++/loop_unroll | 0.035 | 0.100 | 2.86× | 0.100 | 2.86× | ok |
| Adobe-C++/simple_types_constant_folding | 0.035 | 0.100 | 2.86× | 0.107 | 3.06× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.033 | 0.090 | 2.73× | 0.116 | 3.52× | ok |
| Adobe-C++/stepanov_abstraction | 0.034 | 0.066 | 1.94× | 0.085 | 2.50× | ok |
| Adobe-C++/stepanov_vector | 0.054 | 0.134 | 2.48× | 0.190 | 3.52× | ok |
| Bullet | 4.265 | 11.161 | 2.62× | 12.245 | 2.87× | ok |
| CLAMR | 1.924 | 5.282 | 2.75× | 5.717 | 2.97× | ok |
| CoyoteBench/almabench | 0.025 | 0.053 | 2.12× | 0.082 | 3.28× | ok |
| CoyoteBench/fftbench | 0.096 | 0.219 | 2.28× | 0.280 | 2.92× | ok |
| CoyoteBench/huffbench | 0.030 | 0.054 | 1.80× | 0.083 | 2.77× | ok |
| CoyoteBench/lpbench | 0.026 | 0.056 | 2.15× | 0.072 | 2.77× | ok |
| DOE/HACCKernels | 0.098 | 0.229 | 2.34× | 0.285 | 2.91× | ok |
| DOE/HPCCG | 0.661 | 1.345 | 2.03× | 2.102 | 3.18× | ok |
| DOE/PENNANT | 1.294 | 2.787 | 2.15× | 3.622 | 2.80× | ok |
| DOE/miniFE | 0.542 | 1.228 | 2.27× | 1.680 | 3.10× | ok |
| Misc-C++-EH/spirit | 0.287 | 0.963 | 3.36× | 1.255 | 4.37× | ok |
| Misc-C++-Large/ray | 0.091 | 0.231 | 2.54× | 0.247 | 2.71× | ok |
| Misc-C++-Large/sphereflake | 0.077 | 0.193 | 2.51× | 0.222 | 2.88× | ok |
| Misc-C++/bigfib | 0.096 | 0.223 | 2.32× | 0.287 | 2.99× | ok |
| Misc-C++/oopack_v1p8 | 0.027 | 0.056 | 2.07× | 0.086 | 3.19× | ok |
| Misc-C++/stepanov_container | 0.144 | 0.278 | 1.93× | 0.456 | 3.17× | ok |
| Misc-C++/stepanov_v1p2 | 0.027 | 0.061 | 2.26× | 0.073 | 2.70× | ok |
| PAQ8p | 0.039 | 0.104 | 2.67× | 0.115 | 2.95× | ok |
| Prolangs-C++/life | 0.003 | 0.008 | — | 0.018 | — | ok |
| Prolangs-C++/ocean | 0.009 | 0.021 | — | 0.031 | — | ok |
| Prolangs-C++/primes | 0.005 | 0.015 | — | 0.025 | — | ok |
| Shootout-C++-EH/except | 0.062 | 0.143 | 2.31× | 0.184 | 2.97× | ok |
| Shootout-C++/ackermann | 0.071 | 0.164 | 2.31× | 0.223 | 3.14× | ok |
| Shootout-C++/ary3 | 0.069 | 0.164 | 2.38× | 0.200 | 2.90× | ok |
| Shootout-C++/fibo | 0.068 | 0.161 | 2.37× | 0.227 | 3.34× | ok |
| Shootout-C++/hash | 0.086 | 0.220 | 2.56× | 0.249 | 2.90× | ok |
| Shootout-C++/hash2 | 0.101 | 0.223 | 2.21× | 0.270 | 2.67× | ok |
| Shootout-C++/heapsort | 0.076 | 0.168 | 2.21× | 0.216 | 2.84× | ok |
| Shootout-C++/lists | 0.082 | 0.191 | 2.33× | 0.201 | 2.45× | ok |
| Shootout-C++/lists1 | 0.078 | 0.174 | 2.23× | 0.220 | 2.82× | ok |
| Shootout-C++/matrix | 0.060 | 0.142 | 2.37× | 0.179 | 2.98× | ok |
| Shootout-C++/methcall | 0.065 | 0.146 | 2.25× | 0.230 | 3.54× | ok |
| Shootout-C++/moments | 0.084 | 0.183 | 2.18× | 0.275 | 3.27× | ok |
| Shootout-C++/random | 0.078 | 0.164 | 2.10× | 0.219 | 2.81× | ok |
| Shootout-C++/sieve | 0.077 | 0.177 | 2.30× | 0.225 | 2.92× | ok |
| SmallPT | 0.026 | 0.051 | 1.96× | 0.070 | 2.69× | ok |
| Stanford/Bubblesort | 0.008 | 0.021 | — | 0.029 | — | ok |
| Stanford/FloatMM | 0.009 | 0.020 | — | 0.029 | — | ok |
| Stanford/Puzzle | 0.009 | 0.022 | — | 0.030 | — | ok |
| Stanford/Treesort | 0.009 | 0.021 | — | 0.029 | — | ok |
| bg/binarytrees/2 | 0.062 | 0.145 | 2.34× | 0.192 | 3.10× | ok |
| bg/fannkuchredux/3 | 0.032 | 0.062 | 1.94× | 0.073 | 2.28× | ok |
| bg/fasta/1 | 0.045 | 0.089 | 1.98× | 0.122 | 2.71× | ok |
| bg/fasta/2 | 0.045 | 0.091 | 2.02× | 0.113 | 2.51× | ok |
| bg/fasta/3 | 0.084 | 0.169 | 2.01× | 0.226 | 2.69× | ok |
| bg/fasta/4 | 0.068 | 0.140 | 2.06× | 0.166 | 2.44× | ok |
| bg/fasta/6 | 0.113 | 0.254 | 2.25× | 0.365 | 3.23× | ok |
| bg/mandelbrot/0 | 0.123 | 0.281 | 2.28× | 0.352 | 2.86× | ok |
| bg/mandelbrot/2 | 0.091 | 0.177 | 1.95× | 0.233 | 2.56× | ok |
| bg/mandelbrot/3 | 0.088 | 0.178 | 2.02× | 0.250 | 2.84× | ok |
| bg/mandelbrot/5 | 0.039 | 0.083 | 2.13× | 0.121 | 3.10× | ok |
| bg/mandelbrot/7 | 0.047 | 0.083 | 1.77× | 0.114 | 2.43× | ok |
| bg/mandelbrot/9 | 0.039 | 0.078 | 2.00× | 0.127 | 3.26× | ok |
| bg/nbody/1 | 0.027 | 0.056 | 2.07× | 0.067 | 2.48× | ok |
| bg/nbody/2 | 0.025 | 0.051 | 2.04× | 0.070 | 2.80× | ok |
| bg/nbody/3 | 0.025 | 0.049 | 1.96× | 0.072 | 2.88× | ok |
| bg/nbody/6 | 0.026 | 0.052 | 2.00× | 0.072 | 2.77× | ok |
| bg/pidigits/4 | 0.109 | 0.256 | 2.35× | 0.348 | 3.19× | ok |
| bg/pidigits/5 | 0.069 | 0.157 | 2.28× | 0.199 | 2.88× | ok |
| bg/revcomp/1 | 0.079 | 0.163 | 2.06× | 0.212 | 2.68× | ok |
| bg/revcomp/5 | 0.072 | 0.151 | 2.10× | 0.227 | 3.15× | ok |
| bg/spectralnorm/1 | 0.111 | 0.240 | 2.16× | 0.327 | 2.95× | ok |
| box2d | 1.326 | 2.692 | 2.03× | 3.081 | 2.32× | ok |
| fmt | 0.407 | 0.953 | 2.34× | 1.518 | 3.73× | ok |
| hexxagon | 0.236 | 0.552 | 2.34× | 0.755 | 3.20× | ok |
| lambda | 0.039 | 0.115 | 2.95× | 0.151 | 3.87× | ok |
| minisat | 0.048 | 0.127 | 2.65× | 0.156 | 3.25× | ok |
| nlohmann-json | 0.302 | 0.839 | 2.78× | 1.340 | 4.44× | ok |
| pugixml | 0.202 | 0.466 | 2.31× | 0.705 | 3.49× | ok |
| pugixml-tests | 2.870 | 7.178 | 2.50× | 9.119 | 3.18× | ok |
| rapidjson | 0.092 | 0.243 | 2.64× | 0.294 | 3.20× | ok |
| re2 | 2.826 | 6.284 | 2.22× | 5.714 | 2.02× | ok |
| re2-test-re2 | 4.062 | 9.335 | 2.30× | 12.746 | 3.14× | ok |
| re2-test-search | 3.943 | 8.803 | 2.23× | 12.419 | 3.15× | ok |
| tramp3d-v4 | 0.432 | 2.273 | 5.26× | 1.498 | 3.47× | ok |


## Toolchains

- **gcc**: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- **clang**: Ubuntu clang version 21.1.8 (6ubuntu1)
- **valgrind**: valgrind-3.26.0

[Compiler build and codegen results](self-build.md) have their own measured revision.
