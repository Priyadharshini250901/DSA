# Second Largest Distinct Element

## Problem

Return the second-largest distinct value, or `-1` if it does not exist.

## Java solution

```java
class Solution {
    public int secondLargest(int[] a) {
        long largest = Long.MIN_VALUE;
        long second = Long.MIN_VALUE;
        for (int value : a) {
            if (value > largest) {
                second = largest;
                largest = value;
            } else if (value < largest && value > second) {
                second = value;
            }
        }
        return second == Long.MIN_VALUE ? -1 : (int) second;
    }
}
```

Time: `O(n)`; space: `O(1)`.
