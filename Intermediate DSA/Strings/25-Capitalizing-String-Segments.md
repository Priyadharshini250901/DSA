# Capitalizing String Segments

## Problem
Capitalize the first character of each segment and characters after a specified separator, while leaving all other characters as lowercase.

## Approach
Use a boolean `capitalizeNext`, initially true. Letters are transformed to uppercase or lowercase based on the flag, and separators reset the flag.

## C# solution
```csharp
using System.Text;

public class Solution {
    public static string capitalizeSegments(string s, char separator) {
        if (s == null) return "";
        StringBuilder output = new StringBuilder(s.Length);
        bool capitalizeNext = true;
        foreach (char c  in s.ToCharArray()) {
            if (c == separator) {
                output.Append(c);
                capitalizeNext = true;
            } else if (char.IsLetter(c)) {
                output.Append(capitalizeNext ? char.ToUpperInvariant(c) : char.ToLowerInvariant(c));
                capitalizeNext = false;
            } else {
                output.Append(c);
            }
        }
        return output.ToString();
    }
}
```

## Complexity
Time: `O(n)`; extra space: `O(n)` for the result.
