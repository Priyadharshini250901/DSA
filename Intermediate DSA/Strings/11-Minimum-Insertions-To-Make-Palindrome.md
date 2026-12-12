# Insert Minimum Characters to Make Palindrome

## Problem
Return the minimum number of character insertions needed to make a string a palindrome.

## Approach
Use intervals: for a match at the ends, recurse inward; otherwise insert at one end, so use `1 + min(dp[i+1][j], dp[i][j-1])`.

## Java Solution
```java
public class Solution {
    public static int minInsertions(String s) {
        if (s == null) return 0;
        int n = s.length();
        int[] dp = new int[n];
        for (int i = n - 2; i >= 0; i--) {
            int previousDiagonal = 0;
            for (int j = i + 1; j < n; j++) {
                int old = dp[j];
                if (s.charAt(i) == s.charAt(j)) dp[j] = previousDiagonal;
                else dp[j] = 1 + Math.min(dp[j], dp[j - 1]);
                previousDiagonal = old;
            }
        }
        return dp[n - 1];
    }
}
```

## Complexity
Time: `O(n²)`; extra space: `O(n)`.
