# Palindrome Substrings of Length at Least Two

## Problem
Count all contiguous palindromic substrings of length at least two. The source's `Palindrome Substrings` description explicitly excludes one-character substrings, which differs from the existing general palindrome-substring count.

## Approach
Expand around every odd and even center, but add an expansion to the count only when its length is at least two.

## C# solution
```csharp
public class PalindromeSubstringsLengthAtLeastTwo
{
    public static int Count(string s)
    {
        if (s == null) return 0;
        int total = 0;
        for (int center = 0; center < s.Length; center++)
        {
            total += Expand(s, center, center);
            total += Expand(s, center, center + 1);
        }
        return total;
    }

    private static int Expand(string s, int left, int right)
    {
        int count = 0;
        while (left >= 0 && right < s.Length && s[left] == s[right])
        {
            if (right - left + 1 >= 2) count++;
            left--;
            right++;
        }
        return count;
    }
}
```

## Complexity
- Time: `O(n²)`
- Extra space: `O(1)`
