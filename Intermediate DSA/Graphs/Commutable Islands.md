# Commutable Islands

**Problem.** Given an undirected weighted graph, return the minimum total edge cost needed to connect all vertices. The source gives only the title; a connected minimum spanning tree is assumed. This also covers the source's “Construction Cost” minimum-spanning-tree variant.

**Approach.** Sort edges by weight and use disjoint-set union to add only edges that join separate components.

```csharp
using System;
using System.Linq;

public class Solution
{
    public long MinimumSpanningTreeCost(int vertices, int[][] edges)
    {
        var dsu = new Dsu(vertices); long cost = 0; int used = 0;
        foreach (var e in edges.OrderBy(x => x[2]))
            if (dsu.Union(e[0], e[1])) { cost += e[2]; used++; }
        return vertices <= 1 || used == vertices - 1 ? cost : -1;
    }
    private sealed class Dsu
    {
        private readonly int[] parent, size;
        public Dsu(int n) { parent = Enumerable.Range(0, n).ToArray(); size = new int[n]; Array.Fill(size, 1); }
        private int Find(int x) { while (x != parent[x]) { parent[x] = parent[parent[x]]; x = parent[x]; } return x; }
        public bool Union(int a, int b)
        {
            a = Find(a); b = Find(b); if (a == b) return false;
            if (size[a] < size[b]) (a, b) = (b, a);
            parent[b] = a; size[a] += size[b]; return true;
        }
    }
}
```

**Complexity:** `O(E log E)` time and `O(V)` space.
