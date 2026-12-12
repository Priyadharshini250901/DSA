# Count and Say

## Problem
Return the `n`th term of the count-and-say sequence, starting from `"1"`.

## Approach
Repeatedly run-length encode the previous term: count consecutive equal digits, append count followed by digit.

## Java Solution
```java
public class Solution {
    public static String countAndSay(int n) {
        if (n <= 0) return "";
        String result = "1";
        for (int term = 2; term <= n; term++) {
            StringBuilder next = new StringBuilder();
            for (int i = 0; i < result.length();) {
                int j = i + 1;
                while (j < result.length() && result.charAt(j) == result.charAt(i)) j++;
                next.append(j - i).append(result.charAt(i));
                i = j;
            }
            result = next.toString();
        }
        return result;
    }
}
```

## Complexity
Time: `O(total characters generated across n terms)`; extra space: `O(length of nth term)`.
