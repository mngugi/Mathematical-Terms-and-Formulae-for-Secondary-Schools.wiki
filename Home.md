## Welcome to the Mathematical-Terms-and-Formulae-for-Secondary-Schools wiki!
## NaturalNumbers.py
Code:
```python
# -*- coding: utf-8 -*-
"""
Spyder Editor
Author : Mwangi
Purpose : Simple program to input and print natural numbers
"""
n = int(input("Enter Real Numbers i.e,( number >= 1 ... n) : "))
for i in range(1, n+1):
    print (i, end = " " )
```
This code prompts the user to enter a number, **`n`**, and then prints the natural numbers from **`1 to n`**, separated by a space. The for loop iterates over the range of numbers from **`1 to n+1`**, and the **`print()`** function prints each number in the loop, with the end parameter set to a space so that the numbers are printed on the same line, separated by a space.

For example, if the user enters **`5`** as the value for **`n`**, the program will print:
**`1 2 3 4 5`**

---
