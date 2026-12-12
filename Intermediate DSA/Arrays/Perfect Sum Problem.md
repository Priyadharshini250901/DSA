# Perfect Sum Problem

## Problem

Given non-negative integers and a target sum, count subsets whose elements sum to the target. Each array position may be used at most once. Return the count modulo `1_000_000_007`.

The source gives only the problem title. This uses the common subset-counting contract; zero-valued elements count as separate choices.

## Approach

Maintain the number of ways to form each sum. Update sums in descending order for each value so an element is not reused in the same iteration.

## C# solution

```csharp
using System;

class PerfectSum {
    private const int Mod = 1_000_000_007;

    public int countSubsets(int[] values, int target) {
        if (target < 0) throw new ArgumentOutOfRangeException(nameof(target));
        int[] ways = new int[target + 1];
        ways[0] = 1;
        foreach (int value in values) {
            if (value < 0) throw new ArgumentException("Values must be non-negative.");
            if (value > target) continue;
            for (int sum = target; sum >= value; sum--) {
                ways[sum] = (int)(((long)ways[sum] + ways[sum - value]) % Mod);
            }
        }
        return ways[target];
    }
}
```

## Complexity

- Time: `O(n × target)`.
- Extra space: `O(target)`.
