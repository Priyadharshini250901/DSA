# Substring Basics

## Problem
Return the number of substrings of a string and optionally enumerate all of them in start/end order.

## Approach
For each start index, extend an end index and append the slice. Non-empty substrings are counted by `n * (n + 1) / 2`.

## C# solution
```csharp
using System.Collections.Generic;

public class Solution {
    public static long substringCount(string s) {
        if (s == null) return 0;
        long n = s.Length;
        return n * (n + 1) / 2;
    }

    public static List<string> substrings(string s) {
        List<string> result = new();
        if (s == null) return result;
        for (int i = 0; i < s.Length; i++) {
            for (int j = i + 1; j <= s.Length; j++) {
                result.Add(s.Substring(i, j));
            }
        }
        return result;
    }
}
```

## Complexity
Count: `O(1)` time. Enumerating all substrings: `O(n²)` substrings and slicing can take `O(n³)` in worst-case aggregate output; `O(n²)` storage for the returned list of substring text in this implementation.
