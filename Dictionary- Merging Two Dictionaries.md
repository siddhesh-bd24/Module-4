## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program

**Source File:** [Question-2.py](Question-2.py)

```python
dict1 = {'a': 10, 'b': 20}
dict2 = {'b': 30, 'c': 40}


def merge():
    return {**dict1, **dict2}


print("Dictionary 1:", dict1)
print("Dictionary 2:", dict2)
print("Merged Dictionary:", merge())
```

## Output

![Program Output](images/Question-2.png)

## Result

Thus, the Python program to merge two dictionaries using the `**` unpacking operator was executed successfully and the output was verified.
