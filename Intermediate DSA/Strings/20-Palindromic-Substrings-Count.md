# Palindrome Substrings Count

## Problem
Count every contiguous palindromic substring, including one-character substrings.

## Approach
Expand around every one-character and between-character center. Every successful expansion contributes one palindrome.

## Java Solution
```java
public class Solution {
    public static int countPalindromicSubstrings(String s) {
        if (s == null) return 0;
        int count = 0;
        for (int i = 0; i < s.length(); i++) {
            count += expand(s, i, i);
            count += expand(s, i, i + 1);
        }
        return count;
    }

    private static int expand(String s, int left, int right) {
        int count = 0;
        while (left >= 0 && right < s.length() && s.charAt(left) == s.charAt(right)) {
            count++;
            left--;
            right++;
        }
        return count;
    }
}
```

## Complexity
Time: `O(n²)`; extra space: `O(1)`.
