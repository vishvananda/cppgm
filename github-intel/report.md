# Public benchmarks: Intel (GitHub)

Measured compiler: [`4c83c8436`](https://github.com/vishvananda/cppgm/commit/4c83c8436fad08d87e00bebb36a32d46545c559e) · [CI run](https://github.com/vishvananda/cppgm/actions/runs/49199086349) · [Raw program results](results.json)

81 of 81 programs built with cppgm and g++ and agreed. Each number is the reference over cppgm, so above 1× means cppgm is smaller or faster.

CPU: Intel(R) Xeon(R) 6975P-C.

| Measure | vs g++ | Programs | vs clang++ | Programs |
| --- | ---: | ---: | ---: | ---: |
| Frontend CPU, `-fsyntax-only` | 2.29× | 74 | 2.98× | 74 |
| Compile CPU, `-O0` | 3.23× | 75 | 3.21× | 75 |
| Compile CPU, `-O3` | 4.39× | 80 | 3.92× | 80 |
| Compile peak RSS, `-O0` | 1.43× | 81 | 2.18× | 81 |
| Compile peak RSS, `-O3` | 1.70× | 81 | 2.29× | 81 |
| Executable size, `-O0` | 0.93× | 81 | 0.87× | 81 |
| Executable size, `-O3` | 0.97× | 81 | 0.93× | 81 |
| Run CPU, `-O0` | 1.11× | 81 | 1.08× | 81 |
| Run CPU, `-O3` | 1.01× | 80 | 1.02× | 80 |
| Run instructions, `-O3` | 1.05× | 43 | - | 0 |

O3 execution uses paired ABBA/BAAB blocks. GCC A/A CPU ratios ranged from 0.848 to 1.065; raw observations and block ratios are retained in the artifact.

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
| Adobe-C++/functionobjects | 0.062 | 0.245 | 3.95× | 0.171 | 2.76× | ok |
| Adobe-C++/loop_unroll | 0.057 | 0.554 | 9.72× | 0.173 | 3.04× | ok |
| Adobe-C++/simple_types_constant_folding | 0.057 | 0.662 | 11.61× | 0.205 | 3.60× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.046 | 0.469 | 10.20× | 0.186 | 4.04× | ok |
| Adobe-C++/stepanov_abstraction | 0.037 | 0.164 | 4.43× | 0.108 | 2.92× | ok |
| Adobe-C++/stepanov_vector | 0.061 | 0.301 | 4.93× | 0.191 | 3.13× | ok |
| Bullet | 4.560 | 17.556 | 3.85× | 16.821 | 3.69× | ok |
| CLAMR | 2.488 | 8.252 | 3.32× | 8.832 | 3.55× | ok |
| CoyoteBench/almabench | 0.029 | 0.064 | 2.21× | 0.116 | 4.00× | ok |
| CoyoteBench/fftbench | 0.097 | 0.242 | 2.49× | 0.355 | 3.66× | ok |
| CoyoteBench/huffbench | 0.027 | 0.062 | 2.30× | 0.080 | 2.96× | ok |
| CoyoteBench/lpbench | 0.028 | 0.074 | 2.64× | 0.090 | 3.21× | ok |
| DOE/HACCKernels | 0.115 | 0.284 | 2.47× | 0.314 | 2.73× | ok |
| DOE/HPCCG | 0.588 | 1.505 | 2.56× | 1.808 | 3.07× | ok |
| DOE/PENNANT | 1.420 | 3.750 | 2.64× | 3.873 | 2.73× | ok |
| DOE/miniFE | 0.536 | 2.048 | 3.82× | 1.781 | 3.32× | ok |
| Misc-C++-EH/spirit | 0.433 | 2.270 | 5.24× | 1.713 | 3.96× | ok |
| Misc-C++-Large/ray | 0.089 | 0.235 | 2.64× | 0.342 | 3.84× | ok |
| Misc-C++-Large/sphereflake | 0.081 | 0.194 | 2.40× | 0.291 | 3.59× | ok |
| Misc-C++/bigfib | 0.116 | 0.384 | 3.31× | 0.412 | 3.55× | ok |
| Misc-C++/oopack_v1p8 | 0.031 | 0.092 | 2.97× | 0.097 | 3.13× | ok |
| Misc-C++/stepanov_container | 0.141 | 0.584 | 4.14× | 0.484 | 3.43× | ok |
| Misc-C++/stepanov_v1p2 | 0.027 | 0.119 | 4.41× | 0.085 | 3.15× | ok |
| PAQ8p | 0.060 | 0.439 | 7.32× | 0.203 | 3.38× | ok |
| Prolangs-C++/life | 0.004 | 0.031 | — | 0.026 | — | ok |
| Prolangs-C++/ocean | 0.010 | 0.062 | 6.20× | 0.046 | 4.60× | ok |
| Prolangs-C++/primes | 0.005 | 0.021 | — | 0.022 | — | ok |
| Shootout-C++-EH/except | 0.071 | 0.159 | 2.24× | 0.236 | 3.32× | ok |
| Shootout-C++/ackermann | 0.062 | 0.141 | 2.27× | 0.191 | 3.08× | ok |
| Shootout-C++/ary3 | 0.078 | 0.195 | 2.50× | 0.211 | 2.71× | ok |
| Shootout-C++/fibo | 0.063 | 0.139 | 2.21× | 0.220 | 3.49× | ok |
| Shootout-C++/hash | 0.091 | 0.283 | 3.11× | 0.278 | 3.05× | ok |
| Shootout-C++/hash2 | 0.106 | 0.305 | 2.88× | 0.309 | 2.92× | ok |
| Shootout-C++/heapsort | 0.073 | 0.166 | 2.27× | 0.222 | 3.04× | ok |
| Shootout-C++/lists | 0.082 | 0.202 | 2.46× | 0.221 | 2.70× | ok |
| Shootout-C++/lists1 | 0.079 | 0.211 | 2.67× | 0.253 | 3.20× | ok |
| Shootout-C++/matrix | 0.059 | 0.141 | 2.39× | 0.185 | 3.14× | ok |
| Shootout-C++/methcall | 0.061 | 0.149 | 2.44× | 0.239 | 3.92× | ok |
| Shootout-C++/moments | 0.085 | 0.228 | 2.68× | 0.247 | 2.91× | ok |
| Shootout-C++/random | 0.078 | 0.161 | 2.06× | 0.230 | 2.95× | ok |
| Shootout-C++/sieve | 0.079 | 0.217 | 2.75× | 0.245 | 3.10× | ok |
| SmallPT | 0.026 | 0.086 | 3.31× | 0.077 | 2.96× | ok |
| Stanford/Bubblesort | 0.008 | 0.025 | — | 0.027 | — | ok |
| Stanford/FloatMM | 0.008 | 0.025 | — | 0.030 | — | ok |
| Stanford/Puzzle | 0.009 | 0.032 | — | 0.031 | — | ok |
| Stanford/Treesort | 0.008 | 0.027 | — | 0.029 | — | ok |
| bg/binarytrees/2 | 0.068 | 0.149 | 2.19× | 0.203 | 2.99× | ok |
| bg/fannkuchredux/3 | 0.032 | 0.067 | 2.09× | 0.082 | 2.56× | ok |
| bg/fasta/1 | 0.049 | 0.123 | 2.51× | 0.135 | 2.76× | ok |
| bg/fasta/2 | 0.047 | 0.116 | 2.47× | 0.126 | 2.68× | ok |
| bg/fasta/3 | 0.072 | 0.184 | 2.56× | 0.224 | 3.11× | ok |
| bg/fasta/4 | 0.079 | 0.147 | 1.86× | 0.183 | 2.32× | ok |
| bg/fasta/6 | 0.115 | 0.384 | 3.34× | 0.397 | 3.45× | ok |
| bg/mandelbrot/0 | 0.129 | 0.410 | 3.18× | 0.407 | 3.16× | ok |
| bg/mandelbrot/2 | 0.094 | 0.188 | 2.00× | 0.272 | 2.89× | ok |
| bg/mandelbrot/3 | 0.095 | 0.203 | 2.14× | 0.257 | 2.71× | ok |
| bg/mandelbrot/5 | 0.043 | 0.103 | 2.40× | 0.116 | 2.70× | ok |
| bg/mandelbrot/7 | 0.045 | 0.115 | 2.56× | 0.126 | 2.80× | ok |
| bg/mandelbrot/9 | 0.040 | 0.110 | 2.75× | 0.119 | 2.97× | ok |
| bg/nbody/1 | 0.028 | 0.098 | 3.50× | 0.080 | 2.86× | ok |
| bg/nbody/2 | 0.025 | 0.067 | 2.68× | 0.082 | 3.28× | ok |
| bg/nbody/3 | 0.026 | 0.062 | 2.38× | 0.072 | 2.77× | ok |
| bg/nbody/6 | 0.026 | 0.094 | 3.62× | 0.080 | 3.08× | ok |
| bg/pidigits/4 | 0.112 | 0.287 | 2.56× | 0.362 | 3.23× | ok |
| bg/pidigits/5 | 0.073 | 0.176 | 2.41× | 0.251 | 3.44× | ok |
| bg/revcomp/1 | 0.078 | 0.219 | 2.81× | 0.242 | 3.10× | ok |
| bg/revcomp/5 | 0.073 | 0.208 | 2.85× | 0.274 | 3.75× | ok |
| bg/spectralnorm/1 | 0.115 | 0.244 | 2.12× | 0.345 | 3.00× | ok |
| box2d | 1.316 | 4.273 | 3.25× | 4.724 | 3.59× | ok |
| fmt | 0.446 | 2.354 | 5.28× | 1.935 | 4.34× | ok |
| hexxagon | 0.237 | 0.639 | 2.70× | 0.821 | 3.46× | ok |
| lambda | 0.048 | 0.302 | 6.29× | 0.202 | 4.21× | ok |
| minisat | 0.057 | 0.293 | 5.14× | 0.192 | 3.37× | ok |
| nlohmann-json | 0.413 | 1.897 | 4.59× | 1.704 | 4.13× | ok |
| pugixml | 0.271 | 1.200 | 4.43× | 1.021 | 3.77× | ok |
| pugixml-tests | 3.213 | 14.479 | 4.51× | 11.977 | 3.73× | ok |
| rapidjson | 0.108 | 0.460 | 4.26× | 0.384 | 3.56× | ok |
| re2 | 2.123 | 10.408 | 4.90× | 6.545 | 3.08× | ok |
| re2-test-re2 | 4.349 | 14.516 | 3.34× | 14.617 | 3.36× | ok |
| re2-test-search | 4.406 | 13.566 | 3.08× | 14.541 | 3.30× | ok |
| tramp3d-v4 | 1.060 | 8.499 | 8.02× | 2.458 | 2.32× | ok |

### O3 compilation

| Program | cppgm (s) | GCC (s) | Speed vs GCC ↑ | Clang (s) | Speed vs Clang ↑ | Status |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Adobe-C++/functionobjects | 0.109 | 0.892 | 8.18× | 0.482 | 4.42× | ok |
| Adobe-C++/loop_unroll | 0.444 | 5.420 | 12.21× | 4.086 | 9.20× | ok |
| Adobe-C++/simple_types_constant_folding | 0.251 | 3.136 | 12.49× | 2.229 | 8.88× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.220 | 2.294 | 10.43× | 1.761 | 8.00× | ok |
| Adobe-C++/stepanov_abstraction | 0.091 | 0.913 | 10.03× | 0.442 | 4.86× | ok |
| Adobe-C++/stepanov_vector | 0.104 | 1.187 | 11.41× | 0.515 | 4.95× | ok |
| Bullet | 6.241 | 38.460 | 6.16× | 27.653 | 4.43× | ok |
| CLAMR | 4.572 | 23.780 | 5.20× | 18.361 | 4.02× | ok |
| CoyoteBench/almabench | 0.031 | 0.148 | 4.77× | 0.111 | 3.58× | ok |
| CoyoteBench/fftbench | 0.129 | 0.400 | 3.10× | 0.491 | 3.81× | ok |
| CoyoteBench/huffbench | 0.038 | 0.194 | 5.11× | 0.141 | 3.71× | ok |
| CoyoteBench/lpbench | 0.039 | 0.189 | 4.85× | 0.207 | 5.31× | ok |
| DOE/HACCKernels | 0.114 | 0.408 | 3.58× | 0.371 | 3.25× | ok |
| DOE/HPCCG | 0.640 | 2.164 | 3.38× | 2.159 | 3.37× | ok |
| DOE/PENNANT | 1.671 | 6.519 | 3.90× | 5.656 | 3.38× | ok |
| DOE/miniFE | 0.776 | 4.081 | 5.26× | 3.015 | 3.89× | ok |
| Misc-C++-EH/spirit | 0.591 | 3.703 | 6.27× | 3.386 | 5.73× | ok |
| Misc-C++-Large/ray | 0.101 | 0.436 | 4.32× | 0.401 | 3.97× | ok |
| Misc-C++-Large/sphereflake | 0.104 | 0.703 | 6.76× | 0.386 | 3.71× | ok |
| Misc-C++/bigfib | 0.148 | 0.567 | 3.83× | 0.557 | 3.76× | ok |
| Misc-C++/oopack_v1p8 | 0.037 | 0.185 | 5.00× | 0.172 | 4.65× | ok |
| Misc-C++/stepanov_container | 0.209 | 0.890 | 4.26× | 0.866 | 4.14× | ok |
| Misc-C++/stepanov_v1p2 | 0.040 | 0.189 | 4.72× | 0.169 | 4.23× | ok |
| PAQ8p | 0.299 | 3.731 | 12.48× | 1.491 | 4.99× | ok |
| Prolangs-C++/life | 0.010 | 0.103 | 10.30× | 0.070 | 7.00× | ok |
| Prolangs-C++/ocean | 0.021 | 0.204 | 9.71× | 0.119 | 5.67× | ok |
| Prolangs-C++/primes | 0.007 | 0.032 | — | 0.030 | — | ok |
| Shootout-C++-EH/except | 0.073 | 0.189 | 2.59× | 0.252 | 3.45× | ok |
| Shootout-C++/ackermann | 0.067 | 0.180 | 2.69× | 0.200 | 2.99× | ok |
| Shootout-C++/ary3 | 0.084 | 0.241 | 2.87× | 0.294 | 3.50× | ok |
| Shootout-C++/fibo | 0.062 | 0.180 | 2.90× | 0.234 | 3.77× | ok |
| Shootout-C++/hash | 0.107 | 0.340 | 3.18× | 0.363 | 3.39× | ok |
| Shootout-C++/hash2 | 0.129 | 0.443 | 3.43× | 0.443 | 3.43× | ok |
| Shootout-C++/heapsort | 0.078 | 0.202 | 2.59× | 0.238 | 3.05× | ok |
| Shootout-C++/lists | 0.083 | 0.260 | 3.13× | 0.248 | 2.99× | ok |
| Shootout-C++/lists1 | 0.089 | 0.254 | 2.85× | 0.298 | 3.35× | ok |
| Shootout-C++/matrix | 0.068 | 0.191 | 2.81× | 0.277 | 4.07× | ok |
| Shootout-C++/methcall | 0.071 | 0.182 | 2.56× | 0.202 | 2.85× | ok |
| Shootout-C++/moments | 0.097 | 0.286 | 2.95× | 0.389 | 4.01× | ok |
| Shootout-C++/random | 0.080 | 0.192 | 2.40× | 0.241 | 3.01× | ok |
| Shootout-C++/sieve | 0.088 | 0.237 | 2.69× | 0.271 | 3.08× | ok |
| SmallPT | 0.039 | 0.288 | 7.38× | 0.149 | 3.82× | ok |
| Stanford/Bubblesort | 0.011 | 0.049 | 4.45× | 0.042 | 3.82× | ok |
| Stanford/FloatMM | 0.012 | 0.058 | 4.83× | 0.066 | 5.50× | ok |
| Stanford/Puzzle | 0.021 | 0.115 | 5.48× | 0.110 | 5.24× | ok |
| Stanford/Treesort | 0.013 | 0.079 | 6.08× | 0.049 | 3.77× | ok |
| bg/binarytrees/2 | 0.072 | 0.400 | 5.56× | 0.221 | 3.07× | ok |
| bg/fannkuchredux/3 | 0.038 | 0.121 | 3.18× | 0.116 | 3.05× | ok |
| bg/fasta/1 | 0.058 | 0.163 | 2.81× | 0.173 | 2.98× | ok |
| bg/fasta/2 | 0.054 | 0.152 | 2.81× | 0.162 | 3.00× | ok |
| bg/fasta/3 | 0.083 | 0.224 | 2.70× | 0.272 | 3.28× | ok |
| bg/fasta/4 | 0.073 | 0.182 | 2.49× | 0.217 | 2.97× | ok |
| bg/fasta/6 | 0.128 | 0.437 | 3.41× | 0.531 | 4.15× | ok |
| bg/mandelbrot/0 | 0.171 | 0.580 | 3.39× | 0.615 | 3.60× | ok |
| bg/mandelbrot/2 | 0.088 | 0.268 | 3.05× | 0.306 | 3.48× | ok |
| bg/mandelbrot/3 | 0.094 | 0.243 | 2.59× | 0.272 | 2.89× | ok |
| bg/mandelbrot/5 | 0.053 | 0.143 | 2.70× | 0.142 | 2.68× | ok |
| bg/mandelbrot/7 | 0.056 | 0.194 | 3.46× | 0.174 | 3.11× | ok |
| bg/mandelbrot/9 | 0.054 | 0.175 | 3.24× | 0.159 | 2.94× | ok |
| bg/nbody/1 | 0.042 | 0.157 | 3.74× | 0.171 | 4.07× | ok |
| bg/nbody/2 | 0.034 | 0.127 | 3.74× | 0.121 | 3.56× | ok |
| bg/nbody/3 | 0.031 | 0.121 | 3.90× | 0.097 | 3.13× | ok |
| bg/nbody/6 | 0.039 | 0.146 | 3.74× | 0.172 | 4.41× | ok |
| bg/pidigits/4 | 0.119 | 0.328 | 2.76× | 0.381 | 3.20× | ok |
| bg/pidigits/5 | 0.075 | 0.213 | 2.84× | 0.277 | 3.69× | ok |
| bg/revcomp/1 | 0.086 | 0.248 | 2.88× | 0.280 | 3.26× | ok |
| bg/revcomp/5 | 0.082 | 0.216 | 2.63× | 0.294 | 3.59× | ok |
| bg/spectralnorm/1 | 0.107 | 0.327 | 3.06× | 0.423 | 3.95× | ok |
| box2d | 1.705 | 7.462 | 4.38× | 6.442 | 3.78× | ok |
| fmt | 0.916 | 5.182 | 5.66× | 3.727 | 4.07× | ok |
| hexxagon | 0.274 | 1.058 | 3.86× | 1.088 | 3.97× | ok |
| lambda | 0.121 | 1.124 | 9.29× | 0.573 | 4.74× | ok |
| minisat | 0.139 | 0.995 | 7.16× | 0.608 | 4.37× | ok |
| nlohmann-json | 0.791 | 3.360 | 4.25× | 2.924 | 3.70× | ok |
| pugixml | 0.701 | 5.144 | 7.34× | 3.962 | 5.65× | ok |
| pugixml-tests | 4.852 | 34.375 | 7.08× | 23.938 | 4.93× | ok |
| rapidjson | 0.226 | 1.140 | 5.04× | 0.708 | 3.13× | ok |
| re2 | 2.803 | 18.292 | 6.53× | 9.754 | 3.48× | ok |
| re2-test-re2 | 5.630 | 25.704 | 4.57× | 21.462 | 3.81× | ok |
| re2-test-search | 5.629 | 23.286 | 4.14× | 20.541 | 3.65× | ok |
| tramp3d-v4 | 2.530 | 17.941 | 7.09× | 13.427 | 5.31× | ok |

### Frontend only: -fsyntax-only

| Program | cppgm (s) | GCC (s) | Speed vs GCC ↑ | Clang (s) | Speed vs Clang ↑ | Status |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Adobe-C++/functionobjects | 0.054 | 0.133 | 2.46× | 0.145 | 2.69× | ok |
| Adobe-C++/loop_unroll | 0.040 | 0.100 | 2.50× | 0.106 | 2.65× | ok |
| Adobe-C++/simple_types_constant_folding | 0.040 | 0.099 | 2.48× | 0.106 | 2.65× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.034 | 0.089 | 2.62× | 0.097 | 2.85× | ok |
| Adobe-C++/stepanov_abstraction | 0.030 | 0.064 | 2.13× | 0.086 | 2.87× | ok |
| Adobe-C++/stepanov_vector | 0.055 | 0.134 | 2.44× | 0.155 | 2.82× | ok |
| Bullet | 4.259 | 9.656 | 2.27× | 14.109 | 3.31× | ok |
| CLAMR | 2.112 | 4.337 | 2.05× | 7.079 | 3.35× | ok |
| CoyoteBench/almabench | 0.030 | 0.053 | 1.77× | 0.109 | 3.63× | ok |
| CoyoteBench/fftbench | 0.095 | 0.214 | 2.25× | 0.333 | 3.51× | ok |
| CoyoteBench/huffbench | 0.027 | 0.053 | 1.96× | 0.076 | 2.81× | ok |
| CoyoteBench/lpbench | 0.029 | 0.061 | 2.10× | 0.082 | 2.83× | ok |
| DOE/HACCKernels | 0.111 | 0.255 | 2.30× | 0.295 | 2.66× | ok |
| DOE/HPCCG | 0.579 | 1.302 | 2.25× | 1.692 | 2.92× | ok |
| DOE/PENNANT | 1.287 | 2.670 | 2.07× | 3.501 | 2.72× | ok |
| DOE/miniFE | 0.499 | 1.327 | 2.66× | 1.521 | 3.05× | ok |
| Misc-C++-EH/spirit | 0.304 | 0.808 | 2.66× | 1.099 | 3.62× | ok |
| Misc-C++-Large/ray | 0.088 | 0.191 | 2.17× | 0.307 | 3.49× | ok |
| Misc-C++-Large/sphereflake | 0.082 | 0.170 | 2.07× | 0.274 | 3.34× | ok |
| Misc-C++/bigfib | 0.107 | 0.254 | 2.37× | 0.362 | 3.38× | ok |
| Misc-C++/oopack_v1p8 | 0.029 | 0.063 | 2.17× | 0.084 | 2.90× | ok |
| Misc-C++/stepanov_container | 0.126 | 0.336 | 2.67× | 0.406 | 3.22× | ok |
| Misc-C++/stepanov_v1p2 | 0.026 | 0.062 | 2.38× | 0.073 | 2.81× | ok |
| PAQ8p | 0.039 | 0.114 | 2.92× | 0.115 | 2.95× | ok |
| Prolangs-C++/life | 0.003 | 0.010 | — | 0.020 | — | ok |
| Prolangs-C++/ocean | 0.009 | 0.021 | — | 0.031 | — | ok |
| Prolangs-C++/primes | 0.005 | 0.014 | — | 0.021 | — | ok |
| Shootout-C++-EH/except | 0.071 | 0.158 | 2.23× | 0.224 | 3.15× | ok |
| Shootout-C++/ackermann | 0.062 | 0.142 | 2.29× | 0.184 | 2.97× | ok |
| Shootout-C++/ary3 | 0.076 | 0.180 | 2.37× | 0.198 | 2.61× | ok |
| Shootout-C++/fibo | 0.063 | 0.143 | 2.27× | 0.221 | 3.51× | ok |
| Shootout-C++/hash | 0.087 | 0.220 | 2.53× | 0.246 | 2.83× | ok |
| Shootout-C++/hash2 | 0.100 | 0.225 | 2.25× | 0.289 | 2.89× | ok |
| Shootout-C++/heapsort | 0.075 | 0.168 | 2.24× | 0.216 | 2.88× | ok |
| Shootout-C++/lists | 0.082 | 0.167 | 2.04× | 0.202 | 2.46× | ok |
| Shootout-C++/lists1 | 0.077 | 0.172 | 2.23× | 0.231 | 3.00× | ok |
| Shootout-C++/matrix | 0.061 | 0.139 | 2.28× | 0.179 | 2.93× | ok |
| Shootout-C++/methcall | 0.064 | 0.147 | 2.30× | 0.234 | 3.66× | ok |
| Shootout-C++/moments | 0.084 | 0.182 | 2.17× | 0.225 | 2.68× | ok |
| Shootout-C++/random | 0.080 | 0.163 | 2.04× | 0.238 | 2.97× | ok |
| Shootout-C++/sieve | 0.077 | 0.180 | 2.34× | 0.224 | 2.91× | ok |
| SmallPT | 0.025 | 0.051 | 2.04× | 0.070 | 2.80× | ok |
| Stanford/Bubblesort | 0.008 | 0.021 | — | 0.029 | — | ok |
| Stanford/FloatMM | 0.009 | 0.020 | — | 0.029 | — | ok |
| Stanford/Puzzle | 0.009 | 0.022 | — | 0.030 | — | ok |
| Stanford/Treesort | 0.009 | 0.021 | — | 0.029 | — | ok |
| bg/binarytrees/2 | 0.069 | 0.146 | 2.12× | 0.194 | 2.81× | ok |
| bg/fannkuchredux/3 | 0.032 | 0.057 | 1.78× | 0.080 | 2.50× | ok |
| bg/fasta/1 | 0.049 | 0.098 | 2.00× | 0.123 | 2.51× | ok |
| bg/fasta/2 | 0.045 | 0.091 | 2.02× | 0.115 | 2.56× | ok |
| bg/fasta/3 | 0.073 | 0.173 | 2.37× | 0.240 | 3.29× | ok |
| bg/fasta/4 | 0.078 | 0.141 | 1.81× | 0.169 | 2.17× | ok |
| bg/fasta/6 | 0.106 | 0.275 | 2.59× | 0.347 | 3.27× | ok |
| bg/mandelbrot/0 | 0.143 | 0.278 | 1.94× | 0.385 | 2.69× | ok |
| bg/mandelbrot/2 | 0.093 | 0.169 | 1.82× | 0.242 | 2.60× | ok |
| bg/mandelbrot/3 | 0.088 | 0.195 | 2.22× | 0.246 | 2.80× | ok |
| bg/mandelbrot/5 | 0.042 | 0.084 | 2.00× | 0.107 | 2.55× | ok |
| bg/mandelbrot/7 | 0.043 | 0.084 | 1.95× | 0.112 | 2.60× | ok |
| bg/mandelbrot/9 | 0.038 | 0.078 | 2.05× | 0.106 | 2.79× | ok |
| bg/nbody/1 | 0.027 | 0.056 | 2.07× | 0.068 | 2.52× | ok |
| bg/nbody/2 | 0.025 | 0.058 | 2.32× | 0.077 | 3.08× | ok |
| bg/nbody/3 | 0.025 | 0.051 | 2.04× | 0.068 | 2.72× | ok |
| bg/nbody/6 | 0.026 | 0.053 | 2.04× | 0.068 | 2.62× | ok |
| bg/pidigits/4 | 0.102 | 0.259 | 2.54× | 0.335 | 3.28× | ok |
| bg/pidigits/5 | 0.073 | 0.168 | 2.30× | 0.236 | 3.23× | ok |
| bg/revcomp/1 | 0.075 | 0.185 | 2.47× | 0.221 | 2.95× | ok |
| bg/revcomp/5 | 0.071 | 0.158 | 2.23× | 0.246 | 3.46× | ok |
| bg/spectralnorm/1 | 0.099 | 0.246 | 2.48× | 0.317 | 3.20× | ok |
| box2d | 1.288 | 2.796 | 2.17× | 4.139 | 3.21× | ok |
| fmt | 0.373 | 1.072 | 2.87× | 1.549 | 4.15× | ok |
| hexxagon | 0.238 | 0.582 | 2.45× | 0.769 | 3.23× | ok |
| lambda | 0.039 | 0.122 | 3.13× | 0.148 | 3.79× | ok |
| minisat | 0.049 | 0.128 | 2.61× | 0.145 | 2.96× | ok |
| nlohmann-json | 0.304 | 0.821 | 2.70× | 1.311 | 4.31× | ok |
| pugixml | 0.207 | 0.442 | 2.14× | 0.726 | 3.51× | ok |
| pugixml-tests | 2.784 | 6.820 | 2.45× | 9.200 | 3.30× | ok |
| rapidjson | 0.088 | 0.235 | 2.67× | 0.294 | 3.34× | ok |
| re2 | 2.699 | 6.334 | 2.35× | 5.589 | 2.07× | ok |
| re2-test-re2 | 3.936 | 9.566 | 2.43× | 12.554 | 3.19× | ok |
| re2-test-search | 3.984 | 9.179 | 2.30× | 12.686 | 3.18× | ok |
| tramp3d-v4 | 0.561 | 2.320 | 4.14× | 1.421 | 2.53× | ok |


## Toolchains

- **gcc**: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- **clang**: Ubuntu clang version 21.1.8 (6ubuntu1)
- **valgrind**: valgrind-3.26.0

[Compiler build and codegen results](self-build.md) have their own measured revision.
