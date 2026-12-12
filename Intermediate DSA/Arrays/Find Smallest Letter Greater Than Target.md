# Find the Smallest Letter Greater Than Target

## Problem

Given a sorted array of lowercase letters, return the smallest letter strictly greater than `target`. Wrap around to the first letter if no letter is greater.

## Approach

Binary-search the first letter greater than the target. Modulo by the array length handles wraparound.

## C# solution

```csharp
using System;

class NextLetter {
    public char find(char[] letters, char target) {
        if (letters.Length == 0) throw new ArgumentException("Letters must not be empty.");
        int left = 0, right = letters.Length;
        while (left < right) {
            int middle = left + (right - left) / 2;
            if (letters[middle] <= target) left = middle + 1;
            else right = middle;
        }
        return letters[left % letters.Length];
    }
}
```

## Complexity

- Time: `O(log n)`.
- Extra space: `O(1)`.
