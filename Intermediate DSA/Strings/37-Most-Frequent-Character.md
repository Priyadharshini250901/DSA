# Most Frequent Character

## Problem
Given a lowercase English string, return the character with the highest frequency. If multiple characters tie, return the lexicographically smallest character, as specified by the source explanation.

## Approach
Count the 26 lowercase letters, then scan from `'a'` to `'z'`, replacing the answer only when a strictly larger count is found.

## C# solution
```csharp
using System;

public class MostFrequentCharacter
{
    public static char Find(string s)
    {
        if (string.IsNullOrEmpty(s)) throw new ArgumentException("Input must not be empty.");
        int[] counts = new int[26];
        foreach (char c in s)
        {
            if (c < 'a' || c > 'z') throw new ArgumentException("Input must contain lowercase English letters.");
            counts[c - 'a']++;
        }
        int best = 0;
        for (int i = 1; i < counts.Length; i++)
            if (counts[i] > counts[best]) best = i;
        return (char)('a' + best);
    }
}
```

## Complexity
- Time: `O(n + 26) = O(n)`
- Extra space: `O(1)`
