# Two Sum

## Problem

Given an integer array and a target, return the indices of two distinct values whose sum equals the target, or an empty array if no pair exists. The returned order is arbitrary.

## Approach

Store each previously seen value and index in a dictionary. For each value, look for its complement before inserting the current value.

## C# solution

```csharp
using System.Collections.Generic;

class TwoSum {
    public int[] find(int[] values, int target) {
        Dictionary<int, int> indexOf = new Dictionary<int, int>();
        for (int i = 0; i < values.Length; i++) {
            int complement = target - values[i];
            if (indexOf.TryGetValue(complement, out int previous))
                return new int[] { previous, i };
            if (!indexOf.ContainsKey(values[i])) indexOf[values[i]] = i;
        }
        return new int[0];
    }
}
```

## Complexity

- Time: `O(n)` average.
- Extra space: `O(n)`.
