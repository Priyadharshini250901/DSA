# Remove Spaces

## Problem
Remove whitespace characters from a string.

## Approach
Traverse once and append every character for which `char.IsWhiteSpace` is false. This handles regular spaces, tabs, and newline characters.

## C# solution
```csharp
using System.Text;

public class Solution {
    public static string removeSpaces(string s) {
        if (s == null) return "";
        StringBuilder output = new StringBuilder(s.Length);
        for (int i = 0; i < s.Length; i++) {
            char c = s[i];
            if (!char.IsWhiteSpace(c)) output.Append(c);
        }
        return output.ToString();
    }
}
```

## Complexity
Time: `O(n)`; extra space: `O(n)` for the result.
