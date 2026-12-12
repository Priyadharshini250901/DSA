# Next Greater Element in a Sorted Array

## Problem

Given a sorted array and a target, return the smallest value strictly greater than the target, or `-1` if none exists.

## Approach

Binary-search the first array value greater than the target.

## C# solution

```csharp
class NextGreaterInSortedArray {
    public int find(int[] values, int target) {
        int left = 0, right = values.Length;
        while (left < right) {
            int middle = left + (right - left) / 2;
            if (values[middle] <= target) left = middle + 1;
            else right = middle;
        }
        return left == values.Length ? -1 : values[left];
    }
}
```

## Complexity

- Time: `O(log n)`.
- Extra space: `O(1)`.
