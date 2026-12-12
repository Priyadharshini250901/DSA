# Count Special Indices

## Problem

Count indices such that removing that element makes the sum of values at even indices equal the sum at odd indices in the resulting array.

## Approach

Keep prefix sums for even and odd positions. Removing an element swaps the parity of all elements to its right.

## C# solution

```csharp
class Solution {
    public int countSpecialIndices(int[] a) {
        long totalEven = 0, totalOdd = 0;
        for (int i = 0; i < a.Length; i++) {
            if ((i & 1) == 0) totalEven += a[i];
            else totalOdd += a[i];
        }
        long leftEven = 0, leftOdd = 0;
        int count = 0;
        for (int i = 0; i < a.Length; i++) {
            long rightEven = totalEven - leftEven - (((i & 1) == 0) ? a[i] : 0);
            long rightOdd = totalOdd - leftOdd - (((i & 1) == 1) ? a[i] : 0);
            if (leftEven + rightOdd == leftOdd + rightEven) count++;
            if ((i & 1) == 0) leftEven += a[i];
            else leftOdd += a[i];
        }
        return count;
    }
}
```

Time: `O(n)`; space: `O(1)`.
