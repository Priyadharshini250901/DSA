# Restore IP Addresses

**Problem.** Given a string of digits, return every valid IPv4 address obtainable by inserting three dots without changing digit order. Segments must be in `[0,255]` and cannot have leading zeroes except for `"0"`.

**Approach.** Try segment lengths one through three, pruning when remaining characters cannot fill the remaining segments.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public IList<string> RestoreIpAddresses(string s)
    {
        if (s == null) throw new ArgumentNullException(nameof(s));
        var result = new List<string>();
        Build(s, 0, new List<string>(), result);
        return result;
    }

    private void Build(string s, int start, List<string> parts, IList<string> result)
    {
        if (parts.Count == 4)
        {
            if (start == s.Length) result.Add(string.Join(".", parts));
            return;
        }
        int remainingParts = 4 - parts.Count;
        if (s.Length - start < remainingParts || s.Length - start > remainingParts * 3) return;
        for (int len = 1; len <= 3 && start + len <= s.Length; len++)
        {
            string part = s.Substring(start, len);
            if (len > 1 && part[0] == '0') break;
            if (!int.TryParse(part, out int value) || value > 255) continue;
            parts.Add(part); Build(s, start + len, parts, result); parts.RemoveAt(parts.Count - 1);
        }
    }
}
```

**Complexity:** `O(1)` time and space relative to input length (at most `3^4` segment choices); output space excluded.
