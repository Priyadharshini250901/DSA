# Maximum Frequency Stack

## Problem
Design a stack with `Push(x)` and `Pop()`. `Pop` removes the value with the highest frequency; when frequencies tie, it removes the most recently pushed such value. The source's “Maximum Frequency Stack II” is treated as this same design variant.

## Approach
Track each value's frequency and keep a stack of values for every frequency. Pop from the group at the current maximum frequency.

## C# solution
```csharp
using System.Collections.Generic;
using System;

public class FreqStack
{
    private readonly Dictionary<int, int> frequency = new Dictionary<int, int>();
    private readonly Dictionary<int, Stack<int>> groups = new Dictionary<int, Stack<int>>();
    private int maximum;

    public void Push(int value)
    {
        int count = frequency.TryGetValue(value, out int old) ? old + 1 : 1;
        frequency[value] = count;
        if (!groups.TryGetValue(count, out Stack<int> group))
            groups[count] = group = new Stack<int>();
        group.Push(value);
        maximum = Math.Max(maximum, count);
    }

    public int Pop()
    {
        if (maximum == 0) throw new InvalidOperationException("Stack is empty.");
        int value = groups[maximum].Pop();
        frequency[value]--;
        if (groups[maximum].Count == 0) maximum--;
        return value;
    }
}
```

## Complexity
- Time: `O(1)` per operation, expected
- Extra space: `O(n)`
