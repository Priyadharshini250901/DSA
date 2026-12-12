# Next Greater Element I

## Problem
Given distinct values `nums1` drawn from `nums2`, find for each value in `nums1` its first greater value to the right in `nums2`, or `-1` if none exists.

## Approach
Build a value-to-answer map by scanning `nums2` with a decreasing stack. Look up each requested value in the map.

## C# solution
```csharp
using System.Collections.Generic;

public class NextGreaterElementI
{
    public static int[] Find(int[] nums1, int[] nums2)
    {
        var answer = new Dictionary<int, int>();
        var stack = new Stack<int>();
        foreach (int value in nums2)
        {
            while (stack.Count > 0 && stack.Peek() < value) answer[stack.Pop()] = value;
            stack.Push(value);
        }
        while (stack.Count > 0) answer[stack.Pop()] = -1;
        int[] result = new int[nums1.Length];
        for (int i = 0; i < nums1.Length; i++) result[i] = answer[nums1[i]];
        return result;
    }
}
```

## Complexity
- Time: `O(nums1.Length + nums2.Length)`
- Extra space: `O(nums2.Length)`
