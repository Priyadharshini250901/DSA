# Longest Palindromic Substring

## Problem
Find the longest contiguous substring that reads the same in both directions.

## Approach
Expand around each possible center. There are `2n - 1` centers: character centers and gaps between characters.

## Java Solution
```java
public class Solution {
    public static String longestPalindrome(String s) {
        if (s == null || s.length() < 2) return s == null ? "" : s;
        int bestLeft = 0, bestRight = 0;
        for (int c = 0; c < s.length(); c++) {
            int[] odd = expand(s, c, c);
            int[] even = expand(s, c, c + 1);
            int[] pick = odd[1] - odd[0] >= even[1] - even[0] ? odd : even;
            if (pick[1] - pick[0] > bestRight - bestLeft) {
                bestLeft = pick[0]; bestRight = pick[1];
            }
        }
        return s.substring(bestLeft, bestRight);
    }

    private static int[] expand(String s, int left, int right) {
        while (left >= 0 && right < s.length() && s.charAt(left) == s.charAt(right)) {
            left--; right++;
        }
        return new int[]{left + 1, right};
    }
}
```

## Complexity
Time: `O(n²)`; extra space: `O(1)`.
