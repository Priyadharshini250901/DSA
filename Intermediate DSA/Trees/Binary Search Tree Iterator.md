# Binary Search Tree Iterator

**Problem.** Implement an iterator that returns BST values in ascending order, with `HasNext` and `Next` operations.

**Approach.** Keep a stack of the path to the next smallest node; after popping a node, push the left spine of its right subtree.

```csharp
using System;
using System.Collections.Generic;

public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class BSTIterator
{
    private readonly Stack<TreeNode> stack = new Stack<TreeNode>();
    public BSTIterator(TreeNode root) { PushLeft(root); }
    private void PushLeft(TreeNode n) { while (n != null) { stack.Push(n); n = n.left; } }
    public bool HasNext() => stack.Count > 0;
    public int Next()
    {
        if (!HasNext()) throw new InvalidOperationException();
        TreeNode n = stack.Pop(); PushLeft(n.right); return n.val;
    }
}
```

**Complexity:** `O(h)` initialization, amortized `O(1)` per `Next`, and `O(h)` space.
