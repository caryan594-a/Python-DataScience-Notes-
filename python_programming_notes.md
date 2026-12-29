# Python Programming Notes
*Introduction to Python, Tokens, Constants, Literals, Operators, Data Types, Casting, Control Statements & Loops*

---

## 1. Introduction to Python (1991)
- Introduced by **Guido van Rossum**.
- **Key Features:**
  1. Multipurpose language
  2. High-level language
  3. Object-oriented language
  4. Interpreter-based language
  5. Robotics programming language
  6. Mathematical programming language
  7. C/C++ integrated language
  8. Rapid Application Development (RAD) programming language
  9. Library-based programming language
  10. Very secure programming language

---

## 2. Tokens
A **token** is the smallest individual unit or part of a program. Without tokens, you cannot implement any basic programming.

Python has 6 main types of tokens:
- A. Identifiers
- B. Keywords
- C. Variables
- D. Constants
- E. Literals
- F. Operators

### A. Identifiers
- An identity (name) given to elements in your program.
- **Examples:** Program name, variable name, method name, function name.

### B. Keywords
- Python has **35 keywords**.
- To print the full list of keywords in Python, run:
```python
import keyword
print(keyword.kwlist)

# Output:
# ['False', 'None', 'True', 'and', 'as', 'assert', 'async', 'await', 'break',
#  'class', 'continue', 'def', 'del', 'elif', 'else', 'except', 'finally', 'for',
#  'from', 'global', 'if', 'import', 'in', 'is', 'lambda', 'nonlocal', 'not', 'or',
#  'pass', 'raise', 'return', 'try', 'while', 'with', 'yield']
```

### C. Variables
- Used to store data / values in memory.

### D. Constants
- An inbuilt and predefined value of a variable that cannot be changed at runtime.
- Example (using the math module for $\pi$ and mathematical functions):
```python
import math
print(math.pi)
print(math.cos(0))
print(math.log(2))

# Output:
# 3.141592653589793
# 1.0
# 0.6931471805599453
```

### E. Literals
- The value of variables assigned at coding time (also known as hardcoded or user-entered values).
```python
x = int(input("enter the value of variable"))
y = int(input("enter the second value of variable"))
z = x + y
print(z)

# Output (example with 10 and 20):
# enter the value of variable10
# enter the second value of variable20
# 30
```
- **Output Prompt:** `enter 1st value | enter 2nd value`

### F. Operators
Operators are used to perform logic, operations, or conditions in your code.

#### Overview of Operator Types
1. **Arithmetic Operators:** `+`, `-`, `*` (multiply), `%` (modulus), `**` (power), `//` (floor division)
2. **Relational Operators:** `>`, `<`, `>=`, `<=`, `==`, `!=` (not equal)
3. **Logical Operators:** `and`, `or`, `not`
4. **Conditional Operators:** `if`, `else`
5. **Assignment Operators:** `=`, `+=`, `-=`
6. **Identity Operators:** `is`, `is not`
7. **Membership Operators:** `in`, `not in`
8. **Binary / Bitwise Operators:** `>>` (right shift), `<<` (left shift), `&` (AND), `|` (OR / single pipeline), `^` (XOR / exclusive OR), `~` (NOT bit / complement)
9. **Ternary Operator:** Single-line condition
10. **Special Operators:** `#`, `\t`, `\n`, `end=""`, `\\`

#### 1. Arithmetic Operators
Used to perform mathematical operations.
```python
x = 100
y = 23
z = x + y
print(z)

# Output:
# 123
```
- `**` → Power | `x % y` → Modulus (remainder) | `x // y` → Floor division (Output: `4`)

#### 2. Relational (Comparison) Operators
```python
x = 100
y = 200
f = x < y
print(f)

# Output:
# True
```
- **Difference (`=` vs `==`):** `x = y` assigns a value, whereas `x == y` compares values.
- When `x = 100, y = 100` → `x >= y` is `True`, `x <= y` is `True`.
- `print(x != y)` checks if `x` is not equal to `y`.

#### 3. Logical Operators (`and`, `or`, `not`)

**`and` Operator:**
| Input | Input | Output |
| :--- | :--- | :--- |
| True | True | True |
| True | False | False |
| False | True | False |
| False | False | False |

**`or` Operator:**
| Input | Input | Output |
| :--- | :--- | :--- |
| True | True | True |
| True | False | True |
| False | True | True |
| False | False | False |

