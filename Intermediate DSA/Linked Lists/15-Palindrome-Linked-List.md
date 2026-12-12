# Palindrome List

## Problem
Determine whether the sequence of values in a singly linked list reads the same forward and backward.

## Approach
Find the midpoint, reverse the second half, compare corresponding values, then restore the reversed half so the input list is unchanged.

## C# solution
```csharp
public class PalindromeLinkedList
{
    public sealed class Node
    {
        public int Value;
        public Node Next;
        public Node(int value) { Value = value; }
    }
    private static Node Reverse(Node head)
    {
        Node previous = null;
        while (head != null)
        {
            Node next = head.Next;
            head.Next = previous;
            previous = head;
            head = next;
        }
        return previous;
    }
    public static bool IsPalindrome(Node head)
    {
        if (head == null || head.Next == null) return true;
        Node slow = head, fast = head;
        while (fast.Next != null && fast.Next.Next != null) { slow = slow.Next; fast = fast.Next.Next; }
        Node reversed = Reverse(slow.Next);
        bool same = true;
        Node left = head, right = reversed;
        while (right != null)
        {
            if (left.Value != right.Value) same = false;
            left = left.Next;
            right = right.Next;
        }
        slow.Next = Reverse(reversed);
        return same;
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(1)`
