# Finish Maximum Jobs

**Problem.** Given jobs with start and finish times, select the maximum number of mutually non-overlapping jobs. The source gives no endpoint convention; jobs sharing a boundary are treated as compatible.

**Approach.** Sort by finish time and repeatedly take the earliest-finishing compatible job.

```csharp
using System;
using System.Linq;

public class Solution
{
    public int MaximumJobs(int[][] jobs)
    {
        if (jobs == null) throw new ArgumentNullException(nameof(jobs));
        var sorted = jobs.OrderBy(x => x[1]).ThenBy(x => x[0]);
        int count = 0, end = int.MinValue;
        foreach (var job in sorted)
            if (job[0] >= end) { count++; end = job[1]; }
        return count;
    }
}
```

**Complexity:** `O(n log n)` time and `O(n)` space for sorting.
