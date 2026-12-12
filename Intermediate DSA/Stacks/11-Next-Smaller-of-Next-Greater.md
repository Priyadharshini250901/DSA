# Next Smaller of Next Greater

## Problem
For each array position, find its next strictly greater element to the right, then find the next strictly smaller element to the right of that greater element. Return `-1` if either step has no answer. This is the standard interpretation assumed for the source heading.

## Approach
Precompute the index of the next greater and next smaller element for every position with monotonic stacks. The requested result is the next-smaller value at the next-greater index.

## C# solution
```csharp
using System.Collections.Generic;

public class NextSmallerOfNextGreater
{
    public static int[] Find(int[] values)
    {
        int n = values.Length;
        int[] nextGreater = new int[n], nextSmaller = new int[n], answer = new int[n];
        System.Array.Fill(nextGreater, -1);
        System.Array.Fill(nextSmaller, -1);
        var stack = new Stack<int>();
        for (int i = n - 1; i >= 0; i--)
        {
            while (stack.Count > 0 && values[stack.Peek()] <= values[i]) stack.Pop();
            if (stack.Count > 0) nextGreater[i] = stack.Peek();
            stack.Push(i);
        }
        stack.Clear();
        for (int i = n - 1; i >= 0; i--)
        {
            while (stack.Count > 0 && values[stack.Peek()] >= values[i]) stack.Pop();
            if (stack.Count > 0) nextSmaller[i] = stack.Peek();
            stack.Push(i);
        }
        for (int i = 0; i < n; i++)
            answer[i] = nextGreater[i] < 0 || nextSmaller[nextGreater[i]] < 0
                ? -1 : values[nextSmaller[nextGreater[i]]];
        return answer;
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(n)`
