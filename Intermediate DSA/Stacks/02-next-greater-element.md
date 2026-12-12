# Next Greater Element

## Problem
For each array element, find the first greater element to its right. Use `-1` if none exists.

## Approach
Scan from right to left with a monotonic stack of candidate values. Remove values less than or equal to the current value; the remaining top, if any, is the next greater value.

## Java Solution
```java
import java.util.ArrayDeque;
import java.util.Deque;

class NextGreaterElement {
    static int[] nextGreaterToRight(int[] values) {
        if (values == null) throw new IllegalArgumentException("Input must not be null");
        int[] result = new int[values.length];
        Deque<Integer> candidates = new ArrayDeque<>();

        for (int i = values.length - 1; i >= 0; i--) {
            while (!candidates.isEmpty() && candidates.peek() <= values[i])
                candidates.pop();
            result[i] = candidates.isEmpty() ? -1 : candidates.peek();
            candidates.push(values[i]);
        }
        return result;
    }
}
```

Example: `[4, 5, 2, 10]` gives `[5, 10, 10, -1]`. Here `-1` is the chosen “not found” sentinel.

## Complexity
- Time: `O(n)`; each value is pushed and popped at most once.
- Extra space: `O(n)`.
