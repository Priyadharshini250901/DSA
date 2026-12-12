# String Rotated by Two Places

## Problem
Check whether a string equals another after rotating left or right by exactly two positions.

## Approach
For lengths under two, a two-place rotation leaves the entire string unchanged. Compute both rotations explicitly or use the repeated string formula.

## C# solution
```csharp
public class Solution {
    public static bool isRotatedByTwo(string s, string target) {
        if (s == null || target == null || s.Length != target.Length) return false;
        int n = s.Length;
        if (n == 0) return true;
        int k = n == 1 ? 0 : 2 % n;
        string left = s.Substring(k) + s.Substring(0, k);
        string right = s.Substring(n - k) + s.Substring(0, n - k);
        return target.Equals(left) || target.Equals(right);
    }
}
```

## Complexity
Time: `O(n)`; extra space: `O(n)`.
