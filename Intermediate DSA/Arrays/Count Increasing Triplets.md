# Count Increasing Triplets

## Problem

Count triples `(i, j, k)` where `i < j < k` and `a[i] < a[j] < a[k]`.

## Approach

For each middle index, count smaller elements on its left and larger elements on its right. This straightforward solution runs in quadratic time.

## C# solution

```csharp
class Solution {
    public long countIncreasingTriplets(int[] a) {
        long result = 0;
        for (int j = 0; j < a.Length; j++) {
            long smallerLeft = 0;
            long greaterRight = 0;
            for (int i = 0; i < j; i++) if (a[i] < a[j]) smallerLeft++;
            for (int k = j + 1; k < a.Length; k++) if (a[k] > a[j]) greaterRight++;
            result += smallerLeft * greaterRight;
        }
        return result;
    }
}
```

Time: `O(n^2)`; space: `O(1)`.
