# Reverse a String

## Problem
Return a string with characters in reverse order.

## Approach
Swap characters using two pointers.

## Java Solution
```java
public class Solution {
    public static String reverseString(String s) {
        if (s == null) return "";
        char[] chars = s.toCharArray();
        for (int left = 0, right = chars.length - 1; left < right; left++, right--) {
            char temp = chars[left]; chars[left] = chars[right]; chars[right] = temp;
        }
        return new String(chars);
    }
}
```

## Complexity
Time: `O(n)`; extra space: `O(n)` for the character array.
