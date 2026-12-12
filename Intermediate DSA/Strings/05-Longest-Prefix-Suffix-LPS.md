# Longest Prefix Suffix (LPS)

## Problem
Find the length of the longest proper prefix of a string that is also a suffix. A proper match must be shorter than the whole string.

## Approach
Build the KMP prefix table. If the final table value equals `n`, subtract it? For the full-string case, search the fallback `lps[n - 1]`; the proper answer is the fallback value.

## Java Solution
```java
public class Solution {
    public static int longestProperPrefixSuffix(String s) {
        if (s == null || s.length() == 0) return 0;
        int n = s.length();
        int[] lps = new int[n];
        for (int i = 1, len = 0; i < n; ) {
            if (s.charAt(i) == s.charAt(len)) lps[i++] = ++len;
            else if (len > 0) len = lps[len - 1];
            else lps[i++] = 0;
        }
        int value = lps[n - 1];
        return value == n ? (n > 1 ? lps[n - 2] : 0) : value;
    }
}
```

## Complexity
Time: `O(n)`; extra space: `O(n)` for the LPS array.
