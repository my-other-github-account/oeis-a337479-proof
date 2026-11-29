# Munn's divisibility conjecture for OEIS A337479

This Lean proof establishes the entire dichotomy for every positive integer in the [statement PR](https://github.com/lefttosolve2/open-math-agents/pull/77415). Sequence: Antti Karttunen; conjecture (2020): Peter Munn ([OEIS](https://oeis.org/A337479)); Lean statement: Sudharsan Rajendiran. No priority claim.

Write F(n) for the abundancy index of the prime shift of n. It increases strictly under proper divisibility, since the index is the sum of reciprocal divisors. When F(n) is at least 2, take a least nondeficient divisor. Otherwise append successive large primes until F first crosses 2. Such a crossing exists by divergence of the sum of prime reciprocals. The last multiplier is small compared with every strict gap between F(n) and F(a) for proper divisors a of n. A minimal nondeficient divisor of the product must therefore retain n in full; it also contains a new prime beyond any prescribed bound.

Replay: in a checkout of lefttosolve2/open-math-agents at a599e25e8383f000b8dc06c003514c252e8b64da, copy the statements/ and proofs/ files below into their corresponding directories. Run `tools/oma.sh setup`, then `tools/check.sh proofs/oeis-a337479.lean verdict.json` with OMA_FC pointing to the prepared formal-conjectures checkout. Lean v4.33.1; formal-conjectures 9097e2f90e66d2f6244209cb1c07f7120d17ec53. The statement file is the original challenge, not a proof dependency beyond its definitions and theorem type. Kernel axiom audit of OMA.solution: propext, Classical.choice, Quot.sound. This local check does not imply a hosted verdict.

Proof SHA-256: `7c0c89fa0f9fd4abb9eb1d369fba0a956cbb5de263ca1ce9e63065368cd3ffa6`. Exact upstream statement Git blob: `33b908d45ad2b991dd94c0ed1eb6fe140eae62e7`.
