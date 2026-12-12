# Fractional Knapsack

**Problem.** Given items with positive weights and values and a capacity, maximize total value when fractions of items may be taken. The source gives no constraints.

**Approach.** Sort by value-to-weight ratio descending and take each whole item or the remaining fraction.

```csharp
using System;
using System.Linq;

public class Solution
{
    public double FractionalKnapsack(double capacity, double[] weights, double[] values)
    {
        if (weights == null || values == null || weights.Length != values.Length)
            throw new ArgumentException("Item arrays must have equal lengths.");
        if (capacity < 0) throw new ArgumentOutOfRangeException(nameof(capacity));
        var items = Enumerable.Range(0, weights.Length)
            .Select(i => (Weight: weights[i], Value: values[i]))
            .OrderByDescending(x => x.Value / x.Weight);
        double result = 0;
        foreach (var item in items)
        {
            if (item.Weight <= 0) throw new ArgumentException("Weights must be positive.");
            double take = Math.Min(capacity, item.Weight);
            result += take * item.Value / item.Weight;
            capacity -= take;
            if (capacity == 0) break;
        }
        return result;
    }
}
```

**Complexity:** `O(n log n)` time and `O(n)` space for sorting.
