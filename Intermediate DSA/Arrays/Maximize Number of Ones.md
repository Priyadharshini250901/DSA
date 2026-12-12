# Maximize Number of Ones with One Swap

## Problem

Given a binary string, return the maximum number of consecutive ones obtainable by swapping at most one character.

## Approach

Count total ones. For each run of ones, check whether it can be joined across one zero to another run; the total count limits the result.

## C# solution

```csharp
using System;

class Solution {
    public int maxOnesAfterOneSwap(string s) {
        int totalOnes = 0;
        for (int i = 0; i < s.Length; i++) {
            if (s[i] == '1') totalOnes++;
            else if (s[i] != '0') throw new ArgumentException("string must be binary");
        }
        int best = 0;
        for (int left = 0; left < s.Length;) {
            if (s[left] == '0') {
                left++;
                continue;
            }
            int right = left;
            while (right < s.Length && s[right] == '1') right++;
            int run = right - left;
            int combined = run;
            if (right + 1 < s.Length && s[right] == '0') {
                int next = right + 1;
                while (next < s.Length && s[next] == '1') next++;
                if (next - (right + 1) > 0) combined += 1 + next - (right + 1);
            }
            best = Math.Max(best, Math.Min(totalOnes, combined));
            left = right;
        }
        return best;
    }
}
```

Time: `O(n)`; space: `O(1)`.
