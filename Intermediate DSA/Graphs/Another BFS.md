# Another BFS

**Problem.** Given an undirected weighted graph and source and destination vertices, return the length of the shortest path, or `-1` if the destination is unreachable.

**Approach.** The source examples contain different edge weights, so use Dijkstra's algorithm rather than an unweighted BFS.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public long ShortestPath(int nodeCount, int[][] edges, int source, int destination)
    {
        if (nodeCount < 1 || source < 0 || source >= nodeCount ||
            destination < 0 || destination >= nodeCount)
            throw new ArgumentOutOfRangeException();

        var graph = new List<(int To, int Weight)>[nodeCount];
        for (int i = 0; i < nodeCount; i++) graph[i] = new List<(int, int)>();

        foreach (int[] edge in edges)
        {
            if (edge.Length != 3 || edge[2] < 0)
                throw new ArgumentException("Each edge must contain two vertices and a non-negative weight.");
            graph[edge[0]].Add((edge[1], edge[2]));
            graph[edge[1]].Add((edge[0], edge[2]));
        }

        var distance = new long[nodeCount];
        Array.Fill(distance, long.MaxValue);
        distance[source] = 0;
        var queue = new PriorityQueue<(int Node, long Distance), long>();
        queue.Enqueue((source, 0), 0);

        while (queue.Count > 0)
        {
            var current = queue.Dequeue();
            if (current.Distance != distance[current.Node]) continue;
            if (current.Node == destination) return current.Distance;

            foreach (var edge in graph[current.Node])
            {
                long candidate = current.Distance + edge.Weight;
                if (candidate < distance[edge.To])
                {
                    distance[edge.To] = candidate;
                    queue.Enqueue((edge.To, candidate), candidate);
                }
            }
        }

        return -1;
    }
}
```

**Complexity:** `O((V + E) log E)` time and `O(V + E)` space.
