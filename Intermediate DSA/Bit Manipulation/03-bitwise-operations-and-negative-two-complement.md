# Bitwise Operations and Negative Numbers

## Problem
Apply bitwise AND, OR, XOR, and NOT to integers, and understand how Java represents negative integers.

## Approach
Java's `int` is a signed 32-bit two's-complement value. Bitwise operators act on all 32 bits; `~x` flips each bit and equals `-x - 1`. For example, `5` is `000...0101`, while `-5` is `111...1011` in 32-bit two's complement.

## Java Solution
```java
class BitwiseOperations {
    static int and(int a, int b) { return a & b; }
    static int or(int a, int b)  { return a | b; }
    static int xor(int a, int b) { return a ^ b; }
    static int not(int value)    { return ~value; }

    public static void main(String[] args) {
        System.out.println(and(6, 3)); // 2
        System.out.println(or(6, 3));  // 7
        System.out.println(xor(6, 3)); // 5
        System.out.println(not(5));    // -6
    }
}
```

## Complexity
- Time: `O(1)` per operation for Java's fixed-width `int`.
- Extra space: `O(1)`.
