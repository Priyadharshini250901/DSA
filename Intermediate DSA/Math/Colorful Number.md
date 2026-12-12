# Colorful Number

## Problem

A positive integer is colorful if the products of all contiguous digit sequences are distinct. Determine whether the given integer is colorful.

## Approach

Extract the digits in their original order, then enumerate every contiguous digit sequence and store its product in a set. A duplicate product means the number is not colorful.

## Java solution

```java
import java.util.HashSet;
import java.util.Set;

class Solution {
    public boolean isColorful(long number) {
        if (number <= 0) throw new IllegalArgumentException("number must be positive");
        String digits = Long.toString(number);
        Set<Long> products = new HashSet<>();
        for (int start = 0; start < digits.length(); start++) {
            long product = 1;
            for (int end = start; end < digits.length(); end++) {
                product *= digits.charAt(end) - '0';
                if (!products.add(product)) return false;
            }
        }
        return true;
    }
}
```

Time: `O(d^2)`; space: `O(d^2)`, where `d` is the number of digits.
