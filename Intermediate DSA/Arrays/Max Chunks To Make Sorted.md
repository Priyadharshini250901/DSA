# Max Chunks to Make Sorted

## Problem

Given a permutation of the integers `0` through `n - 1`, split it into the maximum number of contiguous chunks such that sorting each chunk individually sorts the whole array.

The source gives only the title; this solution assumes the values form that permutation.

## Approach

At each index, the prefix can end a chunk exactly when its maximum equals the index.

## C# solution

```csharp
class MaxChunksToMakeSorted {
    public int count(int[] permutation) {
        int maximum = -1, chunks = 0;
        for (int i = 0; i < permutation.Length; i++) {
            maximum = System.Math.Max(maximum, permutation[i]);
            if (maximum == i) chunks++;
        }
        return chunks;
    }
}
```

## Complexity

- Time: `O(n)`.
- Extra space: `O(1)`.
