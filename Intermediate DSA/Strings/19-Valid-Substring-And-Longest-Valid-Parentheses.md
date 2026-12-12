# Valid Substring and Longest Valid Parentheses

## Problem
Check whether a string of parentheses is valid, and find the length of the longest balanced contiguous parenthesis substring.

## Approach
A stack of indices supports both tasks. For validity, every `)` must pop a `(`. For longest valid length, keep the start of an invalid boundary and update after matches.

## C# solution
```csharp
using System;
using System.Collections.Generic;

public class Solution {
    public static bool isValidSubstring(string s) {
        if (s == null) return false;
        Stack<char> stack = new();
        foreach (char c  in s.ToCharArray()) {
            if (c == '(') stack.Push(c);
            else if (c == ')') {
                if (stack.Count == 0) return false;
                stack.Pop();
            } else {
                return false;
            }
        }
        return stack.Count == 0;
    }

    public static int longestValidParentheses(string s) {
        if (s == null) return 0;
        Stack<int> stack = new();
        stack.Push(-1);
        int best = 0;
        for (int i = 0; i < s.Length; i++) {
            char c = s[i];
            if (c == '(') stack.Push(i);
            else {
                stack.Pop();
                if (stack.Count == 0) stack.Push(i);
                else best = Math.Max(best, i - stack.Peek());
            }
        }
        return best;
    }
}
```

## Complexity
Time: `O(n)`; extra space: `O(n)`.
