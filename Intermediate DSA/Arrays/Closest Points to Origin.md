# K Closest Points to the Origin

## Problem

Given 2D integer points, return any `k` points closest to `(0, 0)`. Distance is Euclidean; comparing squared distances avoids square roots.

## Approach

Sort points by squared distance and copy the first `k`.

## C# solution

```csharp
using System;

class ClosestPoints {
    public int[][] kClosest(int[][] points, int k) {
        if (k < 0 || k > points.Length) throw new ArgumentOutOfRangeException(nameof(k));
        int[][] sorted = (int[][])points.Clone();
        Array.Sort(sorted, (a, b) => distanceSquared(a).CompareTo(distanceSquared(b)));
        int[][] result = new int[k][];
        Array.Copy(sorted, result, k);
        return result;
    }

    private long distanceSquared(int[] point) {
        if (point == null || point.Length != 2)
            throw new ArgumentException("Each point must contain two coordinates.");
        return (long)point[0] * point[0] + (long)point[1] * point[1];
    }
}
```

## Complexity

- Time: `O(n log n)`.
- Extra space: `O(n)` for a copied array of point references.
