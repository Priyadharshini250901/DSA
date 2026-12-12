# Guess Number Higher or Lower

**Problem.** Find a hidden integer in `[1,n]` using a comparison oracle. The source does not specify the API; the delegate returns `-1` if the guess is too high, `1` if too low, and `0` if correct.

**Approach.** Binary-search the range using the oracle's comparison result.

```csharp
using System;

public class Solution
{
    public int GuessNumber(int n, Func<int, int> compare)
    {
        if (compare == null) throw new ArgumentNullException(nameof(compare));
        int left = 1, right = n;
        while (left <= right)
        {
            int mid = left + (right - left) / 2, result = compare(mid);
            if (result == 0) return mid;
            if (result < 0) right = mid - 1;
            else left = mid + 1;
        }
        return -1;
    }
}
```

**Complexity:** `O(log n)` oracle calls and `O(1)` space.
