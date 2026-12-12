# Maximum Difference Between Prime Indices

## Problem

Given an integer array, return the difference between the last and first indices whose values are prime. Return `-1` if fewer than two prime values exist.

## Approach

Scan once while tracking the first and most recent prime indices.

## C# solution

```csharp
class Solution {
    public int maximumPrimeIndexDifference(int[] a) {
        int first = -1;
        int last = -1;
        for (int i = 0; i < a.Length; i++) {
            if (isPrime(a[i])) {
                if (first < 0) first = i;
                last = i;
            }
        }
        return first < 0 || first == last ? -1 : last - first;
    }

    private bool isPrime(int n) {
        if (n < 2) return false;
        for (int divisor = 2; divisor <= n / divisor; divisor++) {
            if (n % divisor == 0) return false;
        }
        return true;
    }
}
```

Time: `O(n*sqrt(m))`, where `m` is the largest input value; space: `O(1)`.
