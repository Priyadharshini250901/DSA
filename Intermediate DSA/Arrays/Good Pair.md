# Good Pair

## Problem

Given an integer array and a target, determine whether two distinct indices have values whose sum equals the target.

The source names this problem but does not state its input/output contract. This solution assumes a Boolean result.

## Approach

Store values already seen in a hash set. For each value, check whether its complement is present before adding it.

## C# solution

```csharp
using System.Collections.Generic;

class GoodPair {
    public bool exists(int[] values, int target) {
        HashSet<int> seen = new HashSet<int>();
        foreach (int value in values) {
            if (seen.Contains(target - value)) return true;
            seen.Add(value);
        }
        return false;
    }
}
```

## Complexity

- Time: `O(n)` average.
- Extra space: `O(n)`.
