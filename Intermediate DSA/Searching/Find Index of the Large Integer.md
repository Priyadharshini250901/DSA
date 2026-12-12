# Find the Index of the Large Integer

**Problem.** An array has equal values except one larger value. Use a range-comparison oracle to find the larger value's index. The source gives no interface contract; the oracle returns `-1`, `0`, or `1` for comparing two equal-length subranges.

**Approach.** Compare equal-sized halves; if the range length is odd, set aside its middle value and return it if the halves are equal.

```csharp
using System;

public class Solution
{
    public int GetIndex(int n, Func<int, int, int, int, int> compareSub)
    {
        if (n <= 0 || compareSub == null) throw new ArgumentException();
        int left = 0, right = n - 1;
        while (left < right)
        {
            int length = right - left + 1, half = length / 2;
            int result;
            if (length % 2 == 0)
                result = compareSub(left, left + half - 1, left + half, right);
            else
            {
                int middle = left + half;
                result = compareSub(left, middle - 1, middle + 1, right);
                if (result == 0) return middle;
            }
            if (result < 0) left += half + (length % 2);
            else right = left + half - 1;
        }
        return left;
    }
}
```

**Complexity:** `O(log n)` oracle calls and `O(1)` space.
