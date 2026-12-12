# Count and Say

## Problem
Return the `n`th term of the count-and-say sequence, starting from `"1"`.

## Approach
Repeatedly run-length encode the previous term: count consecutive equal digits, append count followed by digit.

## C# solution
```csharp
using System.Text;

public class Solution {
    public static string countAndSay(int n) {
        if (n <= 0) return "";
        string result = "1";
        for (int term = 2; term <= n; term++) {
            StringBuilder next = new StringBuilder();
            for (int i = 0; i < result.Length;) {
                int j = i + 1;
                while (j < result.Length && result[j] == result[i]) j++;
                next.Append(j - i).Append(result[i]);
                i = j;
            }
            result = next.ToString();
        }
        return result;
    }
}
```

## Complexity
Time: `O(total characters generated across n terms)`; extra space: `O(length of nth term)`.
