# Ways to Send the Signal

**Problem.** Count binary signals of length `A` that do not contain two consecutive ON bits. Return the count modulo `1,000,000,007`.

**Approach.** A signal ending in OFF can extend any valid signal of length `A - 1`; one ending in ON must extend a signal ending in OFF of length `A - 2`. This gives the Fibonacci recurrence.

```csharp
public class Solution
{
    public int CountSignals(int length)
    {
        if (length < 0) return 0;
        const long Mod = 1_000_000_007;
        if (length == 0) return 1;
        if (length == 1) return 2;

        long twoBack = 2, oneBack = 3;
        for (int i = 2; i < length; i++)
        {
            long current = (twoBack + oneBack) % Mod;
            twoBack = oneBack;
            oneBack = current;
        }
        return (int)oneBack;
    }
}
```

**Complexity:** `O(A)` time and `O(1)` space.
