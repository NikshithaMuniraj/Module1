# 🧮 Datatypes-Complex Number Creation in Python

## 🎯 Aim
To write a Python program that reads two integers, creates a complex number using them, and then prints the complex number along with its real and imaginary parts.

## 🧠 Algorithm
1. Read an integer input from the user and assign it to the variable `a` (real part).
2. Read another integer input from the user and assign it to the variable `b` (imaginary part).
3. Create a complex number `x` using the `complex(a, b)` function.
4. Print the complex number `x`.
5. Print the real part of `x` using `x.real`.
6. Print the imaginary part of `x` using `x.imag`.

## 💻 Program
```
real_part = int(input("Enter the real part: "))
imag_part = int(input("Enter the imaginary part: "))

c = complex(real_part, imag_part)

print("Complex number:", c)
print("Real part:", c.real)
print("Imaginary part:", c.imag)
```

## Output
<img width="1511" height="801" alt="{FBFC72FE-3178-4A7C-89F9-A15A49460E2F}" src="https://github.com/user-attachments/assets/1d290de8-e403-4df3-9d19-fb7f2e695fd9" />

## Result
Thus python program is verified.
