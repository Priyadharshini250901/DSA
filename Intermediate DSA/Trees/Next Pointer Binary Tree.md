# Next Pointer Binary Tree

**Problem.** For a perfect binary tree, connect each node's `next` pointer to its adjacent node at the same level; the last node's `next` is null.

**Approach.** Use already-established links at one level to connect children at the next level.

```csharp
public class Node
{
    public int val; public Node left, right, next;
    public Node(int v) { val = v; }
}
public class Solution
{
    public Node Connect(Node root)
    {
        if (root == null) return null;
        Node level = root;
        while (level.left != null)
        {
            for (Node n = level; n != null; n = n.next)
            {
                n.left.next = n.right;
                if (n.next != null) n.right.next = n.next.left;
            }
            level = level.left;
        }
        return root;
    }
}
```

**Complexity:** `O(n)` time and `O(1)` extra space.
