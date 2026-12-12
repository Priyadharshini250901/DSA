# Count Smaller Elements After Each Position

## Problem

For each array element, count the number of smaller elements to its right.

## Approach

Merge sort the original indices. When a right-half value is merged before a left-half value, it is smaller and contributes to that left element's count.

## C# solution

```csharp
using System;

class Solution {
    private int[] values = Array.Empty<int>();
    private int[] indices = Array.Empty<int>();
    private int[] temp = Array.Empty<int>();
    private int[] counts = Array.Empty<int>();

    public int[] countSmaller(int[] a) {
        int n = a.Length;
        values = a;
        indices = new int[n];
        temp = new int[n];
        counts = new int[n];
        for (int i = 0; i < n; i++) indices[i] = i;
        sort(0, n);
        return counts;
    }

    private void sort(int left, int right) {
        if (right - left < 2) return;
        int mid = left + (right - left) / 2;
        sort(left, mid);
        sort(mid, right);
        int i = left, j = mid, output = left, movedRight = 0;
        while (i < mid && j < right) {
            if (values[indices[j]] < values[indices[i]]) {
                temp[output++] = indices[j++];
                movedRight++;
            } else {
                counts[indices[i]] += movedRight;
                temp[output++] = indices[i++];
            }
        }
        while (i < mid) {
            counts[indices[i]] += movedRight;
            temp[output++] = indices[i++];
        }
        while (j < right) temp[output++] = indices[j++];
        Array.Copy(temp, left, indices, left, right - left);
    }
}
```

Time: `O(n log n)`; space: `O(n)`.
