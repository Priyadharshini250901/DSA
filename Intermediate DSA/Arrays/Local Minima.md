# Find a Local Minimum

## Problem

Return an index whose value is no greater than either existing neighbor. A missing neighbor at an array endpoint imposes no condition.

## Approach

If the midpoint is greater than its right neighbor, a local minimum lies to the right; otherwise a local minimum lies at or to the left.

## C# solution

```csharp
class LocalMinimum {
    public int find(int[] values) {
        if (values.Length == 0) return -1;
        int left = 0, right = values.Length - 1;
        while (left < right) {
            int middle = left + (right - left) / 2;
            if (values[middle] > values[middle + 1]) left = middle + 1;
            else right = middle;
        }
        return left;
    }
}
```

## Complexity

- Time: `O(log n)`.
- Extra space: `O(1)`.
