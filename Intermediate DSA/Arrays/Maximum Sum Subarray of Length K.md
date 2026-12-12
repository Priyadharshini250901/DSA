# Maximum Sum Subarray of Length K

## Problem

Return the maximum sum among all contiguous subarrays of length `k`.

## C# solution

```csharp
using System;

class Solution {
    public long maxSumLengthK(int[] a, int k) {
        if (k <= 0 || k > a.Length) {
            throw new ArgumentException("k must be between 1 and array length");
        }
        long sum = 0;
        for (int i = 0; i < k; i++) sum += a[i];
        long best = sum;
        for (int right = k; right < a.Length; right++) {
            sum += a[right] - a[right - k];
            best = Math.Max(best, sum);
        }
        return best;
    }
}
```

Time: `O(n)`; space: `O(1)`.
