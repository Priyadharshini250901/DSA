# Reverse a String

## Problem
Return a string with characters in reverse order.

## Approach
Swap characters using two pointers.

## C# solution
```csharp
public class Solution {
    public static string reverseString(string s) {
        if (s == null) return "";
        char[] chars = s.ToCharArray();
        for (int left = 0, right = chars.Length - 1; left < right; left++, right--) {
            char temp = chars[left]; chars[left] = chars[right]; chars[right] = temp;
        }
        return new string(chars);
    }
}
```

## Complexity
Time: `O(n)`; extra space: `O(n)` for the character array.
