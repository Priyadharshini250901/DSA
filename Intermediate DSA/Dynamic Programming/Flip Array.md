# Flip Array

**Problem.** Given non-negative values, flip signs of some values so the absolute resulting sum is as small as possible; among such choices, minimize the number of flipped elements. The source gives only the title; this standard contract is assumed.

**Approach.** For each achievable subset sum, track the fewest elements needed. A subset sum nearest to half the total minimizes the absolute signed sum.

```csharp
using System;

public class Solution
{
    public int MinimumFlips(int[] values)
    {
        if (values == null) throw new ArgumentNullException(nameof(values));
        int total = 0; foreach (int x in values) { if (x < 0) throw new ArgumentException(); total += x; }
        const int Inf = int.MaxValue / 2;
        var dp = new int[total + 1]; Array.Fill(dp, Inf); dp[0] = 0;
        foreach (int x in values)
            for (int sum = total; sum >= x; sum--)
                dp[sum] = Math.Min(dp[sum], dp[sum - x] + 1);
        int answer = int.MaxValue, bestDifference = int.MaxValue;
        for (int sum = 0; sum <= total; sum++)
        {
            int difference = Math.Abs(total - 2 * sum);
            if (difference < bestDifference || (difference == bestDifference && dp[sum] < answer))
            { bestDifference = difference; answer = dp[sum]; }
        }
        return answer;
    }
}
```

**Complexity:** `O(nS)` time and `O(S)` space for total sum `S`.
