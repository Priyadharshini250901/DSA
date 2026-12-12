# Meeting Rooms II

**Problem.** Given meeting start and end times, return the minimum number of rooms required so all meetings can occur. The source gives no endpoint rule; a room is reusable when one meeting ends as another starts.

**Approach.** Sort meetings by start time and maintain the end times of active meetings in a min-heap.

```csharp
using System;
using System.Linq;
using System.Collections.Generic;

public class Solution
{
    public int MinMeetingRooms(int[][] intervals)
    {
        if (intervals == null) throw new ArgumentNullException(nameof(intervals));
        var meetings = intervals.OrderBy(x => x[0]);
        var ends = new PriorityQueue<int, int>();
        int answer = 0;
        foreach (var meeting in meetings)
        {
            while (ends.Count > 0 && ends.Peek() <= meeting[0]) ends.Dequeue();
            ends.Enqueue(meeting[1], meeting[1]);
            answer = Math.Max(answer, ends.Count);
        }
        return answer;
    }
}
```

**Complexity:** `O(n log n)` time and `O(n)` space.
