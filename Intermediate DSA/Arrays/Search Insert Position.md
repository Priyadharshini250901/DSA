# Search Insert Position

## Problem

Given a sorted array of distinct integers and a target, return its index if present, or the index where it should be inserted to preserve order.

## Approach

Use lower-bound binary search for the first element greater than or equal to the target.

## C# solution

```csharp
class SearchInsertPosition {
    public int searchInsert(int[] values, int target) {
        int left = 0, right = values.Length;
        while (left < right) {
            int middle = left + (right - left) / 2;
            if (values[middle] < target) left = middle + 1;
            else right = middle;
        }
        return left;
    }
}
```

## Complexity

- Time: `O(log n)`.
- Extra space: `O(1)`.
