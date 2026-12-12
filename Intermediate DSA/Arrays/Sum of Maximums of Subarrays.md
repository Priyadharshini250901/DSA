# Sum of Maximums of Subarrays

## Problem

Return the sum of the maximum value of every non-empty contiguous subarray.

## Approach

Count the number of subarrays for which each element is the unique selected maximum. Use asymmetric stack comparisons to break ties consistently.

## Java solution

```java
import java.util.ArrayDeque;
import java.util.Deque;

class Solution {
    public long sumSubarrayMaximums(int[] a) {
        int n = a.length;
        int[] left = new int[n];
        int[] right = new int[n];
        Deque<Integer> stack = new ArrayDeque<>();

        for (int i = 0; i < n; i++) {
            while (!stack.isEmpty() && a[stack.peek()] <= a[i]) stack.pop();
            left[i] = stack.isEmpty() ? i + 1 : i - stack.peek();
            stack.push(i);
        }

        stack.clear();
        for (int i = n - 1; i >= 0; i--) {
            while (!stack.isEmpty() && a[stack.peek()] < a[i]) stack.pop();
            right[i] = stack.isEmpty() ? n - i : stack.peek() - i;
            stack.push(i);
        }

        long sum = 0;
        for (int i = 0; i < n; i++) {
            sum += (long) a[i] * left[i] * right[i];
        }
        return sum;
    }
}
```

Time: `O(n)`; space: `O(n)`.
