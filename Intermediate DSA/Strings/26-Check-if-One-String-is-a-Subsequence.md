# Check if One String is a Subsequence of Another

## Problem
Return whether `sub` can be formed by deleting zero or more characters from `main` without changing the order of remaining characters.

## Approach
Use a pointer over `sub`; scan `main` once and advance the sub pointer on matches.

## Java Solution
```java
public class Solution {
    public static boolean isSubsequence(String sub, String main) {
        if (sub == null) sub = "";
        if (main == null) main = "";
        int i = 0;
        for (int j = 0; j < main.length() && i < sub.length(); j++) {
            if (sub.charAt(i) == main.charAt(j)) i++;
        }
        return i == sub.length();
    }
}
```

## Complexity
Time: `O(n)`; extra space: `O(1)`.
