# Capitalizing String Segments

## Problem
Capitalize the first character of each segment and characters after a specified separator, while leaving all other characters as lowercase.

## Approach
Use a boolean `capitalizeNext`, initially true. Letters are transformed to uppercase or lowercase based on the flag, and separators reset the flag.

## Java Solution
```java
public class Solution {
    public static String capitalizeSegments(String s, char separator) {
        if (s == null) return "";
        StringBuilder out = new StringBuilder(s.length());
        boolean capitalizeNext = true;
        for (char c : s.toCharArray()) {
            if (c == separator) {
                out.append(c);
                capitalizeNext = true;
            } else if (Character.isLetter(c)) {
                out.append(capitalizeNext ? Character.toUpperCase(c) : Character.toLowerCase(c));
                capitalizeNext = false;
            } else {
                out.append(c);
            }
        }
        return out.toString();
    }
}
```

## Complexity
Time: `O(n)`; extra space: `O(n)` for the result.
