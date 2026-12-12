# Stock Span Problem

## Problem
For each day, return the number of consecutive days ending today for which the stock price was less than or equal to today's price.

## Approach
Keep indices of prices in a decreasing monotonic stack. Remove earlier prices no greater than the current price; the remaining top determines the span boundary.

## C# solution
```csharp
using System.Collections.Generic;

public class StockSpan
{
    public static int[] Calculate(int[] prices)
    {
        int[] span = new int[prices.Length];
        var stack = new Stack<int>();
        for (int i = 0; i < prices.Length; i++)
        {
            while (stack.Count > 0 && prices[stack.Peek()] <= prices[i]) stack.Pop();
            span[i] = stack.Count == 0 ? i + 1 : i - stack.Peek();
            stack.Push(i);
        }
        return span;
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(n)`
