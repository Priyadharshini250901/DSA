# Topological Sort

**Problem.** Return a topological ordering of a directed acyclic graph. If the graph has a cycle, return an empty array.

**Approach.** Repeatedly remove zero-indegree vertices and reduce the indegrees of their outgoing neighbors.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public int[] TopologicalSort(IList<IList<int>> graph)
    {
        if (graph == null) throw new ArgumentNullException(nameof(graph));
        int n = graph.Count; var indegree = new int[n];
        for (int u = 0; u < n; u++) foreach (int v in graph[u]) indegree[v]++;
        var q = new Queue<int>();
        for (int i = 0; i < n; i++) if (indegree[i] == 0) q.Enqueue(i);
        var order = new int[n]; int count = 0;
        while (q.Count > 0)
        {
            int u = q.Dequeue(); order[count++] = u;
            foreach (int v in graph[u]) if (--indegree[v] == 0) q.Enqueue(v);
        }
        return count == n ? order : Array.Empty<int>();
    }
}
```

**Complexity:** `O(V+E)` time and `O(V)` auxiliary space.
