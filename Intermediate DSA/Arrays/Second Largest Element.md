# Second Largest Distinct Element

## Problem

Return the second-largest distinct value, or `-1` if it does not exist.

## C# solution

```csharp
class Solution {
    public int secondLargest(int[] a) {
        long largest = long.MinValue;
        long second = long.MinValue;
        foreach (int value  in a) {
            if (value > largest) {
                second = largest;
                largest = value;
            } else if (value < largest && value > second) {
                second = value;
            }
        }
        return second == long.MinValue ? -1 : (int) second;
    }
}
```

Time: `O(n)`; space: `O(1)`.
