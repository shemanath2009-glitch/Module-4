## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program

dict1 = {'a': 1, 'b': 2, 'c': 3}
dict2 = {'c': 30, 'd': 4, 'e': 5}

def merge(d1, d2):
    return {**d1, **d2}

merged = merge(dict1, dict2)

print("The merged dictionary is:", merged)

## Output

<img width="1847" height="70" alt="image" src="https://github.com/user-attachments/assets/3647c2be-bd0e-4553-85c7-0301b3806b16" />


## Result

"The Python program merging two dictionaries with the ** unpacking operator was executed successfully. The key 'c' appeared in both dictionaries, and its value from dict2 (30) overwrote the value from dict1 (3). The merged dictionary was {'a': 1, 'b': 2, 'c': 30, 'd': 4, 'e': 5}."
