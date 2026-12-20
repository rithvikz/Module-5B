# 🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

---

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

---

## 💻 Program
```
import pandas as pd

student_data1 = {
    'student_id': ['S1', 'S2', 'S3', 'S4'],
    'name': ['Danni', 'Ridhi', 'Ravi', 'Shree']
}

student_data2 = {
    'student_id': ['S5', 'S6', 'S7', 'S8'],
    'name': ['John', 'Sam', 'David', 'Kumar']
}

df1 = pd.DataFrame(student_data1)
df2 = pd.DataFrame(student_data2)

df = pd.concat([df1, df2], axis=0)

print(df)
```
## Output
<img width="351" height="437" alt="image" src="https://github.com/user-attachments/assets/182eb966-4a6f-43a2-857d-2fa12db8309f" />

## Result
The program was executed successfully and both DataFrames were concatenated row-wise into a new DataFrame.
