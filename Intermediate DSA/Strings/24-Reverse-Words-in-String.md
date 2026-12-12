# Reverse Words in String

## Problem
Reverse the word order and remove/reduce whitespace to one space between words.

## Approach
Trim the input, split on whitespace, and append words from the end, skipping empty pieces.

## Java Solution
```java
public class Solution {
    public static String reverseWords(String s) {
        if (s == null) return "";
        String[] words = s.trim().split("\s+");
        if (words.length == 1 && words[0].isEmpty()) return "";
        StringBuilder out = new StringBuilder();
        for (int i = words.length - 1; i >= 0; i--) {
            if (i < words.length - 1) out.append(' ');
            out.append(words[i]);
        }
        return out.toString();
    }
}
```

## Complexity
Time: `O(n)`; extra space: `O(n)`.
