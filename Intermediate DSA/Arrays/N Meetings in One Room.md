# N Meetings in One Room

## Problem

Given start and finish times of meetings, select the largest set of meetings that can be held in one room without overlap. A meeting may start when the previous one finishes. Return the selected zero-based input indices in chronological order.

The source gives only the title; allowing meetings that touch at an endpoint is the assumed standard contract.

## Approach

Sort meetings by finish time and greedily choose each meeting whose start is at least the last selected finish time.

## C# solution

```csharp
using System;
using System.Collections.Generic;

class MeetingScheduler {
    public int[] maximumMeetings(int[] start, int[] finish) {
        if (start.Length != finish.Length) throw new ArgumentException("Lengths must match.");
        int n = start.Length;
        int[] order = new int[n];
        for (int i = 0; i < n; i++) order[i] = i;
        Array.Sort(order, (a, b) => {
            int byFinish = finish[a].CompareTo(finish[b]);
            return byFinish != 0 ? byFinish : a.CompareTo(b);
        });

        List<int> selected = new List<int>();
        int lastFinish = int.MinValue;
        foreach (int i in order) {
            if (start[i] >= lastFinish) {
                selected.Add(i);
                lastFinish = finish[i];
            }
        }
        return selected.ToArray();
    }
}
```

## Complexity

- Time: `O(n log n)`.
- Extra space: `O(n)` for the sorted index list and result.
