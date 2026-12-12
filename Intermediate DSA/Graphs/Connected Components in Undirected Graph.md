# Connected Components in an Undirected Graph

**Problem.** Count connected components in an undirected graph represented by an adjacency list.

**Approach.** Start a DFS from every unvisited vertex; each such traversal discovers one component.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public int ConnectedComponents(IList<IList<int>> graph)
    {
        if (graph == null) throw new ArgumentNullException(nameof(graph));
        var seen = new bool[graph.Count]; int count = 0;
        for (int i = 0; i < graph.Count; i++)
            if (!seen[i]) { count++; Visit(i, graph, seen); }
        return count;
    }
    private void Visit(int u, IList<IList<int>> g, bool[] seen)
    {
        seen[u] = true;
        foreach (int v in g[u]) if (!seen[v]) Visit(v, g, seen);
    }
}
```

**Complexity:** `O(V+E)` time and `O(V)` space.
