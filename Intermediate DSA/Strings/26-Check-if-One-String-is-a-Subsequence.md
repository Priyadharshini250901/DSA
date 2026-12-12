# Check if One String is a Subsequence of Another

## Problem
Return whether `sub` can be formed by deleting zero or more characters from `main` without changing the order of remaining characters.

## Approach
Use a pointer over `sub`; scan `main` once and advance the sub pointer on matches.

## C# solution
```csharp
public class Solution {
    public static bool isSubsequence(string sub, string main) {
        if (sub == null) sub = "";
        if (main == null) main = "";
        int i = 0;
        for (int j = 0; j < main.Length && i < sub.Length; j++) {
            if (sub[i] == main[j]) i++;
        }
        return i == sub.Length;
    }
}
```

## Complexity
Time: `O(n)`; extra space: `O(1)`.
