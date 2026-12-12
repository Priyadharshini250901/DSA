# Possibility of Finishing

**Problem.** Given course prerequisites as directed edges `course -> prerequisite`, determine whether all courses can be completed.

**Approach.** Kahn's topological-sort algorithm can process every course exactly when the dependency graph has no directed cycle.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public bool CanFinish(int courses, int[][] prerequisites)
    {
        if (courses < 0 || prerequisites == null) throw new ArgumentException();
        var graph = new List<int>[courses]; var indegree = new int[courses];
        for (int i = 0; i < courses; i++) graph[i] = new List<int>();
        foreach (var pair in prerequisites)
        {
            int course = pair[0], prerequisite = pair[1];
            graph[prerequisite].Add(course); indegree[course]++;
        }
        var q = new Queue<int>();
        for (int i = 0; i < courses; i++) if (indegree[i] == 0) q.Enqueue(i);
        int processed = 0;
        while (q.Count > 0)
        {
            int u = q.Dequeue(); processed++;
            foreach (int v in graph[u]) if (--indegree[v] == 0) q.Enqueue(v);
        }
        return processed == courses;
    }
}
```

**Complexity:** `O(V+E)` time and `O(V+E)` space.
