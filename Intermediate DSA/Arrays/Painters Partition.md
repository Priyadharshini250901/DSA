# Painter's Partition

## Problem

Partition boards in their original order among at most `k` painters to minimize the maximum total board length assigned to one painter.

## Approach

Binary-search the maximum allowed length and greedily count the painters needed. This version returns the minimum maximum length (without a time-per-unit multiplier).

## Java solution

```java
class Solution {
    public long minimumMaximumLength(int[] boards, int k) {
        if (k <= 0 || boards.length == 0) {
            throw new IllegalArgumentException("boards and painters must be non-empty");
        }
        long low = 0, high = 0;
        for (int length : boards) {
            if (length < 0) throw new IllegalArgumentException("length cannot be negative");
            low = Math.max(low, length);
            high += length;
        }
        while (low < high) {
            long limit = low + (high - low) / 2;
            if (paintersNeeded(boards, limit) <= k) high = limit;
            else low = limit + 1;
        }
        return low;
    }

    private int paintersNeeded(int[] boards, long limit) {
        int painters = 1;
        long sum = 0;
        for (int length : boards) {
            if (sum + length > limit) {
                painters++;
                sum = 0;
            }
            sum += length;
        }
        return painters;
    }
}
```

Time: `O(n log(sum(boards)))`; space: `O(1)`.
