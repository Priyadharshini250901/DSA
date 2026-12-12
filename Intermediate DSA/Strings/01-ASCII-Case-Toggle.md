# ASCII Case Toggle

## Problem
Convert uppercase ASCII letters to lowercase and lowercase letters to uppercase. Digits and symbols stay unchanged.

## Approach
Process each character. For a lowercase letter add `-32`; for an uppercase letter add `32`. `char` arithmetic works independently of locale.

## C# solution
```csharp
using System.Text;

public class Solution {
    public static string toggleCase(string s) {
        if (s == null) return "";
        StringBuilder output = new StringBuilder(s.Length);
        foreach (char c  in s.ToCharArray()) {
            if (c >= 'a' && c <= 'z') output.Append((char) (c - 32));
            else if (c >= 'A' && c <= 'Z') output.Append((char) (c + 32));
            else output.Append(c);
        }
        return output.ToString();
    }
}
```

## Complexity
Time: `O(n)`; extra space: `O(n)` for the returned string.
