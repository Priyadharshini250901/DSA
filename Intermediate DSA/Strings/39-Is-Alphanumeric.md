# Isalnum

## Problem
Given one character, determine whether it is an ASCII English letter or decimal digit. This character-predicate contract is assumed for the source's `Isalnum()` heading.

## Approach
Check the ASCII letter and digit ranges described in the source.

## C# solution
```csharp
public class IsAlphanumeric
{
    public static bool IsAlnum(char c)
    {
        return (c >= 'A' && c <= 'Z') ||
               (c >= 'a' && c <= 'z') ||
               (c >= '0' && c <= '9');
    }
}
```

## Complexity
- Time: `O(1)`
- Extra space: `O(1)`
