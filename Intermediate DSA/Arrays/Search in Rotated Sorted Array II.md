# Search in Rotated Sorted Array II

## Problem

Determine whether `target` occurs in a sorted array rotated at an unknown pivot. Duplicate values are allowed.

## Approach

Use binary search. When both ends and the midpoint are equal, discard one endpoint; otherwise identify the sorted half.

## Java solution

```java
class Solution {
    public boolean search(int[] a, int target) {
        int left = 0;
        int right = a.length - 1;
        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (a[mid] == target) return true;
            if (a[left] == a[mid] && a[mid] == a[right]) {
                left++;
                right--;
            } else if (a[left] <= a[mid]) {
                if (a[left] <= target && target < a[mid]) right = mid - 1;
                else left = mid + 1;
            } else {
                if (a[mid] < target && target <= a[right]) left = mid + 1;
                else right = mid - 1;
            }
        }
        return false;
    }
}
```

Average time: `O(log n)`; worst-case time with duplicates: `O(n)`; space: `O(1)`.
