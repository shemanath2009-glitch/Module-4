# Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. Use a **try-except** block:
   - In the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
   - In the `except` block, catch the error and print a custom message `"You're out of list range"`.
3. Print the result based on whether the index access succeeds or fails.

## 🧾 Program

list1 = [10, 20, 30, 40, 50]

try:
    print(list1[5])
    print("Index access succeeded")
except IndexError:
    print("You're out of list range")

## Output

<img width="1851" height="86" alt="image" src="https://github.com/user-attachments/assets/c67c1c01-3cc0-4099-a3df-1307a8a9a572" />


## Result

"The Python program handled an IndexError using a try-except block. Accessing list1[5] on a five-element list raised the error, and the except block printed 'You're out of list range'."
