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

<img width="437" height="297" alt="image" src="https://github.com/user-attachments/assets/f3c82ba1-0082-4631-b657-c3710f5d264a" />





## Output

<img width="393" height="241" alt="image" src="https://github.com/user-attachments/assets/8caad844-f335-4795-9dd3-66fadad47b51" />


## Result

Thus the code is written and executed successfully
