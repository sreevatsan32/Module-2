# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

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
```
def fact(n):
    f=1
    for i in range(1,n+1):
        f*=i
    return f

rows=int(input())
for n in range(rows):
    print(" "*(rows-n),end="")
    for k in range(n+1):
        print(fact(n)//(fact(k)*fact(n-k)),end=" ")
    print()
```

## Sample Output
```
5
     1 
    1 1 
   1 2 1 
  1 3 3 1 
 1 4 6 4 1 
```

## Result
Hence when the input 5 is given, the program prints the first 5 rows of Pascal's Triangle using the formula C(n, k) = n! / (k! (n-k)!).

