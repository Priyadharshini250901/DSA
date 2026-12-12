# Longest Substring Without Repeating Characters

**Problem.** Return the length of the longest contiguous substring with no repeated characters.

**Approach.** Maintain a sliding window and the last index of each character.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public int LengthOfLongestSubstring(string s)
    {
        if (s == null) throw new ArgumentNullException(nameof(s));
        var last = new Dictionary<char, int>();
        int left = 0, best = 0;
        for (int right = 0; right < s.Length; right++)
        {
            if (last.TryGetValue(s[right], out int previous) && previous >= left)
                left = previous + 1;
            last[s[right]] = right;
            best = Math.Max(best, right - left + 1);
        }
        return best;
    }
}
```

**Complexity:** `O(n)` expected time and `O(min(n, alphabet))` space.
