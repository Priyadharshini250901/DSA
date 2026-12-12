# Count Occurrences

## Problem
Count occurrences of a pattern in a text, including overlapping occurrences.

## Approach
Try every starting position using `indexOf(pattern, start)` and advance one character after the match.

## C# solution
```csharp
using System;

public class Solution {
    public static int countOccurrences(string text, string pattern) {
        if (text == null || pattern == null || pattern.Length == 0) return 0;
        int count = 0;
        for (int i = 0; i + pattern.Length <= text.Length; i++) {
            if (string.Compare(text, i, pattern, 0, pattern.Length, StringComparison.Ordinal) == 0) count++;
        }
        return count;
    }
}
```

## Complexity
Time: `O(nm)` in the worst case; extra space: `O(1)`.
