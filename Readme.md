# Longest Valid Parentheses – Java

## Problem Statement

Given a string containing only `(` and `)`, find the length of the longest valid (well-formed) parentheses substring.

## Examples

**Example 1**
```text
Input: s = "(()"
Output: 2
Explanation: The longest valid substring is "()".
```

**Example 2**
```text
Input: s = ")()())"
Output: 4
Explanation: The longest valid substring is "()()".
```

**Example 3**
```text
Input: s = ""
Output: 0
```

## Approach: Stack

We use a stack to store the indices of parentheses.

1. Initialize the stack with `-1` as the base index.
2. If the current character is `(`, push its index.
3. If the current character is `)`, pop the stack.
4. If the stack becomes empty, push the current index as the new boundary.
5. Otherwise, calculate the valid substring length using `current index - stack.peek()`.
6. Update the maximum length.

## Java Implementation

See `Main.java` for the complete solution.

## Complexity Analysis

- **Time Complexity:** O(n), because we traverse the string once.
- **Space Complexity:** O(n), because the stack can store up to n indices.

## Technologies Used

- Java
- Stack Data Structure
- Problem Solving
- Data Structures and Algorithms

## How to Run

Compile the program:

```bash
javac Main.java
```

Run the program:

```bash
java Main
```

## Sample Output

```text
2
4
0
```