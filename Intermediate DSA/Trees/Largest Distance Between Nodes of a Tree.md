# Largest Distance Between Nodes of a Tree

**Problem.** Given an undirected tree with `n` vertices labeled `0` through `n-1`, return the maximum number of edges on a path between any two vertices. The source provides only the title; this standard adjacency-list contract is assumed.

**Approach.** Run breadth-first search from any vertex to find a farthest endpoint, then BFS from that endpoint; the second distance maximum is the tree diameter.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public int TreeDiameter(int n, int[][] edges)
    {
        if (n <= 1) return 0;
        var graph = new List<int>[n];
        for (int i = 0; i < n; i++) graph[i] = new List<int>();
        foreach (var e in edges) { graph[e[0]].Add(e[1]); graph[e[1]].Add(e[0]); }
        var first = Farthest(graph, 0);
        return Farthest(graph, first.Node).Distance;
    }
    private (int Node, int Distance) Farthest(List<int>[] graph, int start)
    {
        var distance = new int[graph.Length]; Array.Fill(distance, -1);
        var q = new Queue<int>(); q.Enqueue(start); distance[start] = 0;
        int farthest = start;
        while (q.Count > 0)
        {
            int u = q.Dequeue(); if (distance[u] > distance[farthest]) farthest = u;
            foreach (int v in graph[u]) if (distance[v] < 0) { distance[v] = distance[u] + 1; q.Enqueue(v); }
        }
        return (farthest, distance[farthest]);
    }
}
```

**Complexity:** `O(n)` time and `O(n)` space.
