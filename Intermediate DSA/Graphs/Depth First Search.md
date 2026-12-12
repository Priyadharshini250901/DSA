# First Depth First Search

**Problem.** Given an undirected graph as an adjacency list and a starting vertex, return vertices in recursive DFS visitation order. The source gives no traversal tie-break; neighbors are visited in their listed order.

**Approach.** Recursively visit each unvisited neighbor, marking a vertex before exploring its neighbors.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public IList<int> Dfs(IList<IList<int>> graph, int start)
    {
        if (graph == null || start < 0 || start >= graph.Count) throw new ArgumentException();
        var result = new List<int>(); var visited = new bool[graph.Count];
        Visit(start, graph, visited, result);
        return result;
    }
    private void Visit(int node, IList<IList<int>> graph, bool[] visited, IList<int> result)
    {
        visited[node] = true; result.Add(node);
        foreach (int next in graph[node]) if (!visited[next]) Visit(next, graph, visited, result);
    }
}
```

**Complexity:** `O(V+E)` time and `O(V)` space.
