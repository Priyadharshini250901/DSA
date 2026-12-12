# Longest Common Prefix

## Problem
Return the longest prefix shared by every string in an array.

## Approach
Use vertical scanning. Compare column `i` across all strings and stop at the first mismatch or end of a string.

## C# solution
```csharp
public class Solution {
    public static string longestCommonPrefix(string[] strs) {
        if (strs == null || strs.Length == 0) return "";
        if (strs[0] == null) return "";
        for (int i = 0; i < strs[0].Length; i++) {
            char c = strs[0][i];
            for (int j = 1; j < strs.Length; j++) {
                if (strs[j] == null || i >= strs[j].Length || strs[j][i] != c) {
                    return strs[0].Substring(0, i);
                }
            }
        }
        return strs[0];
    }
}
```

## Complexity
Time: `O(S)`, where `S` is the total compared character count; extra space: `O(1)` excluding the result.
