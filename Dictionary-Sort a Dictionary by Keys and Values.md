# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program

d = {'banana': 3, 'apple': 5, 'cherry': 1, 'date': 4}

sorted_by_keys = dict(sorted(d.items()))
sorted_by_values = dict(sorted(d.items(), key=lambda item: item[1]))

print("Original dictionary:", d)
print("Sorted by keys:", sorted_by_keys)
print("Sorted by values:", sorted_by_values)

## Sample Output

<img width="1857" height="130" alt="image" src="https://github.com/user-attachments/assets/e675671f-3d34-4e9e-bfeb-214ffef80c57" />


## Result

"The Python program sorting a dictionary alphabetically by keys and by values was executed successfully. The dictionary was sorted by keys using sorted(d.items()) and by values using a lambda key on item[1], and both sorted dictionaries were displayed."
