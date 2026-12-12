# Largest Number from Array Values

## Problem

Reorder non-negative integers so that their concatenation forms the largest possible number. Return the result as a string to avoid numeric overflow.

## Approach

For two values `a` and `b`, place `a` first if concatenating `a` then `b` is lexicographically larger than `b` then `a`.

## C# solution

```csharp
using System;

class LargestNumber {
    public string form(int[] values) {
        if (values.Length == 0) return "";
        string[] parts = new string[values.Length];
        for (int i = 0; i < values.Length; i++) {
            if (values[i] < 0) throw new ArgumentException("Values must be non-negative.");
            parts[i] = values[i].ToString();
        }
        Array.Sort(parts, (a, b) => string.CompareOrdinal(b + a, a + b));
        if (parts[0] == "0") return "0";
        return string.Concat(parts);
    }
}
```

## Complexity

- Time: `O(n log n × d)`, where `d` is the maximum number of digits.
- Extra space: `O(n × d)`.
