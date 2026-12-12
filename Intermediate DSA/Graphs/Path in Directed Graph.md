# Path in Directed Graph

**Problem.** Given a directed graph and vertices `source` and `destination`, determine whether a directed path connects them.

**Approach.** Run DFS from the source and stop when the destination is reached.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public bool HasPath(IList<IList<int>> graph, int source, int destination)
    {
        if (graph == null || source < 0 || destination < 0 ||
            source >= graph.Count || destination >= graph.Count) throw new ArgumentException();
        var seen = new bool[graph.Count];
        return Visit(source, destination, graph, seen);
    }
    private bool Visit(int u, int target, IList<IList<int>> g, bool[] seen)
    {
        if (u == target) return true;
        seen[u] = true;
        foreach (int v in g[u]) if (!seen[v] && Visit(v, target, g, seen)) return true;
        return false;
    }
}
```

**Complexity:** `O(V+E)` time and `O(V)` space.
