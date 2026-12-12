# Queue Using a Dynamic Array

## Problem
Implement a FIFO queue supporting `Enqueue`, `Dequeue`, `Peek`, `Count`, and `IsEmpty`. Grow the backing array when it fills. A circular buffer avoids shifting elements on every dequeue.

## Approach
Track the front index and element count. Compute the rear by modular arithmetic and double capacity when full, copying elements in queue order.

## C# solution
```csharp
using System;

public class CircularArrayQueue<T>
{
    private T[] items = new T[4];
    private int front;
    public int Count { get; private set; }
    public bool IsEmpty => Count == 0;

    public void Enqueue(T item)
    {
        if (Count == items.Length) Resize(items.Length * 2);
        items[(front + Count) % items.Length] = item;
        Count++;
    }

    public T Dequeue()
    {
        if (IsEmpty) throw new InvalidOperationException("Queue is empty.");
        T item = items[front];
        items[front] = default(T);
        front = (front + 1) % items.Length;
        Count--;
        if (items.Length > 4 && Count <= items.Length / 4) Resize(items.Length / 2);
        return item;
    }

    public T Peek() => IsEmpty ? throw new InvalidOperationException("Queue is empty.") : items[front];

    private void Resize(int capacity)
    {
        T[] replacement = new T[Math.Max(4, capacity)];
        for (int i = 0; i < Count; i++) replacement[i] = items[(front + i) % items.Length];
        items = replacement;
        front = 0;
    }
}
```

## Complexity
- Enqueue: `O(1)` amortized; `O(n)` when resizing. Dequeue and peek: `O(1)` amortized.
- Extra space: `O(n)` for the queue.
