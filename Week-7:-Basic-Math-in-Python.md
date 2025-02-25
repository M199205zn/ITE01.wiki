<html><head></head><body><h3>Basic Math in Python</h3>
<p>Python provides built-in support for performing basic mathematical operations. You can use arithmetic operators to perform addition, subtraction, multiplication, division, and more. Here’s a breakdown of basic math operations in Python:</p>
<h4>1. <strong>Arithmetic Operators</strong></h4>

Operator | Description | Example


![Screenshot 2025-02-25 at 9 08 28 AM](https://github.com/user-attachments/assets/0f4b7604-95c7-480f-bd29-b3a953677095)



<hr>
<h3>Examples:</h3>
<h4><strong>1. Basic Arithmetic Operations</strong></h4>
<pre><code class="language-python">a = 10
b = 3

print("Addition:", a + b)        # Output: 13
print("Subtraction:", a - b)     # Output: 7
print("Multiplication:", a * b)  # Output: 30
print("Division:", a / b)        # Output: 3.3333
print("Floor Division:", a // b) # Output: 3
print("Modulus:", a % b)         # Output: 1
print("Exponentiation:", a ** b) # Output: 1000
</code></pre>
<hr>
<h4><strong>2. Using Math Functions</strong></h4>
<p>Python’s <code inline="">math</code> module provides additional mathematical functions.</p>
<pre><code class="language-python">import math

print("Square root of 16:", math.sqrt(16))    # Output: 4.0
print("Ceiling of 3.2:", math.ceil(3.2))      # Output: 4
print("Floor of 3.8:", math.floor(3.8))      # Output: 3
print("Power:", math.pow(2, 5))               # Output: 32.0
print("Factorial of 5:", math.factorial(5))   # Output: 120
print("Logarithm of 100 (base 10):", math.log10(100))  # Output: 2.0
</code></pre>
<hr>
<h4><strong>3. Working with Rounding</strong></h4>
<pre><code class="language-python">x = 3.14159
print("Round to 2 decimal places:", round(x, 2))  # Output: 3.14
</code></pre>
<hr>
<h4><strong>4. Using Random Numbers</strong></h4>
<pre><code class="language-python">import random

print("Random number between 1 and 10:", random.randint(1, 10))  # Output: Random int
print("Random float between 0 and 1:", random.random())         # Output: Random float
</code></pre>
<hr>
<h3>Summary:</h3>
<ul>
<li><strong>Basic arithmetic operations</strong> (<code inline="">+, -, *, /, //, %, **</code>)</li>
<li><strong>Math functions</strong> (<code inline="">sqrt</code>, <code inline="">ceil</code>, <code inline="">floor</code>, <code inline="">pow</code>, <code inline="">factorial</code>, <code inline="">log</code>)</li>
<li><strong>Rounding and random functions</strong></li>
</ul>
