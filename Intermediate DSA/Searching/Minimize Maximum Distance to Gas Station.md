# Minimize Maximum Distance to Gas Station

**Problem.** Given sorted positions of existing gas stations and `k` additional stations, minimize the largest gap between adjacent stations. The source gives no precision contract; the result is approximate to `1e-6`.

**Approach.** Binary-search a candidate maximum gap. Count how many new stations each existing gap requires.

```csharp
using System;

public class Solution
{
    public double MinimizeMaxDistance(double[] stations, int k)
    {
        if (stations == null || stations.Length < 2 || k < 0) throw new ArgumentException();
        double low = 0, high = stations[stations.Length - 1] - stations[0];
        for (int iteration = 0; iteration < 100; iteration++)
        {
            double mid = (low + high) / 2, required = 0;
            for (int i = 1; i < stations.Length; i++)
                required += Math.Ceiling((stations[i] - stations[i - 1]) / mid) - 1;
            if (required > k) low = mid; else high = mid;
        }
        return high;
    }
}
```

**Complexity:** `O(100n)` time and `O(1)` space.
