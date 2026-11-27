# List Comprehension

Definition:
Creates a list in a single line.

Syntax:
[expression for item in iterable if condition]

Example:
numbers = [1, 2, 3, 4, 5, 6]

evens = [num for num in numbers if num % 2 == 0]

print(evens)

Output:
[2, 4, 6]

Use Cases:
1. Filtering
2. Transformation
3. Data cleaning
4. Fast list creation

Time Complexity:
O(n)
