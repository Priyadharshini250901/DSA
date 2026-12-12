# Find the Integer Nth Root

## Problem

Given positive integers `n` and `m`, return integer `x` when `x^n == m`; otherwise return `-1`.

The source names the problem without details; exact-root output is assumed.

## Approach

Binary-search `x`. Compare `x^n` with `m` using multiplication that stops as soon as the product exceeds `m`.

## C# solution

```csharp
class IntegerNthRoot {
    public int find(int n, int m) {
        if (n <= 0 || m < 0) return -1;
        int left = 0, right = m;
        while (left <= right) {
            int middle = left + (right - left) / 2;
            int comparison = comparePower(middle, n, m);
            if (comparison == 0) return middle;
            if (comparison < 0) left = middle + 1;
            else right = middle - 1;
        }
        return -1;
    }

    private int comparePower(int value, int exponent, int limit) {
        long product = 1;
        for (int i = 0; i < exponent; i++) {
            product *= value;
            if (product > limit) return 1;
        }
        return product.CompareTo(limit);
    }
}
```

## Complexity

- Time: `O(n log m)`.
- Extra space: `O(1)`.
