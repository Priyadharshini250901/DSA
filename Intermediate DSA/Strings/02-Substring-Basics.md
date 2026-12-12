# Substring Basics

## Problem
Return the number of substrings of a string and optionally enumerate all of them in start/end order.

## Approach
For each start index, extend an end index and append the slice. Non-empty substrings are counted by `n * (n + 1) / 2`.

## Java Solution
```java
import java.util.ArrayList;
import java.util.List;

public class Solution {
    public static long substringCount(String s) {
        if (s == null) return 0;
        long n = s.length();
        return n * (n + 1) / 2;
    }

    public static List<String> substrings(String s) {
        List<String> result = new ArrayList<>();
        if (s == null) return result;
        for (int i = 0; i < s.length(); i++) {
            for (int j = i + 1; j <= s.length(); j++) {
                result.add(s.substring(i, j));
            }
        }
        return result;
    }
}
```

## Complexity
Count: `O(1)` time. Enumerating all substrings: `O(n²)` substrings and slicing can take `O(n³)` in worst-case aggregate output; `O(n²)` storage for the returned list of substring text in this implementation.
