# Merge K Sorted Lists

**Problem.** Merge `k` sorted singly linked lists into one sorted list.

**Approach.** Put each list head in a min-priority queue; repeatedly append the minimum and enqueue its successor.

```csharp
using System.Collections.Generic;

public class ListNode { public int val; public ListNode next; public ListNode(int v) { val = v; } }
public class Solution
{
    public ListNode MergeKLists(ListNode[] lists)
    {
        var heap = new PriorityQueue<ListNode, int>();
        if (lists != null) foreach (var node in lists) if (node != null) heap.Enqueue(node, node.val);
        var dummy = new ListNode(0); ListNode tail = dummy;
        while (heap.Count > 0)
        {
            ListNode node = heap.Dequeue(); tail.next = node; tail = node;
            if (node.next != null) heap.Enqueue(node.next, node.next.val);
        }
        tail.next = null;
        return dummy.next;
    }
}
```

**Complexity:** `O(N log k)` time and `O(k)` auxiliary space, where `N` is the total number of nodes.
