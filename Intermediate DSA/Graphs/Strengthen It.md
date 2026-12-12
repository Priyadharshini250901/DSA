# Strengthen It

**Problem.** In an undirected graph, a component's strength is its edge count. Add at most `C` distinct edges and return the greatest strength achievable for any connected component.

**Approach.** Find each original component's vertex and edge counts. If there are more components than the budget can connect, choose up to `C + 1` components with the most existing edges. Otherwise, all components can be joined. The result cannot exceed the number of edges in a complete graph on the selected vertices.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public long MaximumStrength(int nodeCount, int[][] edges, long edgeBudget)
    {
        if (nodeCount < 1) throw new ArgumentOutOfRangeException(nameof(nodeCount));
        if (edgeBudget < 0) throw new ArgumentOutOfRangeException(nameof(edgeBudget));

        var parent = new int[nodeCount + 1];
        var size = new int[nodeCount + 1];
        for (int node = 1; node <= nodeCount; node++)
        {
            parent[node] = node;
            size[node] = 1;
        }

        foreach (int[] edge in edges)
            Union(edge[0], edge[1], parent, size);

        var edgeCounts = new Dictionary<int, long>();
        foreach (int[] edge in edges)
        {
            int root = Find(edge[0], parent);
            edgeCounts.TryGetValue(root, out long count);
            edgeCounts[root] = count + 1;
        }

        var components = new List<(int Vertices, long Edges)>();
        for (int node = 1; node <= nodeCount; node++)
        {
            if (Find(node, parent) == node)
            {
                edgeCounts.TryGetValue(node, out long count);
                components.Add((size[node], count));
            }
        }

        components.Sort((first, second) => second.Edges.CompareTo(first.Edges));
        int take = (int)Math.Min(components.Count, edgeBudget + 1);
        long selectedVertices = 0, selectedEdges = 0;
        for (int i = 0; i < take; i++)
        {
            selectedVertices += components[i].Vertices;
            selectedEdges += components[i].Edges;
        }

        long completeGraphEdges = selectedVertices * (selectedVertices - 1) / 2;
        return Math.Min(completeGraphEdges, selectedEdges + edgeBudget);
    }

    private int Find(int node, int[] parent)
    {
        while (parent[node] != node)
        {
            parent[node] = parent[parent[node]];
            node = parent[node];
        }
        return node;
    }

    private void Union(int first, int second, int[] parent, int[] size)
    {
        int rootFirst = Find(first, parent);
        int rootSecond = Find(second, parent);
        if (rootFirst == rootSecond) return;
        if (size[rootFirst] < size[rootSecond])
            (rootFirst, rootSecond) = (rootSecond, rootFirst);
        parent[rootSecond] = rootFirst;
        size[rootFirst] += size[rootSecond];
    }
}
```

**Complexity:** `O((V + E) α(V) + K log K)` time and `O(V + K)` space, where `K` is the number of components.
