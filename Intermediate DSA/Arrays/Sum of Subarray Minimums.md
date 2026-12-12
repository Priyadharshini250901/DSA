# Sum of Subarray Minimums

## Problem

Return the sum of the minimum value of every non-empty contiguous subarray, modulo `1_000_000_007`.

## Approach

For each value, count subarrays where it is the minimum using monotonic stacks. The asymmetric comparisons ensure duplicate minima are counted exactly once.

## Java solution

```java
import java.util.ArrayDeque;
import java.util.Deque;

class Solution {
    private static final long MOD = 1_000_000_007L;

    public int sumSubarrayMins(int[] a) {
        int n = a.length;
        int[] left = new int[n];
        int[] right = new int[n];
        Deque<Integer> stack = new ArrayDeque<>();

        for (int i = 0; i < n; i++) {
            while (!stack.isEmpty() && a[stack.peek()] >= a[i]) stack.pop();
            left[i] = stack.isEmpty() ? i + 1 : i - stack.peek();
            stack.push(i);
        }

        stack.clear();
        for (int i = n - 1; i >= 0; i--) {
            while (!stack.isEmpty() && a[stack.peek()] > a[i]) stack.pop();
            right[i] = stack.isEmpty() ? n - i : stack.peek() - i;
            stack.push(i);
        }

        long answer = 0;
        for (int i = 0; i < n; i++) {
            answer = (answer + (long) a[i] * left[i] * right[i]) % MOD;
        }
        return (int) answer;
    }
}
```

Time: `O(n)`; space: `O(n)`.
