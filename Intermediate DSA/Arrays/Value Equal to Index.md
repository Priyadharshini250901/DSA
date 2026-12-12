# Value Equal to Index

## Problem

In a sorted array of distinct integers, return an index `i` for which `a[i] == i`, or `-1`.

## Approach

Binary search works because distinct sorted integers make `a[i]-i` monotonic.

## C# solution

```csharp
class Solution {
    public int valueEqualToIndex(int[] a) {
        int left = 0;
        int right = a.Length - 1;
        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (a[mid] == mid) return mid;
            if (a[mid] < mid) left = mid + 1;
            else right = mid - 1;
        }
        return -1;
    }
}
```

Time: `O(log n)`; space: `O(1)`.
