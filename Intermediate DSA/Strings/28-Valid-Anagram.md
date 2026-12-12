# Valid Anagram

## Problem
Given two strings, determine whether one is an anagram of the other (contains the same characters with the same multiplicities). Assume case-sensitive character comparison.

## Approach
Count each character in the first string and decrement the counts while scanning the second. A length mismatch or a negative count means they are not anagrams.

## C# solution
```csharp
using System.Collections.Generic;

public class ValidAnagram
{
    public static bool IsAnagram(string first, string second)
    {
        if (first == null || second == null || first.Length != second.Length) return false;
        var counts = new Dictionary<char, int>();
        foreach (char c in first)
            counts[c] = counts.TryGetValue(c, out int count) ? count + 1 : 1;
        foreach (char c in second)
        {
            if (!counts.TryGetValue(c, out int count) || count == 0) return false;
            counts[c] = count - 1;
        }
        return true;
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(u)`, where `u` is the number of distinct characters.
