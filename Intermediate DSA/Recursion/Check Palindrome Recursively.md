# Check Palindrome Using Recursion

**Problem.** Return whether a string reads identically from left to right and right to left. The source gives no normalization rules; comparison here is exact and case-sensitive.

**Approach.** Compare the outer characters and recurse inward.

```csharp
using System;

public class Solution
{
    public bool IsPalindrome(string text)
    {
        if (text == null) throw new ArgumentNullException(nameof(text));
        return Check(text, 0, text.Length - 1);
    }

    private bool Check(string s, int left, int right)
    {
        if (left >= right) return true;
        return s[left] == s[right] && Check(s, left + 1, right - 1);
    }
}
```

**Complexity:** `O(n)` time and `O(n)` call-stack space.
