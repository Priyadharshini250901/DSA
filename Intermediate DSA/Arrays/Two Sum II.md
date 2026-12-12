# Two Sum II: Input Array Is Sorted

## Problem

Given a non-decreasing array and a target, return the one-based indices of two distinct values that sum to the target, or an empty array if none exists.

## Approach

Compare the sum at the two ends. If it is too small, advance the left pointer; if too large, move the right pointer inward.

## C# solution

```csharp
class TwoSumSorted {
    public int[] find(int[] values, int target) {
        int left = 0, right = values.Length - 1;
        while (left < right) {
            long sum = (long)values[left] + values[right];
            if (sum == target) return new int[] { left + 1, right + 1 };
            if (sum < target) left++;
            else right--;
        }
        return new int[0];
    }
}
```

## Complexity

- Time: `O(n)`.
- Extra space: `O(1)`.
