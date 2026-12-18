## Loops in Python: Palindrome Number Checker
# Name: Siva Sakthi A
# Reg No:212224223005

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program
~~~
num = int(input())

temp = num
rev = 0

while temp > 0:
    rev = (10 * rev) + temp % 10
    temp = temp // 10

if rev == num:
    print("Palindrome")
else:
    print("Not Palindrome")
~~~
## Output
<img width="163" height="125" alt="image" src="https://github.com/user-attachments/assets/179bac8c-66d2-4f2a-9865-1cdb837d83d2" />

## Result
Thus, the Python program was executed successfully to check whether the given number is a palindrome using a while loop.
