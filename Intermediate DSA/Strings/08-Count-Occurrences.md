# Count Occurrences

## Problem
Count occurrences of a pattern in a text, including overlapping occurrences.

## Approach
Try every starting position using `indexOf(pattern, start)` and advance one character after the match.

## Java Solution
```java
public class Solution {
    public static int countOccurrences(String text, String pattern) {
        if (text == null || pattern == null || pattern.isEmpty()) return 0;
        int count = 0;
        for (int i = 0; i + pattern.length() <= text.length(); i++) {
            if (text.regionMatches(i, pattern, 0, pattern.length())) count++;
        }
        return count;
    }
}
```

## Complexity
Time: `O(nm)` in the worst case; extra space: `O(1)`.
