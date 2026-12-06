# Public benchmarks: Intel (GitHub)

Measured compiler: [`7168d7432`](https://github.com/vishvananda/cppgm/commit/7168d7432d2f4b6a49eb97a5e5077f339001dbc9) · [CI run](https://github.com/vishvananda/cppgm/actions/runs/47600946173) · [Raw program results](results.json)

81 of 81 programs built with cppgm and g++ and agreed. Each number is the reference over cppgm, so above 1× means cppgm is smaller or faster.

CPU: Intel(R) Xeon(R) 6975P-C.

| Measure | vs g++ | Programs | vs clang++ | Programs |
| --- | ---: | ---: | ---: | ---: |
| Frontend CPU, `-fsyntax-only` | 2.29× | 75 | 2.92× | 75 |
| Compile CPU, `-O0` | 3.15× | 76 | 3.10× | 76 |
| Compile CPU, `-O3` | 4.27× | 80 | 3.84× | 80 |
| Compile peak RSS, `-O0` | 1.42× | 81 | 2.16× | 81 |
| Compile peak RSS, `-O3` | 1.68× | 81 | 2.25× | 81 |
| Executable size, `-O0` | 0.93× | 81 | 0.87× | 81 |
| Executable size, `-O3` | 0.97× | 81 | 0.93× | 81 |
| Run CPU, `-O0` | 1.12× | 81 | 1.07× | 81 |
| Run CPU, `-O3` | 1.01× | 80 | 1.02× | 80 |
| Run instructions, `-O3` | 1.05× | 43 | - | 0 |

O3 execution uses paired ABBA/BAAB blocks. GCC A/A CPU ratios ranged from 0.883 to 1.103; raw observations and block ratios are retained in the artifact.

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
| Adobe-C++/functionobjects | 0.066 | 0.252 | 3.82× | 0.181 | 2.74× | ok |
| Adobe-C++/loop_unroll | 0.054 | 0.563 | 10.43× | 0.171 | 3.17× | ok |
| Adobe-C++/simple_types_constant_folding | 0.060 | 0.653 | 10.88× | 0.210 | 3.50× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.047 | 0.472 | 10.04× | 0.185 | 3.94× | ok |
| Adobe-C++/stepanov_abstraction | 0.038 | 0.168 | 4.42× | 0.108 | 2.84× | ok |
| Adobe-C++/stepanov_vector | 0.063 | 0.303 | 4.81× | 0.194 | 3.08× | ok |
| Bullet | 4.425 | 18.483 | 4.18× | 17.282 | 3.91× | ok |
| CLAMR | 2.573 | 9.740 | 3.79× | 7.129 | 2.77× | ok |
| CoyoteBench/almabench | 0.029 | 0.068 | 2.34× | 0.076 | 2.62× | ok |
| CoyoteBench/fftbench | 0.104 | 0.252 | 2.42× | 0.343 | 3.30× | ok |
| CoyoteBench/huffbench | 0.027 | 0.066 | 2.44× | 0.088 | 3.26× | ok |
| CoyoteBench/lpbench | 0.030 | 0.075 | 2.50× | 0.088 | 2.93× | ok |
| DOE/HACCKernels | 0.105 | 0.293 | 2.79× | 0.321 | 3.06× | ok |
| DOE/HPCCG | 0.703 | 1.567 | 2.23× | 2.330 | 3.31× | ok |
| DOE/PENNANT | 1.378 | 3.754 | 2.72× | 3.894 | 2.83× | ok |
| DOE/miniFE | 0.606 | 2.153 | 3.55× | 2.184 | 3.60× | ok |
| Misc-C++-EH/spirit | 0.482 | 2.696 | 5.59× | 1.950 | 4.05× | ok |
| Misc-C++-Large/ray | 0.105 | 0.276 | 2.63× | 0.347 | 3.30× | ok |
| Misc-C++-Large/sphereflake | 0.087 | 0.212 | 2.44× | 0.275 | 3.16× | ok |
| Misc-C++/bigfib | 0.122 | 0.361 | 2.96× | 0.429 | 3.52× | ok |
| Misc-C++/oopack_v1p8 | 0.029 | 0.098 | 3.38× | 0.084 | 2.90× | ok |
| Misc-C++/stepanov_container | 0.144 | 0.565 | 3.92× | 0.448 | 3.11× | ok |
| Misc-C++/stepanov_v1p2 | 0.028 | 0.108 | 3.86× | 0.088 | 3.14× | ok |
| PAQ8p | 0.061 | 0.422 | 6.92× | 0.205 | 3.36× | ok |
| Prolangs-C++/life | 0.004 | 0.032 | — | 0.028 | — | ok |
| Prolangs-C++/ocean | 0.011 | 0.064 | 5.82× | 0.048 | 4.36× | ok |
| Prolangs-C++/primes | 0.005 | 0.022 | — | 0.024 | — | ok |
| Shootout-C++-EH/except | 0.073 | 0.165 | 2.26× | 0.205 | 2.81× | ok |
| Shootout-C++/ackermann | 0.067 | 0.145 | 2.16× | 0.242 | 3.61× | ok |
| Shootout-C++/ary3 | 0.074 | 0.189 | 2.55× | 0.225 | 3.04× | ok |
| Shootout-C++/fibo | 0.070 | 0.158 | 2.26× | 0.228 | 3.26× | ok |
| Shootout-C++/hash | 0.106 | 0.300 | 2.83× | 0.335 | 3.16× | ok |
| Shootout-C++/hash2 | 0.096 | 0.269 | 2.80× | 0.288 | 3.00× | ok |
| Shootout-C++/heapsort | 0.093 | 0.185 | 1.99× | 0.245 | 2.63× | ok |
| Shootout-C++/lists | 0.072 | 0.193 | 2.68× | 0.263 | 3.65× | ok |
| Shootout-C++/lists1 | 0.082 | 0.253 | 3.09× | 0.250 | 3.05× | ok |
| Shootout-C++/matrix | 0.062 | 0.143 | 2.31× | 0.194 | 3.13× | ok |
| Shootout-C++/methcall | 0.066 | 0.151 | 2.29× | 0.190 | 2.88× | ok |
| Shootout-C++/moments | 0.089 | 0.238 | 2.67× | 0.250 | 2.81× | ok |
| Shootout-C++/random | 0.080 | 0.168 | 2.10× | 0.234 | 2.92× | ok |
| Shootout-C++/sieve | 0.083 | 0.221 | 2.66× | 0.278 | 3.35× | ok |
| SmallPT | 0.029 | 0.092 | 3.17× | 0.077 | 2.66× | ok |
| Stanford/Bubblesort | 0.008 | 0.025 | — | 0.030 | — | ok |
| Stanford/FloatMM | 0.008 | 0.025 | — | 0.030 | — | ok |
| Stanford/Puzzle | 0.010 | 0.032 | 3.20× | 0.032 | 3.20× | ok |
| Stanford/Treesort | 0.009 | 0.027 | — | 0.034 | — | ok |
| bg/binarytrees/2 | 0.064 | 0.148 | 2.31× | 0.201 | 3.14× | ok |
| bg/fannkuchredux/3 | 0.033 | 0.073 | 2.21× | 0.085 | 2.58× | ok |
| bg/fasta/1 | 0.052 | 0.124 | 2.38× | 0.137 | 2.63× | ok |
| bg/fasta/2 | 0.048 | 0.115 | 2.40× | 0.119 | 2.48× | ok |
| bg/fasta/3 | 0.078 | 0.180 | 2.31× | 0.238 | 3.05× | ok |
| bg/fasta/4 | 0.072 | 0.146 | 2.03× | 0.190 | 2.64× | ok |
| bg/fasta/6 | 0.128 | 0.400 | 3.12× | 0.391 | 3.05× | ok |
| bg/mandelbrot/0 | 0.134 | 0.416 | 3.10× | 0.408 | 3.04× | ok |
| bg/mandelbrot/2 | 0.085 | 0.202 | 2.38× | 0.261 | 3.07× | ok |
| bg/mandelbrot/3 | 0.083 | 0.191 | 2.30× | 0.259 | 3.12× | ok |
| bg/mandelbrot/5 | 0.047 | 0.098 | 2.09× | 0.117 | 2.49× | ok |
| bg/mandelbrot/7 | 0.046 | 0.117 | 2.54× | 0.121 | 2.63× | ok |
| bg/mandelbrot/9 | 0.043 | 0.111 | 2.58× | 0.124 | 2.88× | ok |
| bg/nbody/1 | 0.028 | 0.099 | 3.54× | 0.088 | 3.14× | ok |
| bg/nbody/2 | 0.024 | 0.066 | 2.75× | 0.075 | 3.12× | ok |
| bg/nbody/3 | 0.025 | 0.064 | 2.56× | 0.074 | 2.96× | ok |
| bg/nbody/6 | 0.028 | 0.095 | 3.39× | 0.091 | 3.25× | ok |
| bg/pidigits/4 | 0.113 | 0.299 | 2.65× | 0.356 | 3.15× | ok |
| bg/pidigits/5 | 0.074 | 0.163 | 2.20× | 0.255 | 3.45× | ok |
| bg/revcomp/1 | 0.081 | 0.210 | 2.59× | 0.264 | 3.26× | ok |
| bg/revcomp/5 | 0.077 | 0.191 | 2.48× | 0.212 | 2.75× | ok |
| bg/spectralnorm/1 | 0.115 | 0.244 | 2.12× | 0.355 | 3.09× | ok |
| box2d | 1.347 | 4.076 | 3.03× | 3.432 | 2.55× | ok |
| fmt | 0.542 | 2.409 | 4.44× | 1.761 | 3.25× | ok |
| hexxagon | 0.261 | 0.657 | 2.52× | 0.730 | 2.80× | ok |
| lambda | 0.047 | 0.271 | 5.77× | 0.188 | 4.00× | ok |
| minisat | 0.065 | 0.260 | 4.00× | 0.214 | 3.29× | ok |
| nlohmann-json | 0.412 | 1.760 | 4.27× | 1.696 | 4.12× | ok |
| pugixml | 0.275 | 1.256 | 4.57× | 1.043 | 3.79× | ok |
| pugixml-tests | 3.295 | 14.502 | 4.40× | 13.093 | 3.97× | ok |
| rapidjson | 0.134 | 0.452 | 3.37× | 0.358 | 2.67× | ok |
| re2 | 3.087 | 10.407 | 3.37× | 6.654 | 2.16× | ok |
| re2-test-re2 | 4.738 | 15.369 | 3.24× | 15.318 | 3.23× | ok |
| re2-test-search | 4.605 | 14.657 | 3.18× | 14.681 | 3.19× | ok |
| tramp3d-v4 | 0.930 | 7.039 | 7.57× | 2.687 | 2.89× | ok |

### O3 compilation

| Program | cppgm (s) | GCC (s) | Speed vs GCC ↑ | Clang (s) | Speed vs Clang ↑ | Status |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Adobe-C++/functionobjects | 0.127 | 0.827 | 6.51× | 0.493 | 3.88× | ok |
| Adobe-C++/loop_unroll | 0.452 | 5.522 | 12.22× | 4.071 | 9.01× | ok |
| Adobe-C++/simple_types_constant_folding | 0.254 | 3.175 | 12.50× | 2.565 | 10.10× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.238 | 2.241 | 9.42× | 1.808 | 7.60× | ok |
| Adobe-C++/stepanov_abstraction | 0.099 | 0.922 | 9.31× | 0.445 | 4.49× | ok |
| Adobe-C++/stepanov_vector | 0.106 | 1.203 | 11.35× | 0.521 | 4.92× | ok |
| Bullet | 6.341 | 36.649 | 5.78× | 26.892 | 4.24× | ok |
| CLAMR | 4.182 | 24.264 | 5.80× | 18.207 | 4.35× | ok |
| CoyoteBench/almabench | 0.036 | 0.146 | 4.06× | 0.110 | 3.06× | ok |
| CoyoteBench/fftbench | 0.133 | 0.416 | 3.13× | 0.496 | 3.73× | ok |
| CoyoteBench/huffbench | 0.038 | 0.194 | 5.11× | 0.135 | 3.55× | ok |
| CoyoteBench/lpbench | 0.038 | 0.190 | 5.00× | 0.207 | 5.45× | ok |
| DOE/HACCKernels | 0.114 | 0.409 | 3.59× | 0.378 | 3.32× | ok |
| DOE/HPCCG | 0.760 | 2.205 | 2.90× | 2.569 | 3.38× | ok |
| DOE/PENNANT | 1.731 | 5.927 | 3.42× | 5.925 | 3.42× | ok |
| DOE/miniFE | 0.914 | 4.120 | 4.51× | 3.392 | 3.71× | ok |
| Misc-C++-EH/spirit | 0.621 | 3.895 | 6.27× | 3.597 | 5.79× | ok |
| Misc-C++-Large/ray | 0.116 | 0.486 | 4.19× | 0.415 | 3.58× | ok |
| Misc-C++-Large/sphereflake | 0.112 | 0.719 | 6.42× | 0.380 | 3.39× | ok |
| Misc-C++/bigfib | 0.154 | 0.539 | 3.50× | 0.454 | 2.95× | ok |
| Misc-C++/oopack_v1p8 | 0.036 | 0.171 | 4.75× | 0.153 | 4.25× | ok |
| Misc-C++/stepanov_container | 0.195 | 0.834 | 4.28× | 0.801 | 4.11× | ok |
| Misc-C++/stepanov_v1p2 | 0.038 | 0.197 | 5.18× | 0.185 | 4.87× | ok |
| PAQ8p | 0.302 | 3.623 | 12.00× | 1.554 | 5.15× | ok |
| Prolangs-C++/life | 0.010 | 0.104 | 10.40× | 0.071 | 7.10× | ok |
| Prolangs-C++/ocean | 0.022 | 0.210 | 9.55× | 0.121 | 5.50× | ok |
| Prolangs-C++/primes | 0.007 | 0.033 | — | 0.032 | — | ok |
| Shootout-C++-EH/except | 0.070 | 0.196 | 2.80× | 0.222 | 3.17× | ok |
| Shootout-C++/ackermann | 0.070 | 0.181 | 2.59× | 0.239 | 3.41× | ok |
| Shootout-C++/ary3 | 0.079 | 0.222 | 2.81× | 0.249 | 3.15× | ok |
| Shootout-C++/fibo | 0.076 | 0.204 | 2.68× | 0.247 | 3.25× | ok |
| Shootout-C++/hash | 0.126 | 0.401 | 3.18× | 0.439 | 3.48× | ok |
| Shootout-C++/hash2 | 0.117 | 0.398 | 3.40× | 0.412 | 3.52× | ok |
| Shootout-C++/heapsort | 0.094 | 0.218 | 2.32× | 0.256 | 2.72× | ok |
| Shootout-C++/lists | 0.082 | 0.221 | 2.70× | 0.253 | 3.09× | ok |
| Shootout-C++/lists1 | 0.091 | 0.300 | 3.30× | 0.286 | 3.14× | ok |
| Shootout-C++/matrix | 0.071 | 0.195 | 2.75× | 0.285 | 4.01× | ok |
| Shootout-C++/methcall | 0.064 | 0.188 | 2.94× | 0.203 | 3.17× | ok |
| Shootout-C++/moments | 0.101 | 0.297 | 2.94× | 0.310 | 3.07× | ok |
| Shootout-C++/random | 0.089 | 0.192 | 2.16× | 0.278 | 3.12× | ok |
| Shootout-C++/sieve | 0.089 | 0.246 | 2.76× | 0.322 | 3.62× | ok |
| SmallPT | 0.038 | 0.287 | 7.55× | 0.153 | 4.03× | ok |
| Stanford/Bubblesort | 0.011 | 0.051 | 4.64× | 0.047 | 4.27× | ok |
| Stanford/FloatMM | 0.012 | 0.058 | 4.83× | 0.066 | 5.50× | ok |
| Stanford/Puzzle | 0.021 | 0.116 | 5.52× | 0.109 | 5.19× | ok |
| Stanford/Treesort | 0.014 | 0.079 | 5.64× | 0.052 | 3.71× | ok |
| bg/binarytrees/2 | 0.075 | 0.445 | 5.93× | 0.221 | 2.95× | ok |
| bg/fannkuchredux/3 | 0.038 | 0.122 | 3.21× | 0.115 | 3.03× | ok |
| bg/fasta/1 | 0.058 | 0.155 | 2.67× | 0.175 | 3.02× | ok |
| bg/fasta/2 | 0.055 | 0.152 | 2.76× | 0.174 | 3.16× | ok |
| bg/fasta/3 | 0.085 | 0.224 | 2.64× | 0.269 | 3.16× | ok |
| bg/fasta/4 | 0.076 | 0.179 | 2.36× | 0.242 | 3.18× | ok |
| bg/fasta/6 | 0.145 | 0.435 | 3.00× | 0.491 | 3.39× | ok |
| bg/mandelbrot/0 | 0.172 | 0.612 | 3.56× | 0.661 | 3.84× | ok |
| bg/mandelbrot/2 | 0.091 | 0.253 | 2.78× | 0.292 | 3.21× | ok |
| bg/mandelbrot/3 | 0.089 | 0.212 | 2.38× | 0.279 | 3.13× | ok |
| bg/mandelbrot/5 | 0.054 | 0.149 | 2.76× | 0.158 | 2.93× | ok |
| bg/mandelbrot/7 | 0.056 | 0.183 | 3.27× | 0.183 | 3.27× | ok |
| bg/mandelbrot/9 | 0.053 | 0.181 | 3.42× | 0.159 | 3.00× | ok |
| bg/nbody/1 | 0.044 | 0.158 | 3.59× | 0.165 | 3.75× | ok |
| bg/nbody/2 | 0.033 | 0.115 | 3.48× | 0.119 | 3.61× | ok |
| bg/nbody/3 | 0.031 | 0.106 | 3.42× | 0.104 | 3.35× | ok |
| bg/nbody/6 | 0.041 | 0.155 | 3.78× | 0.169 | 4.12× | ok |
| bg/pidigits/4 | 0.128 | 0.332 | 2.59× | 0.403 | 3.15× | ok |
| bg/pidigits/5 | 0.077 | 0.195 | 2.53× | 0.268 | 3.48× | ok |
| bg/revcomp/1 | 0.087 | 0.252 | 2.90× | 0.316 | 3.63× | ok |
| bg/revcomp/5 | 0.085 | 0.223 | 2.62× | 0.243 | 2.86× | ok |
| bg/spectralnorm/1 | 0.108 | 0.330 | 3.06× | 0.404 | 3.74× | ok |
| box2d | 1.730 | 7.509 | 4.34× | 4.615 | 2.67× | ok |
| fmt | 0.969 | 5.183 | 5.35× | 3.638 | 3.75× | ok |
| hexxagon | 0.267 | 1.056 | 3.96× | 0.957 | 3.58× | ok |
| lambda | 0.112 | 1.086 | 9.70× | 0.501 | 4.47× | ok |
| minisat | 0.145 | 0.910 | 6.28× | 0.665 | 4.59× | ok |
| nlohmann-json | 0.792 | 3.238 | 4.09× | 2.981 | 3.76× | ok |
| pugixml | 0.711 | 5.419 | 7.62× | 4.017 | 5.65× | ok |
| pugixml-tests | 4.974 | 34.637 | 6.96× | 25.262 | 5.08× | ok |
| rapidjson | 0.231 | 1.062 | 4.60× | 0.740 | 3.20× | ok |
| re2 | 2.978 | 17.857 | 6.00× | 10.084 | 3.39× | ok |
| re2-test-re2 | 5.889 | 27.376 | 4.65× | 22.390 | 3.80× | ok |
| re2-test-search | 5.738 | 24.034 | 4.19× | 20.553 | 3.58× | ok |
| tramp3d-v4 | 2.611 | 19.632 | 7.52× | 14.092 | 5.40× | ok |

### Frontend only: -fsyntax-only

| Program | cppgm (s) | GCC (s) | Speed vs GCC ↑ | Clang (s) | Speed vs Clang ↑ | Status |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Adobe-C++/functionobjects | 0.059 | 0.125 | 2.12× | 0.155 | 2.63× | ok |
| Adobe-C++/loop_unroll | 0.037 | 0.101 | 2.73× | 0.100 | 2.70× | ok |
| Adobe-C++/simple_types_constant_folding | 0.041 | 0.101 | 2.46× | 0.109 | 2.66× | ok |
| Adobe-C++/simple_types_loop_invariant | 0.035 | 0.093 | 2.66× | 0.101 | 2.89× | ok |
| Adobe-C++/stepanov_abstraction | 0.032 | 0.065 | 2.03× | 0.087 | 2.72× | ok |
| Adobe-C++/stepanov_vector | 0.055 | 0.134 | 2.44× | 0.157 | 2.85× | ok |
| Bullet | 4.423 | 11.461 | 2.59× | 14.318 | 3.24× | ok |
| CLAMR | 2.245 | 5.339 | 2.38× | 5.823 | 2.59× | ok |
| CoyoteBench/almabench | 0.029 | 0.054 | 1.86× | 0.071 | 2.45× | ok |
| CoyoteBench/fftbench | 0.098 | 0.223 | 2.28× | 0.334 | 3.41× | ok |
| CoyoteBench/huffbench | 0.027 | 0.055 | 2.04× | 0.084 | 3.11× | ok |
| CoyoteBench/lpbench | 0.030 | 0.060 | 2.00× | 0.081 | 2.70× | ok |
| DOE/HACCKernels | 0.103 | 0.259 | 2.51× | 0.298 | 2.89× | ok |
| DOE/HPCCG | 0.680 | 1.338 | 1.97× | 2.175 | 3.20× | ok |
| DOE/PENNANT | 1.265 | 2.813 | 2.22× | 3.466 | 2.74× | ok |
| DOE/miniFE | 0.552 | 1.467 | 2.66× | 1.609 | 2.91× | ok |
| Misc-C++-EH/spirit | 0.330 | 0.988 | 2.99× | 1.330 | 4.03× | ok |
| Misc-C++-Large/ray | 0.100 | 0.230 | 2.30× | 0.320 | 3.20× | ok |
| Misc-C++-Large/sphereflake | 0.084 | 0.184 | 2.19× | 0.266 | 3.17× | ok |
| Misc-C++/bigfib | 0.111 | 0.237 | 2.14× | 0.362 | 3.26× | ok |
| Misc-C++/oopack_v1p8 | 0.028 | 0.064 | 2.29× | 0.075 | 2.68× | ok |
| Misc-C++/stepanov_container | 0.130 | 0.335 | 2.58× | 0.377 | 2.90× | ok |
| Misc-C++/stepanov_v1p2 | 0.026 | 0.057 | 2.19× | 0.075 | 2.88× | ok |
| PAQ8p | 0.041 | 0.108 | 2.63× | 0.116 | 2.83× | ok |
| Prolangs-C++/life | 0.003 | 0.010 | — | 0.021 | — | ok |
| Prolangs-C++/ocean | 0.009 | 0.022 | — | 0.032 | — | ok |
| Prolangs-C++/primes | 0.005 | 0.014 | — | 0.022 | — | ok |
| Shootout-C++-EH/except | 0.074 | 0.162 | 2.19× | 0.194 | 2.62× | ok |
| Shootout-C++/ackermann | 0.067 | 0.146 | 2.18× | 0.223 | 3.33× | ok |
| Shootout-C++/ary3 | 0.071 | 0.172 | 2.42× | 0.209 | 2.94× | ok |
| Shootout-C++/fibo | 0.071 | 0.161 | 2.27× | 0.217 | 3.06× | ok |
| Shootout-C++/hash | 0.098 | 0.228 | 2.33× | 0.306 | 3.12× | ok |
| Shootout-C++/hash2 | 0.090 | 0.198 | 2.20× | 0.253 | 2.81× | ok |
| Shootout-C++/heapsort | 0.094 | 0.189 | 2.01× | 0.236 | 2.51× | ok |
| Shootout-C++/lists | 0.069 | 0.161 | 2.33× | 0.238 | 3.45× | ok |
| Shootout-C++/lists1 | 0.078 | 0.204 | 2.62× | 0.225 | 2.88× | ok |
| Shootout-C++/matrix | 0.062 | 0.141 | 2.27× | 0.184 | 2.97× | ok |
| Shootout-C++/methcall | 0.065 | 0.149 | 2.29× | 0.183 | 2.82× | ok |
| Shootout-C++/moments | 0.085 | 0.187 | 2.20× | 0.227 | 2.67× | ok |
| Shootout-C++/random | 0.081 | 0.167 | 2.06× | 0.224 | 2.77× | ok |
| Shootout-C++/sieve | 0.080 | 0.182 | 2.27× | 0.291 | 3.64× | ok |
| SmallPT | 0.028 | 0.062 | 2.21× | 0.070 | 2.50× | ok |
| Stanford/Bubblesort | 0.009 | 0.022 | — | 0.029 | — | ok |
| Stanford/FloatMM | 0.009 | 0.021 | — | 0.029 | — | ok |
| Stanford/Puzzle | 0.010 | 0.022 | 2.20× | 0.030 | 3.00× | ok |
| Stanford/Treesort | 0.009 | 0.021 | — | 0.033 | — | ok |
| bg/binarytrees/2 | 0.064 | 0.148 | 2.31× | 0.193 | 3.02× | ok |
| bg/fannkuchredux/3 | 0.033 | 0.063 | 1.91× | 0.081 | 2.45× | ok |
| bg/fasta/1 | 0.050 | 0.099 | 1.98× | 0.124 | 2.48× | ok |
| bg/fasta/2 | 0.046 | 0.091 | 1.98× | 0.109 | 2.37× | ok |
| bg/fasta/3 | 0.076 | 0.171 | 2.25× | 0.225 | 2.96× | ok |
| bg/fasta/4 | 0.071 | 0.141 | 1.99× | 0.187 | 2.63× | ok |
| bg/fasta/6 | 0.118 | 0.266 | 2.25× | 0.344 | 2.92× | ok |
| bg/mandelbrot/0 | 0.124 | 0.277 | 2.23× | 0.358 | 2.89× | ok |
| bg/mandelbrot/2 | 0.083 | 0.183 | 2.20× | 0.258 | 3.11× | ok |
| bg/mandelbrot/3 | 0.083 | 0.185 | 2.23× | 0.246 | 2.96× | ok |
| bg/mandelbrot/5 | 0.046 | 0.080 | 1.74× | 0.117 | 2.54× | ok |
| bg/mandelbrot/7 | 0.043 | 0.088 | 2.05× | 0.107 | 2.49× | ok |
| bg/mandelbrot/9 | 0.040 | 0.087 | 2.17× | 0.103 | 2.57× | ok |
| bg/nbody/1 | 0.024 | 0.058 | 2.42× | 0.075 | 3.12× | ok |
| bg/nbody/2 | 0.023 | 0.057 | 2.48× | 0.072 | 3.13× | ok |
| bg/nbody/3 | 0.025 | 0.051 | 2.04× | 0.070 | 2.80× | ok |
| bg/nbody/6 | 0.027 | 0.056 | 2.07× | 0.082 | 3.04× | ok |
| bg/pidigits/4 | 0.110 | 0.270 | 2.45× | 0.330 | 3.00× | ok |
| bg/pidigits/5 | 0.079 | 0.158 | 2.00× | 0.204 | 2.58× | ok |
| bg/revcomp/1 | 0.077 | 0.169 | 2.19× | 0.255 | 3.31× | ok |
| bg/revcomp/5 | 0.073 | 0.155 | 2.12× | 0.191 | 2.62× | ok |
| bg/spectralnorm/1 | 0.104 | 0.225 | 2.16× | 0.332 | 3.19× | ok |
| box2d | 1.338 | 2.861 | 2.14× | 3.249 | 2.43× | ok |
| fmt | 0.393 | 1.069 | 2.72× | 1.367 | 3.48× | ok |
| hexxagon | 0.250 | 0.495 | 1.98× | 0.669 | 2.68× | ok |
| lambda | 0.037 | 0.108 | 2.92× | 0.134 | 3.62× | ok |
| minisat | 0.054 | 0.114 | 2.11× | 0.156 | 2.89× | ok |
| nlohmann-json | 0.314 | 0.879 | 2.80× | 1.343 | 4.28× | ok |
| pugixml | 0.208 | 0.464 | 2.23× | 0.740 | 3.56× | ok |
| pugixml-tests | 2.932 | 7.052 | 2.41× | 8.821 | 3.01× | ok |
| rapidjson | 0.094 | 0.231 | 2.46× | 0.277 | 2.95× | ok |
| re2 | 2.757 | 6.963 | 2.53× | 5.661 | 2.05× | ok |
| re2-test-re2 | 4.272 | 9.906 | 2.32× | 12.622 | 2.95× | ok |
| re2-test-search | 4.052 | 8.842 | 2.18× | 12.858 | 3.17× | ok |
| tramp3d-v4 | 0.449 | 2.380 | 5.30× | 1.557 | 3.47× | ok |


## Toolchains

- **gcc**: g++ (Ubuntu 15.2.0-16ubuntu1) 15.2.0
- **clang**: Ubuntu clang version 21.1.8 (6ubuntu1)
- **valgrind**: valgrind-3.26.0

[Compiler build and codegen results](self-build.md) have their own measured revision.
