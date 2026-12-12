# Edit Distance

## Problem
Return the minimum insertions, deletions, and substitutions needed to convert one string into another.

## Approach
Use dynamic programming on prefixes. Matching characters do not cost; otherwise take the minimum of delete, insert, and replace operations.

## C# solution
```csharp
using System;

public class Solution {
    public static int editDistance(string a, string b) {
        if (a == null) a = "";
        if (b == null) b = "";
        int[] dp = new int[b.Length + 1];
        for (int j = 0; j <= b.Length; j++) dp[j] = j;
        for (int i = 1; i <= a.Length; i++) {
            int diagonal = dp[0];
            dp[0] = i;
            for (int j = 1; j <= b.Length; j++) {
                int above = dp[j];
                if (a[i - 1] == b[j - 1]) dp[j] = diagonal;
                else dp[j] = 1 + Math.Min(dp[j - 1], Math.Min(dp[j], diagonal));
                diagonal = above;
            }
        }
        return dp[b.Length];
    }
}
```

## Complexity
Time: `O(nm)`; extra space: `O(m)`.
