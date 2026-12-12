# Generate Parentheses

**Problem.** Return all strings containing `n` pairs of parentheses that are balanced. The source lists “Generate Parentheses (Generate all Parentheses II)”; the standard contract is assumed.

**Approach.** Add an opening parenthesis while fewer than `n` have been used; add a closing one only when it keeps the prefix valid.

```csharp
using System;
using System.Collections.Generic;
using System.Text;

public class Solution
{
    public IList<string> GenerateParenthesis(int n)
    {
        if (n < 0) throw new ArgumentOutOfRangeException(nameof(n));
        var result = new List<string>();
        Build(n, 0, 0, new StringBuilder(), result);
        return result;
    }

    private void Build(int n, int open, int close, StringBuilder path, IList<string> result)
    {
        if (path.Length == 2 * n) { result.Add(path.ToString()); return; }
        if (open < n) { path.Append('('); Build(n, open + 1, close, path, result); path.Length--; }
        if (close < open) { path.Append(')'); Build(n, open, close + 1, path, result); path.Length--; }
    }
}
```

**Complexity:** `O(Cn · n)` time and `O(n)` auxiliary space, where `Cn` is the nth Catalan number.
