# Check Whether an Array Is Sorted and Rotated

## Problem

Return whether an array can be obtained by rotating a non-decreasing array. Equal adjacent values are allowed.

## Approach

Count descents, including the wraparound pair from the last element to the first. A sorted rotation has at most one descent.

## C# solution

```csharp
class SortedAndRotated {
    public bool isSortedAndRotated(int[] values) {
        if (values.Length < 2) return true;
        int descents = 0;
        for (int i = 0; i < values.Length; i++) {
            int next = (i + 1) % values.Length;
            if (values[i] > values[next] && ++descents > 1) return false;
        }
        return true;
    }
}
```

## Complexity

- Time: `O(n)`.
- Extra space: `O(1)`.
