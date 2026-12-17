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
```
Original dictionary: {'c': 'Cherry', 'a': 'Apple', 'b': 'Banana'}

Sorted by keys: {'a': 'Apple', 'b': 'Banana', 'c': 'Cherry'}

Sorted by values: {'a': 'Apple', 'b': 'Banana', 'c': 'Cherry'}
```

## Sample Output
<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/097e0245-080b-4252-9b4f-8dd86121fcab" />


## Result
```
Thus, the Python program to sort a dictionary alphabetically by keys and values was successfully executed.
```

