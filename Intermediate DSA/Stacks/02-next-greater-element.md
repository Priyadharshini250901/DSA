# Next Greater Element

## Problem
For each array element, find the first greater element to its right. Use `-1` if none exists.

## Approach
Scan from right to left with a monotonic stack of candidate values. Remove values less than or equal to the current value; the remaining top, if any, is the next greater value.

## C# solution
```csharp
using System;
using System.Collections.Generic;

class NextGreaterElement {
    static int[] nextGreaterToRight(int[] values) {
        if (values == null) throw new ArgumentException("Input must not be null");
        int[] result = new int[values.Length];
        Stack<int> candidates = new();

        for (int i = values.Length - 1; i >= 0; i--) {
            while (candidates.Count != 0 && candidates.Peek() <= values[i])
                candidates.Pop();
            result[i] = candidates.Count == 0 ? -1 : candidates.Peek();
            candidates.Push(values[i]);
        }
        return result;
    }
}
```

Example: `[4, 5, 2, 10]` gives `[5, 10, 10, -1]`. Here `-1` is the chosen “not found” sentinel.

## Complexity
- Time: `O(n)`; each value is pushed and popped at most once.
- Extra space: `O(n)`.
