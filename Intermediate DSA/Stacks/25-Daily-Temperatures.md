# Daily Temperatures

## Problem
For each day's temperature, return how many days must pass until a warmer temperature. Return `0` if no warmer day occurs.

## Approach
Scan from right to left and maintain a stack of candidate day indices. Discard candidates whose temperatures are no warmer than today's.

## C# solution
```csharp
using System.Collections.Generic;

public class DailyTemperatures
{
    public static int[] WaitDays(int[] temperatures)
    {
        int[] answer = new int[temperatures.Length];
        var stack = new Stack<int>();
        for (int i = temperatures.Length - 1; i >= 0; i--)
        {
            while (stack.Count > 0 && temperatures[stack.Peek()] <= temperatures[i]) stack.Pop();
            answer[i] = stack.Count == 0 ? 0 : stack.Peek() - i;
            stack.Push(i);
        }
        return answer;
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(n)`
