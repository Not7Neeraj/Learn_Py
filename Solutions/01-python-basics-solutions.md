# ✅ Python Basics — Solutions

Try solving the exercises yourself before checking these answers.

## Exercise 1: Hello World

```python
print("Hello, World!")
```

## Exercise 2: Personal Introduction

```python
name = input("Enter your name: ")
age = input("Enter your age: ")
country = input("Enter your country: ")
dream = input("Enter your dream career: ")

print("Name:", name)
print("Age:", age)
print("Country:", country)
print("Dream career:", dream)
```

## Exercise 3: Simple Calculator

```python
a = float(input("First number: "))
b = float(input("Second number: "))

print("Sum:", a + b)
```

## Exercise 4: Area of Rectangle

```python
length = float(input("Enter length: "))
width = float(input("Enter width: "))

area = length * width

print("Area:", area)
```

## Exercise 5: Age Calculator

```python
from datetime import date

birth_year = int(input("Enter your birth year: "))
age = date.today().year - birth_year

print("Approximate age:", age)
```

## Exercise 6: Even or Odd

```python
number = int(input("Enter a number: "))

if number % 2 == 0:
    print("Even")
else:
    print("Odd")
```

## Exercise 7: Positive or Negative

```python
number = float(input("Enter a number: "))

if number > 0:
    print("Positive")
elif number < 0:
    print("Negative")
else:
    print("Zero")
```

## Exercise 8: Multiplication Table

```python
number = int(input("Enter a number: "))

for i in range(1, 11):
    print(number, "x", i, "=", number * i)
```

## Exercise 9: Number Guessing

```python
import random

secret = random.randint(1, 10)

while True:
    guess = int(input("Guess a number (1-10): "))

    if guess == secret:
        print("Correct!")
        break
    elif guess < secret:
        print("Too low!")
    else:
        print("Too high!")
```

## Exercise 10: Password Checker

```python
password = "python123"
user_password = input("Enter password: ")

if user_password == password:
    print("Access granted!")
else:
    print("Access denied!")
```

## Challenge: Calculator

```python
a = float(input("First number: "))
operator = input("Choose (+, -, *, /): ")
b = float(input("Second number: "))

if operator == "+":
    print(a + b)
elif operator == "-":
    print(a - b)
elif operator == "*":
    print(a * b)
elif operator == "/":
    if b != 0:
        print(a / b)
    else:
        print("Cannot divide by zero!")
else:
    print("Invalid operator!")
```

**Congratulations! Keep coding! 🐍**
