# Dictionary Comprehension

Definition:
Creates dictionaries in one line.

Syntax:
{key:value for item in iterable}

Example:
numbers = [1, 2, 3, 4, 5]

square_dict = {num: num * num for num in numbers}

print(square_dict)

Output:
{1: 1, 2: 4, 3: 9, 4: 16, 5: 25}

Use Cases:
1. Lookup tables
2. Frequency maps
3. Data transformation
4. Quick dictionary creation

Time Complexity:
O(n)
