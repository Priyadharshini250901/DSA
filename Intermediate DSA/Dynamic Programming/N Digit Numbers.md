# N Digit Numbers

**Problem.** Count `A`-digit positive numbers whose digits sum to `B`. The first digit cannot be zero. Return the result modulo `1,000,000,007`.

**Approach.** Dynamic programming tracks how many prefixes have each digit sum. The first position uses digits `1` through `9`; later positions use `0` through `9`.

```csharp
using System;

public class Solution
{
    public int CountNumbers(int digitCount, int targetSum)
    {
        if (digitCount <= 0 || targetSum < 0) return 0;
        if (targetSum > 9 * digitCount) return 0;

        const int Mod = 1_000_000_007;
        var ways = new int[targetSum + 1];
        for (int digit = 1; digit <= 9 && digit <= targetSum; digit++)
            ways[digit] = 1;

        for (int position = 1; position < digitCount; position++)
        {
            var next = new int[targetSum + 1];
            long window = 0;
            for (int sum = 0; sum <= targetSum; sum++)
            {
                window += ways[sum];
                if (sum >= 10) window -= ways[sum - 10];
                next[sum] = (int)(window % Mod);
            }
            ways = next;
        }

        return ways[targetSum];
    }
}
```

**Complexity:** `O(AB)` time and `O(B)` space.
