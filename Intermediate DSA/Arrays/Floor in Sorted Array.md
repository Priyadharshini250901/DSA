# Floor in a Sorted Array

## Problem

Return the largest index whose value is less than or equal to `x`, or `-1` if no such value exists.

## C# solution

```csharp
class Solution {
    public int floorIndex(int[] sorted, int x) {
        int left = 0;
        int right = sorted.Length - 1;
        int answer = -1;
        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (sorted[mid] <= x) {
                answer = mid;
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        return answer;
    }
}
```

Time: `O(log n)`; space: `O(1)`.
