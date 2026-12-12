# Buying Candies

**Problem.** Each packet type has a packet size, sweetness per candy, and cost. Buy any number of packets with total cost at most `D` to maximize total sweetness.

**Approach.** This is unbounded knapsack: each type can be selected repeatedly, and its packet value is packet size multiplied by sweetness per candy.

```csharp
using System;

public class Solution
{
    public long MaximumSweetness(int[] candiesPerPacket, int[] sweetnessPerCandy, int[] costs, int budget)
    {
        if (candiesPerPacket == null || sweetnessPerCandy == null || costs == null ||
            candiesPerPacket.Length != sweetnessPerCandy.Length ||
            candiesPerPacket.Length != costs.Length)
            throw new ArgumentException("Packet data arrays must have equal lengths.");
        if (budget < 0) throw new ArgumentOutOfRangeException(nameof(budget));

        var best = new long[budget + 1];
        for (int type = 0; type < costs.Length; type++)
        {
            if (costs[type] <= 0)
                throw new ArgumentException("Packet costs must be positive.", nameof(costs));

            long value = (long)candiesPerPacket[type] * sweetnessPerCandy[type];
            for (int money = costs[type]; money <= budget; money++)
                best[money] = Math.Max(best[money], best[money - costs[type]] + value);
        }
        return best[budget];
    }
}
```

**Complexity:** `O(ND)` time and `O(D)` space.
