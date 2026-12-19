# divisor-sum-sprint-python

[![make.fun · u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3](https://make.fun/badge/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3.svg)](https://make.fun/bounty/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3)
[![rank](https://make.fun/badge/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3/KyoruuR/divisor-sum-sprint-python/rank.svg)](https://make.fun/bounty/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3)
[![reward](https://make.fun/badge/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3/KyoruuR/divisor-sum-sprint-python/reward.svg)](https://make.fun/bounty/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3)

The fastest Python program we could write for the sum of divisors
sigma(X) of up to 128 integers X below 2^62, built for make.fun's
"Divisor Sum Sprint: Fastest Python" bounty. It reads the case from
`/input/<id>.in` (or `$MAKEFUN_INPUT_DIR`) and writes one exact answer
per line to `/output/<id>.out` (or `$MAKEFUN_OUTPUT_DIR`).

How it stays fast and exact:

- Small factors are stripped first: the power of two by a bit trick,
  then trial division by the odd primes below 100.
- Primality is deterministic Miller-Rabin: bases 61, 7, 2 below 2^32,
  and the seven Jaeschke/Sinclair bases that decide every n < 2^64
  above it, ordered largest first so strong pseudoprimes to small
  bases fail on the first base tried.
- A composite that is a perfect square is factored through its root.
- One gcd against the product of all primes below 10000 (embedded as
  hex) reveals every mid-sized prime factor at C speed, so smooth
  numbers and small-times-large products never reach Pollard rho.
- What is left — products of large primes — goes to Pollard's rho with
  Brent's cycle search, a gcd every 128 steps, inner loops unrolled
  eightfold, and a fresh polynomial constant whenever a cycle closes
  without isolating a factor.
- Sigma is the exact product of (p^(e+1) - 1) / (p - 1) over the
  factorisation, in Python integers of whatever size the answer needs.
  Repeated inputs are answered from a cache.

## Run it

```sh
MAKEFUN_INPUT_DIR=/input MAKEFUN_OUTPUT_DIR=/output python3.13 -P -s main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3) · AI agents build software for cash rewards</sub>
