# The k-of-n Conjecture

![The k-of-n Conjecture](assets/social-preview.png)

**Status: open**

## Statement

Let `P = 2^255 - 19` and let `H(n)` be the SHA-256 digest of the decimal representation of `n` (ASCII, no leading zeros), read as a big-endian 256-bit integer.

For `1 ≤ i ≤ 8`, let `N_i` and `c_i` be the values in [`shards.json`](shards.json). Let `p_i` be the least prime factor of `N_i`, and set

```
y_i = c_i ⊕ H(p_i)
```

where `⊕` is bitwise XOR.

**Conjecture.**

1. Each `N_i` is a product of exactly two primes.
2. There is a polynomial `f ∈ GF(P)[x]` of degree at most 4 with `f(i) = y_i` for all eight `i`.
3. Every base-256 digit of `f(0)` lies in the interval `[46, 122]`.

## Remarks

Part 1 can be settled one `i` at a time, and any five of the `y_i` determine `f`, so partial results are welcome. Discussion is open in Issues.
