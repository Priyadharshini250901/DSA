# Palindrome Sentence

## Problem
Check whether a sentence is palindromic while ignoring case and non-alphanumeric characters.

## Approach
Scan from both ends. Skip characters that are not letters or digits, normalize letters to lowercase, and compare.

## C# solution
```csharp
public class Solution {
    public static bool isPalindromeSentence(string s) {
        if (s == null) return false;
        int left = 0, right = s.Length - 1;
        while (left < right) {
            while (left < right && !char.IsLetterOrDigit(s[left])) left++;
            while (left < right && !char.IsLetterOrDigit(s[right])) right--;
            if (char.ToLowerInvariant(s[left]) != char.ToLowerInvariant(s[right])) return false;
            left++; right--;
        }
        return true;
    }
}
```

## Complexity
Time: `O(n)`; extra space: `O(1)`.
