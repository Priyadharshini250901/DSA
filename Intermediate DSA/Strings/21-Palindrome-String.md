# Palindrome String

## Problem
Check whether a string reads the same forward and backward, using exact character equality.

## Approach
Use two pointers. Continue while characters match and stop immediately on a mismatch.

## Java Solution
```java
public class Solution {
    public static boolean isPalindromeString(String s) {
        if (s == null) return false;
        int left = 0, right = s.length() - 1;
        while (left < right) {
            if (s.charAt(left++) != s.charAt(right--)) return false;
        }
        return true;
    }
}
```

## Complexity
Time: `O(n)`; extra space: `O(1)`.
