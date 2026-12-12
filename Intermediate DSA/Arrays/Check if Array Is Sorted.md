# Check Whether an Array Is Sorted

## Problem

Determine whether an integer array is sorted in non-decreasing order.

## Approach

Compare each value with its predecessor. A single descending adjacent pair proves the array is not sorted.

## C# solution

```csharp
class CheckSortedArray {
    public bool isSorted(int[] values) {
        for (int i = 1; i < values.Length; i++) {
            if (values[i] < values[i - 1]) return false;
        }
        return true;
    }
}
```

## Complexity

- Time: `O(n)`.
- Extra space: `O(1)`.
