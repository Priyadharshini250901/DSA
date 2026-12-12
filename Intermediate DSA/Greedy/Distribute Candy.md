# Distribute Candy

**Problem.** Each child has a rating; give each at least one candy, and give a child with a higher rating than an adjacent child more candies. Return the minimum total candies.

**Approach.** A left-to-right pass enforces the left-neighbor rule; a right-to-left pass enforces the right-neighbor rule.

```csharp
using System;

public class Solution
{
    public long Candy(int[] ratings)
    {
        if (ratings == null) throw new ArgumentNullException(nameof(ratings));
        if (ratings.Length == 0) return 0;
        var candy = new int[ratings.Length];
        Array.Fill(candy, 1);
        for (int i = 1; i < ratings.Length; i++)
            if (ratings[i] > ratings[i - 1]) candy[i] = candy[i - 1] + 1;
        for (int i = ratings.Length - 2; i >= 0; i--)
            if (ratings[i] > ratings[i + 1]) candy[i] = Math.Max(candy[i], candy[i + 1] + 1);
        long total = 0; foreach (int x in candy) total += x;
        return total;
    }
}
```

**Complexity:** `O(n)` time and `O(n)` space.
