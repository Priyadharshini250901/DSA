# Nearest Smaller Element

## Problem
For each array element, return the nearest strictly smaller value to its left, or `-1` if no such value exists. The source heading does not specify direction; this standard previous-smaller variant is assumed.

## Approach
Scan left to right with a monotonic increasing stack, removing values greater than or equal to the current value.

## C# solution
```csharp
using System.Collections.Generic;

public class NearestSmallerElement
{
    public static int[] PreviousSmaller(int[] values)
    {
        int[] answer = new int[values.Length];
        var stack = new Stack<int>();
        for (int i = 0; i < values.Length; i++)
        {
            while (stack.Count > 0 && stack.Peek() >= values[i]) stack.Pop();
            answer[i] = stack.Count == 0 ? -1 : stack.Peek();
            stack.Push(values[i]);
        }
        return answer;
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(n)`
