# String Rotated by Two Places

## Problem
Check whether a string equals another after rotating left or right by exactly two positions.

## Approach
For lengths under two, a two-place rotation leaves the entire string unchanged. Compute both rotations explicitly or use the repeated string formula.

## Java Solution
```java
public class Solution {
    public static boolean isRotatedByTwo(String s, String target) {
        if (s == null || target == null || s.length() != target.length()) return false;
        int n = s.length();
        if (n == 0) return true;
        int k = n == 1 ? 0 : 2 % n;
        String left = s.substring(k) + s.substring(0, k);
        String right = s.substring(n - k) + s.substring(0, n - k);
        return target.equals(left) || target.equals(right);
    }
}
```

## Complexity
Time: `O(n)`; extra space: `O(n)`.
