## Loops in Python: Palindrome Number Checker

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
```
num = int(input("Enter a number: "))
temp = num
rev = 0

while temp > 0:
    rev = (rev * 10) + (temp % 10)
    temp = temp // 10

if num == rev:
    print("Palindrome")
else:
    print("Not a Palindrome")
   ```
## Output
<img width="188" height="110" alt="image" src="https://github.com/user-attachments/assets/6257bad3-80d7-4bd4-ad98-10682e8cc4d9" /><br>
<img width="192" height="77" alt="image" src="https://github.com/user-attachments/assets/c26471ff-6b56-49d3-9e1f-34897cebf96a" />


## Result
Thus, the Python program to check whether a given number is a palindrome using a while loop was successfully executed.
