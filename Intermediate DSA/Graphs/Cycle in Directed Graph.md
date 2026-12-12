# Cycle in Directed Graph

**Problem.** Determine whether a directed graph contains a cycle. The graph is represented as an adjacency list.

**Approach.** Use three DFS states: unvisited, active on the recursion path, and fully processed. An edge to an active vertex is a cycle.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public bool HasCycle(IList<IList<int>> graph)
    {
        if (graph == null) throw new ArgumentNullException(nameof(graph));
        var state = new byte[graph.Count];
        for (int i = 0; i < graph.Count; i++)
            if (state[i] == 0 && Visit(i, graph, state)) return true;
        return false;
    }
    private bool Visit(int u, IList<IList<int>> g, byte[] state)
    {
        state[u] = 1;
        foreach (int v in g[u])
        {
            if (state[v] == 1) return true;
            if (state[v] == 0 && Visit(v, g, state)) return true;
        }
        state[u] = 2; return false;
    }
}
```

**Complexity:** `O(V+E)` time and `O(V)` space.
