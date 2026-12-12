# Non-Repeating Character

## Problem
Return the first character in a string that occurs exactly once, or `'#'` if no such character exists. The source only names this problem; this standard first-non-repeating-character contract is assumed.

## Approach
Count all characters, then scan the original string once more to preserve the order of first appearance.

## C# solution
```csharp
using System.Collections.Generic;

public class FirstNonRepeatingCharacter
{
    public static char Find(string s)
    {
        if (s == null) return '#';
        var counts = new Dictionary<char, int>();
        foreach (char c in s)
            counts[c] = counts.TryGetValue(c, out int count) ? count + 1 : 1;
        foreach (char c in s)
            if (counts[c] == 1) return c;
        return '#';
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(u)`, where `u` is the number of distinct characters.
