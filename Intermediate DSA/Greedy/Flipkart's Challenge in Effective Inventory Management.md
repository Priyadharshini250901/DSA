# Flipkart's Challenge in Effective Inventory Management

**Problem.** Each item has a deadline and a profit, and takes one time slot to sell. Select and schedule items before their deadlines to maximize total profit.

**Approach.** Process items by deadline. Keep the highest-profit feasible set in a min-priority queue, removing its least profitable item whenever the number selected exceeds the current deadline.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public long MaximumProfit(int[] deadlines, int[] profits)
    {
        if (deadlines == null || profits == null || deadlines.Length != profits.Length)
            throw new ArgumentException("Deadlines and profits must have equal lengths.");

        var jobs = new (int Deadline, int Profit)[deadlines.Length];
        for (int i = 0; i < jobs.Length; i++)
            jobs[i] = (deadlines[i], profits[i]);
        Array.Sort(jobs, (first, second) => first.Deadline.CompareTo(second.Deadline));

        var selectedProfits = new PriorityQueue<int, int>();
        long total = 0;
        foreach (var job in jobs)
        {
            if (job.Deadline <= 0 || job.Profit <= 0) continue;
            selectedProfits.Enqueue(job.Profit, job.Profit);
            total += job.Profit;

            if (selectedProfits.Count > job.Deadline)
                total -= selectedProfits.Dequeue();
        }

        return total;
    }
}
```

**Complexity:** `O(n log n)` time and `O(n)` space.
