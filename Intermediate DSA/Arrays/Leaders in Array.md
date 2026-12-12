# Leaders in an Array

## Problem

Return values that are greater than or equal to every value to their right. The rightmost element is always a leader.

## Approach

Scan from right to left while maintaining the maximum seen so far, then reverse the collected values to restore their original order.

## C# solution

```csharp
using System.Collections.Generic;

class Solution {
    public List<int> leaders(int[] a) {
        List<int> result = new();
        int maxRight = int.MinValue;
        for (int i = a.Length - 1; i >= 0; i--) {
            if (a[i] >= maxRight) {
                result.Add(a[i]);
                maxRight = a[i];
            }
        }
        result.Reverse();
        return result;
    }
}
```

Time: `O(n)`; auxiliary space: `O(1)` excluding the result.
