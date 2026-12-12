# Edit Distance

## Problem
Return the minimum insertions, deletions, and substitutions needed to convert one string into another.

## Approach
Use dynamic programming on prefixes. Matching characters do not cost; otherwise take the minimum of delete, insert, and replace operations.

## Java Solution
```java
public class Solution {
    public static int editDistance(String a, String b) {
        if (a == null) a = "";
        if (b == null) b = "";
        int[] dp = new int[b.length() + 1];
        for (int j = 0; j <= b.length(); j++) dp[j] = j;
        for (int i = 1; i <= a.length(); i++) {
            int diagonal = dp[0];
            dp[0] = i;
            for (int j = 1; j <= b.length(); j++) {
                int above = dp[j];
                if (a.charAt(i - 1) == b.charAt(j - 1)) dp[j] = diagonal;
                else dp[j] = 1 + Math.min(dp[j - 1], Math.min(dp[j], diagonal));
                diagonal = above;
            }
        }
        return dp[b.length()];
    }
}
```

## Complexity
Time: `O(nm)`; extra space: `O(m)`.
