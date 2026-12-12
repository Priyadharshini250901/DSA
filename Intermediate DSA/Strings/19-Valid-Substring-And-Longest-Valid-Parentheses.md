# Valid Substring and Longest Valid Parentheses

## Problem
Check whether a string of parentheses is valid, and find the length of the longest balanced contiguous parenthesis substring.

## Approach
A stack of indices supports both tasks. For validity, every `)` must pop a `(`. For longest valid length, keep the start of an invalid boundary and update after matches.

## Java Solution
```java
import java.util.ArrayDeque;
import java.util.Deque;

public class Solution {
    public static boolean isValidSubstring(String s) {
        if (s == null) return false;
        Deque<Character> stack = new ArrayDeque<>();
        for (char c : s.toCharArray()) {
            if (c == '(') stack.push(c);
            else if (c == ')') {
                if (stack.isEmpty()) return false;
                stack.pop();
            } else {
                return false;
            }
        }
        return stack.isEmpty();
    }

    public static int longestValidParentheses(String s) {
        if (s == null) return 0;
        Deque<Integer> stack = new ArrayDeque<>();
        stack.push(-1);
        int best = 0;
        for (int i = 0; i < s.length(); i++) {
            char c = s.charAt(i);
            if (c == '(') stack.push(i);
            else {
                stack.pop();
                if (stack.isEmpty()) stack.push(i);
                else best = Math.max(best, i - stack.peek());
            }
        }
        return best;
    }
}
```

## Complexity
Time: `O(n)`; extra space: `O(n)`.
