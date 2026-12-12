# Substring Search: Naive and KMP

## Problem
Return the starting index of the first occurrence of a pattern in text, or `-1` if absent.

## Approach
Naive search checks every start. KMP builds an LPS table and then scans text once while safely falling back on partial matches.

## Java Solution
```java
import java.util.ArrayList;
import java.util.List;

public class Solution {
    public static int naiveSearch(String text, String pattern) {
        if (text == null || pattern == null) return -1;
        if (pattern.isEmpty()) return 0;
        if (pattern.length() > text.length()) return -1;
        for (int i = 0; i + pattern.length() <= text.length(); i++) {
            int j = 0;
            while (j < pattern.length() && text.charAt(i + j) == pattern.charAt(j)) j++;
            if (j == pattern.length()) return i;
        }
        return -1;
    }

    public static int kmpSearch(String text, String pattern) {
        if (text == null || pattern == null) return -1;
        if (pattern.isEmpty()) return 0;
        if (pattern.length() > text.length()) return -1;
        int[] lps = buildLps(pattern);
        int i = 0, j = 0;
        while (i < text.length()) {
            if (text.charAt(i) == pattern.charAt(j)) {
                i++; j++;
                if (j == pattern.length()) return i - j;
            } else if (j > 0) j = lps[j - 1];
            else i++;
        }
        return -1;
    }

    public static List<Integer> kmpAllPositions(String text, String pattern) {
        List<Integer> result = new ArrayList<>();
        if (text == null || pattern == null || pattern.isEmpty()) return result;
        int[] lps = buildLps(pattern);
        int i = 0, j = 0;
        while (i < text.length()) {
            if (text.charAt(i) == pattern.charAt(j)) {
                i++; j++;
                if (j == pattern.length()) {
                    result.add(i - j);
                    j = lps[j - 1];
                }
            } else if (j > 0) j = lps[j - 1];
            else i++;
        }
        return result;
    }

    private static int[] buildLps(String p) {
        int[] lps = new int[p.length()];
        for (int i = 1, len = 0; i < p.length();) {
            if (p.charAt(i) == p.charAt(len)) lps[i++] = ++len;
            else if (len > 0) len = lps[len - 1];
            else lps[i++] = 0;
        }
        return lps;
    }
}
```

## Complexity
Naive: `O(nm)` time, `O(1)` extra space. KMP: `O(n+m)` time and `O(m)` extra space.
