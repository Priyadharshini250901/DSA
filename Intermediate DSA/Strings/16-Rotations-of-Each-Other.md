# Strings Rotations of Each Other

## Problem
Determine whether `b` is a rotation of `a` (including itself).

## Approach
Rotations of `a` are exactly substrings of `a + a`. Require equal lengths and search `b` in the doubled string.

## Java Solution
```java
public class Solution {
    public static boolean areRotations(String a, String b) {
        if (a == null || b == null) return false;
        if (a.length() != b.length()) return false;
        if (a.isEmpty()) return true;
        return (a + a).contains(b);
    }
}
```

## Complexity
Time: Java `String.contains` is commonly linear on practical implementations; use `O(n)` as the linear average/common bound. Extra space: `O(n)` for `a + a`.
