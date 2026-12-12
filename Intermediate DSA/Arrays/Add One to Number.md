# Add One to a Number Represented by Digits

## Problem

Given a non-empty array of decimal digits, return the digits representing the number plus one, without leading zeroes.

## C# solution

```csharp
using System;
using System.Collections.Generic;

class Solution {
    public List<int> plusOne(List<int> digits) {
        List<int> result = new(digits);
        for (int i = result.Count - 1; i >= 0; i--) {
            if (result[i] < 0 || result[i] > 9) {
                throw new ArgumentException("each value must be a digit");
            }
            if (result[i] < 9) {
                result[i] = result[i] + 1;
                while (result.Count > 1 && result[0] == 0) result.RemoveAt(0);
                return result;
            }
            result[i] = 0;
        }
        result.Insert(0, 1);
        while (result.Count > 1 && result[0] == 0) result.RemoveAt(0);
        return result;
    }
}
```

Time: `O(n)`; space: `O(n)`.
