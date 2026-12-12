# Range Sum Queries

## Problem

Preprocess an array so the sum of any inclusive range `[left, right]` can be returned efficiently.

## Approach

Store cumulative sums with an extra leading zero. The query result is `prefix[right + 1] - prefix[left]`.

## Java solution

```java
class NumArray {
    private final long[] prefix;

    public NumArray(int[] values) {
        prefix = new long[values.length + 1];
        for (int i = 0; i < values.length; i++) {
            prefix[i + 1] = prefix[i] + values[i];
        }
    }

    public long sumRange(int left, int right) {
        if (left < 0 || right < left || right + 1 >= prefix.length) {
            throw new IndexOutOfBoundsException("invalid range");
        }
        return prefix[right + 1] - prefix[left];
    }
}
```

Preprocessing: `O(n)` time and space; each query: `O(1)`.
