
# Pruning table size

| Solver     | Size/MB |
|------------|---------|
| nxopt11    | 20.3366 |
| nxopt21    | 325.386 |
| nxopt31    | 2603.08 |
| vcube104   | 20.3366 |
| vcube108   | 325.386 |
| vcube112   | 2603.08 |
| reid       | 35.2271 * 2 |
| kocpy      | 833.172 |
| 3Color835M | 1043.65 |
| 3ColorOpt  | 2959.11 |
| h48h0      | 29.3918 + 59.9050 |
| h48h1      | 58.7837 + 59.9050 |
| h48h2      | 117.567 + 59.9050 |
| h48h6      | 1881.07 + 59.9050 |
| cubeopt10  | 20.3366 |
| cubeopt20  | 325.386 |
| cubeopt30  | 2603.08 |
| cube48opt1 | 30.4012 |
| cube48opt2 | 121.605 |
| cube48opt6 | 1945.68 |
| cube48opt7 | 3891.36 |
| cubenp10   | 23.5438 |
| cubenp20   | 376.700 |
| cubenp30   | 3013.60 |

# Number of nodes visited

Average of 100 solves, in units of 1 million.

"X-move" denotes random-move scramble of specific number of moves, "inf-move" denotes random-state scramble.

| Solver     | 15-move | 16-move | 17-move | inf-move |
|------------|---------|---------|---------|----------|
| nxopt11    |  4.180  | 50.627  |         |          |
| nxopt21    |  0.451  |  4.200  |         |          |
| nxopt31    |  0.121  |  0.863  |   7.801 |  70.467  |
| vcube104   |  4.295  |         |         |          |
| vcube108   |  0.431  |  4.297  |         |          |
| vcube112   |  0.107  |  0.886  |   7.837 |  69.947  |
| reid       | 12.877  |         |         |          |
| kocpy      |  1.100  | 13.271  | 132.400 |          |
| 3Color835M |  1.451  | 14.910  |         |          |
| 3ColorOpt  |  0.506  |  4.760  |  46.727 |          |
| h48h0      | 13.645  |         |         |          |
| h48h1      |  6.836  | 80.400  |         |          |
| h48h2      |  3.371  | 39.384  |         |          |
| h48h6      |  0.249  |  2.734  |  27.655 |          |
| cubeopt10  |  4.125  | 49.592  |         |          |
| cubeopt20  |  0.705  |  4.167  |         |          |
| cubeopt30  |  0.121  |  1.150  |   7.758 |  69.736  |
| cube48opt1 |  6.977  |         |         |          |
| cube48opt2 |  2.586  | 17.514  |         |          |
| cube48opt6 |  0.192  |  1.902  |  12.556 | 105.695  |
| cube48opt7 |  0.102  |  0.976  |   6.596 |  53.621  |
| cubenp10   |  2.604  | 33.090  |         |          |
| cubenp20   |  0.455  |  2.841  |  33.299 |          |
| cubenp30   |  0.079  |  0.747  |   5.123 |  45.562  |

# Single-thread average time per node

Average of 100 solves, in units of 1 nanosecond.

Please note that the following results are highly dependent on the executing environment.

## Intel Core i7-10750H

| Solver     | 15-move | 16-move | 17-move | inf-move |
|------------|---------|---------|---------|----------|
| nxopt11    | 139.539 |         |         |          |
| nxopt21    | 185.758 | 176.827 |         |          |
| nxopt31    | 225.167 | 201.615 | 191.337 |  201.617 |
| vcube104   |  93.216 |         |         |          |
| vcube108   | 131.679 | 128.264 |         |          |
| vcube112   | 183.137 | 150.037 | 143.185 |  145.752 |
| reid       |  61.377 |         |         |          |
| kocpy      | 332.935 |         |         |          |
| 3Color835M |         |         |         |          |
| 3ColorOpt  |         |         |         |          |
| h48h0      | 112.491 |         |         |          |
| h48h1      | 116.153 |         |         |          |
| h48h2      | 118.351 |         |         |          |
| h48h6      | 143.903 | 136.752 | 137.878 |          |
| cubeopt10  |  80.814 |         |         |          |
| cubeopt20  |  98.198 |  91.771 |         |          |
| cubeopt30  | 106.758 | 105.099 |  99.448 |  101.621 |
| cube48opt1 |  46.721 |         |         |          |
| cube48opt2 |  53.585 |         |         |          |
| cube48opt6 |  58.653 |  59.028 |  55.392 |   55.650 |
| cube48opt7 |  67.161 |  69.245 |  66.025 |   64.136 |
| cubenp10   | 161.004 |         |         |          |
| cubenp20   | 187.639 | 170.481 |         |          |
| cubenp30   | 196.371 | 194.563 | 184.437 |  192.834 |
