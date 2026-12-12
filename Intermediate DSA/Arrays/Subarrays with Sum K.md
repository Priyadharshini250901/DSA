# Count Subarrays with Sum K

## Problem

Count contiguous subarrays whose sum equals `k`, including arrays with negative values.

## Approach

For each prefix sum, add the number of earlier prefix sums equal to `sum-k`.

## C# solution

```csharp
using System.Collections.Generic;

class Solution {
    public long countSubarrays(int[] a, long k) {
        Dictionary<long, long> frequency = new();
        frequency[0L] = 1L;
        long sum = 0;
        long count = 0;
        foreach (int value  in a) {
            sum += value;
            count += frequency.GetValueOrDefault(sum - k, 0L);
            frequency[sum] = frequency.GetValueOrDefault(sum) + 1L;
        }
        return count;
    }
}
```

Time: `O(n)` average; space: `O(n)`.
