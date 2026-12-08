
# Ex.No.6 AI-Assisted Programming and Debugging

# Date: 08/12/26
# Register no.212223060201
# Aim:
Write and implement Python code that integrates with multiple AI tools to automate the task of interacting with APIs, comparing outputs, and generating actionable insights with Multiple AI Tools

# 1. Title

AI-Assisted Programming and Debugging

# 2. Objective

To learn how AI tools can assist programmers in code generation, debugging, optimization, complexity analysis, and unit testing. The exercise also helps learners evaluate the differences between manual coding and AI-assisted coding in terms of accuracy, efficiency, code quality, and development time.

# 3. Exercise

The same programming problem is implemented in:

Python
C
Java

AI is used to generate the initial programs. The generated programs are then analyzed for:

Bugs
Code optimization
Time and space complexity
Unit testing

Finally, manual coding and AI-assisted coding are compared.

# 4. Problem Statement

Problem: Write a program to find the largest number in an array/list.

Example:

Input: 10 25 7 45 32
Output: 45
# 5. Python Implementation
AI Prompt

Generate a Python program to find the largest element in a list. Include input from the user and display the largest value.

Generated Python Code
```
numbers = list(map(int, input("Enter numbers: ").split()))

largest = numbers[0]

for i in range(len(numbers)):
    if numbers[i] > largest:
        largest = numbers[i]

print("Largest number:", largest)
```
# Bug Identification

Potential problems:

If the user enters an empty list, numbers[0] causes an IndexError.
The loop starts from index 0, although the first element is already stored in largest.
# Optimized Python Code
```
numbers = list(map(int, input("Enter numbers: ").split()))

if not numbers:
    print("No numbers entered")
else:
    largest = numbers[0]

    for number in numbers[1:]:
        if number > largest:
            largest = number

    print("Largest number:", largest)
```
# 6. C Implementation
AI Prompt

Generate a C program to read an array of integers and find the largest element. Handle invalid or empty input appropriately.

Generated C Code
```
#include <stdio.h>

int main() {
    int n;
    int arr[100];

    printf("Enter number of elements: ");
    scanf("%d", &n);

    for (int i = 0; i < n; i++) {
        scanf("%d", &arr[i]);
    }

    int largest = arr[0];

    for (int i = 0; i < n; i++) {
        if (arr[i] > largest) {
            largest = arr[i];
        }
    }

    printf("Largest number: %d\n", largest);

    return 0;
}
```
# Bug Identification

Potential problems:

If n = 0, arr[0] is accessed.
If n > 100, the array limit is exceeded.
The first array element is unnecessarily compared again.
# Optimized C Code
```
#include <stdio.h>

int main() {
    int n;
    int arr[100];

    printf("Enter number of elements: ");
    scanf("%d", &n);

    if (n <= 0 || n > 100) {
        printf("Invalid number of elements.\n");
        return 1;
    }

    for (int i = 0; i < n; i++) {
        scanf("%d", &arr[i]);
    }

    int largest = arr[0];

    for (int i = 1; i < n; i++) {
        if (arr[i] > largest) {
            largest = arr[i];
        }
    }

    printf("Largest number: %d\n", largest);

    return 0;
}
```
# 7. Java Implementation
AI Prompt

Generate a Java program to read integers from the user and find the largest number. Handle invalid input and explain the complexity.

Generated Java Code
```
import java.util.Scanner;

public class LargestNumber {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter number of elements: ");
        int n = sc.nextInt();

        int[] numbers = new int[n];

        for (int i = 0; i < n; i++) {
            numbers[i] = sc.nextInt();
        }

        int largest = numbers[0];

        for (int i = 0; i < n; i++) {
            if (numbers[i] > largest) {
                largest = numbers[i];
            }
        }

        System.out.println("Largest number: " + largest);

        sc.close();
    }
}
```
# Bug Identification

Potential problems:

