# Lambda Function

Definition:
Lambda is an anonymous one-line function.

Syntax:
lambda arguments: expression

Example:
numbers = [1, 2, 3, 4, 5]

squares = list(map(lambda x: x * x, numbers))

print(squares)

Output:
[1, 4, 9, 16, 25]

Use Cases:
1. map()
2. filter()
3. sorted(key=...)
4. Quick utility functions

Time Complexity:
O(n)
