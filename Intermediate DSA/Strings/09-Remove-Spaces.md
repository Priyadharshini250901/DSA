# Remove Spaces

## Problem
Remove whitespace characters from a string.

## Approach
Traverse once and append every character for which `Character.isWhitespace` is false. This handles regular spaces, tabs, and newline characters.

## Java Solution
```java
public class Solution {
    public static String removeSpaces(String s) {
        if (s == null) return "";
        StringBuilder out = new StringBuilder(s.length());
        for (int i = 0; i < s.length(); i++) {
            char c = s.charAt(i);
            if (!Character.isWhitespace(c)) out.append(c);
        }
        return out.toString();
    }
}
```

## Complexity
Time: `O(n)`; extra space: `O(n)` for the result.
