# Merge Two Sorted Arrays

## Problem

Given two sorted integer arrays, return a new sorted array containing all their values, including duplicates. The source also names the in-place “Merge Sorted Array” variant; `mergeInto` supports that contract when the first array has enough trailing capacity.

## Approach

Use two pointers to repeatedly copy the smaller next value, then append any remaining values.

## C# solution

```csharp
class MergeSortedArrays {
    public int[] merge(int[] first, int[] second) {
        int[] result = new int[first.Length + second.Length];
        int i = 0, j = 0, write = 0;
        while (i < first.Length && j < second.Length) {
            if (first[i] <= second[j]) result[write++] = first[i++];
            else result[write++] = second[j++];
        }
        while (i < first.Length) result[write++] = first[i++];
        while (j < second.Length) result[write++] = second[j++];
        return result;
    }

    public void mergeInto(int[] destination, int initializedCount, int[] source) {
        if (initializedCount < 0 || initializedCount > destination.Length ||
            destination.Length - initializedCount < source.Length)
            throw new System.ArgumentException("Destination has insufficient capacity.");
        int i = initializedCount - 1;
        int j = source.Length - 1;
        int write = initializedCount + source.Length - 1;
        while (j >= 0) {
            if (i >= 0 && destination[i] > source[j]) destination[write--] = destination[i--];
            else destination[write--] = source[j--];
        }
    }
}
```

## Complexity

- Time: `O(n + m)`.
- Extra space: `O(n + m)` for the returned array.
