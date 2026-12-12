# Longest Palindromic List

## Problem
Find the length of the longest contiguous sequence of nodes whose values form a palindrome. This contiguous-sublist interpretation is assumed for the source heading.

## Approach
Copy node values into an array, then expand around every odd- and even-length center while tracking the longest matching range.

## C# solution
```csharp
using System.Collections.Generic;

public class LongestPalindromicList
{
    public sealed class Node
    {
        public int Value;
        public Node Next;
        public Node(int value) { Value = value; }
    }

    public static int Length(Node head)
    {
        var values = new List<int>();
        for (Node node = head; node != null; node = node.Next) values.Add(node.Value);
        int best = 0;
        for (int center = 0; center < values.Count; center++)
        {
            best = System.Math.Max(best, Expand(values, center, center));
            best = System.Math.Max(best, Expand(values, center, center + 1));
        }
        return best;
    }

    private static int Expand(List<int> values, int left, int right)
    {
        while (left >= 0 && right < values.Count && values[left] == values[right]) { left--; right++; }
        return right - left - 1;
    }
}
```

## Complexity
- Time: `O(n²)`
- Extra space: `O(n)`
