# Reverse Words in String

## Problem
Reverse the word order and remove/reduce whitespace to one space between words.

## Approach
Trim the input, split on whitespace, and append words from the end, skipping empty pieces.

## C# solution
```csharp
using System;
using System.Text;

public class Solution {
    public static string reverseWords(string s) {
        if (string.IsNullOrWhiteSpace(s)) return "";
        string[] words = System.Text.RegularExpressions.Regex.Split(s.Trim(), @"\s+");
        StringBuilder output = new StringBuilder();
        for (int i = words.Length - 1; i >= 0; i--) {
            if (i < words.Length - 1) output.Append(' ');
            output.Append(words[i]);
        }
        return output.ToString();
    }
}
```

## Complexity
Time: `O(n)`; extra space: `O(n)`.
