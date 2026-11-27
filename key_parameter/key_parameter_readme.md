# key Parameter

Definition:
Used to specify the basis of sorting.

Example:
words = ["banana", "kiwi", "apple", "watermelon"]

result = sorted(words, key=len)

print(result)

Output:
['kiwi', 'apple', 'banana', 'watermelon']

Use Cases:
1. Sort by length
2. Sort by age
3. Sort tuples
4. Custom sorting

Time Complexity:
O(n log n)
