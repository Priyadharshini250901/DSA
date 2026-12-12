# ASCII Case Toggle

## Problem
Convert uppercase ASCII letters to lowercase and lowercase letters to uppercase. Digits and symbols stay unchanged.

## Approach
Process each character. For a lowercase letter add `-32`; for an uppercase letter add `32`. `char` arithmetic works independently of locale.

## Java Solution
```java
public class Solution {
    public static String toggleCase(String s) {
        if (s == null) return "";
        StringBuilder out = new StringBuilder(s.length());
        for (char c : s.toCharArray()) {
            if (c >= 'a' && c <= 'z') out.append((char) (c - 32));
            else if (c >= 'A' && c <= 'Z') out.append((char) (c + 32));
            else out.append(c);
        }
        return out.toString();
    }
}
```

## Complexity
Time: `O(n)`; extra space: `O(n)` for the returned string.
