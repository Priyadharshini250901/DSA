# Kth Missing Positive Number

## Problem

Given a strictly increasing array of positive integers, return the `k`th positive integer missing from the array.

## Approach

At index `i`, the number of missing positive values through that position is `values[i] - i - 1`. Binary-search the first index where this count reaches `k`.

## C# solution

```csharp
class KthMissingPositive {
    public int find(int[] values, int k) {
        int left = 0, right = values.Length;
        while (left < right) {
            int middle = left + (right - left) / 2;
            if (values[middle] - middle - 1 < k) left = middle + 1;
            else right = middle;
        }
        return left + k;
    }
}
```

## Complexity

- Time: `O(log n)`.
- Extra space: `O(1)`.
