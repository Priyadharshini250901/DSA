# Isomorphic Strings

## Problem
Return whether characters in `s` map bijectively to characters in `t` with the same positions and counts.

## Approach
Maintain both directions: `s -> t` and `t -> s`. A mismatch or remapping in either direction rejects the strings.

## C# solution
```csharp
using System.Collections.Generic;

public class Solution {
    public static bool isIsomorphic(string s, string t) {
        if (s == null || t == null || s.Length != t.Length) return false;
        Dictionary<char, char> forward = new();
        Dictionary<char, char> backward = new();
        for (int i = 0; i < s.Length; i++) {
            char a = s[i], b = t[i];
            if (forward.TryGetValue(a, out char mapped) && mapped != b) return false;
            if (backward.TryGetValue(b, out char reverse) && reverse != a) return false;
            forward[a] = b;
            backward[b] = a;
        }
        return true;
    }
}
```

## Complexity
Time: `O(n)` expected; extra space: `O(k)` for distinct characters.
