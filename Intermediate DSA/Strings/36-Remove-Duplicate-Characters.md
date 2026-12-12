# Remove Duplicates

## Problem
Given a string, remove repeated characters while preserving the first occurrence and the relative order of all remaining characters. This is the standard string-deduplication contract assumed for the source heading.

## Approach
Track seen characters and append each character to a result builder only on its first appearance.

## C# solution
```csharp
using System.Collections.Generic;
using System.Text;

public class RemoveDuplicateCharacters
{
    public static string Remove(string s)
    {
        if (s == null) return null;
        var seen = new HashSet<char>();
        var result = new StringBuilder();
        foreach (char c in s)
            if (seen.Add(c)) result.Append(c);
        return result.ToString();
    }
}
```

## Complexity
- Time: `O(n)` expected
- Extra space: `O(u)` plus the returned string.
