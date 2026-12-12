# Compare Version Numbers

## Problem
Compare two dot-separated version strings numerically, ignoring leading zeroes and trailing revision components equal to zero.

## Approach
Split on literal dots. Compare revision components after normalizing them by removing leading zeroes and comparing lengths, then lexicographically.

## C# solution
```csharp
using System;

public class Solution {
    public static int compareVersion(string version1, string version2) {
        string[] a = version1 == null ? new string[0] : version1.Split('.', StringSplitOptions.None);
        string[] b = version2 == null ? new string[0] : version2.Split('.', StringSplitOptions.None);
        int n = Math.Max(a.Length, b.Length);
        for (int i = 0; i < n; i++) {
            string x = normalize(i < a.Length ? a[i] : "0");
            string y = normalize(i < b.Length ? b[i] : "0");
            if (x.Length != y.Length) return x.Length < y.Length ? -1 : 1;
            int cmp = x.CompareTo(y);
            if (cmp != 0) return cmp < 0 ? -1 : 1;
        }
        return 0;
    }

    private static string normalize(string s) {
        int i = 0;
        while (i < s.Length && s[i] == '0') i++;
        return i == s.Length ? "0" : s.Substring(i);
    }
}
```

## Complexity
Time: `O(total digits)`; extra space: `O(total revision text)` from splitting.
