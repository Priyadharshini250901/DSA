# 3Sum Closest

## Problem

Given an integer array and target, return the sum of three values closest to the target. If tied, return the smaller sum.

## Approach

Sort the array and fix one value. A two-pointer scan considers pairs while moving toward the target.

## C# solution

```csharp
using System;

class ThreeSumClosest {
    public long find(int[] input, long target) {
        if (input.Length < 3) throw new ArgumentException("At least three values are required.");
        int[] values = (int[])input.Clone();
        Array.Sort(values);
        long best = (long)values[0] + values[1] + values[2];
        for (int i = 0; i < values.Length - 2; i++) {
            int left = i + 1, right = values.Length - 1;
            while (left < right) {
                long sum = (long)values[i] + values[left] + values[right];
                long distance = Math.Abs(sum - target);
                long bestDistance = Math.Abs(best - target);
                if (distance < bestDistance || (distance == bestDistance && sum < best)) best = sum;
                if (sum < target) left++;
                else if (sum > target) right--;
                else return sum;
            }
        }
        return best;
    }
}
```

## Complexity

- Time: `O(n²)`.
- Extra space: `O(n)` for the sorted copy.
