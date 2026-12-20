# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

## 🧾 Program
```
import numpy as np

a = np.array([[1, 2, 3],
              [4, 5, 6],
              [7, 8, 9]])

new_col = np.array([10, 20, 30])

print("Original Array:")
print(a)

b = np.delete(a, 1, axis=1)
c = np.insert(b, 1, new_col, axis=1)

print("Updated Array:")
print(c)
```
## Output
<img width="285" height="411" alt="image" src="https://github.com/user-attachments/assets/4c1fb009-b37f-4e6d-9911-b404f2394989" />

## Result
The program was executed successfully and the second column was replaced with the new column.
