# Sum of Subarray Minimums

## Problem

Return the sum of the minimum value of every non-empty contiguous subarray, modulo `1_000_000_007`.

## Approach

For each value, count subarrays where it is the minimum using monotonic stacks. The asymmetric comparisons ensure duplicate minima are counted exactly once.

## C# solution

```csharp
using System.Collections.Generic;

class Solution {
    private const long MOD = 1_000_000_007L;

    public int sumSubarrayMins(int[] a) {
        int n = a.Length;
        int[] left = new int[n];
        int[] right = new int[n];
        Stack<int> stack = new();

        for (int i = 0; i < n; i++) {
            while (stack.Count != 0 && a[stack.Peek()] >= a[i]) stack.Pop();
            left[i] = stack.Count == 0 ? i + 1 : i - stack.Peek();
            stack.Push(i);
        }

        stack.Clear();
        for (int i = n - 1; i >= 0; i--) {
            while (stack.Count != 0 && a[stack.Peek()] > a[i]) stack.Pop();
            right[i] = stack.Count == 0 ? n - i : stack.Peek() - i;
            stack.Push(i);
        }

        long answer = 0;
        for (int i = 0; i < n; i++) {
            answer = (answer + (long) a[i] * left[i] * right[i]) % MOD;
        }
        return (int) answer;
    }
}
```

Time: `O(n)`; space: `O(n)`.
