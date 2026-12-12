# Passing Game

## Problem
Assume the source's walkthrough contract: the current player starts at player `2`; each positive input names the player receiving the ball and saves the previous player, while `0` returns the ball to the most recently saved player. Return the final current player.

The source walkthrough's commands `[3, 4, 0, 5, 0, 0]` return player `2`.

## Approach
Use a stack to retain previous players whenever the ball is passed forward; a zero command pops the last saved player.

## C# solution
```csharp
using System;
using System.Collections.Generic;

public class PassingGame
{
    public static int Play(int[] commands)
    {
        int current = 2;
        var history = new Stack<int>();
        foreach (int command in commands)
        {
            if (command == 0)
            {
                if (history.Count == 0) throw new ArgumentException("Cannot return without a prior pass.");
                current = history.Pop();
            }
            else
            {
                history.Push(current);
                current = command;
            }
        }
        return current;
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(n)`