**`not` Operator:**
| Input | Output |
| :--- | :--- |
| True | False |
| False | True |

**Examples (with `x = 100, y = 150, z = 200`):**
```python
# and examples
print(x > y and y < z)  # False  (False and True)
print(x < y and y < z)  # True   (True and True)
print(x < y and y > z)  # False  (True and False)
print(x > y and y > z)  # False  (False and False)

# or examples
print(x > y or y < z)   # True   (False or True)
print(x < y or y > z)   # True   (True or False)
print(x < y or y < z)   # True   (True or True)
print(x > y or y > z)   # False  (False or False)

# not examples
print(not(x > y or y > z))   # True   (not False)
print(not(x < y or y > z))   # False  (not True)
print(not(x < y or y < z))   # False  (not True)
print(not(x > y or y < z))   # False  (not True)
print(not(x > y and y < z))  # True   (not False)
print(not(x < y and y < z))  # False  (not True)
print(not(x < y and y > z))  # True   (not False)
print(not(x > y and y > z))  # True   (not False)
```

#### 4. Conditional Operator (`if` / `else`)
Used to apply conditions in your code.
```python
x = 100
y = 200
if (x > y):
    print('x is greater than y')
else:
    print('y is greater than x')

# Output:
# y is greater than x
```
- **Important Notes:** If we write `else (y > x):`, it shows an error. Indentation must be proper and directly below the colon (`:`).

#### 5. Assignment Operator
Used to assign values to a variable.
```python
a = 10
b = 20
c = a + b
print("value of a:", a)
print("value of b:", b)
print("sum:", c)

# Output:
# value of a: 10
# value of b: 20
# sum: 30
```

#### 6. Identity Operators (`is`, `is not`)
Used to compare the memory address of variables and check whether two variables refer to the same object.
```python
x = input("enter the first variable value")
y = input("enter the second value")
print(id(x))
print(id(y))
print(x is y)

# Output (example with Ravi and Mohan):
# (memory address of x)
# (memory address of y)
# False
# (With Ravi and Ravi -> True)
```
- `x = Ravi, y = Mohan` → `False` | `x = Ravi, y = Ravi` → `True`
- `print(x is not y)` with `x = Ravi, y = Mohan` → `True`

#### 7. Membership Operators (`in`, `not in`)
Useful for searching any element in large datasets. (Note: Python is a case-sensitive language.)
```python
h = "hello how are you this is python hello my name"
x = input("enter the search element")
print(x in h)      # checks if value is in h
print(x not in h)  # checks if value is not in h

# Output (example with "this"):
# True
# False
```
- `print(x in h)`: `this` → `True` | `ravi` → `False`
- `print(x not in h)`: `this` → `False` | `rave` → `True`
```python
print(x in h, h.count(x))

# Output (Input: y):
# True 3
```

#### 8. Binary / Bitwise Operators
- **Right Shift (`>>`):**
  - `x = 15` (`1111` in binary: `8 4 2 1`) → `1 1 1 1` → `0 0 0 1`
  - `print(x >> 3)` → Output: `1` (`0 0 0 1`)
  - `print(x >> 2)` → Output: `3` (`0 0 1 1`)
- **Left Shift (`<<`):**
  - `x = 35` (`100011` in binary: `32 16 8 4 2 1`)
  - `print(x << 3)` → `100011000` ($256 + 16 + 8$) → Output: `280`

| `&` (AND) | `\|` (OR) | `^` (XOR) |
| :--- | :--- | :--- |
| `0 & 0` → `0` | `0 \| 0` → `0` | `0 ^ 0` → `0` |
| `0 & 1` → `0` | `0 \| 1` → `1` | `0 ^ 1` → `1` |
| `1 & 0` → `0` | `1 \| 0` → `1` | `1 ^ 0` → `1` |
| `1 & 1` → `1` | `1 \| 1` → `1` | `1 ^ 1` → `0` |

- **Examples (`x = 15` → `01111`, `y = 20` → `10100`):**
  - `z = x & y` → `00100` → Output: `4`
  - `z = x | y` → `11111` → Output: `31`
  - `z = x ^ y` → `11011` → Output: `27`

#### 9. Ternary Operator (Single-Line Condition)
```python
x = 200
y = 300
d = 'x is greater than y' if x > y else 'y is greater than x'
print(d)
print(d)
print(d)

# Output:
# y is greater than x
# y is greater than x
# y is greater than x
```
- **Output:** `y is greater than x` (printed 3 times).
- Storing the result in `d` allows reusing it anywhere with `print(d)`, rather than retyping a full `if/else` block.

