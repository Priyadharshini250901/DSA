# Insert Minimum Characters to Make Palindrome

## Problem
Return the minimum number of character insertions needed to make a string a palindrome.

## Approach
Use intervals: for a match at the ends, recurse inward; otherwise insert at one end, so use `1 + min(dp[i+1][j], dp[i][j-1])`.

## C# solution
```csharp
using System;

public class Solution {
    public static int minInsertions(string s) {
        if (s == null) return 0;
        int n = s.Length;
        int[] dp = new int[n];
        for (int i = n - 2; i >= 0; i--) {
            int previousDiagonal = 0;
            for (int j = i + 1; j < n; j++) {
                int old = dp[j];
                if (s[i] == s[j]) dp[j] = previousDiagonal;
                else dp[j] = 1 + Math.Min(dp[j], dp[j - 1]);
                previousDiagonal = old;
            }
        }
        return dp[n - 1];
    }
}
```

## Complexity
Time: `O(n²)`; extra space: `O(n)`.
