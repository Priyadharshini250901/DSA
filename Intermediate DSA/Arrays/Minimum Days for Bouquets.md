# Minimum Days to Make M Bouquets

## Problem

Each bouquet needs `flowersPerBouquet` adjacent flowers. Return the minimum day on which at least `bouquets` bouquets can be made, or `-1` if impossible.

## Approach

Binary-search the day. A linear scan counts consecutive flowers that have bloomed by that day.

## Java solution

```java
class Solution {
    public int minDays(int[] bloomDay, int bouquets, int flowersPerBouquet) {
        if (bouquets <= 0 || flowersPerBouquet <= 0) {
            throw new IllegalArgumentException("counts must be positive");
        }
        if ((long) bouquets * flowersPerBouquet > bloomDay.length) return -1;

        int low = Integer.MAX_VALUE;
        int high = Integer.MIN_VALUE;
        for (int day : bloomDay) {
            low = Math.min(low, day);
            high = Math.max(high, day);
        }
        while (low < high) {
            int day = low + (high - low) / 2;
            if (canMake(bloomDay, bouquets, flowersPerBouquet, day)) high = day;
            else low = day + 1;
        }
        return low;
    }

    private boolean canMake(int[] days, int required, int size, int day) {
        int made = 0;
        int consecutive = 0;
        for (int bloom : days) {
            if (bloom <= day) {
                if (++consecutive == size) {
                    made++;
                    consecutive = 0;
                    if (made == required) return true;
                }
            } else {
                consecutive = 0;
            }
        }
        return false;
    }
}
```

Time: `O(n log(maxDay-minDay))`; space: `O(1)`.
