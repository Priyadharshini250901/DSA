# Equilibrium Index

## Problem

Return an index where the sum of values strictly to its left equals the sum strictly to its right, or `-1` if none exists.

## C# solution

```csharp
class Solution {
    public int equilibriumIndex(int[] a) {
        long total = 0;
        foreach (int value  in a) total += value;
        long left = 0;
        for (int i = 0; i < a.Length; i++) {
            total -= a[i];
            if (left == total) return i;
            left += a[i];
        }
        return -1;
    }
}
```

Time: `O(n)`; space: `O(1)`.
