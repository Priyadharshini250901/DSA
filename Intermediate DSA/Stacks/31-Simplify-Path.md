# Simplify Path

## Problem
Given an absolute Unix-style path, return its canonical simplified path. Ignore empty segments and `.`, and let `..` move to the parent directory when possible.

## Approach
Split the path on `/` and maintain a stack of directory names. Ignore `.`, pop for `..` when possible, and join the remaining segments.

## C# solution
```csharp
using System.Collections.Generic;

public class SimplifyPath
{
    public static string Simplify(string path)
    {
        var directories = new Stack<string>();
        foreach (string part in path.Split('/'))
        {
            if (part.Length == 0 || part == ".") continue;
            if (part == "..")
            {
                if (directories.Count > 0) directories.Pop();
            }
            else directories.Push(part);
        }
        string[] parts = directories.ToArray();
        System.Array.Reverse(parts);
        return "/" + string.Join("/", parts);
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(n)`
