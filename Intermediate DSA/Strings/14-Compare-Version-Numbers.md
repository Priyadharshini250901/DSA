# Compare Version Numbers

## Problem
Compare two dot-separated version strings numerically, ignoring leading zeroes and trailing revision components equal to zero.

## Approach
Split on literal dots. Compare revision components after normalizing them by removing leading zeroes and comparing lengths, then lexicographically.

## Java Solution
```java
public class Solution {
    public static int compareVersion(String version1, String version2) {
        String[] a = version1 == null ? new String[0] : version1.split("\\.", -1);
        String[] b = version2 == null ? new String[0] : version2.split("\\.", -1);
        int n = Math.max(a.length, b.length);
        for (int i = 0; i < n; i++) {
            String x = normalize(i < a.length ? a[i] : "0");
            String y = normalize(i < b.length ? b[i] : "0");
            if (x.length() != y.length()) return x.length() < y.length() ? -1 : 1;
            int cmp = x.compareTo(y);
            if (cmp != 0) return cmp < 0 ? -1 : 1;
        }
        return 0;
    }

    private static String normalize(String s) {
        int i = 0;
        while (i < s.length() && s.charAt(i) == '0') i++;
        return i == s.length() ? "0" : s.substring(i);
    }
}
```

## Complexity
Time: `O(total digits)`; extra space: `O(total revision text)` from splitting.
