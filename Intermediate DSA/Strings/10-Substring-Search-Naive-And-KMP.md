# Substring Search: Naive and KMP

## Problem
Return the starting index of the first occurrence of a pattern in text, or `-1` if absent.

## Approach
Naive search checks every start. KMP builds an LPS table and then scans text once while safely falling back on partial matches.

## C# solution
```csharp
using System.Collections.Generic;

public class Solution {
    public static int naiveSearch(string text, string pattern) {
        if (text == null || pattern == null) return -1;
        if (pattern.Length == 0) return 0;
        if (pattern.Length > text.Length) return -1;
        for (int i = 0; i + pattern.Length <= text.Length; i++) {
            int j = 0;
            while (j < pattern.Length && text[i + j] == pattern[j]) j++;
            if (j == pattern.Length) return i;
        }
        return -1;
    }

    public static int kmpSearch(string text, string pattern) {
        if (text == null || pattern == null) return -1;
        if (pattern.Length == 0) return 0;
        if (pattern.Length > text.Length) return -1;
        int[] lps = buildLps(pattern);
        int i = 0, j = 0;
        while (i < text.Length) {
            if (text[i] == pattern[j]) {
                i++; j++;
                if (j == pattern.Length) return i - j;
            } else if (j > 0) j = lps[j - 1];
            else i++;
        }
        return -1;
    }

    public static List<int> kmpAllPositions(string text, string pattern) {
        List<int> result = new();
        if (text == null || pattern == null || pattern.Length == 0) return result;
        int[] lps = buildLps(pattern);
        int i = 0, j = 0;
        while (i < text.Length) {
            if (text[i] == pattern[j]) {
                i++; j++;
                if (j == pattern.Length) {
                    result.Add(i - j);
                    j = lps[j - 1];
                }
            } else if (j > 0) j = lps[j - 1];
            else i++;
        }
        return result;
    }

    private static int[] buildLps(string p) {
        int[] lps = new int[p.Length];
        for (int i = 1, len = 0; i < p.Length;) {
            if (p[i] == p[len]) lps[i++] = ++len;
            else if (len > 0) len = lps[len - 1];
            else lps[i++] = 0;
        }
        return lps;
    }
}
```

## Complexity
Naive: `O(nm)` time, `O(1)` extra space. KMP: `O(n+m)` time and `O(m)` extra space.
