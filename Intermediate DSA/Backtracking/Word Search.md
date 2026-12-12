# Word Search

**Problem.** Given a character grid and a word, determine whether the word can be traced through orthogonally adjacent cells without reusing a cell. The source gives no constraints; this standard contract is assumed.

**Approach.** Try each cell as a starting point and backtrack over its four neighbors while marking visited cells.

```csharp
using System;

public class Solution
{
    public bool Exist(char[][] board, string word)
    {
        if (board == null || word == null) throw new ArgumentNullException();
        if (word.Length == 0) return true;
        for (int r = 0; r < board.Length; r++)
            for (int c = 0; c < board[r].Length; c++)
                if (Search(board, word, r, c, 0)) return true;
        return false;
    }

    private bool Search(char[][] b, string w, int r, int c, int i)
    {
        if (i == w.Length) return true;
        if (r < 0 || r >= b.Length || c < 0 || c >= b[r].Length || b[r][c] != w[i]) return false;
        char saved = b[r][c]; b[r][c] = '\0';
        bool found = Search(b, w, r + 1, c, i + 1) || Search(b, w, r - 1, c, i + 1)
            || Search(b, w, r, c + 1, i + 1) || Search(b, w, r, c - 1, i + 1);
        b[r][c] = saved;
        return found;
    }
}
```

**Complexity:** `O(RC · 4^L)` time in the worst case and `O(L)` call-stack space.
