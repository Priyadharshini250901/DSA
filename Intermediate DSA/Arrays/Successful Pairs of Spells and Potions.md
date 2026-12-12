# Successful Pairs of Spells and Potions

## Problem

For every spell, count potions such that `spell * potion >= success`. Inputs are positive integers.

## Approach

Sort potions. For each spell, binary-search the first potion that satisfies the product condition, using `long` for multiplication.

## C# solution

```csharp
using System;

class SuccessfulPairs {
    public int[] count(int[] spells, int[] potions, long success) {
        int[] sorted = (int[])potions.Clone();
        Array.Sort(sorted);
        int[] result = new int[spells.Length];
        foreach (int spell in spells)
            if (spell <= 0) throw new ArgumentException("Spells must be positive.");
        foreach (int potion in sorted)
            if (potion <= 0) throw new ArgumentException("Potions must be positive.");

        for (int i = 0; i < spells.Length; i++) {
            int left = 0, right = sorted.Length;
            while (left < right) {
                int middle = left + (right - left) / 2;
                if ((long)spells[i] * sorted[middle] >= success) right = middle;
                else left = middle + 1;
            }
            result[i] = sorted.Length - left;
        }
        return result;
    }
}
```

## Complexity

- Time: `O(m log m + n log m)`.
- Extra space: `O(m)` for sorted potions.
