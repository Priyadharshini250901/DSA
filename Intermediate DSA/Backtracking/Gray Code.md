# Gray Code

**Problem.** Return a sequence of all `2^n` n-bit values where adjacent values differ in one bit. The source gives no constraints; this is the standard reflected Gray-code sequence.

**Approach.** The value at index `i` is `i XOR (i >> 1)`.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public IList<int> GrayCode(int n)
    {
        if (n < 0 || n > 30) throw new ArgumentOutOfRangeException(nameof(n));
        var result = new List<int>(1 << n);
        for (int i = 0; i < (1 << n); i++) result.Add(i ^ (i >> 1));
        return result;
    }
}
```

**Complexity:** `O(2^n)` time and output space.
