# Longest Substring with K Unique Characters

## Problem
Find the length of the longest contiguous substring containing exactly `k` distinct characters.

## Approach
Sliding window tracks character frequencies. Shrink while the distinct count exceeds `k`; after every expansion, update the answer only if the distinct count equals `k`.

## Java Solution
```java
import java.util.HashMap;
import java.util.Map;

public class Solution {
    public static int longestKSubstr(String s, int k) {
        if (s == null || k <= 0) return 0;
        Map<Character, Integer> frequency = new HashMap<>();
        int left = 0, best = 0;
        for (int right = 0; right < s.length(); right++) {
            char c = s.charAt(right);
            frequency.put(c, frequency.getOrDefault(c, 0) + 1);
            while (frequency.size() > k) {
                char out = s.charAt(left++);
                int count = frequency.get(out) - 1;
                if (count == 0) frequency.remove(out);
                else frequency.put(out, count);
            }
            if (frequency.size() == k) best = Math.max(best, right - left + 1);
        }
        return best;
    }
}
```

## Complexity
Time: `O(n)` expected; extra space: `O(k)`.
