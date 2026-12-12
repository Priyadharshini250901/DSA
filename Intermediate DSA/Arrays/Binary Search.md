# Binary Search in a Sorted Array

## Problem

Given a non-decreasing array and a target, return any matching index or `-1` if it is absent.

## Approach

Compare the target with the middle value and discard the half that cannot contain it.

## C# solution

```csharp
class BinarySearch {
    public int find(int[] values, int target) {
        int left = 0, right = values.Length - 1;
        while (left <= right) {
            int middle = left + (right - left) / 2;
            if (values[middle] == target) return middle;
            if (values[middle] < target) left = middle + 1;
            else right = middle - 1;
        }
        return -1;
    }
}
```

## Complexity

- Time: `O(log n)`.
- Extra space: `O(1)`.
