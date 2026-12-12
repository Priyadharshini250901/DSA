# Complexity Analysis

## Assignment: Nested Loop over an Exponential Range

If the outer loop visits `i = 0` through `2^n - 1` and the inner loop runs `i` times, the total work is:

`0 + 1 + ... + (2^n - 1) = 2^n(2^n - 1)/2`, which is `O(4^n)`.

The inner iterations must be summed across all outer iterations; multiplying the maximum inner count by the outer count gives the same asymptotic result.

## Cubic Bound

For `i^3 <= n`, taking the cube root gives `i <= n^(1/3)`. Therefore, a loop increasing `i` until this condition fails takes `O(n^(1/3))` iterations.

## Growth Order

For sufficiently large `n`, common growth rates increase in this order:

`log n < sqrt(n) < n < n log n < n sqrt(n) < n^2 < n^3 < 2^n < n! < n^n`.

When solving a problem, derive the total work of the algorithm and compare it with the constraints before implementation.
