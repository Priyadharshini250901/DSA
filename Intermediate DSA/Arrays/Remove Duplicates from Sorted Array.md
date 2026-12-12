# Remove Duplicates from a Sorted Array

## Problem

Given a non-decreasing array, remove duplicate values in place and return the number of distinct values. The first returned-count elements contain the distinct values in sorted order.

## Approach

Use a write pointer to keep one copy of each value encountered.

## C# solution

```csharp
class RemoveDuplicatesSortedArray {
    public int removeDuplicates(int[] values) {
        if (values.Length == 0) return 0;
        int write = 1;
        for (int read = 1; read < values.Length; read++) {
            if (values[read] != values[write - 1])
                values[write++] = values[read];
        }
        return write;
    }
}
```

## Complexity

- Time: `O(n)`.
- Extra space: `O(1)`.
