# First and Last Position of an Element in a Sorted Array

## Problem

Return the first and last indices of `target` in a sorted array, or `[-1, -1]` if it is absent.

## Approach

Run two binary searches: one for the first index not less than the target and one for the first index greater than it.

## C# solution

```csharp
class FirstLastPosition {
    public int[] searchRange(int[] values, int target) {
        int first = lowerBound(values, target);
        if (first == values.Length || values[first] != target)
            return new int[] { -1, -1 };
        int afterLast = upperBound(values, target);
        return new int[] { first, afterLast - 1 };
    }

    private int lowerBound(int[] values, int target) {
        int left = 0, right = values.Length;
        while (left < right) {
            int middle = left + (right - left) / 2;
            if (values[middle] < target) left = middle + 1;
            else right = middle;
        }
        return left;
    }

    private int upperBound(int[] values, int target) {
        int left = 0, right = values.Length;
        while (left < right) {
            int middle = left + (right - left) / 2;
            if (values[middle] <= target) left = middle + 1;
            else right = middle;
        }
        return left;
    }
}
```

## Complexity

- Time: `O(log n)`.
- Extra space: `O(1)`.
