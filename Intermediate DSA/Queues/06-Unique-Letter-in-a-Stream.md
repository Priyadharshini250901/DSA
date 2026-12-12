# Unique Letter

## Problem
For each character arriving in a stream, report the first character seen exactly once so far, or `'#'` if none exists. The source gives only the title; this common queue-based interpretation is assumed.

## Approach
Count occurrences and keep candidate characters in arrival order. Discard queue-front characters as soon as their count exceeds one.

## C# solution
```csharp
using System.Collections.Generic;
using System.Text;

public class FirstUniqueInStream
{
    public static string Report(string stream)
    {
        var counts = new Dictionary<char, int>();
        var candidates = new Queue<char>();
        var result = new StringBuilder();
        foreach (char c in stream)
        {
            counts[c] = counts.TryGetValue(c, out int count) ? count + 1 : 1;
            candidates.Enqueue(c);
            while (candidates.Count > 0 && counts[candidates.Peek()] > 1) candidates.Dequeue();
            result.Append(candidates.Count == 0 ? '#' : candidates.Peek());
        }
        return result.ToString();
    }
}
```

## Complexity
- Time: `O(n)` expected
- Extra space: `O(u)` for the counts and candidate queue.