#### 10. Special Operators
- `\t` → 4-space tab | `\n` → Line break
```python
print("hello how are \t\t\t you this is me")
print("hello how are \n this is me")

# Output:
# hello how are             you this is me
# hello how are
#  this is me
```
- `end=" "` → joins the next `print()` statement on the same line:
```python
print("hello how are you", end=" and or ")
print("where are you")
# Output: hello how are you and or where are you
```
- `\\` → prints a literal backslash (used in file paths because a single `\` escapes special characters):
```python
h = "C:\\users\\window\\91936"
print(h)
# Output: C:\users\window\91936
```
- Default quote behavior in lists (double quotes display as single quotes in output):
```python
k = ['gaurav', "tomar"]
print(k)
# Output: ['gaurav', 'tomar']
```

---

## 3. Data Types
A **data type** is the classification of a value implemented as a built-in class that determines what kind of data an object holds and which operations you can perform on it.

- **Text:** `string` → `"Hello"`
- **Numeric:**
  - `int` → `42`
  - `float` → `3.14` (decimal values)
  - `complex` → `2+3j`
- **Sequence:**
  - `list` → `[1, 2, 3]` (ordered, changeable)
  - `tuple` → `(1, 2, 3)` (ordered, unchangeable)
  - `range` → `range(5)`
- **Boolean:** `True` or `False`

### Types of Data Types (2)

#### A. Permanent / Static / Implicit
- `int` → type of digit (`1, 2, 3`)
- `float` → decimal values (`25.5, 12.3`)
- `Character` → (`A, B, C`)
- `String` → (`Ram, Kapil, '45678'`)
- `Boolean` → (`True, False`)
- `Complex` → `(5i+6)`, `(5j+6)` where `5` = coefficient, `i/j` = imaginary unit, `6` = constant

#### B. Dynamic / Non-Permanent / Explicit
- List
- Tuple
- Dictionary
- Set
- Sequence

---

## 4. Data Type Casting
Used to convert one data type value into another data type value. There are **2 types**:

### A. Implicit Data Type Casting
- Data type casting which is inbuilt in your system (e.g., `print("enter the value")`).
- **Other names:** By default type casting, System-defined type casting.
- It always gives string by default.

### B. Explicit Data Type Casting
- Data type casting which is converted by the user (`int`, `float`).
- **Other name:** User-defined type casting.
```python
x = int(input("enter the value"))
y = float(input("enter the value"))
s = int(y)
print(s)

# Here float is converted to int automatically.
```

### String vs Integer & Ternary Login Example
- `string` = word (`ABC`)
- `integer` = Number (`123`)
- To make an integer a string, write `y = "'123'"`.
```python
x = "'Ravi'"
y = "'123'"
z = x + y
print(z)

# Output: ravi123
# Note: Writing mismatched quotes causes an error, so consistent quotes must be used every time.
```

**Ternary Operator Login Example:**
```python
user = input("enter the username")
password = input("enter the password")
d = "login success" if user == 'ravi' and password == '123' else "login failed"
print(d)

# Outputs:
# username = Ravi, password = 123   -> login success
# username = Ravi, password = 456   -> login failed
# username = Mohan, password = 123  -> login failed
```

---

## 5. Conditional Control Statements
These are useful to implement any type of conditions in Python code.
- **A. Control Statements:** `if`, `else`, `nested if`, `ladder if`
- **B. Looping Statements:** `for` loop, `while` loop, nested `for` loop, nested `while` loop
- **C. Break**

### A. Control Statements

#### 1. `if` / `else`
```python
x = int(input("enter the value"))
if (x % 2 == 0):
    print('x is even')
else:
    print('x is odd')

# Output:
# enter the value 26 -> x is even number
# enter the value 25 -> x is odd number
```
**Ternary Version:**
```python
x = int(input("enter the value"))
h = "x is even number" if (x % 2 == 0) else "x is odd number"
print(h)
```

#### 2. Nested `if` (inner condition under a condition)
```python
x = int(input("enter the value"))
if (x > 50 and x < 100):
    if (x % 2 == 0):
        print("even")
    else:
        print("odd")
else:
    print("out of range")
```
**Nested Ternary Version:** *(Note: Ternary allows only `if` and `else`, not `elif`.)*
```python
x = int(input("enter the value"))
h = ("even" if x % 2 == 0 else "x is odd") if (50 < x < 100) else ("out of range")
print(h)
```

#### 3. `elif` (ladder `if` — for many conditions)
```python
x = int(input("enter the choice"))
if (x == 1):
    print("sunday")
elif (x == 2):
    print("monday")
elif (x == 3):
    print("tuesday")
elif (x == 4):
    print("wednesday")
else:
    print("no choice")
```
**Ternary Version (1–4):**
```python
x = int(input("enter a number (1-4): "))
h = "sunday" if x == 1 else "monday" if x == 2 else "tuesday" if x == 3 else "wednesday" if x == 4 else "no choice"
print(h)
```
**Ternary Version (1–7):**
```python
x = int(input("enter a number (1-7):"))
h = "sunday" if x == 1 else "monday" if x == 2 else "tuesday" if x == 3 else "wednesday" if x == 4 else "thursday" if x == 5 else "friday" if x == 6 else "saturday" if x == 7 else "no choice"
print(h)
```

#### 4. Calculator Program
**Standard Version:**
```python
print("1. ADD")
print("2. SUB")
print("3. MUL")
print("4. DIV")
print("5. Exit")
x = int(input("enter the choice"))
if (x == 1):
    a = int(input("enter the value"))
    b = int(input("enter the second value"))
    c = a + b
    print(c)
if (x == 2):
    a = int(input("enter the value"))
    b = int(input("enter the second value"))
    c = a - b
    print(c)
if (x == 3):
    a = int(input("enter the value"))
    b = int(input("enter the second value"))
    c = a * b
    print(c)
if (x == 4):
    a = int(input("enter the value"))
    b = int(input("enter the second value"))
    c = a % b
    print(c)
else:
    print("no choice")
```
**Optimized Version (checking choice range first):**
```python
if (x > 0 and x <= 4):
    a = int(input("enter the value"))
    b = int(input("enter the second value"))
    if (x == 1):
        c = a + b
        print(c)
    if (x == 2):
        c = a - b
        print(c)
    if (x == 3):
        c = a * b
        print(c)
    if (x == 4):
        c = a % b
        print(c)
else:
    print("no choice")
```

---

## 6. Loops
Loops are useful to print any statement multiple times according to your condition.
1. `for` loop
2. `while` loop
3. Nested `for` loop
4. Nested `while` loop

### 1. `for` Loop
Syntax: `for i in range(0, 20, 1):` or `range(0, 20):`
- **`for`, `in`** → Keywords
- **`i`** → Variable
- **`range`** → Function
- **`0`** → Start value of loop
- **`20`** → End value of loop
- **`1`** → Increment (takes `1` by default)
- Python loop always goes $n - 1$ ($n$ = last value). Example: $n = 20 \rightarrow 19$ (`0, 1, 2, ..., 19`).

#### Forward Loop
```python
for i in range(0, 20, 1):  # or range(0, 20):
    print("Aryan")

# Output: It will print Aryan - 20 times
# (0, 20, 2) -> 10 times
# (0, 20, 3) -> 7 times
```

#### Backward Loop
```python
for i in range(10, 0, -1):
    print("Aryan")

# Output: It will print Aryan - 10 times
# (10, 0, -3) -> 4 times
```

#### Sum of Numbers
```python
total = 0
for i in range(1, 21):
    total = total + i
print(total)

# Output: 1 + 2 + 3 + ... + 20 -> 210
```
**Alternative Methods:**
```python
# Method 1 (using sum and range):
print(sum(range(1, 21)))

# Method 2 (formula):
n = 21
total = n * (n + 1) // 2
print(total)
```

#### Multiplication Table
```python
x = int(input("enter the value"))
for i in range(1, 11):
    print(x * i)

# Output (enter value -> 4):
# 4, 8, 12, 16, 20, 24, 28, 32, 36, 40
```
**Formatted Multiplication Table (`f`-string):**
```python
num = int(input("Enter a number: "))
for i in range(1, 11):
    print(f"{num} x {i} = {num * i}")

# Output (e.g., 5):
# 5 x 1 = 5
# 5 x 2 = 10
# 5 x 3 = 15
# ...
# 5 x 10 = 50
```

#### Factorial
```python
n = int(input("enter the value"))
import math
print(math.factorial(n))
```