# Rotate an Array

## Problem

Rotate an array left or right by `k` positions in place.

## Approach

Normalize `k`, reverse the whole array, then reverse the two resulting portions. For left rotation, reverse the prefix of length `k` and then the suffix; for right rotation, reverse the prefix of length `n-k` and then the suffix.

## Java solution

```java
class Solution {
    public void rotateLeft(int[] a, int k) {
        if (a.length == 0) return;
        k = Math.floorMod(k, a.length);
        reverse(a, 0, a.length - 1);
        reverse(a, 0, a.length - k - 1);
        reverse(a, a.length - k, a.length - 1);
    }

    public void rotateRight(int[] a, int k) {
        if (a.length == 0) return;
        k = Math.floorMod(k, a.length);
        reverse(a, 0, a.length - 1);
        reverse(a, 0, k - 1);
        reverse(a, k, a.length - 1);
    }

    private void reverse(int[] a, int left, int right) {
        while (left < right) {
            int temp = a[left];
            a[left++] = a[right];
            a[right--] = temp;
        }
    }
}
```

Time: `O(n)`; space: `O(1)`.
