# Longest Substring with K Unique Characters

## Problem
Find the length of the longest contiguous substring containing exactly `k` distinct characters.

## Approach
Sliding window tracks character frequencies. Shrink while the distinct count exceeds `k`; after every expansion, update the answer only if the distinct count equals `k`.

## C# solution
```csharp
using System;
using System.Collections.Generic;

public class Solution {
    public static int longestKSubstr(string s, int k) {
        if (s == null || k <= 0) return 0;
        Dictionary<char, int> frequency = new();
        int left = 0, best = 0;
        for (int right = 0; right < s.Length; right++) {
            char c = s[right];
            frequency[c] = frequency.GetValueOrDefault(c, 0) + 1;
            while (frequency.Count > k) {
                char output = s[left++];
                int count = frequency[output] - 1;
                if (count == 0) frequency.Remove(output);
                else frequency[output] = count;
            }
            if (frequency.Count == k) best = Math.Max(best, right - left + 1);
        }
        return best;
    }
}
```

## Complexity
Time: `O(n)` expected; extra space: `O(k)`.
