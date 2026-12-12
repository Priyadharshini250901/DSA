# Colorful Number

## Problem

A positive integer is colorful if the products of all contiguous digit sequences are distinct. Determine whether the given integer is colorful.

## Approach

Extract the digits in their original order, then enumerate every contiguous digit sequence and store its product in a set. A duplicate product means the number is not colorful.

## C# solution

```csharp
using System;
using System.Collections.Generic;

class Solution {
    public bool isColorful(long number) {
        if (number <= 0) throw new ArgumentException("number must be positive");
        string digits = number.ToString();
        HashSet<long> products = new();
        for (int start = 0; start < digits.Length; start++) {
            long product = 1;
            for (int end = start; end < digits.Length; end++) {
                product *= digits[end] - '0';
                if (!products.Add(product)) return false;
            }
        }
        return true;
    }
}
```

Time: `O(d^2)`; space: `O(d^2)`, where `d` is the number of digits.
