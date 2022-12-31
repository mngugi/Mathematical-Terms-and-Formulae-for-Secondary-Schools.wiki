## Welcome to the Mathematical-Terms-and-Formulae-for-Secondary-Schools wiki!
## NaturalNumbers.py
**Code:**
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
## divisibility.py
**Code:**
```python
# -*- coding: utf-8 -*-
"""
Spyder Editor
Author:Mwangi
Purpose: A program that checks divisibility test for any number greater than 1 to infinity
    
"""
# z can be any number greater than 0

z = int(input("Enter number: "))
result = z % 11 == 0
print ('the number is divisible by 11', result) 
```
This code prompts the user to enter a number, **`z`**, and then checks if **`z`** is divisible by **`11`** using the modulo operator **`(%)`**. The modulo operator returns the remainder of the division of z by 11. If the remainder is 0, then z is divisible by 11. The result of the divisibility test is stored in the variable result and printed to the screen.

For example, if the user enters **`22`** as the value for **`z`**, the program will print:
the number is divisible by **`11`** True.

If the user enters **`23`** as the value for **`z`**, the program will print:
the number is divisible by **`11`** False. This program can be modified to check for divisibility by other numbers by replacing the value of **`11`** with the desired number in the modulo operator.

---
## factors.py
**Code:**
```python
# -*- coding: utf-8 -*-
"""
Spyder Editor
Author : Mwangi
Purpose : a simple factor function
"""
def factor(a,b):
    if b % a == 0:
        return True
    else:
        return False
factor()
```
This code defines a function called factor that takes two arguments, **`a`** and **`b`**. The function checks if **`a`** is **`a`** factor of **`b`** by using the modulo operator **`(%)`** . If the remainder of **`b`** divided by **`a`** is **`0`**, then **`a`** is a factor of **`b`** and the function returns **`True`**. If the remainder is not **`0`**, then **`a`** is not a factor of b and the function returns **`False`**.

To use this function, you need to call it and pass in values for **`a`** and **`b`** as arguments. For example:

**Code**
```python
is_factor = factor(3, 9)
print(is_factor)
This will print True because **`3`** is a factor of **`9`**.
```
**Code**
```python
is_factor = factor(4, 9)
print(is_factor)
```
This will print **`False`** because **`4`** is not a factor of **`9`**.

Note that the **`factor()`** function call at the end of the code is missing arguments and will result in an error when the code is run.