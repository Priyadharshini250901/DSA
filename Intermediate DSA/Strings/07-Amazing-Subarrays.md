# Amazing Subarrays

## Problem
Sum, modulo `10^9+7`, the values of amazing subarrays. A substring is amazing when it starts with a vowel. Each vowel at zero-based index `i` contributes `(i + 1) × (n - i)`.

## Approach
Scan left to right. If the character at zero-based index `i` is a vowel, it starts `n - i` substrings, so in 1-based form its contribution is `(i + 1) × (n - i)`.

## C# solution
```csharp
public class Solution {
    private const int MOD = 1_000_000_007;

    public static int amazingSubarrays(string s) {
        if (s == null) return 0;
        long answer = 0;
        for (int i = 0; i < s.Length; i++) {
            char c = char.ToLowerInvariant(s[i]);
            if (c == 'a' || c == 'e' || c == 'i' || c == 'o' || c == 'u') {
                answer = (answer + (long)(i + 1) * (s.Length - i)) % MOD;
            }
        }
        return (int) answer;
    }
}
```

## Complexity
Time: `O(n)`; extra space: `O(1)`.
