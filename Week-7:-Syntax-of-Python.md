### **Basic Syntax of Python with Examples** 🐍📜  

Python is known for its **clean, readable, and easy-to-learn** syntax. Below are the fundamental syntax rules and examples to help you get started.

---

## **1. Comments in Python**  
- Comments are used to add explanations in the code.  
- **Single-line comments** use `#`, and **multi-line comments** use `""" """` or `''' '''`.  

**Example:**
```python
# This is a single-line comment
print("Hello, Python!")  # This is an inline comment

""" 
This is a 
multi-line comment 
"""
print("Multi-line comments exist!")
```

---

## **2. Variables and Data Types**  
- Python does **not** require declaring variables with types.
- It is **dynamically typed** (no need to specify int, float, etc.).

**Example:**
```python
name = "Alice"      # String
age = 25           # Integer
height = 5.8       # Float
is_student = True  # Boolean

print(name, age, height, is_student)
```
**Output:**
```
Alice 25 5.8 True
```

---

## **3. Indentation** (Instead of `{}`)  
Python uses **indentation (whitespace)** to define code blocks.

**Example (Correct Indentation):**
```python
if age > 18:
    print("You are an adult.")  # Indented block
```

**Example (Incorrect Indentation - Causes an Error):**
```python
if age > 18:
print("You are an adult.")  # ❌ IndentationError
```

---

## **4. Taking User Input**  
Python uses `input()` to take user input (always returns a string).

**Example:**
```python
name = input("Enter your name: ")
print("Hello,", name)
```
**Output (User enters "Bob"):**
```
Enter your name: Bob
Hello, Bob
```

---

## **5. Type Casting**  
Convert between data types using `int()`, `float()`, `str()`, etc.

**Example:**
```python
num = input("Enter a number: ")  # Takes input as string
num = int(num)  # Convert to integer
print("Square:", num ** 2)
```

---

## **6. Arithmetic Operators**
Python supports basic mathematical operations.

**Example:**
```python
a = 10
b = 3
print("Addition:", a + b)
print("Subtraction:", a - b)
print("Multiplication:", a * b)
print("Division:", a / b)
print("Integer Division:", a // b)  # Floor division
print("Modulus:", a % b)  # Remainder
print("Exponent:", a ** b)  # Power
```
**Output:**
```
Addition: 13
Subtraction: 7
Multiplication: 30
Division: 3.3333333333333335
Integer Division: 3
Modulus: 1
Exponent: 1000
```

---

## **7. Conditional Statements (if, elif, else)**  
Control flow using `if`, `elif`, and `else`.

**Example:**
```python
num = int(input("Enter a number: "))

if num > 0:
    print("Positive number")
elif num < 0:
    print("Negative number")
else:
    print("Zero")
```

---

## **8. Loops (for, while)**  
### **For Loop**  
Used to iterate over sequences like lists and ranges.

**Example:**
```python
for i in range(1, 6):  # Loop from 1 to 5
    print(i)
```
**Output:**
```
1
2
3
4
5
```

### **While Loop**  
Runs while a condition is `True`.

**Example:**
```python
count = 0
while count < 3:
    print("Hello")
    count += 1
```
**Output:**
```
Hello
Hello
Hello
```

---

## **9. Functions in Python**  
Define reusable blocks of code using `def`.

**Example:**
```python
def greet(name):
    return "Hello, " + name + "!"

print(greet("Alice"))
```
**Output:**
```
Hello, Alice!
```

---

## **10. Lists in Python**  
Lists store multiple values in one variable.

**Example:**
```python
fruits = ["apple", "banana", "cherry"]
print(fruits[0])  # Access first element
fruits.append("mango")  # Add new item
print(fruits)
```
**Output:**
```
apple
['apple', 'banana', 'cherry', 'mango']
```

---

## **11. Dictionaries in Python**  
Stores key-value pairs.

**Example:**
```python
student = {"name": "Alice", "age": 25, "grade": "A"}
print(student["name"])  # Access value by key
```
**Output:**
```
Alice
```

---

## **12. Exception Handling (Try-Except)**  
Catches errors to prevent program crashes.

**Example:**
```python
try:
    num = int(input("Enter a number: "))
    print("Square:", num ** 2)
except ValueError:
    print("Invalid input! Please enter a number.")
```

---

## **13. File Handling**  
Python can read and write files.

**Example (Writing to a file):**
```python
with open("sample.txt", "w") as file:
    file.write("Hello, file!")
```
**Example (Reading a file):**
```python
with open("sample.txt", "r") as file:
    content = file.read()
    print(content)
```

---

## **Conclusion** 🎉  
These are the fundamental syntax rules in Python! Mastering these will help you build powerful applications.  
