# Add One to a Number Represented by Digits

## Problem

Given a non-empty array of decimal digits, return the digits representing the number plus one, without leading zeroes.

## Java solution

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

class Solution {
    public List<Integer> plusOne(List<Integer> digits) {
        List<Integer> result = new ArrayList<>(digits);
        for (int i = result.size() - 1; i >= 0; i--) {
            if (result.get(i) < 0 || result.get(i) > 9) {
                throw new IllegalArgumentException("each value must be a digit");
            }
            if (result.get(i) < 9) {
                result.set(i, result.get(i) + 1);
                while (result.size() > 1 && result.get(0) == 0) result.remove(0);
                return result;
            }
            result.set(i, 0);
        }
        result.add(0, 1);
        while (result.size() > 1 && result.get(0) == 0) result.remove(0);
        return result;
    }
}
```

Time: `O(n)`; space: `O(n)`.
