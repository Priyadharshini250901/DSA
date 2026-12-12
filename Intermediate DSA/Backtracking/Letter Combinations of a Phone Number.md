# Letter Combinations of a Phone Number

**Problem.** Return all strings represented by a digit string on a telephone keypad (`2`–`9`). The source also calls this “Letter Phone”; empty input returns no combinations.

**Approach.** For each digit, append each corresponding letter and recurse.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    private static readonly string[] Map =
        { "", "", "abc", "def", "ghi", "jkl", "mno", "pqrs", "tuv", "wxyz" };

    public IList<string> LetterCombinations(string digits)
    {
        if (digits == null) throw new ArgumentNullException(nameof(digits));
        var result = new List<string>();
        if (digits.Length == 0) return result;
        Build(digits, 0, new char[digits.Length], result);
        return result;
    }

    private void Build(string digits, int i, char[] path, IList<string> result)
    {
        if (i == digits.Length) { result.Add(new string(path)); return; }
        int d = digits[i] - '0';
        if (d < 2 || d > 9) throw new ArgumentException("Digits must be in 2..9.");
        foreach (char c in Map[d]) { path[i] = c; Build(digits, i + 1, path, result); }
    }
}
```

**Complexity:** `O(4^n · n)` time including output and `O(n)` auxiliary space.
