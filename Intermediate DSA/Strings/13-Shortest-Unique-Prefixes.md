# Shortest Unique Prefixes

## Problem
For each word, find its shortest prefix not shared as a prefix by any other word.

## Approach
Insert words into a trie and count how many words pass through each node. For a word, stop at the first node with count `1`.

## C# solution
```csharp
using System.Collections.Generic;
using System.Text;

public class Solution {
    private class TrieNode {
        public Dictionary<char, TrieNode> children = new();
        public int count;
    }

    public static string[] shortestUniquePrefixes(string[] words) {
        if (words == null) return new string[0];
        TrieNode root = new TrieNode();
        foreach (string word  in words) {
            if (word == null) continue;
            TrieNode node = root;
            for (int i = 0; i < word.Length; i++) {
                if (!node.children.ContainsKey(word[i])) {
                    node.children[word[i]] = new TrieNode();
                }
                node = node.children[word[i]];
                node.count++;
            }
        }
        string[] answer = new string[words.Length];
        for (int k = 0; k < words.Length; k++) {
            string word = words[k];
            if (word == null) { answer[k] = ""; continue; }
            TrieNode node = root;
            StringBuilder prefix = new StringBuilder();
            for (int i = 0; i < word.Length; i++) {
                prefix.Append(word[i]);
                node = node.children[word[i]];
                if (node.count == 1) break;
            }
            answer[k] = prefix.ToString();
        }
        return answer;
    }
}
```

## Complexity
Time: `O(total characters)`. Extra trie space: `O(total characters)`.
