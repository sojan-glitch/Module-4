## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program

```
dict1 = {'name': 'Sojan', 'age': 20}
dict2 = {'course': 'CSE', 'age': 21}

def merge(d1, d2):
    merged = {**d1, **d2}
    return merged

result = merge(dict1, dict2)
print("Merged Dictionary:", result)
```

## Output
<img width="1402" height="1122" alt="image" src="https://github.com/user-attachments/assets/e113c1e6-520e-4d0a-abda-b813e2ef343e" />


## Result

```
Thus, the Python program to merge two dictionaries using the ** unpacking operator was successfully executed.
```
