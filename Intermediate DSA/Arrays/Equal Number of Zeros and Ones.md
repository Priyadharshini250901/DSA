# Count Subarrays with Equal 0s and 1s

## Problem

Count contiguous subarrays in a binary array that contain equal numbers of zeroes and ones.

## Approach

Treat each `0` as `-1`. The valid subarrays are exactly the zero-sum subarrays, which can be counted with prefix-sum frequencies.

## C# solution

```csharp
using System;
using System.Collections.Generic;

class Solution {
    public long countEqualZeroOne(int[] a) {
        Dictionary<int, long> frequency = new();
        frequency[0] = 1L;
        int sum = 0;
        long count = 0;
        foreach (int value  in a) {
            if (value != 0 && value != 1) {
                throw new ArgumentException("array must be binary");
            }
            sum += (value == 0) ? -1 : 1;
            count += frequency.GetValueOrDefault(sum, 0L);
            frequency[sum] = frequency.GetValueOrDefault(sum) + 1L;
        }
        return count;
    }
}
```

Time: `O(n)` average; space: `O(n)`.
