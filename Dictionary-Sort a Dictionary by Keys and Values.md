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
dictionary = {

    'banana': 'yellow',
    
    'apple': 'red',
    
    'mango': 'orange',
    
    'grapes': 'green'
}

sort_keys = dict(sorted(dictionary.items()))

sort_values = dict(sorted(dictionary.items(), key=lambda item: item[1]))

print("Original Dictionary:", dictionary)

print("Dictionary sorted by keys:", sort_keys)

print("Dictionary sorted by values:", sort_values)
## Sample Output
Original Dictionary: {'banana': 'yellow', 'apple': 'red', 'mango': 'orange', 'grapes': 'green'}

Dictionary sorted by keys: {'apple': 'red', 'banana': 'yellow', 'grapes': 'green', 'mango': 'orange'}

Dictionary sorted by values: {'grapes': 'green', 'mango': 'orange', 'apple': 'red', 'banana': 'yellow'}
## Result

Thus, the Python program to sort a dictionary by its keys and values in alphabetical order using the sorted() function and lambda expression was executed successfully.
