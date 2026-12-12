# Even- and Odd-Index Sums in a Range

## Problem

Answer queries for the sum of values at even indices and odd indices in an inclusive array range.

## Approach

Maintain separate prefix sums for even and odd indices. Return the difference between the prefix values at the range boundaries.

## Java solution

```java
class ParityRangeSums {
    private final long[] evenPrefix;
    private final long[] oddPrefix;

    public ParityRangeSums(int[] values) {
        evenPrefix = new long[values.length + 1];
        oddPrefix = new long[values.length + 1];
        for (int i = 0; i < values.length; i++) {
            evenPrefix[i + 1] = evenPrefix[i];
            oddPrefix[i + 1] = oddPrefix[i];
            if ((i & 1) == 0) evenPrefix[i + 1] += values[i];
            else oddPrefix[i + 1] += values[i];
        }
    }

    public long[] sums(int left, int right) {
        if (left < 0 || right < left || right + 1 >= evenPrefix.length) {
            throw new IndexOutOfBoundsException("invalid inclusive range");
        }
        return new long[] {
            evenPrefix[right + 1] - evenPrefix[left],
            oddPrefix[right + 1] - oddPrefix[left]
        };
    }
}
```

Preprocessing: `O(n)`; each query: `O(1)`.
