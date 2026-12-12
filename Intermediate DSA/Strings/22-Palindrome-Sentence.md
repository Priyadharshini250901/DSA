# Palindrome Sentence

## Problem
Check whether a sentence is palindromic while ignoring case and non-alphanumeric characters.

## Approach
Scan from both ends. Skip characters that are not letters or digits, normalize letters to lowercase, and compare.

## Java Solution
```java
public class Solution {
    public static boolean isPalindromeSentence(String s) {
        if (s == null) return false;
        int left = 0, right = s.length() - 1;
        while (left < right) {
            while (left < right && !Character.isLetterOrDigit(s.charAt(left))) left++;
            while (left < right && !Character.isLetterOrDigit(s.charAt(right))) right--;
            if (Character.toLowerCase(s.charAt(left)) != Character.toLowerCase(s.charAt(right))) return false;
            left++; right--;
        }
        return true;
    }
}
```

## Complexity
Time: `O(n)`; extra space: `O(1)`.
