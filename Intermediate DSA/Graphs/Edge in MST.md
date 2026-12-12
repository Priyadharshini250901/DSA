# Edge in MST

**Problem.** For every weighted undirected graph edge, determine whether it belongs to at least one minimum spanning tree. The source provides only the title; the result is one boolean per edge in input order.

**Approach.** Process equal-weight edges as a group. Before merging that group, an edge can occur in an MST exactly when its endpoints belong to different components formed by strictly lighter edges.

```csharp
using System;
using System.Linq;

public class Solution
{
    public bool[] EdgesInSomeMst(int vertices, int[][] edges)
    {
        if (edges == null) throw new ArgumentNullException(nameof(edges));
        var result = new bool[edges.Length];
        var order = Enumerable.Range(0, edges.Length).OrderBy(i => edges[i][2]).ToArray();
        var dsu = new Dsu(vertices);
        for (int start = 0; start < order.Length; )
        {
            int end = start + 1, weight = edges[order[start]][2];
            while (end < order.Length && edges[order[end]][2] == weight) end++;
            for (int p = start; p < end; p++)
            {
                var edge = edges[order[p]];
                result[order[p]] = dsu.Find(edge[0]) != dsu.Find(edge[1]);
            }
            for (int p = start; p < end; p++)
            {
                var edge = edges[order[p]];
                dsu.Union(edge[0], edge[1]);
            }
            start = end;
        }
        return result;
    }

    private sealed class Dsu
    {
        private readonly int[] parent, size;
        public Dsu(int n)
        {
            parent = Enumerable.Range(0, n).ToArray();
            size = new int[n]; Array.Fill(size, 1);
        }
        public int Find(int x)
        {
            if (parent[x] != x) parent[x] = Find(parent[x]);
            return parent[x];
        }
        public void Union(int a, int b)
        {
            a = Find(a); b = Find(b); if (a == b) return;
            if (size[a] < size[b]) (a, b) = (b, a);
            parent[b] = a; size[a] += size[b];
        }
    }
}
```

**Complexity:** `O(E log E)` time and `O(V+E)` space.
