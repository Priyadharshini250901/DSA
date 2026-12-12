# Length of Last Word

## Problem
Given a string of words separated by spaces, return the length of its last word. A word is a maximal sequence of non-space characters. This is the standard contract assumed for the source heading.

## Approach
Scan backward, first skipping trailing spaces, then count the final word.

## C# solution
```csharp
public class LengthOfLastWord
{
    public static int Length(string s)
    {
        if (string.IsNullOrEmpty(s)) return 0;
        int i = s.Length - 1;
        while (i >= 0 && s[i] == ' ') i--;
        int length = 0;
        while (i >= 0 && s[i] != ' ')
        {
            length++;
            i--;
        }
        return length;
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(1)`
