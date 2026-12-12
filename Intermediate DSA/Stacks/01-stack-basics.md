# Stack Basics

## Problem
Demonstrate the fundamental last-in, first-out stack operations: push, pop, peek, and checking whether the stack is empty.

## Approach
Use C#'s `Stack<T>`. Its `push`, `pop`, and `peek` methods operate on the front of the deque as a stack. Check for emptiness before removing or inspecting an element.

## C# solution
```csharp
using System;
using System.Collections.Generic;

class StackBasics {
    static void push(Stack<int> stack, int value) {
        stack.Push(value);
    }

    static int pop(Stack<int> stack) {
        if (stack.Count == 0) throw new InvalidOperationException("Stack is empty");
        return stack.Pop();
    }

    static int peek(Stack<int> stack) {
        if (stack.Count == 0) throw new InvalidOperationException("Stack is empty");
        return stack.Peek();
    }

    public static void main(string[] args) {
        Stack<int> stack = new();
        push(stack, 10);
        push(stack, 20);
        Console.WriteLine(peek(stack)); // 20; does not remove it
        Console.WriteLine(pop(stack));  // 20
        Console.WriteLine(stack.Count == 0); // false
    }
}
```

## Complexity
- Push, pop, peek, and empty check: `O(1)` amortized.
- Extra space: `O(n)` for `n` stored elements.
