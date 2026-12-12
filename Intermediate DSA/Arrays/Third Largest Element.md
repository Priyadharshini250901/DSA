# Third-Largest Distinct Element

## Problem

Return the third-largest distinct value in an integer array, or `-1` if fewer than three distinct values exist.

The source gives only the title; this solution assumes “largest” refers to distinct values.

## Approach

Track the three largest distinct values in one pass, using `long` sentinels so every `int` value is valid input.

## C# solution

```csharp
class ThirdLargestElement {
    public int thirdLargest(int[] values) {
        long first = long.MinValue, second = long.MinValue, third = long.MinValue;
        foreach (int value in values) {
            if (value == first || value == second || value == third) continue;
            if (value > first) {
                third = second;
                second = first;
                first = value;
            } else if (value > second) {
                third = second;
                second = value;
            } else if (value > third) {
                third = value;
            }
        }
        return third == long.MinValue ? -1 : (int) third;
    }
}
```

## Complexity

- Time: `O(n)`.
- Extra space: `O(1)`.
