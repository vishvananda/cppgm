# Public benchmarks: Intel (GitHub)

Measured compiler: [`bab034e96`](https://github.com/vishvananda/cppgm/commit/bab034e968160b4c8af39502325881ecbb02c8d7) · [CI run](https://github.com/vishvananda/cppgm/actions/runs/49005890949) · [Raw program results](results.json)

81 of 81 programs built with cppgm and g++ and agreed. Each number is the reference over cppgm, so above 1× means cppgm is smaller or faster.

CPU: Intel(R) Xeon(R) 6975P-C.

| Measure | vs g++ | Programs | vs clang++ | Programs |
| --- | ---: | ---: | ---: | ---: |
| Frontend CPU, `-fsyntax-only` | 2.29× | 74 | 2.92× | 74 |
| Compile CPU, `-O0` | 3.24× | 75 | 3.17× | 75 |
| Compile CPU, `-O3` | 4.37× | 80 | 3.86× | 80 |
| Compile peak RSS, `-O0` | 1.42× | 81 | 2.15× | 81 |
| Compile peak RSS, `-O3` | 1.69× | 81 | 2.26× | 81 |
| Executable size, `-O0` | 0.93× | 81 | 0.87× | 81 |
| Executable size, `-O3` | 0.97× | 81 | 0.93× | 81 |
| Run CPU, `-O0` | 1.12× | 81 | 1.09× | 81 |
| Run CPU, `-O3` | 1.01× | 80 | 1.02× | 80 |
| Run instructions, `-O3` | 1.05× | 43 | - | 0 |

O3 execution uses paired ABBA/BAAB blocks. GCC A/A CPU ratios ranged from 0.869 to 1.019; raw observations and block ratios are retained in the artifact.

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
| Adobe-C++/functionobjects | 0.067 | 0.242 | 3.61× | 0.208 | 3.10× | ok |
| Adobe-C++/loop_unroll | 0.046 | 0.559 | 12.15× | 0.164 | 3.57× | ok |
| Adobe-C++/simple_types_constant_folding | 0.050 | 0.627 | 12.54× | 0.201 | 4.02× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.049 | 0.467 | 9.53× | 0.218 | 4.45× | ok |
| Adobe-C++/stepanov_abstraction | 0.036 | 0.166 | 4.61× | 0.111 | 3.08× | ok |
| Adobe-C++/stepanov_vector | 0.072 | 0.264 | 3.67× | 0.189 | 2.62× | ok |
| Bullet | 4.107 | 15.973 | 3.89× | 15.399 | 3.75× | ok |
| CLAMR | 2.368 | 8.171 | 3.45× | 8.766 | 3.70× | ok |
| CoyoteBench/almabench | 0.030 | 0.072 | 2.40× | 0.080 | 2.67× | ok |
| CoyoteBench/fftbench | 0.098 | 0.245 | 2.50× | 0.303 | 3.09× | ok |
| CoyoteBench/huffbench | 0.024 | 0.068 | 2.83× | 0.086 | 3.58× | ok |
| CoyoteBench/lpbench | 0.026 | 0.070 | 2.69× | 0.076 | 2.92× | ok |
| DOE/HACCKernels | 0.105 | 0.255 | 2.43× | 0.320 | 3.05× | ok |
| DOE/HPCCG | 0.651 | 1.744 | 2.68× | 2.307 | 3.54× | ok |
| DOE/PENNANT | 1.275 | 4.193 | 3.29× | 4.000 | 3.14× | ok |
| DOE/miniFE | 0.574 | 1.923 | 3.35× | 1.812 | 3.16× | ok |
| Misc-C++-EH/spirit | 0.372 | 2.847 | 7.65× | 1.547 | 4.16× | ok |
| Misc-C++-Large/ray | 0.104 | 0.239 | 2.30× | 0.295 | 2.84× | ok |
| Misc-C++-Large/sphereflake | 0.090 | 0.224 | 2.49× | 0.277 | 3.08× | ok |
| Misc-C++/bigfib | 0.109 | 0.353 | 3.24× | 0.359 | 3.29× | ok |
| Misc-C++/oopack_v1p8 | 0.031 | 0.093 | 3.00× | 0.096 | 3.10× | ok |
| Misc-C++/stepanov_container | 0.155 | 0.571 | 3.68× | 0.537 | 3.46× | ok |
| Misc-C++/stepanov_v1p2 | 0.028 | 0.116 | 4.14× | 0.095 | 3.39× | ok |
| PAQ8p | 0.064 | 0.448 | 7.00× | 0.205 | 3.20× | ok |
| Prolangs-C++/life | 0.004 | 0.032 | — | 0.029 | — | ok |
| Prolangs-C++/ocean | 0.011 | 0.058 | 5.27× | 0.048 | 4.36× | ok |
| Prolangs-C++/primes | 0.006 | 0.022 | — | 0.027 | — | ok |
| Shootout-C++-EH/except | 0.063 | 0.146 | 2.32× | 0.199 | 3.16× | ok |
| Shootout-C++/ackermann | 0.073 | 0.162 | 2.22× | 0.230 | 3.15× | ok |
| Shootout-C++/ary3 | 0.071 | 0.183 | 2.58× | 0.284 | 4.00× | ok |
| Shootout-C++/fibo | 0.062 | 0.142 | 2.29× | 0.191 | 3.08× | ok |
| Shootout-C++/hash | 0.094 | 0.261 | 2.78× | 0.282 | 3.00× | ok |
| Shootout-C++/hash2 | 0.109 | 0.308 | 2.83× | 0.311 | 2.85× | ok |
| Shootout-C++/heapsort | 0.076 | 0.170 | 2.24× | 0.227 | 2.99× | ok |
| Shootout-C++/lists | 0.088 | 0.233 | 2.65× | 0.218 | 2.48× | ok |
| Shootout-C++/lists1 | 0.081 | 0.241 | 2.98× | 0.251 | 3.10× | ok |
| Shootout-C++/matrix | 0.066 | 0.152 | 2.30× | 0.232 | 3.52× | ok |
| Shootout-C++/methcall | 0.063 | 0.144 | 2.29× | 0.196 | 3.11× | ok |
| Shootout-C++/moments | 0.107 | 0.253 | 2.36× | 0.245 | 2.29× | ok |
| Shootout-C++/random | 0.079 | 0.169 | 2.14× | 0.232 | 2.94× | ok |
| Shootout-C++/sieve | 0.083 | 0.216 | 2.60× | 0.250 | 3.01× | ok |
| SmallPT | 0.027 | 0.083 | 3.07× | 0.081 | 3.00× | ok |
| Stanford/Bubblesort | 0.009 | 0.026 | — | 0.030 | — | ok |
| Stanford/FloatMM | 0.008 | 0.027 | — | 0.028 | — | ok |
| Stanford/Puzzle | 0.009 | 0.033 | — | 0.031 | — | ok |
| Stanford/Treesort | 0.009 | 0.027 | — | 0.031 | — | ok |
| bg/binarytrees/2 | 0.062 | 0.151 | 2.44× | 0.203 | 3.27× | ok |
| bg/fannkuchredux/3 | 0.032 | 0.067 | 2.09× | 0.082 | 2.56× | ok |
| bg/fasta/1 | 0.051 | 0.121 | 2.37× | 0.133 | 2.61× | ok |
| bg/fasta/2 | 0.047 | 0.117 | 2.49× | 0.123 | 2.62× | ok |
| bg/fasta/3 | 0.078 | 0.179 | 2.29× | 0.206 | 2.64× | ok |
| bg/fasta/4 | 0.069 | 0.145 | 2.10× | 0.174 | 2.52× | ok |
| bg/fasta/6 | 0.120 | 0.334 | 2.78× | 0.399 | 3.33× | ok |
| bg/mandelbrot/0 | 0.141 | 0.453 | 3.21× | 0.402 | 2.85× | ok |
| bg/mandelbrot/2 | 0.082 | 0.200 | 2.44× | 0.253 | 3.09× | ok |
| bg/mandelbrot/3 | 0.087 | 0.208 | 2.39× | 0.282 | 3.24× | ok |
| bg/mandelbrot/5 | 0.048 | 0.106 | 2.21× | 0.115 | 2.40× | ok |
| bg/mandelbrot/7 | 0.051 | 0.117 | 2.29× | 0.119 | 2.33× | ok |
| bg/mandelbrot/9 | 0.037 | 0.108 | 2.92× | 0.112 | 3.03× | ok |
| bg/nbody/1 | 0.027 | 0.096 | 3.56× | 0.079 | 2.93× | ok |
| bg/nbody/2 | 0.024 | 0.064 | 2.67× | 0.072 | 3.00× | ok |
| bg/nbody/3 | 0.025 | 0.063 | 2.52× | 0.070 | 2.80× | ok |
| bg/nbody/6 | 0.027 | 0.088 | 3.26× | 0.087 | 3.22× | ok |
| bg/pidigits/4 | 0.110 | 0.297 | 2.70× | 0.335 | 3.05× | ok |
| bg/pidigits/5 | 0.066 | 0.180 | 2.73× | 0.212 | 3.21× | ok |
| bg/revcomp/1 | 0.078 | 0.223 | 2.86× | 0.227 | 2.91× | ok |
| bg/revcomp/5 | 0.073 | 0.215 | 2.95× | 0.278 | 3.81× | ok |
| bg/spectralnorm/1 | 0.094 | 0.237 | 2.52× | 0.287 | 3.05× | ok |
| box2d | 1.361 | 4.102 | 3.01× | 4.759 | 3.50× | ok |
| fmt | 0.527 | 2.234 | 4.24× | 2.085 | 3.96× | ok |
| hexxagon | 0.217 | 0.621 | 2.86× | 0.710 | 3.27× | ok |
| lambda | 0.046 | 0.270 | 5.87× | 0.188 | 4.09× | ok |
| minisat | 0.053 | 0.269 | 5.08× | 0.217 | 4.09× | ok |
| nlohmann-json | 0.389 | 1.751 | 4.50× | 1.659 | 4.26× | ok |
| pugixml | 0.253 | 1.331 | 5.26× | 0.932 | 3.68× | ok |
| pugixml-tests | 3.305 | 14.804 | 4.48× | 12.343 | 3.73× | ok |
| rapidjson | 0.114 | 0.449 | 3.94× | 0.350 | 3.07× | ok |
| re2 | 2.248 | 10.572 | 4.70× | 6.583 | 2.93× | ok |
| re2-test-re2 | 4.415 | 14.682 | 3.33× | 15.847 | 3.59× | ok |
| re2-test-search | 4.233 | 13.406 | 3.17× | 14.587 | 3.45× | ok |
| tramp3d-v4 | 1.023 | 8.389 | 8.20× | 2.555 | 2.50× | ok |

### O3 compilation

| Program | cppgm (s) | GCC (s) | Speed vs GCC ↑ | Clang (s) | Speed vs Clang ↑ | Status |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Adobe-C++/functionobjects | 0.112 | 0.899 | 8.03× | 0.484 | 4.32× | ok |
| Adobe-C++/loop_unroll | 0.445 | 5.110 | 11.48× | 3.996 | 8.98× | ok |
| Adobe-C++/simple_types_constant_folding | 0.248 | 2.943 | 11.87× | 2.210 | 8.91× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.250 | 2.345 | 9.38× | 1.775 | 7.10× | ok |
| Adobe-C++/stepanov_abstraction | 0.092 | 0.948 | 10.30× | 0.445 | 4.84× | ok |
| Adobe-C++/stepanov_vector | 0.129 | 1.386 | 10.74× | 0.637 | 4.94× | ok |
| Bullet | 5.991 | 38.067 | 6.35× | 26.147 | 4.36× | ok |
| CLAMR | 4.491 | 22.086 | 4.92× | 16.749 | 3.73× | ok |
| CoyoteBench/almabench | 0.030 | 0.168 | 5.60× | 0.111 | 3.70× | ok |
| CoyoteBench/fftbench | 0.118 | 0.401 | 3.40× | 0.417 | 3.53× | ok |
| CoyoteBench/huffbench | 0.035 | 0.196 | 5.60× | 0.143 | 4.09× | ok |
| CoyoteBench/lpbench | 0.035 | 0.170 | 4.86× | 0.203 | 5.80× | ok |
| DOE/HACCKernels | 0.115 | 0.361 | 3.14× | 0.419 | 3.64× | ok |
| DOE/HPCCG | 0.674 | 2.464 | 3.66× | 2.645 | 3.92× | ok |
| DOE/PENNANT | 1.686 | 5.749 | 3.41× | 5.724 | 3.40× | ok |
| DOE/miniFE | 0.793 | 3.849 | 4.85× | 3.053 | 3.85× | ok |
| Misc-C++-EH/spirit | 0.633 | 3.816 | 6.03× | 3.208 | 5.07× | ok |
| Misc-C++-Large/ray | 0.105 | 0.455 | 4.33× | 0.357 | 3.40× | ok |
| Misc-C++-Large/sphereflake | 0.108 | 0.749 | 6.94× | 0.367 | 3.40× | ok |
| Misc-C++/bigfib | 0.137 | 0.514 | 3.75× | 0.486 | 3.55× | ok |
| Misc-C++/oopack_v1p8 | 0.039 | 0.180 | 4.62× | 0.169 | 4.33× | ok |
| Misc-C++/stepanov_container | 0.219 | 0.896 | 4.09× | 0.941 | 4.30× | ok |
| Misc-C++/stepanov_v1p2 | 0.040 | 0.201 | 5.03× | 0.173 | 4.32× | ok |
| PAQ8p | 0.320 | 3.909 | 12.22× | 1.519 | 4.75× | ok |
| Prolangs-C++/life | 0.011 | 0.102 | 9.27× | 0.061 | 5.55× | ok |
| Prolangs-C++/ocean | 0.022 | 0.188 | 8.55× | 0.122 | 5.55× | ok |
| Prolangs-C++/primes | 0.008 | 0.035 | — | 0.039 | — | ok |
| Shootout-C++-EH/except | 0.068 | 0.174 | 2.56× | 0.210 | 3.09× | ok |
| Shootout-C++/ackermann | 0.075 | 0.203 | 2.71× | 0.240 | 3.20× | ok |
| Shootout-C++/ary3 | 0.087 | 0.219 | 2.52× | 0.280 | 3.22× | ok |
| Shootout-C++/fibo | 0.066 | 0.177 | 2.68× | 0.200 | 3.03× | ok |
| Shootout-C++/hash | 0.109 | 0.358 | 3.28× | 0.378 | 3.47× | ok |
| Shootout-C++/hash2 | 0.130 | 0.450 | 3.46× | 0.488 | 3.75× | ok |
| Shootout-C++/heapsort | 0.081 | 0.202 | 2.49× | 0.241 | 2.98× | ok |
| Shootout-C++/lists | 0.089 | 0.267 | 3.00× | 0.253 | 2.84× | ok |
| Shootout-C++/lists1 | 0.092 | 0.256 | 2.78× | 0.289 | 3.14× | ok |
| Shootout-C++/matrix | 0.077 | 0.203 | 2.64× | 0.276 | 3.58× | ok |
| Shootout-C++/methcall | 0.069 | 0.191 | 2.77× | 0.210 | 3.04× | ok |
| Shootout-C++/moments | 0.100 | 0.308 | 3.08× | 0.306 | 3.06× | ok |
| Shootout-C++/random | 0.082 | 0.192 | 2.34× | 0.253 | 3.09× | ok |
| Shootout-C++/sieve | 0.089 | 0.229 | 2.57× | 0.275 | 3.09× | ok |
| SmallPT | 0.039 | 0.283 | 7.26× | 0.152 | 3.90× | ok |
| Stanford/Bubblesort | 0.012 | 0.053 | 4.42× | 0.049 | 4.08× | ok |
| Stanford/FloatMM | 0.012 | 0.061 | 5.08× | 0.065 | 5.42× | ok |
| Stanford/Puzzle | 0.021 | 0.117 | 5.57× | 0.109 | 5.19× | ok |
| Stanford/Treesort | 0.014 | 0.080 | 5.71× | 0.052 | 3.71× | ok |
| bg/binarytrees/2 | 0.068 | 0.400 | 5.88× | 0.218 | 3.21× | ok |
| bg/fannkuchredux/3 | 0.037 | 0.113 | 3.05× | 0.116 | 3.14× | ok |
| bg/fasta/1 | 0.059 | 0.162 | 2.75× | 0.173 | 2.93× | ok |
| bg/fasta/2 | 0.055 | 0.154 | 2.80× | 0.155 | 2.82× | ok |
| bg/fasta/3 | 0.083 | 0.244 | 2.94× | 0.326 | 3.93× | ok |
| bg/fasta/4 | 0.074 | 0.178 | 2.41× | 0.194 | 2.62× | ok |
| bg/fasta/6 | 0.136 | 0.486 | 3.57× | 0.484 | 3.56× | ok |
| bg/mandelbrot/0 | 0.165 | 0.647 | 3.92× | 0.631 | 3.82× | ok |
| bg/mandelbrot/2 | 0.085 | 0.249 | 2.93× | 0.315 | 3.71× | ok |
| bg/mandelbrot/3 | 0.087 | 0.250 | 2.87× | 0.280 | 3.22× | ok |
| bg/mandelbrot/5 | 0.045 | 0.145 | 3.22× | 0.156 | 3.47× | ok |
| bg/mandelbrot/7 | 0.056 | 0.197 | 3.52× | 0.170 | 3.04× | ok |
| bg/mandelbrot/9 | 0.048 | 0.179 | 3.73× | 0.161 | 3.35× | ok |
| bg/nbody/1 | 0.043 | 0.153 | 3.56× | 0.149 | 3.47× | ok |
| bg/nbody/2 | 0.032 | 0.125 | 3.91× | 0.125 | 3.91× | ok |
| bg/nbody/3 | 0.030 | 0.114 | 3.80× | 0.108 | 3.60× | ok |
| bg/nbody/6 | 0.041 | 0.177 | 4.32× | 0.165 | 4.02× | ok |
| bg/pidigits/4 | 0.115 | 0.328 | 2.85× | 0.424 | 3.69× | ok |
| bg/pidigits/5 | 0.074 | 0.189 | 2.55× | 0.235 | 3.18× | ok |
| bg/revcomp/1 | 0.084 | 0.242 | 2.88× | 0.286 | 3.40× | ok |
| bg/revcomp/5 | 0.085 | 0.222 | 2.61× | 0.295 | 3.47× | ok |
| bg/spectralnorm/1 | 0.104 | 0.325 | 3.13× | 0.336 | 3.23× | ok |
| box2d | 1.686 | 7.406 | 4.39× | 6.214 | 3.69× | ok |
| fmt | 0.984 | 5.506 | 5.60× | 3.717 | 3.78× | ok |
| hexxagon | 0.279 | 0.965 | 3.46× | 1.082 | 3.88× | ok |
| lambda | 0.112 | 1.011 | 9.03× | 0.495 | 4.42× | ok |
| minisat | 0.144 | 0.901 | 6.26× | 0.638 | 4.43× | ok |
| nlohmann-json | 0.826 | 3.526 | 4.27× | 2.905 | 3.52× | ok |
| pugixml | 0.670 | 5.503 | 8.21× | 3.911 | 5.84× | ok |
| pugixml-tests | 4.529 | 34.079 | 7.52× | 24.970 | 5.51× | ok |
| rapidjson | 0.239 | 1.141 | 4.77× | 0.665 | 2.78× | ok |
| re2 | 2.810 | 17.953 | 6.39× | 9.772 | 3.48× | ok |
| re2-test-re2 | 5.627 | 25.703 | 4.57× | 21.111 | 3.75× | ok |
| re2-test-search | 5.811 | 23.222 | 4.00× | 20.411 | 3.51× | ok |
| tramp3d-v4 | 2.548 | 20.983 | 8.24× | 13.514 | 5.30× | ok |

### Frontend only: -fsyntax-only

| Program | cppgm (s) | GCC (s) | Speed vs GCC ↑ | Clang (s) | Speed vs Clang ↑ | Status |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Adobe-C++/functionobjects | 0.061 | 0.129 | 2.11× | 0.181 | 2.97× | ok |
| Adobe-C++/loop_unroll | 0.034 | 0.098 | 2.88× | 0.100 | 2.94× | ok |
| Adobe-C++/simple_types_constant_folding | 0.034 | 0.098 | 2.88× | 0.104 | 3.06× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.037 | 0.088 | 2.38× | 0.114 | 3.08× | ok |
| Adobe-C++/stepanov_abstraction | 0.030 | 0.065 | 2.17× | 0.087 | 2.90× | ok |
| Adobe-C++/stepanov_vector | 0.055 | 0.118 | 2.15× | 0.154 | 2.80× | ok |
| Bullet | 3.737 | 9.210 | 2.46× | 12.238 | 3.27× | ok |
| CLAMR | 2.059 | 4.339 | 2.11× | 6.945 | 3.37× | ok |
| CoyoteBench/almabench | 0.030 | 0.062 | 2.07× | 0.073 | 2.43× | ok |
| CoyoteBench/fftbench | 0.096 | 0.216 | 2.25× | 0.281 | 2.93× | ok |
| CoyoteBench/huffbench | 0.024 | 0.058 | 2.42× | 0.082 | 3.42× | ok |
| CoyoteBench/lpbench | 0.026 | 0.056 | 2.15× | 0.070 | 2.69× | ok |
| DOE/HACCKernels | 0.102 | 0.227 | 2.23× | 0.298 | 2.92× | ok |
| DOE/HPCCG | 0.617 | 1.528 | 2.48× | 2.066 | 3.35× | ok |
| DOE/PENNANT | 1.310 | 2.856 | 2.18× | 3.768 | 2.88× | ok |
| DOE/miniFE | 0.529 | 1.235 | 2.33× | 1.549 | 2.93× | ok |
| Misc-C++-EH/spirit | 0.309 | 0.982 | 3.18× | 1.012 | 3.28× | ok |
| Misc-C++-Large/ray | 0.103 | 0.195 | 1.89× | 0.272 | 2.64× | ok |
| Misc-C++-Large/sphereflake | 0.089 | 0.197 | 2.21× | 0.231 | 2.60× | ok |
| Misc-C++/bigfib | 0.099 | 0.234 | 2.36× | 0.311 | 3.14× | ok |
| Misc-C++/oopack_v1p8 | 0.029 | 0.065 | 2.24× | 0.085 | 2.93× | ok |
| Misc-C++/stepanov_container | 0.138 | 0.326 | 2.36× | 0.439 | 3.18× | ok |
| Misc-C++/stepanov_v1p2 | 0.026 | 0.060 | 2.31× | 0.089 | 3.42× | ok |
| PAQ8p | 0.042 | 0.117 | 2.79× | 0.116 | 2.76× | ok |
| Prolangs-C++/life | 0.003 | 0.010 | — | 0.021 | — | ok |
| Prolangs-C++/ocean | 0.009 | 0.019 | — | 0.033 | — | ok |
| Prolangs-C++/primes | 0.006 | 0.015 | — | 0.025 | — | ok |
| Shootout-C++-EH/except | 0.063 | 0.145 | 2.30× | 0.187 | 2.97× | ok |
| Shootout-C++/ackermann | 0.073 | 0.165 | 2.26× | 0.222 | 3.04× | ok |
| Shootout-C++/ary3 | 0.070 | 0.166 | 2.37× | 0.258 | 3.69× | ok |
| Shootout-C++/fibo | 0.062 | 0.145 | 2.34× | 0.182 | 2.94× | ok |
| Shootout-C++/hash | 0.089 | 0.198 | 2.22× | 0.249 | 2.80× | ok |
| Shootout-C++/hash2 | 0.102 | 0.232 | 2.27× | 0.274 | 2.69× | ok |
| Shootout-C++/heapsort | 0.078 | 0.171 | 2.19× | 0.218 | 2.79× | ok |
| Shootout-C++/lists | 0.082 | 0.195 | 2.38× | 0.199 | 2.43× | ok |
| Shootout-C++/lists1 | 0.079 | 0.183 | 2.32× | 0.227 | 2.87× | ok |
| Shootout-C++/matrix | 0.065 | 0.152 | 2.34× | 0.209 | 3.22× | ok |
| Shootout-C++/methcall | 0.062 | 0.142 | 2.29× | 0.188 | 3.03× | ok |
| Shootout-C++/moments | 0.102 | 0.198 | 1.94× | 0.221 | 2.17× | ok |
| Shootout-C++/random | 0.082 | 0.169 | 2.06× | 0.223 | 2.72× | ok |
| Shootout-C++/sieve | 0.078 | 0.178 | 2.28× | 0.229 | 2.94× | ok |
| SmallPT | 0.026 | 0.054 | 2.08× | 0.074 | 2.85× | ok |
| Stanford/Bubblesort | 0.009 | 0.022 | — | 0.030 | — | ok |
| Stanford/FloatMM | 0.008 | 0.021 | — | 0.028 | — | ok |
| Stanford/Puzzle | 0.009 | 0.022 | — | 0.029 | — | ok |
| Stanford/Treesort | 0.009 | 0.021 | — | 0.030 | — | ok |
| bg/binarytrees/2 | 0.062 | 0.147 | 2.37× | 0.232 | 3.74× | ok |
| bg/fannkuchredux/3 | 0.032 | 0.058 | 1.81× | 0.080 | 2.50× | ok |
| bg/fasta/1 | 0.049 | 0.097 | 1.98× | 0.123 | 2.51× | ok |
| bg/fasta/2 | 0.046 | 0.093 | 2.02× | 0.115 | 2.50× | ok |
| bg/fasta/3 | 0.080 | 0.170 | 2.12× | 0.208 | 2.60× | ok |
| bg/fasta/4 | 0.069 | 0.140 | 2.03× | 0.158 | 2.29× | ok |
| bg/fasta/6 | 0.111 | 0.240 | 2.16× | 0.365 | 3.29× | ok |
| bg/mandelbrot/0 | 0.127 | 0.271 | 2.13× | 0.357 | 2.81× | ok |
| bg/mandelbrot/2 | 0.081 | 0.202 | 2.49× | 0.238 | 2.94× | ok |
| bg/mandelbrot/3 | 0.087 | 0.211 | 2.43× | 0.243 | 2.79× | ok |
| bg/mandelbrot/5 | 0.045 | 0.087 | 1.93× | 0.108 | 2.40× | ok |
| bg/mandelbrot/7 | 0.047 | 0.084 | 1.79× | 0.115 | 2.45× | ok |
| bg/mandelbrot/9 | 0.035 | 0.078 | 2.23× | 0.103 | 2.94× | ok |
| bg/nbody/1 | 0.027 | 0.055 | 2.04× | 0.078 | 2.89× | ok |
| bg/nbody/2 | 0.024 | 0.053 | 2.21× | 0.068 | 2.83× | ok |
| bg/nbody/3 | 0.025 | 0.051 | 2.04× | 0.067 | 2.68× | ok |
| bg/nbody/6 | 0.026 | 0.051 | 1.96× | 0.074 | 2.85× | ok |
| bg/pidigits/4 | 0.112 | 0.274 | 2.45× | 0.386 | 3.45× | ok |
| bg/pidigits/5 | 0.067 | 0.170 | 2.54× | 0.202 | 3.01× | ok |
| bg/revcomp/1 | 0.076 | 0.185 | 2.43× | 0.198 | 2.61× | ok |
| bg/revcomp/5 | 0.075 | 0.164 | 2.19× | 0.235 | 3.13× | ok |
| bg/spectralnorm/1 | 0.108 | 0.217 | 2.01× | 0.270 | 2.50× | ok |
| box2d | 1.364 | 2.655 | 1.95× | 3.229 | 2.37× | ok |
| fmt | 0.440 | 0.964 | 2.19× | 1.614 | 3.67× | ok |
| hexxagon | 0.216 | 0.577 | 2.67× | 0.668 | 3.09× | ok |
| lambda | 0.036 | 0.105 | 2.92× | 0.134 | 3.72× | ok |
| minisat | 0.044 | 0.113 | 2.57× | 0.157 | 3.57× | ok |
| nlohmann-json | 0.322 | 0.759 | 2.36× | 1.344 | 4.17× | ok |
| pugixml | 0.204 | 0.503 | 2.47× | 0.675 | 3.31× | ok |
| pugixml-tests | 2.777 | 7.238 | 2.61× | 8.635 | 3.11× | ok |
| rapidjson | 0.091 | 0.235 | 2.58× | 0.279 | 3.07× | ok |
| re2 | 2.760 | 6.727 | 2.44× | 5.532 | 2.00× | ok |
| re2-test-re2 | 3.913 | 9.324 | 2.38× | 13.073 | 3.34× | ok |
| re2-test-search | 3.639 | 9.597 | 2.64× | 13.354 | 3.67× | ok |
| tramp3d-v4 | 0.606 | 1.952 | 3.22× | 1.442 | 2.38× | ok |


## Toolchains

- **gcc**: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- **clang**: Ubuntu clang version 21.1.8 (6ubuntu1)
- **valgrind**: valgrind-3.26.0

[Compiler build and codegen results](self-build.md) have their own measured revision.
