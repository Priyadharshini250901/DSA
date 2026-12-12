# Isomorphic Strings

## Problem
Return whether characters in `s` map bijectively to characters in `t` with the same positions and counts.

## Approach
Maintain both directions: `s -> t` and `t -> s`. A mismatch or remapping in either direction rejects the strings.

## Java Solution
```java
import java.util.HashMap;
import java.util.Map;

public class Solution {
    public static boolean isIsomorphic(String s, String t) {
        if (s == null || t == null || s.length() != t.length()) return false;
        Map<Character, Character> forward = new HashMap<>();
        Map<Character, Character> backward = new HashMap<>();
        for (int i = 0; i < s.length(); i++) {
            char a = s.charAt(i), b = t.charAt(i);
            Character mapped = forward.get(a);
            if (mapped != null && mapped != b) return false;
            Character reverse = backward.get(b);
            if (reverse != null && reverse != a) return false;
            forward.put(a, b);
            backward.put(b, a);
        }
        return true;
    }
}
```

## Complexity
Time: `O(n)` expected; extra space: `O(k)` for distinct characters.
