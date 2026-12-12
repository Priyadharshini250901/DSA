# Split an Array into Two Equal-Sum Parts

## Problem

Determine whether a non-empty array can be split between two elements so that the sums on each side are equal.

## Approach

Compute the total sum, then move a running left sum across every valid split. A split is valid when twice the left sum equals the total.

## C# solution

```csharp
class SplitEqualSum {
    public bool canSplit(int[] values) {
        if (values.Length < 2) return false;
        long total = 0;
        foreach (int value in values) total += value;
        long left = 0;
        for (int i = 0; i < values.Length - 1; i++) {
            left += values[i];
            if (left == total - left) return true;
        }
        return false;
    }
}
```

## Complexity

- Time: `O(n)`.
- Extra space: `O(1)`.
