# Anagrams

## Problem
Group strings that are anagrams of one another. Assume the source's `Anagrams` heading refers to the standard grouping problem; comparison is case-sensitive and character order within a group is not significant.

## Approach
Sort each word's characters to form a canonical key, then collect words with the same key.

## C# solution
```csharp
using System.Collections.Generic;
using System.Linq;

public class GroupAnagrams
{
    public static IList<IList<string>> Group(string[] words)
    {
        var groups = new Dictionary<string, IList<string>>();
        if (words == null) return new List<IList<string>>();
        foreach (string word in words)
        {
            string key = new string(word.OrderBy(c => c).ToArray());
            if (!groups.TryGetValue(key, out IList<string> group))
            {
                group = new List<string>();
                groups[key] = group;
            }
            group.Add(word);
        }
        return new List<IList<string>>(groups.Values);
    }
}
```

## Complexity
- Time: `O(n · k log k)`, for `n` words of maximum length `k`
- Extra space: `O(nk)` for the grouped output and keys.
