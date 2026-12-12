# Sum of Maximums of Subarrays

## Problem

Return the sum of the maximum value of every non-empty contiguous subarray.

## Approach

Count the number of subarrays for which each element is the unique selected maximum. Use asymmetric stack comparisons to break ties consistently.

## C# solution

```csharp
using System.Collections.Generic;

class Solution {
    public long sumSubarrayMaximums(int[] a) {
        int n = a.Length;
        int[] left = new int[n];
        int[] right = new int[n];
        Stack<int> stack = new();

        for (int i = 0; i < n; i++) {
            while (stack.Count != 0 && a[stack.Peek()] <= a[i]) stack.Pop();
            left[i] = stack.Count == 0 ? i + 1 : i - stack.Peek();
            stack.Push(i);
        }

        stack.Clear();
        for (int i = n - 1; i >= 0; i--) {
            while (stack.Count != 0 && a[stack.Peek()] < a[i]) stack.Pop();
            right[i] = stack.Count == 0 ? n - i : stack.Peek() - i;
            stack.Push(i);
        }

        long sum = 0;
        for (int i = 0; i < n; i++) {
            sum += (long) a[i] * left[i] * right[i];
        }
        return sum;
    }
}
```

Time: `O(n)`; space: `O(n)`.
