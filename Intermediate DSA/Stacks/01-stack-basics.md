# Stack Basics

## Problem
Demonstrate the fundamental last-in, first-out stack operations: push, pop, peek, and checking whether the stack is empty.

## Approach
Use Java's `ArrayDeque` through the `Deque` interface. Its `push`, `pop`, and `peek` methods operate on the front of the deque as a stack. Check for emptiness before removing or inspecting an element.

## Java Solution
```java
import java.util.ArrayDeque;
import java.util.Deque;
import java.util.NoSuchElementException;

class StackBasics {
    static void push(Deque<Integer> stack, int value) {
        stack.push(value);
    }

    static int pop(Deque<Integer> stack) {
        if (stack.isEmpty()) throw new NoSuchElementException("Stack is empty");
        return stack.pop();
    }

    static int peek(Deque<Integer> stack) {
        if (stack.isEmpty()) throw new NoSuchElementException("Stack is empty");
        return stack.peek();
    }

    public static void main(String[] args) {
        Deque<Integer> stack = new ArrayDeque<>();
        push(stack, 10);
        push(stack, 20);
        System.out.println(peek(stack)); // 20; does not remove it
        System.out.println(pop(stack));  // 20
        System.out.println(stack.isEmpty()); // false
    }
}
```

## Complexity
- Push, pop, peek, and empty check: `O(1)` amortized.
- Extra space: `O(n)` for `n` stored elements.
