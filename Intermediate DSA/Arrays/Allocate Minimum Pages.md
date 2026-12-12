# Allocate Minimum Pages

## Problem

Allocate contiguous books to `students` non-empty groups, minimizing the maximum pages assigned to any student. Return `-1` if there are more students than books.

## Approach

Binary-search the maximum page allowance. A greedy scan determines whether the books can be split into at most the requested number of groups.

## Java solution

```java
class Solution {
    public long minimumMaximumPages(int[] pages, int students) {
        if (students <= 0 || pages.length < students) return -1;
        long low = 0, high = 0;
        for (int value : pages) {
            if (value < 0) throw new IllegalArgumentException("pages cannot be negative");
            low = Math.max(low, value);
            high += value;
        }
        while (low < high) {
            long limit = low + (high - low) / 2;
            if (groupsNeeded(pages, limit) <= students) high = limit;
            else low = limit + 1;
        }
        return low;
    }

    private int groupsNeeded(int[] pages, long limit) {
        int groups = 1;
        long sum = 0;
        for (int value : pages) {
            if (sum + value > limit) {
                groups++;
                sum = 0;
            }
            sum += value;
        }
        return groups;
    }
}
```

Time: `O(n log(sum(pages)))`; space: `O(1)`.
