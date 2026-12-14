# Public benchmarks: AMD EPYC

Measured compiler: [`583c3b54b`](https://github.com/vishvananda/cppgm/commit/583c3b54b95852ea6de8812b1a04b965568d1548) · [CI run](https://github.com/vishvananda/cppgm/actions/runs/49226094049) · [Raw program results](results.json)

81 of 81 programs built with cppgm and g++ and agreed. Each number is the reference over cppgm, so above 1× means cppgm is smaller or faster.

CPU: AMD EPYC 9V74 80-Core Processor.

| Measure | vs g++ | Programs | vs clang++ | Programs |
| --- | ---: | ---: | ---: | ---: |
| Frontend CPU, `-fsyntax-only` | 2.20× | 79 | 2.90× | 79 |
| Compile CPU, `-O0` | 2.97× | 79 | 3.14× | 79 |
| Compile CPU, `-O3` | 4.10× | 80 | 3.83× | 80 |
| Compile peak RSS, `-O0` | 1.48× | 81 | 2.41× | 81 |
| Compile peak RSS, `-O3` | 1.75× | 81 | 2.52× | 81 |
| Executable size, `-O0` | 0.93× | 81 | 0.87× | 81 |
| Executable size, `-O3` | 0.97× | 81 | 0.93× | 81 |
| Run CPU, `-O0` | 1.21× | 81 | 1.25× | 81 |
| Run CPU, `-O3` | 1.01× | 80 | 1.02× | 80 |
| Run instructions, `-O3` | 1.05× | 43 | - | 0 |

O3 execution uses paired ABBA/BAAB blocks. GCC A/A CPU ratios ranged from 0.945 to 1.065; raw observations and block ratios are retained in the artifact.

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
| Adobe-C++/functionobjects | 0.083 | 0.295 | 3.55× | 0.221 | 2.66× | ok |
| Adobe-C++/loop_unroll | 0.066 | 0.613 | 9.29× | 0.234 | 3.55× | ok |
| Adobe-C++/simple_types_constant_folding | 0.074 | 0.676 | 9.14× | 0.289 | 3.91× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.073 | 0.520 | 7.12× | 0.243 | 3.33× | ok |
| Adobe-C++/stepanov_abstraction | 0.055 | 0.217 | 3.95× | 0.184 | 3.35× | ok |
| Adobe-C++/stepanov_vector | 0.094 | 0.312 | 3.32× | 0.253 | 2.69× | ok |
| Bullet | 5.918 | 20.118 | 3.40× | 19.222 | 3.25× | ok |
| CLAMR | 2.978 | 10.288 | 3.45× | 9.337 | 3.14× | ok |
| CoyoteBench/almabench | 0.035 | 0.082 | 2.34× | 0.094 | 2.69× | ok |
| CoyoteBench/fftbench | 0.130 | 0.292 | 2.25× | 0.418 | 3.22× | ok |
| CoyoteBench/huffbench | 0.036 | 0.099 | 2.75× | 0.115 | 3.19× | ok |
| CoyoteBench/lpbench | 0.035 | 0.083 | 2.37× | 0.095 | 2.71× | ok |
| DOE/HACCKernels | 0.133 | 0.311 | 2.34× | 0.395 | 2.97× | ok |
| DOE/HPCCG | 0.782 | 1.864 | 2.38× | 2.427 | 3.10× | ok |
| DOE/PENNANT | 2.034 | 4.922 | 2.42× | 5.311 | 2.61× | ok |
| DOE/miniFE | 0.709 | 2.444 | 3.45× | 3.119 | 4.40× | ok |
| Misc-C++-EH/spirit | 0.525 | 2.899 | 5.52× | 2.602 | 4.96× | ok |
| Misc-C++-Large/ray | 0.122 | 0.327 | 2.68× | 0.359 | 2.94× | ok |
| Misc-C++-Large/sphereflake | 0.108 | 0.245 | 2.27× | 0.317 | 2.94× | ok |
| Misc-C++/bigfib | 0.143 | 0.407 | 2.85× | 0.474 | 3.31× | ok |
| Misc-C++/oopack_v1p8 | 0.042 | 0.107 | 2.55× | 0.108 | 2.57× | ok |
| Misc-C++/stepanov_container | 0.188 | 0.676 | 3.60× | 0.586 | 3.12× | ok |
| Misc-C++/stepanov_v1p2 | 0.039 | 0.130 | 3.33× | 0.113 | 2.90× | ok |
| PAQ8p | 0.093 | 0.500 | 5.38× | 0.292 | 3.14× | ok |
| Prolangs-C++/life | 0.005 | 0.035 | — | 0.034 | — | ok |
| Prolangs-C++/ocean | 0.013 | 0.074 | 5.69× | 0.067 | 5.15× | ok |
| Prolangs-C++/primes | 0.007 | 0.028 | — | 0.032 | — | ok |
| Shootout-C++-EH/except | 0.100 | 0.194 | 1.94× | 0.300 | 3.00× | ok |
| Shootout-C++/ackermann | 0.096 | 0.192 | 2.00× | 0.261 | 2.72× | ok |
| Shootout-C++/ary3 | 0.104 | 0.222 | 2.13× | 0.376 | 3.62× | ok |
| Shootout-C++/fibo | 0.086 | 0.188 | 2.19× | 0.259 | 3.01× | ok |
| Shootout-C++/hash | 0.127 | 0.340 | 2.68× | 0.405 | 3.19× | ok |
| Shootout-C++/hash2 | 0.115 | 0.309 | 2.69× | 0.363 | 3.16× | ok |
| Shootout-C++/heapsort | 0.107 | 0.231 | 2.16× | 0.295 | 2.76× | ok |
| Shootout-C++/lists | 0.093 | 0.242 | 2.60× | 0.294 | 3.16× | ok |
| Shootout-C++/lists1 | 0.108 | 0.253 | 2.34× | 0.312 | 2.89× | ok |
| Shootout-C++/matrix | 0.080 | 0.182 | 2.27× | 0.300 | 3.75× | ok |
| Shootout-C++/methcall | 0.082 | 0.219 | 2.67× | 0.251 | 3.06× | ok |
| Shootout-C++/moments | 0.126 | 0.314 | 2.49× | 0.313 | 2.48× | ok |
| Shootout-C++/random | 0.112 | 0.216 | 1.93× | 0.300 | 2.68× | ok |
| Shootout-C++/sieve | 0.100 | 0.272 | 2.72× | 0.324 | 3.24× | ok |
| SmallPT | 0.035 | 0.105 | 3.00× | 0.103 | 2.94× | ok |
| Stanford/Bubblesort | 0.012 | 0.033 | 2.75× | 0.038 | 3.17× | ok |
| Stanford/FloatMM | 0.011 | 0.035 | 3.18× | 0.038 | 3.45× | ok |
| Stanford/Puzzle | 0.012 | 0.041 | 3.42× | 0.041 | 3.42× | ok |
| Stanford/Treesort | 0.011 | 0.036 | 3.27× | 0.040 | 3.64× | ok |
| bg/binarytrees/2 | 0.086 | 0.182 | 2.12× | 0.253 | 2.94× | ok |
| bg/fannkuchredux/3 | 0.040 | 0.085 | 2.12× | 0.103 | 2.57× | ok |
| bg/fasta/1 | 0.063 | 0.146 | 2.32× | 0.158 | 2.51× | ok |
| bg/fasta/2 | 0.061 | 0.142 | 2.33× | 0.185 | 3.03× | ok |
| bg/fasta/3 | 0.098 | 0.218 | 2.22× | 0.279 | 2.85× | ok |
| bg/fasta/4 | 0.097 | 0.173 | 1.78× | 0.255 | 2.63× | ok |
| bg/fasta/6 | 0.154 | 0.447 | 2.90× | 0.481 | 3.12× | ok |
| bg/mandelbrot/0 | 0.203 | 0.521 | 2.57× | 0.520 | 2.56× | ok |
| bg/mandelbrot/2 | 0.105 | 0.263 | 2.50× | 0.312 | 2.97× | ok |
| bg/mandelbrot/3 | 0.112 | 0.232 | 2.07× | 0.238 | 2.12× | ok |
| bg/mandelbrot/5 | 0.052 | 0.123 | 2.37× | 0.144 | 2.77× | ok |
| bg/mandelbrot/7 | 0.056 | 0.130 | 2.32× | 0.158 | 2.82× | ok |
| bg/mandelbrot/9 | 0.052 | 0.126 | 2.42× | 0.155 | 2.98× | ok |
| bg/nbody/1 | 0.035 | 0.118 | 3.37× | 0.106 | 3.03× | ok |
| bg/nbody/2 | 0.034 | 0.078 | 2.29× | 0.088 | 2.59× | ok |
| bg/nbody/3 | 0.032 | 0.089 | 2.78× | 0.087 | 2.72× | ok |
| bg/nbody/6 | 0.036 | 0.109 | 3.03× | 0.112 | 3.11× | ok |
| bg/pidigits/4 | 0.139 | 0.335 | 2.41× | 0.588 | 4.23× | ok |
| bg/pidigits/5 | 0.091 | 0.202 | 2.22× | 0.348 | 3.82× | ok |
| bg/revcomp/1 | 0.099 | 0.268 | 2.71× | 0.284 | 2.87× | ok |
| bg/revcomp/5 | 0.097 | 0.224 | 2.31× | 0.268 | 2.76× | ok |
| bg/spectralnorm/1 | 0.125 | 0.282 | 2.26× | 0.417 | 3.34× | ok |
| box2d | 1.954 | 4.975 | 2.55× | 6.987 | 3.58× | ok |
| fmt | 0.629 | 2.761 | 4.39× | 2.593 | 4.12× | ok |
| hexxagon | 0.330 | 0.781 | 2.37× | 1.062 | 3.22× | ok |
| lambda | 0.080 | 0.380 | 4.75× | 0.313 | 3.91× | ok |
| minisat | 0.078 | 0.337 | 4.32× | 0.307 | 3.94× | ok |
| nlohmann-json | 0.518 | 2.211 | 4.27× | 2.192 | 4.23× | ok |
| pugixml | 0.302 | 1.595 | 5.28× | 1.279 | 4.24× | ok |
| pugixml-tests | 4.734 | 17.345 | 3.66× | 16.463 | 3.48× | ok |
| rapidjson | 0.148 | 0.553 | 3.74× | 0.483 | 3.26× | ok |
| re2 | 4.017 | 12.255 | 3.05× | 8.230 | 2.05× | ok |
| re2-test-re2 | 5.824 | 17.319 | 2.97× | 20.207 | 3.47× | ok |
| re2-test-search | 6.122 | 17.220 | 2.81× | 17.403 | 2.84× | ok |
| tramp3d-v4 | 0.833 | 9.841 | 11.81× | 3.085 | 3.70× | ok |

### O3 compilation

| Program | cppgm (s) | GCC (s) | Speed vs GCC ↑ | Clang (s) | Speed vs Clang ↑ | Status |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Adobe-C++/functionobjects | 0.150 | 1.002 | 6.68× | 0.571 | 3.81× | ok |
| Adobe-C++/loop_unroll | 0.517 | 5.958 | 11.52× | 4.803 | 9.29× | ok |
| Adobe-C++/simple_types_constant_folding | 0.284 | 3.074 | 10.82× | 2.505 | 8.82× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.232 | 1.909 | 8.23× | 2.005 | 8.64× | ok |
| Adobe-C++/stepanov_abstraction | 0.125 | 1.294 | 10.35× | 0.548 | 4.38× | ok |
| Adobe-C++/stepanov_vector | 0.143 | 1.499 | 10.48× | 0.609 | 4.26× | ok |
| Bullet | 7.541 | 42.116 | 5.58× | 29.950 | 3.97× | ok |
| CLAMR | 5.221 | 26.096 | 5.00× | 19.176 | 3.67× | ok |
| CoyoteBench/almabench | 0.039 | 0.173 | 4.44× | 0.133 | 3.41× | ok |
| CoyoteBench/fftbench | 0.161 | 0.480 | 2.98× | 0.626 | 3.89× | ok |
| CoyoteBench/huffbench | 0.049 | 0.253 | 5.16× | 0.171 | 3.49× | ok |
| CoyoteBench/lpbench | 0.043 | 0.191 | 4.44× | 0.203 | 4.72× | ok |
| DOE/HACCKernels | 0.148 | 0.423 | 2.86× | 0.455 | 3.07× | ok |
| DOE/HPCCG | 0.838 | 2.647 | 3.16× | 3.355 | 4.00× | ok |
| DOE/PENNANT | 2.086 | 6.777 | 3.25× | 6.428 | 3.08× | ok |
| DOE/miniFE | 0.983 | 4.329 | 4.40× | 4.574 | 4.65× | ok |
| Misc-C++-EH/spirit | 0.836 | 4.442 | 5.31× | 3.693 | 4.42× | ok |
| Misc-C++-Large/ray | 0.131 | 0.521 | 3.98× | 0.410 | 3.13× | ok |
| Misc-C++-Large/sphereflake | 0.128 | 0.831 | 6.49× | 0.463 | 3.62× | ok |
| Misc-C++/bigfib | 0.171 | 0.571 | 3.34× | 0.608 | 3.56× | ok |
| Misc-C++/oopack_v1p8 | 0.048 | 0.207 | 4.31× | 0.183 | 3.81× | ok |
| Misc-C++/stepanov_container | 0.236 | 1.045 | 4.43× | 0.968 | 4.10× | ok |
| Misc-C++/stepanov_v1p2 | 0.047 | 0.274 | 5.83× | 0.250 | 5.32× | ok |
| PAQ8p | 0.345 | 4.465 | 12.94× | 1.863 | 5.40× | ok |
| Prolangs-C++/life | 0.011 | 0.109 | 9.91× | 0.074 | 6.73× | ok |
| Prolangs-C++/ocean | 0.025 | 0.217 | 8.68× | 0.132 | 5.28× | ok |
| Prolangs-C++/primes | 0.009 | 0.043 | — | 0.042 | — | ok |
| Shootout-C++-EH/except | 0.095 | 0.232 | 2.44× | 0.300 | 3.16× | ok |
| Shootout-C++/ackermann | 0.091 | 0.245 | 2.69× | 0.271 | 2.98× | ok |
| Shootout-C++/ary3 | 0.122 | 0.269 | 2.20× | 0.358 | 2.93× | ok |
| Shootout-C++/fibo | 0.090 | 0.228 | 2.53× | 0.273 | 3.03× | ok |
| Shootout-C++/hash | 0.146 | 0.444 | 3.04× | 0.489 | 3.35× | ok |
| Shootout-C++/hash2 | 0.136 | 0.425 | 3.12× | 0.501 | 3.68× | ok |
| Shootout-C++/heapsort | 0.110 | 0.280 | 2.55× | 0.319 | 2.90× | ok |
| Shootout-C++/lists | 0.103 | 0.273 | 2.65× | 0.362 | 3.51× | ok |
| Shootout-C++/lists1 | 0.116 | 0.299 | 2.58× | 0.353 | 3.04× | ok |
| Shootout-C++/matrix | 0.093 | 0.226 | 2.43× | 0.372 | 4.00× | ok |
| Shootout-C++/methcall | 0.086 | 0.221 | 2.57× | 0.268 | 3.12× | ok |
| Shootout-C++/moments | 0.125 | 0.386 | 3.09× | 0.409 | 3.27× | ok |
| Shootout-C++/random | 0.109 | 0.242 | 2.22× | 0.292 | 2.68× | ok |
| Shootout-C++/sieve | 0.104 | 0.264 | 2.54× | 0.349 | 3.36× | ok |
| SmallPT | 0.046 | 0.323 | 7.02× | 0.180 | 3.91× | ok |
| Stanford/Bubblesort | 0.015 | 0.062 | 4.13× | 0.057 | 3.80× | ok |
| Stanford/FloatMM | 0.015 | 0.070 | 4.67× | 0.074 | 4.93× | ok |
| Stanford/Puzzle | 0.025 | 0.134 | 5.36× | 0.129 | 5.16× | ok |
| Stanford/Treesort | 0.017 | 0.095 | 5.59× | 0.062 | 3.65× | ok |
| bg/binarytrees/2 | 0.088 | 0.444 | 5.05× | 0.271 | 3.08× | ok |
| bg/fannkuchredux/3 | 0.045 | 0.136 | 3.02× | 0.133 | 2.96× | ok |
| bg/fasta/1 | 0.069 | 0.174 | 2.52× | 0.200 | 2.90× | ok |
| bg/fasta/2 | 0.068 | 0.181 | 2.66× | 0.200 | 2.94× | ok |
| bg/fasta/3 | 0.102 | 0.250 | 2.45× | 0.311 | 3.05× | ok |
| bg/fasta/4 | 0.100 | 0.207 | 2.07× | 0.303 | 3.03× | ok |
| bg/fasta/6 | 0.169 | 0.494 | 2.92× | 0.577 | 3.41× | ok |
| bg/mandelbrot/0 | 0.201 | 0.721 | 3.59× | 0.737 | 3.67× | ok |
| bg/mandelbrot/2 | 0.113 | 0.334 | 2.96× | 0.350 | 3.10× | ok |
| bg/mandelbrot/3 | 0.116 | 0.274 | 2.36× | 0.362 | 3.12× | ok |
| bg/mandelbrot/5 | 0.058 | 0.165 | 2.84× | 0.175 | 3.02× | ok |
| bg/mandelbrot/7 | 0.070 | 0.217 | 3.10× | 0.222 | 3.17× | ok |
| bg/mandelbrot/9 | 0.062 | 0.204 | 3.29× | 0.207 | 3.34× | ok |
| bg/nbody/1 | 0.049 | 0.177 | 3.61× | 0.190 | 3.88× | ok |
| bg/nbody/2 | 0.042 | 0.144 | 3.43× | 0.157 | 3.74× | ok |
| bg/nbody/3 | 0.037 | 0.131 | 3.54× | 0.119 | 3.22× | ok |
| bg/nbody/6 | 0.051 | 0.190 | 3.73× | 0.196 | 3.84× | ok |
| bg/pidigits/4 | 0.145 | 0.376 | 2.59× | 0.599 | 4.13× | ok |
| bg/pidigits/5 | 0.102 | 0.249 | 2.44× | 0.378 | 3.71× | ok |
| bg/revcomp/1 | 0.103 | 0.278 | 2.70× | 0.325 | 3.16× | ok |
| bg/revcomp/5 | 0.101 | 0.279 | 2.76× | 0.312 | 3.09× | ok |
| bg/spectralnorm/1 | 0.132 | 0.375 | 2.84× | 0.472 | 3.58× | ok |
| box2d | 2.274 | 8.274 | 3.64× | 8.013 | 3.52× | ok |
| fmt | 1.040 | 5.869 | 5.64× | 5.322 | 5.12× | ok |
| hexxagon | 0.367 | 1.296 | 3.53× | 1.395 | 3.80× | ok |
| lambda | 0.135 | 1.228 | 9.10× | 0.691 | 5.12× | ok |
| minisat | 0.160 | 1.133 | 7.08× | 0.730 | 4.56× | ok |
| nlohmann-json | 0.871 | 3.857 | 4.43× | 3.462 | 3.97× | ok |
| pugixml | 0.693 | 5.924 | 8.55× | 4.489 | 6.48× | ok |
| pugixml-tests | 6.414 | 38.956 | 6.07× | 28.995 | 4.52× | ok |
| rapidjson | 0.266 | 1.334 | 5.02× | 0.811 | 3.05× | ok |
| re2 | 3.760 | 19.280 | 5.13× | 11.705 | 3.11× | ok |
| re2-test-re2 | 6.938 | 31.684 | 4.57× | 26.670 | 3.84× | ok |
| re2-test-search | 7.306 | 26.479 | 3.62× | 24.991 | 3.42× | ok |
| tramp3d-v4 | 2.578 | 19.867 | 7.71× | 14.952 | 5.80× | ok |

### Frontend only: -fsyntax-only

| Program | cppgm (s) | GCC (s) | Speed vs GCC ↑ | Clang (s) | Speed vs Clang ↑ | Status |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Adobe-C++/functionobjects | 0.078 | 0.166 | 2.13× | 0.190 | 2.44× | ok |
| Adobe-C++/loop_unroll | 0.047 | 0.126 | 2.68× | 0.136 | 2.89× | ok |
| Adobe-C++/simple_types_constant_folding | 0.051 | 0.131 | 2.57× | 0.145 | 2.84× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.050 | 0.119 | 2.38× | 0.131 | 2.62× | ok |
| Adobe-C++/stepanov_abstraction | 0.046 | 0.089 | 1.93× | 0.143 | 3.11× | ok |
| Adobe-C++/stepanov_vector | 0.080 | 0.144 | 1.80× | 0.203 | 2.54× | ok |
| Bullet | 5.464 | 12.568 | 2.30× | 16.469 | 3.01× | ok |
| CLAMR | 2.813 | 5.697 | 2.03× | 7.660 | 2.72× | ok |
| CoyoteBench/almabench | 0.034 | 0.068 | 2.00× | 0.088 | 2.59× | ok |
| CoyoteBench/fftbench | 0.127 | 0.261 | 2.06× | 0.376 | 2.96× | ok |
| CoyoteBench/huffbench | 0.035 | 0.080 | 2.29× | 0.122 | 3.49× | ok |
| CoyoteBench/lpbench | 0.035 | 0.069 | 1.97× | 0.089 | 2.54× | ok |
| DOE/HACCKernels | 0.129 | 0.275 | 2.13× | 0.368 | 2.85× | ok |
| DOE/HPCCG | 0.760 | 1.650 | 2.17× | 2.217 | 2.92× | ok |
| DOE/PENNANT | 1.782 | 3.999 | 2.24× | 4.483 | 2.52× | ok |
| DOE/miniFE | 0.654 | 1.665 | 2.55× | 2.497 | 3.82× | ok |
| Misc-C++-EH/spirit | 0.434 | 0.998 | 2.30× | 1.486 | 3.42× | ok |
| Misc-C++-Large/ray | 0.118 | 0.268 | 2.27× | 0.327 | 2.77× | ok |
| Misc-C++-Large/sphereflake | 0.104 | 0.220 | 2.12× | 0.300 | 2.88× | ok |
| Misc-C++/bigfib | 0.130 | 0.277 | 2.13× | 0.416 | 3.20× | ok |
| Misc-C++/oopack_v1p8 | 0.039 | 0.079 | 2.03× | 0.097 | 2.49× | ok |
| Misc-C++/stepanov_container | 0.165 | 0.395 | 2.39× | 0.506 | 3.07× | ok |
| Misc-C++/stepanov_v1p2 | 0.039 | 0.073 | 1.87× | 0.094 | 2.41× | ok |
| PAQ8p | 0.056 | 0.138 | 2.46× | 0.201 | 3.59× | ok |
| Prolangs-C++/life | 0.004 | 0.012 | — | 0.024 | — | ok |
| Prolangs-C++/ocean | 0.011 | 0.028 | 2.55× | 0.045 | 4.09× | ok |
| Prolangs-C++/primes | 0.007 | 0.021 | — | 0.030 | — | ok |
| Shootout-C++-EH/except | 0.097 | 0.193 | 1.99× | 0.282 | 2.91× | ok |
| Shootout-C++/ackermann | 0.096 | 0.191 | 1.99× | 0.251 | 2.61× | ok |
| Shootout-C++/ary3 | 0.102 | 0.203 | 1.99× | 0.358 | 3.51× | ok |
| Shootout-C++/fibo | 0.086 | 0.191 | 2.22× | 0.246 | 2.86× | ok |
| Shootout-C++/hash | 0.122 | 0.264 | 2.16× | 0.341 | 2.80× | ok |
| Shootout-C++/hash2 | 0.109 | 0.236 | 2.17× | 0.324 | 2.97× | ok |
| Shootout-C++/heapsort | 0.109 | 0.223 | 2.05× | 0.288 | 2.64× | ok |
| Shootout-C++/lists | 0.090 | 0.205 | 2.28× | 0.266 | 2.96× | ok |
| Shootout-C++/lists1 | 0.106 | 0.211 | 1.99× | 0.277 | 2.61× | ok |
| Shootout-C++/matrix | 0.080 | 0.176 | 2.20× | 0.292 | 3.65× | ok |
| Shootout-C++/methcall | 0.080 | 0.221 | 2.76× | 0.241 | 3.01× | ok |
| Shootout-C++/moments | 0.120 | 0.252 | 2.10× | 0.286 | 2.38× | ok |
| Shootout-C++/random | 0.122 | 0.229 | 1.88× | 0.287 | 2.35× | ok |
| Shootout-C++/sieve | 0.095 | 0.197 | 2.07× | 0.294 | 3.09× | ok |
| SmallPT | 0.034 | 0.072 | 2.12× | 0.093 | 2.74× | ok |
| Stanford/Bubblesort | 0.012 | 0.029 | 2.42× | 0.037 | 3.08× | ok |
| Stanford/FloatMM | 0.011 | 0.029 | 2.64× | 0.036 | 3.27× | ok |
| Stanford/Puzzle | 0.012 | 0.030 | 2.50× | 0.037 | 3.08× | ok |
| Stanford/Treesort | 0.012 | 0.030 | 2.50× | 0.037 | 3.08× | ok |
| bg/binarytrees/2 | 0.084 | 0.178 | 2.12× | 0.244 | 2.90× | ok |
| bg/fannkuchredux/3 | 0.040 | 0.073 | 1.82× | 0.098 | 2.45× | ok |
| bg/fasta/1 | 0.060 | 0.118 | 1.97× | 0.146 | 2.43× | ok |
| bg/fasta/2 | 0.060 | 0.114 | 1.90× | 0.156 | 2.60× | ok |
| bg/fasta/3 | 0.097 | 0.208 | 2.14× | 0.262 | 2.70× | ok |
| bg/fasta/4 | 0.099 | 0.172 | 1.74× | 0.211 | 2.13× | ok |
| bg/fasta/6 | 0.145 | 0.308 | 2.12× | 0.421 | 2.90× | ok |
| bg/mandelbrot/0 | 0.179 | 0.360 | 2.01× | 0.460 | 2.57× | ok |
| bg/mandelbrot/2 | 0.102 | 0.236 | 2.31× | 0.292 | 2.86× | ok |
| bg/mandelbrot/3 | 0.110 | 0.225 | 2.05× | 0.228 | 2.07× | ok |
| bg/mandelbrot/5 | 0.050 | 0.101 | 2.02× | 0.133 | 2.66× | ok |
| bg/mandelbrot/7 | 0.053 | 0.096 | 1.81× | 0.141 | 2.66× | ok |
| bg/mandelbrot/9 | 0.052 | 0.093 | 1.79× | 0.137 | 2.63× | ok |
| bg/nbody/1 | 0.034 | 0.072 | 2.12× | 0.090 | 2.65× | ok |
| bg/nbody/2 | 0.033 | 0.066 | 2.00× | 0.083 | 2.52× | ok |
| bg/nbody/3 | 0.032 | 0.080 | 2.50× | 0.082 | 2.56× | ok |
| bg/nbody/6 | 0.035 | 0.067 | 1.91× | 0.094 | 2.69× | ok |
| bg/pidigits/4 | 0.137 | 0.302 | 2.20× | 0.440 | 3.21× | ok |
| bg/pidigits/5 | 0.088 | 0.195 | 2.22× | 0.326 | 3.70× | ok |
| bg/revcomp/1 | 0.094 | 0.209 | 2.22× | 0.257 | 2.73× | ok |
| bg/revcomp/5 | 0.092 | 0.181 | 1.97× | 0.243 | 2.64× | ok |
| bg/spectralnorm/1 | 0.125 | 0.257 | 2.06× | 0.391 | 3.13× | ok |
| box2d | 1.686 | 3.546 | 2.10× | 5.487 | 3.25× | ok |
| fmt | 0.554 | 1.348 | 2.43× | 2.142 | 3.87× | ok |
| hexxagon | 0.324 | 0.671 | 2.07× | 1.063 | 3.28× | ok |
| lambda | 0.063 | 0.161 | 2.56× | 0.226 | 3.59× | ok |
| minisat | 0.066 | 0.167 | 2.53× | 0.206 | 3.12× | ok |
| nlohmann-json | 0.401 | 1.016 | 2.53× | 1.680 | 4.19× | ok |
| pugixml | 0.261 | 0.633 | 2.43× | 0.932 | 3.57× | ok |
| pugixml-tests | 3.837 | 9.163 | 2.39× | 13.135 | 3.42× | ok |
| rapidjson | 0.120 | 0.279 | 2.33× | 0.394 | 3.28× | ok |
| re2 | 3.744 | 7.592 | 2.03× | 6.984 | 1.87× | ok |
| re2-test-re2 | 5.473 | 11.422 | 2.09× | 16.602 | 3.03× | ok |
| re2-test-search | 5.331 | 12.252 | 2.30× | 16.882 | 3.17× | ok |
| tramp3d-v4 | 0.504 | 2.845 | 5.64× | 1.843 | 3.66× | ok |


## Toolchains

- **gcc**: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- **clang**: Ubuntu clang version 21.1.8 (6ubuntu1)
- **valgrind**: valgrind-3.26.0

[Compiler build and codegen results](self-build.md) have their own measured revision.
