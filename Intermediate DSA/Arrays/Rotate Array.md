# Rotate an Array

## Problem

Rotate an array left or right by `k` positions in place.

## Approach

Normalize `k`, reverse the whole array, then reverse the two resulting portions. For left rotation, reverse the prefix of length `k` and then the suffix; for right rotation, reverse the prefix of length `n-k` and then the suffix.

## C# solution

```csharp
class Solution {
    public void rotateLeft(int[] a, int k) {
        if (a.Length == 0) return;
        k %= a.Length;
        if (k < 0) k += a.Length;
        reverse(a, 0, a.Length - 1);
        reverse(a, 0, a.Length - k - 1);
        reverse(a, a.Length - k, a.Length - 1);
    }

    public void rotateRight(int[] a, int k) {
        if (a.Length == 0) return;
        k %= a.Length;
        if (k < 0) k += a.Length;
        reverse(a, 0, a.Length - 1);
        reverse(a, 0, k - 1);
        reverse(a, k, a.Length - 1);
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
