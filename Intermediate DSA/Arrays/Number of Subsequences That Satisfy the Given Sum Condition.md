# Number of Subsequences That Satisfy the Sum Condition

## Problem

Count non-empty subsequences for which the minimum plus maximum value is at most `target`. Return the result modulo `1_000_000_007`.

## Approach

Sort the values and precompute powers of two. For each minimum at the left pointer, all choices among the remaining values through the largest valid right endpoint work.

## C# solution

```csharp
using System;

class SubsequencesWithSumCondition {
    private const int Mod = 1_000_000_007;

    public int count(int[] input, int target) {
        int[] values = (int[])input.Clone();
        Array.Sort(values);
        int n = values.Length;
        long[] powerOfTwo = new long[n + 1];
        powerOfTwo[0] = 1;
        for (int i = 1; i <= n; i++) powerOfTwo[i] = powerOfTwo[i - 1] * 2 % Mod;

        long answer = 0;
        int left = 0, right = n - 1;
        while (left <= right) {
            if ((long)values[left] + values[right] <= target) {
                answer = (answer + powerOfTwo[right - left]) % Mod;
                left++;
            } else {
                right--;
            }
        }
        return (int)answer;
    }
}
```

## Complexity

- Time: `O(n log n)`.
- Extra space: `O(n)`.
