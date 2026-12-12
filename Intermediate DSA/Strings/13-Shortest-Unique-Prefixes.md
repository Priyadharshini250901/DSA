# Shortest Unique Prefixes

## Problem
For each word, find its shortest prefix not shared as a prefix by any other word.

## Approach
Insert words into a trie and count how many words pass through each node. For a word, stop at the first node with count `1`.

## Java Solution
```java
import java.util.HashMap;
import java.util.Map;

public class Solution {
    private static class TrieNode {
        Map<Character, TrieNode> children = new HashMap<>();
        int count;
    }

    public static String[] shortestUniquePrefixes(String[] words) {
        if (words == null) return new String[0];
        TrieNode root = new TrieNode();
        for (String word : words) {
            if (word == null) continue;
            TrieNode node = root;
            for (int i = 0; i < word.length(); i++) {
                node = node.children.computeIfAbsent(word.charAt(i), k -> new TrieNode());
                node.count++;
            }
        }
        String[] answer = new String[words.length];
        for (int k = 0; k < words.length; k++) {
            String word = words[k];
            if (word == null) { answer[k] = ""; continue; }
            TrieNode node = root;
            StringBuilder prefix = new StringBuilder();
            for (int i = 0; i < word.length(); i++) {
                prefix.append(word.charAt(i));
                node = node.children.get(word.charAt(i));
                if (node.count == 1) break;
            }
            answer[k] = prefix.toString();
        }
        return answer;
    }
}
```

## Complexity
Time: `O(total characters)`. Extra trie space: `O(total characters)`.
