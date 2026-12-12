# Next Greater Element II

## Problem
For every element in a circular array, find the first strictly greater element encountered to its right while wrapping around once. Use `-1` if none exists.

## Approach
Scan two virtual copies of the array from right to left. Keep unresolved candidate values in a monotonic stack and only write answers during the first pass.

## C# solution
```csharp
using System.Collections.Generic;

public class NextGreaterElementII
{
    public static int[] Find(int[] values)
    {
        int n = values.Length;
        int[] result = new int[n];
        System.Array.Fill(result, -1);
        var stack = new Stack<int>();
        for (int i = 2 * n - 1; i >= 0; i--)
        {
            int value = values[i % n];
            while (stack.Count > 0 && stack.Peek() <= value) stack.Pop();
            if (i < n && stack.Count > 0) result[i] = stack.Peek();
            stack.Push(value);
        }
        return result;
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(n)`
