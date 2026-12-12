# Maximum Depth

**Problem.** Given a rooted tree with nodes numbered from `1` to `A`, answer queries `(L, X)`: at depth `L mod (maximumDepth + 1)`, return the smallest node number greater than or equal to `X`, or `-1` if none exists. The root is at depth zero.

**Approach.** Traverse the tree from node `1`, collect and sort node numbers at each depth, then answer each query with binary search.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public int[] Solve(int nodeCount, int[][] edges, int[] requestedLevels, int[] lowerBounds)
    {
        if (nodeCount < 1) throw new ArgumentOutOfRangeException(nameof(nodeCount));
        if (requestedLevels.Length != lowerBounds.Length)
            throw new ArgumentException("Each query needs a level and a lower bound.");

        var graph = new List<int>[nodeCount + 1];
        for (int node = 1; node <= nodeCount; node++) graph[node] = new List<int>();
        foreach (int[] edge in edges)
        {
            graph[edge[0]].Add(edge[1]);
            graph[edge[1]].Add(edge[0]);
        }

        var levels = new List<List<int>> { new List<int> { 1 } };
        var visited = new bool[nodeCount + 1];
        var stack = new Stack<(int Node, int Depth)>();
        stack.Push((1, 0));
        visited[1] = true;

        while (stack.Count > 0)
        {
            var current = stack.Pop();
            foreach (int next in graph[current.Node])
            {
                if (visited[next]) continue;
                visited[next] = true;
                int depth = current.Depth + 1;
                while (levels.Count <= depth) levels.Add(new List<int>());
                levels[depth].Add(next);
                stack.Push((next, depth));
            }
        }

        foreach (List<int> level in levels) level.Sort();

        var answers = new int[requestedLevels.Length];
        for (int i = 0; i < answers.Length; i++)
        {
            if (requestedLevels[i] < 0) throw new ArgumentOutOfRangeException(nameof(requestedLevels));
            int level = requestedLevels[i] % levels.Count;
            answers[i] = LowerBound(levels[level], lowerBounds[i]);
        }
        return answers;
    }

    private int LowerBound(List<int> values, int target)
    {
        int low = 0, high = values.Count;
        while (low < high)
        {
            int mid = low + (high - low) / 2;
            if (values[mid] < target) low = mid + 1;
            else high = mid;
        }
        return low == values.Count ? -1 : values[low];
    }
}
```

**Complexity:** `O(A log A + Q log A)` time and `O(A)` space.
