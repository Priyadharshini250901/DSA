# Move Zeroes to the End

## Problem

Move every zero in an integer array to the end while preserving the relative order of non-zero values. Modify the array in place.

## Approach

Compact non-zero values at the front in their original order, then fill the remaining positions with zeroes.

## C# solution

```csharp
class MoveZeroes {
    public void move(int[] values) {
        int write = 0;
        foreach (int value in values) {
            if (value != 0) values[write++] = value;
        }
        while (write < values.Length) values[write++] = 0;
    }
}
```

## Complexity

- Time: `O(n)`.
- Extra space: `O(1)`.
