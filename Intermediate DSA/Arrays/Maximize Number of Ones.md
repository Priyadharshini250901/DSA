# Maximize Number of Ones with One Swap

## Problem

Given a binary string, return the maximum number of consecutive ones obtainable by swapping at most one character.

## Approach

Count total ones. For each run of ones, check whether it can be joined across one zero to another run; the total count limits the result.

## Java solution

```java
class Solution {
    public int maxOnesAfterOneSwap(String s) {
        int totalOnes = 0;
        for (int i = 0; i < s.length(); i++) {
            if (s.charAt(i) == '1') totalOnes++;
            else if (s.charAt(i) != '0') throw new IllegalArgumentException("string must be binary");
        }
        int best = 0;
        for (int left = 0; left < s.length();) {
            if (s.charAt(left) == '0') {
                left++;
                continue;
            }
            int right = left;
            while (right < s.length() && s.charAt(right) == '1') right++;
            int run = right - left;
            int combined = run;
            if (right + 1 < s.length() && s.charAt(right) == '0') {
                int next = right + 1;
                while (next < s.length() && s.charAt(next) == '1') next++;
                if (next - (right + 1) > 0) combined += 1 + next - (right + 1);
            }
            best = Math.max(best, Math.min(totalOnes, combined));
            left = right;
        }
        return best;
    }
}
```

Time: `O(n)`; space: `O(1)`.
