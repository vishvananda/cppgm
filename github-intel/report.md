# Public benchmarks: Intel (GitHub)

Measured compiler: [`245df713a`](https://github.com/vishvananda/cppgm/commit/245df713a29076ad7ba397ffae6caf81dfccc1e5) · [CI run](https://github.com/vishvananda/cppgm/actions/runs/49129567560) · [Raw program results](results.json)

81 of 81 programs built with cppgm and g++ and agreed. Each number is the reference over cppgm, so above 1× means cppgm is smaller or faster.

CPU: Intel(R) Xeon(R) 6973P-C.

| Measure | vs g++ | Programs | vs clang++ | Programs |
| --- | ---: | ---: | ---: | ---: |
| Frontend CPU, `-fsyntax-only` | 2.23× | 75 | 2.85× | 75 |
| Compile CPU, `-O0` | 3.13× | 77 | 3.12× | 77 |
| Compile CPU, `-O3` | 4.30× | 80 | 3.78× | 80 |
| Compile peak RSS, `-O0` | 1.40× | 81 | 2.08× | 81 |
| Compile peak RSS, `-O3` | 1.67× | 81 | 2.17× | 81 |
| Executable size, `-O0` | 0.93× | 81 | 0.87× | 81 |
| Executable size, `-O3` | 0.97× | 81 | 0.93× | 81 |
| Run CPU, `-O0` | 1.13× | 81 | 1.08× | 81 |
| Run CPU, `-O3` | 1.03× | 81 | 1.02× | 80 |
| Run instructions, `-O3` | 1.05× | 43 | - | 0 |

O3 execution uses paired ABBA/BAAB blocks. GCC A/A CPU ratios ranged from 0.727 to 1.121; raw observations and block ratios are retained in the artifact.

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
| Adobe-C++/functionobjects | 0.058 | 0.237 | 4.09× | 0.227 | 3.91× | ok |
| Adobe-C++/loop_unroll | 0.053 | 0.572 | 10.79× | 0.162 | 3.06× | ok |
| Adobe-C++/simple_types_constant_folding | 0.051 | 0.662 | 12.98× | 0.191 | 3.75× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.043 | 0.451 | 10.49× | 0.213 | 4.95× | ok |
| Adobe-C++/stepanov_abstraction | 0.035 | 0.160 | 4.57× | 0.126 | 3.60× | ok |
| Adobe-C++/stepanov_vector | 0.071 | 0.288 | 4.06× | 0.221 | 3.11× | ok |
| Bullet | 4.522 | 15.505 | 3.43× | 14.393 | 3.18× | ok |
| CLAMR | 2.244 | 8.045 | 3.59× | 7.541 | 3.36× | ok |
| CoyoteBench/almabench | 0.024 | 0.062 | 2.58× | 0.072 | 3.00× | ok |
| CoyoteBench/fftbench | 0.084 | 0.264 | 3.14× | 0.275 | 3.27× | ok |
| CoyoteBench/huffbench | 0.027 | 0.065 | 2.41× | 0.079 | 2.93× | ok |
| CoyoteBench/lpbench | 0.026 | 0.062 | 2.38× | 0.075 | 2.88× | ok |
| DOE/HACCKernels | 0.096 | 0.253 | 2.64× | 0.284 | 2.96× | ok |
| DOE/HPCCG | 0.573 | 1.669 | 2.91× | 1.881 | 3.28× | ok |
| DOE/PENNANT | 1.353 | 4.279 | 3.16× | 3.891 | 2.88× | ok |
| DOE/miniFE | 0.627 | 2.087 | 3.33× | 1.832 | 2.92× | ok |
| Misc-C++-EH/spirit | 0.459 | 2.447 | 5.33× | 2.023 | 4.41× | ok |
| Misc-C++-Large/ray | 0.103 | 0.241 | 2.34× | 0.280 | 2.72× | ok |
| Misc-C++-Large/sphereflake | 0.096 | 0.200 | 2.08× | 0.307 | 3.20× | ok |
| Misc-C++/bigfib | 0.110 | 0.333 | 3.03× | 0.331 | 3.01× | ok |
| Misc-C++/oopack_v1p8 | 0.031 | 0.084 | 2.71× | 0.102 | 3.29× | ok |
| Misc-C++/stepanov_container | 0.159 | 0.578 | 3.64× | 0.479 | 3.01× | ok |
| Misc-C++/stepanov_v1p2 | 0.030 | 0.117 | 3.90× | 0.089 | 2.97× | ok |
| PAQ8p | 0.067 | 0.404 | 6.03× | 0.203 | 3.03× | ok |
| Prolangs-C++/life | 0.004 | 0.033 | — | 0.027 | — | ok |
| Prolangs-C++/ocean | 0.010 | 0.058 | 5.80× | 0.043 | 4.30× | ok |
| Prolangs-C++/primes | 0.005 | 0.022 | — | 0.028 | — | ok |
| Shootout-C++-EH/except | 0.067 | 0.154 | 2.30× | 0.210 | 3.13× | ok |
| Shootout-C++/ackermann | 0.075 | 0.153 | 2.04× | 0.197 | 2.63× | ok |
| Shootout-C++/ary3 | 0.085 | 0.192 | 2.26× | 0.237 | 2.79× | ok |
| Shootout-C++/fibo | 0.072 | 0.144 | 2.00× | 0.194 | 2.69× | ok |
| Shootout-C++/hash | 0.102 | 0.275 | 2.70× | 0.333 | 3.26× | ok |
| Shootout-C++/hash2 | 0.109 | 0.267 | 2.45× | 0.284 | 2.61× | ok |
| Shootout-C++/heapsort | 0.089 | 0.175 | 1.97× | 0.253 | 2.84× | ok |
| Shootout-C++/lists | 0.074 | 0.189 | 2.55× | 0.259 | 3.50× | ok |
| Shootout-C++/lists1 | 0.089 | 0.206 | 2.31× | 0.233 | 2.62× | ok |
| Shootout-C++/matrix | 0.067 | 0.141 | 2.10× | 0.198 | 2.96× | ok |
| Shootout-C++/methcall | 0.075 | 0.146 | 1.95× | 0.188 | 2.51× | ok |
| Shootout-C++/moments | 0.106 | 0.279 | 2.63× | 0.249 | 2.35× | ok |
| Shootout-C++/random | 0.078 | 0.169 | 2.17× | 0.240 | 3.08× | ok |
| Shootout-C++/sieve | 0.081 | 0.222 | 2.74× | 0.247 | 3.05× | ok |
| SmallPT | 0.030 | 0.080 | 2.67× | 0.078 | 2.60× | ok |
| Stanford/Bubblesort | 0.009 | 0.025 | — | 0.030 | — | ok |
| Stanford/FloatMM | 0.008 | 0.026 | — | 0.029 | — | ok |
| Stanford/Puzzle | 0.010 | 0.032 | 3.20× | 0.035 | 3.50× | ok |
| Stanford/Treesort | 0.010 | 0.030 | 3.00× | 0.033 | 3.30× | ok |
| bg/binarytrees/2 | 0.061 | 0.164 | 2.69× | 0.187 | 3.07× | ok |
| bg/fannkuchredux/3 | 0.029 | 0.067 | 2.31× | 0.076 | 2.62× | ok |
| bg/fasta/1 | 0.045 | 0.111 | 2.47× | 0.119 | 2.64× | ok |
| bg/fasta/2 | 0.047 | 0.117 | 2.49× | 0.129 | 2.74× | ok |
| bg/fasta/3 | 0.072 | 0.167 | 2.32× | 0.201 | 2.79× | ok |
| bg/fasta/4 | 0.062 | 0.148 | 2.39× | 0.188 | 3.03× | ok |
| bg/fasta/6 | 0.124 | 0.344 | 2.77× | 0.419 | 3.38× | ok |
| bg/mandelbrot/0 | 0.153 | 0.410 | 2.68× | 0.424 | 2.77× | ok |
| bg/mandelbrot/2 | 0.090 | 0.203 | 2.26× | 0.302 | 3.36× | ok |
| bg/mandelbrot/3 | 0.091 | 0.231 | 2.54× | 0.251 | 2.76× | ok |
| bg/mandelbrot/5 | 0.040 | 0.096 | 2.40× | 0.115 | 2.88× | ok |
| bg/mandelbrot/7 | 0.041 | 0.119 | 2.90× | 0.131 | 3.20× | ok |
| bg/mandelbrot/9 | 0.039 | 0.099 | 2.54× | 0.109 | 2.79× | ok |
| bg/nbody/1 | 0.027 | 0.100 | 3.70× | 0.085 | 3.15× | ok |
| bg/nbody/2 | 0.024 | 0.067 | 2.79× | 0.079 | 3.29× | ok |
| bg/nbody/3 | 0.028 | 0.063 | 2.25× | 0.074 | 2.64× | ok |
| bg/nbody/6 | 0.024 | 0.093 | 3.88× | 0.083 | 3.46× | ok |
| bg/pidigits/4 | 0.099 | 0.283 | 2.86× | 0.395 | 3.99× | ok |
| bg/pidigits/5 | 0.074 | 0.163 | 2.20× | 0.240 | 3.24× | ok |
| bg/revcomp/1 | 0.078 | 0.203 | 2.60× | 0.229 | 2.94× | ok |
| bg/revcomp/5 | 0.072 | 0.186 | 2.58× | 0.225 | 3.13× | ok |
| bg/spectralnorm/1 | 0.122 | 0.229 | 1.88× | 0.341 | 2.80× | ok |
| box2d | 1.314 | 4.084 | 3.11× | 4.310 | 3.28× | ok |
| fmt | 0.481 | 2.433 | 5.06× | 1.905 | 3.96× | ok |
| hexxagon | 0.225 | 0.615 | 2.73× | 0.690 | 3.07× | ok |
| lambda | 0.048 | 0.282 | 5.87× | 0.196 | 4.08× | ok |
| minisat | 0.064 | 0.238 | 3.72× | 0.213 | 3.33× | ok |
| nlohmann-json | 0.376 | 1.652 | 4.39× | 1.673 | 4.45× | ok |
| pugixml | 0.267 | 1.274 | 4.77× | 0.972 | 3.64× | ok |
| pugixml-tests | 3.236 | 13.739 | 4.25× | 12.806 | 3.96× | ok |
| rapidjson | 0.107 | 0.425 | 3.97× | 0.355 | 3.32× | ok |
| re2 | 2.793 | 10.295 | 3.69× | 6.141 | 2.20× | ok |
| re2-test-re2 | 4.404 | 14.065 | 3.19× | 13.883 | 3.15× | ok |
| re2-test-search | 4.517 | 13.447 | 2.98× | 14.178 | 3.14× | ok |
| tramp3d-v4 | 0.984 | 8.126 | 8.26× | 2.537 | 2.58× | ok |

### O3 compilation

| Program | cppgm (s) | GCC (s) | Speed vs GCC ↑ | Clang (s) | Speed vs Clang ↑ | Status |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Adobe-C++/functionobjects | 0.119 | 0.764 | 6.42× | 0.447 | 3.76× | ok |
| Adobe-C++/loop_unroll | 0.486 | 5.119 | 10.53× | 4.046 | 8.33× | ok |
| Adobe-C++/simple_types_constant_folding | 0.233 | 2.795 | 12.00× | 2.191 | 9.40× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.190 | 2.036 | 10.72× | 1.714 | 9.02× | ok |
| Adobe-C++/stepanov_abstraction | 0.096 | 1.069 | 11.14× | 0.454 | 4.73× | ok |
| Adobe-C++/stepanov_vector | 0.129 | 1.386 | 10.74× | 0.484 | 3.75× | ok |
| Bullet | 5.707 | 34.479 | 6.04× | 27.415 | 4.80× | ok |
| CLAMR | 3.988 | 21.367 | 5.36× | 17.513 | 4.39× | ok |
| CoyoteBench/almabench | 0.031 | 0.142 | 4.58× | 0.123 | 3.97× | ok |
| CoyoteBench/fftbench | 0.111 | 0.381 | 3.43× | 0.376 | 3.39× | ok |
| CoyoteBench/huffbench | 0.038 | 0.182 | 4.79× | 0.140 | 3.68× | ok |
| CoyoteBench/lpbench | 0.033 | 0.151 | 4.58× | 0.171 | 5.18× | ok |
| DOE/HACCKernels | 0.107 | 0.355 | 3.32× | 0.381 | 3.56× | ok |
| DOE/HPCCG | 0.774 | 2.445 | 3.16× | 2.169 | 2.80× | ok |
| DOE/PENNANT | 1.683 | 6.456 | 3.84× | 5.501 | 3.27× | ok |
| DOE/miniFE | 0.896 | 4.302 | 4.80× | 3.099 | 3.46× | ok |
| Misc-C++-EH/spirit | 0.659 | 3.822 | 5.80× | 3.542 | 5.37× | ok |
| Misc-C++-Large/ray | 0.102 | 0.466 | 4.57× | 0.327 | 3.21× | ok |
| Misc-C++-Large/sphereflake | 0.102 | 0.669 | 6.56× | 0.335 | 3.28× | ok |
| Misc-C++/bigfib | 0.150 | 0.570 | 3.80× | 0.465 | 3.10× | ok |
| Misc-C++/oopack_v1p8 | 0.039 | 0.159 | 4.08× | 0.172 | 4.41× | ok |
| Misc-C++/stepanov_container | 0.208 | 0.931 | 4.48× | 0.760 | 3.65× | ok |
| Misc-C++/stepanov_v1p2 | 0.038 | 0.209 | 5.50× | 0.174 | 4.58× | ok |
| PAQ8p | 0.292 | 3.570 | 12.23× | 1.532 | 5.25× | ok |
| Prolangs-C++/life | 0.011 | 0.101 | 9.18× | 0.066 | 6.00× | ok |
| Prolangs-C++/ocean | 0.020 | 0.185 | 9.25× | 0.107 | 5.35× | ok |
| Prolangs-C++/primes | 0.008 | 0.033 | — | 0.037 | — | ok |
| Shootout-C++-EH/except | 0.070 | 0.184 | 2.63× | 0.224 | 3.20× | ok |
| Shootout-C++/ackermann | 0.071 | 0.193 | 2.72× | 0.210 | 2.96× | ok |
| Shootout-C++/ary3 | 0.084 | 0.243 | 2.89× | 0.278 | 3.31× | ok |
| Shootout-C++/fibo | 0.069 | 0.182 | 2.64× | 0.207 | 3.00× | ok |
| Shootout-C++/hash | 0.118 | 0.367 | 3.11× | 0.385 | 3.26× | ok |
| Shootout-C++/hash2 | 0.143 | 0.439 | 3.07× | 0.410 | 2.87× | ok |
| Shootout-C++/heapsort | 0.085 | 0.210 | 2.47× | 0.235 | 2.76× | ok |
| Shootout-C++/lists | 0.081 | 0.268 | 3.31× | 0.268 | 3.31× | ok |
| Shootout-C++/lists1 | 0.096 | 0.244 | 2.54× | 0.272 | 2.83× | ok |
| Shootout-C++/matrix | 0.074 | 0.202 | 2.73× | 0.287 | 3.88× | ok |
| Shootout-C++/methcall | 0.067 | 0.208 | 3.10× | 0.202 | 3.01× | ok |
| Shootout-C++/moments | 0.103 | 0.301 | 2.92× | 0.306 | 2.97× | ok |
| Shootout-C++/random | 0.087 | 0.193 | 2.22× | 0.235 | 2.70× | ok |
| Shootout-C++/sieve | 0.090 | 0.240 | 2.67× | 0.279 | 3.10× | ok |
| SmallPT | 0.038 | 0.309 | 8.13× | 0.148 | 3.89× | ok |
| Stanford/Bubblesort | 0.011 | 0.050 | 4.55× | 0.047 | 4.27× | ok |
| Stanford/FloatMM | 0.013 | 0.058 | 4.46× | 0.065 | 5.00× | ok |
| Stanford/Puzzle | 0.021 | 0.116 | 5.52× | 0.120 | 5.71× | ok |
| Stanford/Treesort | 0.015 | 0.088 | 5.87× | 0.054 | 3.60× | ok |
| bg/binarytrees/2 | 0.067 | 0.443 | 6.61× | 0.201 | 3.00× | ok |
| bg/fannkuchredux/3 | 0.035 | 0.108 | 3.09× | 0.106 | 3.03× | ok |
| bg/fasta/1 | 0.053 | 0.147 | 2.77× | 0.176 | 3.32× | ok |
| bg/fasta/2 | 0.055 | 0.147 | 2.67× | 0.182 | 3.31× | ok |
| bg/fasta/3 | 0.078 | 0.206 | 2.64× | 0.244 | 3.13× | ok |
| bg/fasta/4 | 0.081 | 0.204 | 2.52× | 0.215 | 2.65× | ok |
| bg/fasta/6 | 0.140 | 0.437 | 3.12× | 0.551 | 3.94× | ok |
| bg/mandelbrot/0 | 0.179 | 0.605 | 3.38× | 0.588 | 3.28× | ok |
| bg/mandelbrot/2 | 0.118 | 0.275 | 2.33× | 0.290 | 2.46× | ok |
| bg/mandelbrot/3 | 0.100 | 0.222 | 2.22× | 0.295 | 2.95× | ok |
| bg/mandelbrot/5 | 0.051 | 0.131 | 2.57× | 0.172 | 3.37× | ok |
| bg/mandelbrot/7 | 0.052 | 0.184 | 3.54× | 0.164 | 3.15× | ok |
| bg/mandelbrot/9 | 0.045 | 0.166 | 3.69× | 0.154 | 3.42× | ok |
| bg/nbody/1 | 0.040 | 0.151 | 3.77× | 0.155 | 3.88× | ok |
| bg/nbody/2 | 0.031 | 0.110 | 3.55× | 0.119 | 3.84× | ok |
| bg/nbody/3 | 0.034 | 0.107 | 3.15× | 0.102 | 3.00× | ok |
| bg/nbody/6 | 0.038 | 0.154 | 4.05× | 0.172 | 4.53× | ok |
| bg/pidigits/4 | 0.106 | 0.313 | 2.95× | 0.394 | 3.72× | ok |
| bg/pidigits/5 | 0.079 | 0.190 | 2.41× | 0.262 | 3.32× | ok |
| bg/revcomp/1 | 0.084 | 0.229 | 2.73× | 0.293 | 3.49× | ok |
| bg/revcomp/5 | 0.080 | 0.247 | 3.09× | 0.273 | 3.41× | ok |
| bg/spectralnorm/1 | 0.123 | 0.308 | 2.50× | 0.378 | 3.07× | ok |
| box2d | 1.627 | 7.059 | 4.34× | 5.331 | 3.28× | ok |
| fmt | 0.957 | 4.669 | 4.88× | 3.983 | 4.16× | ok |
| hexxagon | 0.249 | 1.008 | 4.05× | 0.968 | 3.89× | ok |
| lambda | 0.104 | 1.029 | 9.89× | 0.462 | 4.44× | ok |
| minisat | 0.134 | 0.888 | 6.63× | 0.622 | 4.64× | ok |
| nlohmann-json | 0.799 | 3.138 | 3.93× | 2.756 | 3.45× | ok |
| pugixml | 0.702 | 5.168 | 7.36× | 3.884 | 5.53× | ok |
| pugixml-tests | 4.720 | 33.884 | 7.18× | 23.900 | 5.06× | ok |
| rapidjson | 0.219 | 1.230 | 5.62× | 0.694 | 3.17× | ok |
| re2 | 2.806 | 17.693 | 6.31× | 9.141 | 3.26× | ok |
| re2-test-re2 | 5.404 | 24.954 | 4.62× | 20.137 | 3.73× | ok |
| re2-test-search | 5.452 | 22.729 | 4.17× | 19.935 | 3.66× | ok |
| tramp3d-v4 | 2.371 | 22.614 | 9.54× | 12.926 | 5.45× | ok |

### Frontend only: -fsyntax-only

| Program | cppgm (s) | GCC (s) | Speed vs GCC ↑ | Clang (s) | Speed vs Clang ↑ | Status |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Adobe-C++/functionobjects | 0.058 | 0.130 | 2.24× | 0.183 | 3.16× | ok |
| Adobe-C++/loop_unroll | 0.038 | 0.094 | 2.47× | 0.096 | 2.53× | ok |
| Adobe-C++/simple_types_constant_folding | 0.035 | 0.098 | 2.80× | 0.099 | 2.83× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.033 | 0.088 | 2.67× | 0.118 | 3.58× | ok |
| Adobe-C++/stepanov_abstraction | 0.031 | 0.063 | 2.03× | 0.094 | 3.03× | ok |
| Adobe-C++/stepanov_vector | 0.057 | 0.130 | 2.28× | 0.177 | 3.11× | ok |
| Bullet | 4.153 | 9.080 | 2.19× | 12.357 | 2.98× | ok |
| CLAMR | 1.992 | 4.262 | 2.14× | 5.575 | 2.80× | ok |
| CoyoteBench/almabench | 0.025 | 0.053 | 2.12× | 0.072 | 2.88× | ok |
| CoyoteBench/fftbench | 0.085 | 0.207 | 2.44× | 0.257 | 3.02× | ok |
| CoyoteBench/huffbench | 0.027 | 0.056 | 2.07× | 0.075 | 2.78× | ok |
| CoyoteBench/lpbench | 0.026 | 0.051 | 1.96× | 0.073 | 2.81× | ok |
| DOE/HACCKernels | 0.096 | 0.221 | 2.30× | 0.273 | 2.84× | ok |
| DOE/HPCCG | 0.628 | 1.349 | 2.15× | 1.747 | 2.78× | ok |
| DOE/PENNANT | 1.404 | 3.146 | 2.24× | 3.354 | 2.39× | ok |
| DOE/miniFE | 0.563 | 1.351 | 2.40× | 1.622 | 2.88× | ok |
| Misc-C++-EH/spirit | 0.348 | 0.817 | 2.35× | 1.311 | 3.77× | ok |
| Misc-C++-Large/ray | 0.093 | 0.198 | 2.13× | 0.277 | 2.98× | ok |
| Misc-C++-Large/sphereflake | 0.094 | 0.174 | 1.85× | 0.248 | 2.64× | ok |
| Misc-C++/bigfib | 0.104 | 0.223 | 2.14× | 0.289 | 2.78× | ok |
| Misc-C++/oopack_v1p8 | 0.026 | 0.058 | 2.23× | 0.090 | 3.46× | ok |
| Misc-C++/stepanov_container | 0.144 | 0.327 | 2.27× | 0.407 | 2.83× | ok |
| Misc-C++/stepanov_v1p2 | 0.029 | 0.062 | 2.14× | 0.076 | 2.62× | ok |
| PAQ8p | 0.040 | 0.103 | 2.57× | 0.116 | 2.90× | ok |
| Prolangs-C++/life | 0.003 | 0.010 | — | 0.021 | — | ok |
| Prolangs-C++/ocean | 0.008 | 0.020 | — | 0.030 | — | ok |
| Prolangs-C++/primes | 0.005 | 0.014 | — | 0.025 | — | ok |
| Shootout-C++-EH/except | 0.067 | 0.152 | 2.27× | 0.208 | 3.10× | ok |
| Shootout-C++/ackermann | 0.077 | 0.157 | 2.04× | 0.196 | 2.55× | ok |
| Shootout-C++/ary3 | 0.079 | 0.168 | 2.13× | 0.222 | 2.81× | ok |
| Shootout-C++/fibo | 0.066 | 0.149 | 2.26× | 0.186 | 2.82× | ok |
| Shootout-C++/hash | 0.096 | 0.209 | 2.18× | 0.311 | 3.24× | ok |
| Shootout-C++/hash2 | 0.101 | 0.219 | 2.17× | 0.253 | 2.50× | ok |
| Shootout-C++/heapsort | 0.090 | 0.174 | 1.93× | 0.239 | 2.66× | ok |
| Shootout-C++/lists | 0.071 | 0.157 | 2.21× | 0.228 | 3.21× | ok |
| Shootout-C++/lists1 | 0.084 | 0.169 | 2.01× | 0.213 | 2.54× | ok |
| Shootout-C++/matrix | 0.066 | 0.138 | 2.09× | 0.190 | 2.88× | ok |
| Shootout-C++/methcall | 0.075 | 0.143 | 1.91× | 0.179 | 2.39× | ok |
| Shootout-C++/moments | 0.099 | 0.199 | 2.01× | 0.224 | 2.26× | ok |
| Shootout-C++/random | 0.079 | 0.173 | 2.19× | 0.225 | 2.85× | ok |
| Shootout-C++/sieve | 0.078 | 0.182 | 2.33× | 0.227 | 2.91× | ok |
| SmallPT | 0.029 | 0.052 | 1.79× | 0.072 | 2.48× | ok |
| Stanford/Bubblesort | 0.009 | 0.022 | — | 0.029 | — | ok |
| Stanford/FloatMM | 0.009 | 0.021 | — | 0.028 | — | ok |
| Stanford/Puzzle | 0.009 | 0.023 | — | 0.032 | — | ok |
| Stanford/Treesort | 0.010 | 0.024 | 2.40× | 0.031 | 3.10× | ok |
| bg/binarytrees/2 | 0.063 | 0.160 | 2.54× | 0.181 | 2.87× | ok |
| bg/fannkuchredux/3 | 0.030 | 0.062 | 2.07× | 0.074 | 2.47× | ok |
| bg/fasta/1 | 0.045 | 0.089 | 1.98× | 0.110 | 2.44× | ok |
| bg/fasta/2 | 0.047 | 0.093 | 1.98× | 0.115 | 2.45× | ok |
| bg/fasta/3 | 0.072 | 0.156 | 2.17× | 0.195 | 2.71× | ok |
| bg/fasta/4 | 0.063 | 0.139 | 2.21× | 0.196 | 3.11× | ok |
| bg/fasta/6 | 0.116 | 0.250 | 2.16× | 0.328 | 2.83× | ok |
| bg/mandelbrot/0 | 0.138 | 0.275 | 1.99× | 0.425 | 3.08× | ok |
| bg/mandelbrot/2 | 0.089 | 0.169 | 1.90× | 0.240 | 2.70× | ok |
| bg/mandelbrot/3 | 0.090 | 0.227 | 2.52× | 0.273 | 3.03× | ok |
| bg/mandelbrot/5 | 0.039 | 0.077 | 1.97× | 0.107 | 2.74× | ok |
| bg/mandelbrot/7 | 0.040 | 0.088 | 2.20× | 0.103 | 2.57× | ok |
| bg/mandelbrot/9 | 0.038 | 0.080 | 2.11× | 0.099 | 2.61× | ok |
| bg/nbody/1 | 0.026 | 0.061 | 2.35× | 0.071 | 2.73× | ok |
| bg/nbody/2 | 0.024 | 0.054 | 2.25× | 0.067 | 2.79× | ok |
| bg/nbody/3 | 0.028 | 0.051 | 1.82× | 0.067 | 2.39× | ok |
| bg/nbody/6 | 0.024 | 0.053 | 2.21× | 0.071 | 2.96× | ok |
| bg/pidigits/4 | 0.107 | 0.247 | 2.31× | 0.307 | 2.87× | ok |
| bg/pidigits/5 | 0.072 | 0.158 | 2.19× | 0.223 | 3.10× | ok |
| bg/revcomp/1 | 0.068 | 0.162 | 2.38× | 0.209 | 3.07× | ok |
| bg/revcomp/5 | 0.070 | 0.156 | 2.23× | 0.174 | 2.49× | ok |
| bg/spectralnorm/1 | 0.097 | 0.216 | 2.23× | 0.308 | 3.18× | ok |
| box2d | 1.323 | 2.737 | 2.07× | 3.690 | 2.79× | ok |
| fmt | 0.393 | 1.038 | 2.64× | 1.473 | 3.75× | ok |
| hexxagon | 0.207 | 0.546 | 2.64× | 0.672 | 3.25× | ok |
| lambda | 0.037 | 0.114 | 3.08× | 0.136 | 3.68× | ok |
| minisat | 0.059 | 0.106 | 1.80× | 0.166 | 2.81× | ok |
| nlohmann-json | 0.347 | 0.724 | 2.09× | 1.197 | 3.45× | ok |
| pugixml | 0.204 | 0.473 | 2.32× | 0.687 | 3.37× | ok |
| pugixml-tests | 2.736 | 6.961 | 2.54× | 8.325 | 3.04× | ok |
| rapidjson | 0.088 | 0.233 | 2.65× | 0.264 | 3.00× | ok |
| re2 | 2.700 | 6.817 | 2.52× | 5.498 | 2.04× | ok |
| re2-test-re2 | 3.836 | 9.093 | 2.37× | 12.145 | 3.17× | ok |
| re2-test-search | 3.889 | 8.653 | 2.22× | 12.360 | 3.18× | ok |
| tramp3d-v4 | 0.621 | 2.207 | 3.55× | 1.367 | 2.20× | ok |


## Toolchains

- **gcc**: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- **clang**: Ubuntu clang version 21.1.8 (6ubuntu1)
- **valgrind**: valgrind-3.26.0

[Compiler build and codegen results](self-build.md) have their own measured revision.
