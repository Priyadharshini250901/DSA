# Dijkstra

**Problem.** Given a directed weighted graph with non-negative edge weights and a source vertex, return shortest distances from the source; unreachable vertices are `long.MaxValue`.

**Approach.** Use a min-priority queue and relax outgoing edges when a shorter path is found.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public long[] Dijkstra(IList<IList<(int To, int Weight)>> graph, int source)
    {
        if (graph == null || source < 0 || source >= graph.Count) throw new ArgumentException();
        var dist = new long[graph.Count]; Array.Fill(dist, long.MaxValue); dist[source] = 0;
        var pq = new PriorityQueue<(int Node, long Distance), long>(); pq.Enqueue((source, 0), 0);
        while (pq.Count > 0)
        {
            var item = pq.Dequeue();
            int u = item.Node;
            long d = item.Distance;
            if (d != dist[u]) continue;
            foreach (var edge in graph[u])
            {
                if (edge.Weight < 0) throw new ArgumentException("Weights must be non-negative.");
                long candidate = d + edge.Weight;
                if (candidate < dist[edge.To])
                {
                    dist[edge.To] = candidate;
                    pq.Enqueue((edge.To, candidate), candidate);
                }
            }
        }
        return dist;
    }
}
```

**Complexity:** `O((V+E) log E)` time and `O(V+E)` space.
