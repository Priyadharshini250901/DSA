# Strings Rotations of Each Other

## Problem
Determine whether `b` is a rotation of `a` (including itself).

## Approach
Rotations of `a` are exactly substrings of `a + a`. Require equal lengths and search `b` in the doubled string.

## C# solution
```csharp
public class Solution {
    public static bool areRotations(string a, string b) {
        if (a == null || b == null) return false;
        if (a.Length != b.Length) return false;
        if (a.Length == 0) return true;
        return (a + a).Contains(b);
    }
}
```

## Complexity
Time: C# `string.Contains` is commonly linear on practical implementations; use `O(n)` as the linear average/common bound. Extra space: `O(n)` for `a + a`.