n = 0 causes an error when accessing numbers[0].
Negative array size causes NegativeArraySizeException.
The first element is unnecessarily compared again.
# Optimized Java Code
```
import java.util.Scanner;

public class LargestNumber {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter number of elements: ");
        int n = sc.nextInt();

        if (n <= 0) {
            System.out.println("Invalid number of elements.");
            sc.close();
            return;
        }

        int[] numbers = new int[n];

        for (int i = 0; i < n; i++) {
            numbers[i] = sc.nextInt();
        }

        int largest = numbers[0];

        for (int i = 1; i < n; i++) {
            if (numbers[i] > largest) {
                largest = numbers[i];
            }
        }

        System.out.println("Largest number: " + largest);

        sc.close();
    }
}
```
# 8. Complexity Analysis

All three optimized implementations use a linear search.

# Explanation

The program examines each element once.

Therefore:

Time Complexity = O(n)

The input itself requires storage for n elements.

Therefore:

Space Complexity = O(n)

The algorithm cannot generally find the maximum without examining the elements, so its worst-case running time is linear.

# 9. Unit Tests
Python Unit Tests
```
def find_largest(numbers):
    if not numbers:
        return None

    largest = numbers[0]

    for number in numbers[1:]:
        if number > largest:
            largest = number

    return largest


assert find_largest([10, 25, 7, 45, 32]) == 45
assert find_largest([5]) == 5
assert find_largest([-10, -5, -20]) == -5
assert find_largest([3, 3, 3]) == 3
assert find_largest([]) is None

print("All tests passed.")
```
## Unit Test Cases

| Test Case | Input | Expected Output |
|---|---|---|
| 1 | `[10, 25, 7, 45, 32]` | `45` |
| 2 | `[5]` | `5` |
| 3 | `[-10, -5, -20]` | `-5` |
| 4 | `[3, 3, 3]` | `3` |
| 5 | `[]` | `None` |
# 10. AI Prompt for Debugging

# A useful debugging prompt is:

Analyze the following code for syntax errors, logical errors, edge cases, and runtime errors. Explain each problem and provide a corrected version without changing the intended functionality.

This is better than simply asking:

# Fix my code.

because it asks the AI to identify and explain the problems rather than only producing replacement code.

# 11. AI Prompt for Optimization

Analyze this program and optimize it for readability, execution efficiency, and memory usage. Maintain the same functionality. Explain what you changed and provide the time and space complexity before and after optimization.

# 12. AI Prompt for Unit Testing

Generate unit tests for this function. Include normal cases, boundary cases, empty input, negative values, duplicate values, and invalid input where applicable. For each test, provide the expected result.


## Manual Coding vs AI-Assisted Coding

| Factor | Manual Coding | AI-Assisted Coding |
|---|---|---|
| Development time | Higher | Lower |
| Code generation | Programmer writes everything | AI generates initial code |
| Debugging | Programmer identifies errors | AI can identify possible errors |
| Optimization | Requires programming knowledge | AI can suggest improvements |
| Unit tests | Must write manually | AI can generate test cases |
| Learning | Strong understanding through implementation | Requires verification of AI output |
| Accuracy | Depends on programmer | AI can make mistakes |
| Creativity | High | AI provides suggestions |
| Verification | Programmer required | Still required |
| Productivity | Moderate | Generally higher |
# 14. Code Quality Analysis

# The AI-generated code was analyzed using the following parameters:

## Code Quality Analysis

| Parameter | Observation |
|---|---|
| Readability | Good |
| Syntax correctness | Mostly correct |
| Error handling | Required improvement |
| Edge-case handling | Initially incomplete |
| Efficiency | O(n) |
| Maintainability | Good after optimization |
| Unit testing | Improved using AI |
| Documentation | Can be improved |
| Overall quality | Good after human review |
# Key Finding

AI can generate working code quickly, but AI-generated code should not be accepted without testing and human verification. In this exercise, the initial implementations had edge-case issues such as empty input and invalid array sizes. Human review was therefore necessary.

# 15. Result

The exercise demonstrated that AI-assisted programming can significantly reduce the time required for code generation, debugging, optimization, complexity analysis, and test-case creation.

However, manual programming knowledge remains important because programmers must:

Verify AI-generated code.
Identify incorrect assumptions.
Test edge cases.
Understand complexity.
Check security and reliability.
Modify the solution according to project requirements.
# Conclusion

AI-assisted programming improves developer productivity, but it works best as a programming assistant rather than a complete replacement for the programmer. Combining human programming knowledge with AI assistance produces better code quality, faster development, and more effective debugging.
