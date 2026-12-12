# Palindrome String

## Problem
Check whether a string reads the same forward and backward, using exact character equality.

## Approach
Use two pointers. Continue while characters match and stop immediately on a mismatch.

## C# solution
```csharp
public class Solution {
    public static bool isPalindromeString(string s) {
        if (s == null) return false;
        int left = 0, right = s.Length - 1;
        while (left < right) {
            if (s[left++] != s[right--]) return false;
        }
        return true;
    }
}
```

## Complexity
Time: `O(n)`; extra space: `O(1)`.
