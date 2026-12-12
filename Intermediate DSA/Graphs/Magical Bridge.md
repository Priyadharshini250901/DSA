# Magical Bridge

**Problem.** Starting at the first plank of a bridge, move forward by one plank or use the current plank's value as a forward jump. Return the minimum number of steps needed to get beyond the last plank.

**Approach.** Treat each plank as a vertex with at most two forward transitions. Breadth-first search finds the minimum number of moves.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public int MinimumStepsToCross(int[] jumpLengths)
    {
        if (jumpLengths == null) throw new ArgumentNullException(nameof(jumpLengths));
        if (jumpLengths.Length == 0) return 0;

        var visited = new bool[jumpLengths.Length];
        var queue = new Queue<(int Position, int Steps)>();
        queue.Enqueue((0, 0));
        visited[0] = true;

        while (queue.Count > 0)
        {
            var current = queue.Dequeue();
            int normalMove = current.Position + 1;
            if (normalMove >= jumpLengths.Length) return current.Steps + 1;
            EnqueueIfNew(normalMove, current.Steps + 1, visited, queue);

            int magicMove = current.Position + jumpLengths[current.Position];
            if (magicMove >= jumpLengths.Length) return current.Steps + 1;
            EnqueueIfNew(magicMove, current.Steps + 1, visited, queue);
        }

        return -1;
    }

    private void EnqueueIfNew(
        int position,
        int steps,
        bool[] visited,
        Queue<(int Position, int Steps)> queue)
    {
        if (visited[position]) return;
        visited[position] = true;
        queue.Enqueue((position, steps));
    }
}
```

**Complexity:** `O(n)` time and `O(n)` space.
