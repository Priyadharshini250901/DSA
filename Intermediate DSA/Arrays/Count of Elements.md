# Count of Elements Below a Threshold

## Problem

Given an integer array and a value `threshold`, count values strictly less than the threshold.

The source supplies only the title. The strict comparison is the stated assumption; change `<` to `<=` if the intended contract includes the threshold.

## Approach

Scan the array once and increment a counter for every qualifying value.

## C# solution

```csharp
class CountElements {
    public int countLessThan(int[] values, int threshold) {
        int count = 0;
        foreach (int value in values) {
            if (value < threshold) count++;
        }
        return count;
    }
}
```

## Complexity

- Time: `O(n)`.
- Extra space: `O(1)`.
