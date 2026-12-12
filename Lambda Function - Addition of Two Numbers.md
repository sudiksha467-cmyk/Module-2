# Lambda Function in Python: Addition of Two Numbers

## 🎯 Aim
To write a Python program that defines a **lambda function** which takes two arguments `a` and `b`, and returns their sum.

## 🧠 Algorithm
1. Get two integer inputs from the user.
2. Use a **lambda function** to define a function `f` that returns `a + b`.
3. Call the function with the user inputs and print the result.

## 🧾 Program

```python
x = int(input("Enter first number: "))
y = int(input("Enter second number: "))
f = lambda a, b: a + b
print("Sum:", f(x, y))
```

## Output

![Output](screenshots/lambda_addition.png)

## Result

Thus, the Python program using a lambda function to add two user-provided numbers was executed and verified successfully.
