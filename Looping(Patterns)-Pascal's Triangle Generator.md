# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python
# Name: Siva Sakthi A
# Reg No:212224223005

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Loop from 0 to the number of rows.
4. For each row:
   - Print appropriate spaces to shape the triangle.
   - Compute values using the formula:  
     \[
     C(n, k) = \frac{n!}{k!(n-k)!}
     \]
5. Print all rows of Pascal’s Triangle.
6. End the program.

---

## 🧪 Program
~~~
n = int(input())

for i in range(n):
    for j in range(n - i - 1):
        print(" ", end="")

    for j in range(i + 1):
        from math import factorial
        print(factorial(i) // (factorial(j) * factorial(i-j)), end=" ")

    print()
~~~

## Sample Output
<img width="188" height="239" alt="image" src="https://github.com/user-attachments/assets/a1356a9e-8609-4200-9885-6b3c1c2f908f" />

## Result
Thus, the Python program was executed successfully to generate Pascal's Triangle based on the number of rows entered by the user.
