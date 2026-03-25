# Java Utility: Check if a Number is Even

A simple Java utility to check whether a given integer is even. Multiple methods are included to suit different use cases and performance needs.

---

## Description

This project provides a `Solution` class with static methods to determine if a number is even. It includes:

- Modulus operator
- Bitwise AND
- Division & multiplication
- `Math.floorMod`
- Boolean toggle approach

---

## Class Reference

### `Solution`

| Method | Description |
|--------|-------------|
| `static boolean isEven(int n)` | Returns `true` if `n` is even using modulus operator |
| `static boolean isEvenBitwise(int n)` | Returns `true` if `n` is even using bitwise AND |
| `static boolean isEvenDivMult(int n)` | Returns `true` if `n` is even using division & multiplication |
| `static boolean isEvenFloorMod(int n)` | Returns `true` if `n` is even using `Math.floorMod` |
| `static boolean isEvenSequence(int n)` | Returns `true` if `n` is even using boolean toggle (for sequences) |

---

## Usage Examples

```java
class Main {
    public static void main(String[] args) {
        int number = 10;

        System.out.println(Solution.isEven(number));          // true
        System.out.println(Solution.isEvenBitwise(number));   // true
        System.out.println(Solution.isEvenDivMult(number));   // true
        System.out.println(Solution.isEvenFloorMod(number));  // true
        System.out.println(Solution.isEvenSequence(number));  // true

        number = 7;
        System.out.println(Solution.isEven(number));          // false
    }
}
Methods Implementation
class Solution {
    // 1. Modulus
    static boolean isEven(int n) {
        return n % 2 == 0;
    }

    // 2. Bitwise
    static boolean isEvenBitwise(int n) {
        return (n & 1) == 0;
    }

    // 3. Division & Multiplication
    static boolean isEvenDivMult(int n) {
        return n / 2 * 2 == n;
    }

    // 4. Math.floorMod
    static boolean isEvenFloorMod(int n) {
        return Math.floorMod(n, 2) == 0;
    }

    // 5. Boolean toggle (for sequences)
    static boolean isEvenSequence(int n) {
        boolean isEven = true;
        for(int i = 0; i < n; i++) {
            isEven = !isEven;
        }
        return isEven;
    }
}
Advantages of Each Method
Method	Pros	Cons
Modulus	Simple and readable	Slightly slower than bitwise
Bitwise	Fast, low-level	Might be less readable for beginners
Div/Mult	Works without modulus	Slower, unnecessary
Math.floorMod	Handles negative numbers safely	Slightly verbose
Boolean toggle	Useful for sequences	Inefficient for single numbers
Requirements
Java 8 or higher


Author
Sanjeev Sharma
