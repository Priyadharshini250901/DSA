# Longest Common Prefix

## Problem
Return the longest prefix shared by every string in an array.

## Approach
Use vertical scanning. Compare column `i` across all strings and stop at the first mismatch or end of a string.

## Java Solution
```java
public class Solution {
    public static String longestCommonPrefix(String[] strs) {
        if (strs == null || strs.length == 0) return "";
        if (strs[0] == null) return "";
        for (int i = 0; i < strs[0].length(); i++) {
            char c = strs[0].charAt(i);
            for (int j = 1; j < strs.length; j++) {
                if (strs[j] == null || i >= strs[j].length() || strs[j].charAt(i) != c) {
                    return strs[0].substring(0, i);
                }
            }
        }
        return strs[0];
    }
}
```

## Complexity
Time: `O(S)`, where `S` is the total compared character count; extra space: `O(1)` excluding the result.
