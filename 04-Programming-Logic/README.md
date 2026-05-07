# 04 — Programming Logic / ပရိုဂရမ် ယုတ္တိ

---

## 📖 ဒီ Module မှာ ဘာတွေ သင်မလဲ / What You'll Learn

- Programming ဆိုတာ ဘာလဲ / What is programming?
- Variables နှင့် Data Types
- Conditional Logic (if/else)
- Loops (for, while)
- Functions
- Pseudocode — code မရေးခင် စဉ်းစားနည်း

---

## 4.1 Programming ဆိုတာ ဘာလဲ / What Is Programming?

### 🇲🇲

Programming ဆိုတာ **ကွန်ပျူတာကို ဘာလုပ်ရမလဲ ဆိုတာ အဆင့်ဆင့် ညွှန်ကြားချက်** ရေးတာ ဖြစ်ပါတယ်။

Recipe (ဟင်းချက်နည်း) နဲ့ နှိုင်းယှဉ်လို့ ရပါတယ်:
1. ပါဝင်ပစ္စည်း ယူပါ (input)
2. အဆင့်ဆင့် ချက်ပါ (process)
3. ဟင်းပန်းကန်ထဲ ထည့်ပါ (output)

### 🇬🇧

Programming is **giving a computer step-by-step instructions** to solve a problem or perform a task.

Think of it like a recipe:
1. **Ingredients** → Input (data)
2. **Steps** → Process (logic)
3. **Dish** → Output (result)

**Real-world analogy:**
```
Recipe:    "Boil water → Add noodles → Wait 3 min → Drain → Serve"
Program:   input() → process() → output()
```

---

## 4.2 Variables နှင့် Data Types

### 🇲🇲

Variable ဆိုတာ ဒေတာ သိမ်းထားတဲ့ **သေတ္တာ** ပါ။ နာမည်ပေးပြီး တန်ဖိုး ထည့်ပါတယ်။

```
📦 name    = "Mg Mg"
📦 age     = 25
📦 height  = 1.75
📦 is_student = true
```

### 🇬🇧

A **variable** is a named container that stores a value.

```python
# Python ဥပမာ / Python example
name = "Mg Mg"           # string  — text
age = 25                  # integer — whole number
height = 1.75             # float   — decimal number
is_student = True         # boolean — true or false
scores = [90, 85, 78]    # list    — collection of items
```

### 🔑 Jargon Buster

| Term | Myanmar | English |
|------|---------|---------|
| Variable | ဒေတာ သေတ္တာ | Named storage for data |
| String | စာသား | Text data (`"hello"`) |
| Integer | ကိန်းပြည့် | Whole number (`42`) |
| Float | ဒသမ ကိန်း | Decimal number (`3.14`) |
| Boolean | ဟုတ်/မဟုတ် | True or False |
| Array / List | စာရင်း | Ordered collection |

---

## 4.3 Conditional Logic (if/else)

### 🇲🇲

ဆုံးဖြတ်ချက် ချတာ ဖြစ်ပါတယ် — **"if condition မှန်ရင် ဒါလုပ်၊ မမှန်ရင် ဒါလုပ်"**

### 🇬🇧

Conditionals let your program **make decisions**.

```
if မိုးရွာတယ်:
    ထီးယူပါ
else:
    နေကာမျက်မှန် တပ်ပါ
```

### Pseudocode → Real Code

**Pseudocode (မြန်မာ):**
```
if score >= 80:
    grade = "A"
else if score >= 60:
    grade = "B"
else:
    grade = "C"
```

**Python:**
```python
score = 75

if score >= 80:
    grade = "A"
elif score >= 60:
    grade = "B"
else:
    grade = "C"

print(f"Grade: {grade}")  # Output: Grade: B
```

**JavaScript:**
```javascript
let score = 75;
let grade;

if (score >= 80) {
    grade = "A";
} else if (score >= 60) {
    grade = "B";
} else {
    grade = "C";
}

console.log(`Grade: ${grade}`);  // Grade: B
```

---

## 4.4 Comparison Operators

| Operator | Myanmar | English | Example |
|----------|---------|---------|---------|
| `==` | ညီတယ် | Equal to | `5 == 5` → True |
| `!=` | မညီဘူး | Not equal | `5 != 3` → True |
| `>` | ပိုကြီးတယ် | Greater than | `7 > 3` → True |
| `<` | ပိုငယ်တယ် | Less than | `3 < 7` → True |
| `>=` | ပိုကြီး သို့မဟုတ် ညီ | Gte | `5 >= 5` → True |
| `<=` | ပိုငယ် သို့မဟုတ် ညီ | Lte | `3 <= 5` → True |

---

## 4.5 Loops (for / while)

### 🇲🇲

Loop ဆိုတာ **အလုပ်တစ်ခုကို ထပ်ခါထပ်ခါ လုပ်ခိုင်းတာ** ဖြစ်ပါတယ်။

### 🇬🇧

A **loop** repeats a block of code multiple times.

### for loop — "ဒီအရေအတွက် လုပ်ပါ" / "Do this N times"

```python
# Myanmar အတန်းထဲမှာ ကျောင်းသား ၅ ယောက် / 5 students in class
students = ["Mg Mg", "Hla Hla", "Aung Aung", "Su Su", "Kyaw Kyaw"]

for student in students:
    print(f"Hello, {student}!")

# Output:
# Hello, Mg Mg!
# Hello, Hla Hla!
# Hello, Aung Aung!
# Hello, Su Su!
# Hello, Kyaw Kyaw!
```

```python
# 1 မှ 5 အထိ / Count from 1 to 5
for i in range(1, 6):
    print(i)
# 1 2 3 4 5
```

### while loop — "ဒီအခြေအနေ မှန်သရွေ့ လုပ်ပါ" / "Do this WHILE condition is true"

```python
# Password မှန်တဲ့အထိ ထပ်ထပ်မေးပါ / Keep asking until correct
password = ""

while password != "open sesame":
    password = input("Enter password: ")

print("Access granted! ✅")
```

### 🔑 Loop Control

| Keyword | Myanmar | English |
|---------|---------|---------|
| `break` | loop ကနေ ထွက်ပါ | Exit the loop immediately |
| `continue` | ဒီအဆင့် ကျော်ပါ | Skip to next iteration |

```python
for i in range(1, 11):
    if i == 5:
        continue    # 5 ကျော်ပါ / skip 5
    if i == 8:
        break       # 8 မှာ ရပ်ပါ / stop at 8
    print(i)
# Output: 1 2 3 4 6 7
```

---

## 4.6 Functions

### 🇲🇲

Function ဆိုတာ **အလုပ်တစ်ခုကို package လုပ်ပြီး လိုတဲ့အခါ ပြန်ခေါ်သုံးလို့ရတာ** ဖြစ်ပါတယ်။

Recipe တစ်ခု ရေးထားပြီး လိုတိုင်း ချက်လို့ ရတာပေါ့။

### 🇬🇧

A **function** is a reusable block of code that does one specific job.

```
📦 Function = သေတ္တာထဲ ထည့်ထားတဲ့ အလုပ်
   Input  → [Function] → Output
```

### Creating & Calling Functions

**Python:**
```python
# Function ဖန်တီး / Define a function
def greet(name):
    """နာမည်နဲ့ နှုတ်ဆက်ပါ / Greet by name"""
    print(f"Mingalaba, {name}! 🇲🇲")

# Function ခေါ်သုံး / Call the function
greet("Mg Mg")      # Mingalaba, Mg Mg! 🇲🇲
greet("Hla Hla")    # Mingalaba, Hla Hla! 🇲🇲
```

**Function with return value:**
```python
def add(a, b):
    """နှစ်ခု ပေါင်းပါ / Add two numbers"""
    return a + b

result = add(10, 25)
print(result)  # 35
```

**Function with default parameter:**
```python
def greet(name, greeting="Mingalaba"):
    print(f"{greeting}, {name}!")

greet("Mg Mg")                    # Mingalaba, Mg Mg!
greet("Mg Mg", greeting="Hello")  # Hello, Mg Mg!
```

---

## 4.7 Pseudocode — Code မရေးခင် စဉ်းစားနည်း

### 🇲🇲

Pseudocode ဆိုတာ **code မဟုတ်ဘဲ ယုတ္တိကျတဲ့ အဆင့်ဆင့် စဉ်းစားချက်** ဖြစ်ပါတယ်။ Programming language မရွေး နားလည်နိုင်ပါတယ်။

### 🇬🇧

Pseudocode is **logic written in plain language** (or a mix of language + code-like structure) before writing real code.

### ဥပမာ / Example: ATM Withdrawal

```
START
  ကျန်ငွေ (balance) = 100000
  ထုတ်ငွေ (amount) = input("ဘယ်လောက် ထုတ်မလဲ?")

  if amount <= 0:
      print("မှားနေပါတယ် ❌")
  else if amount > balance:
      print("ငွေ မလောက်ပါ ❌")
  else:
      balance = balance - amount
      print("ထုတ်ပြီးပါပြီ ✅")
      print("ကျန်ငွေ: " + balance)
END
```

### Flowchart (ASCII)

```
        ┌─────────────┐
        │   START     │
        └──────┬──────┘
               │
        ┌──────▼──────┐
        │ amount =    │
        │ input()     │
        └──────┬──────┘
               │
        ┌──────▼──────┐
       ╱  amount <= 0? ╲──── Yes ──→ "မှားနေပါတယ်"
       ╲              ╱
        └──────┬──────┘
               │ No
        ┌──────▼──────┐
       ╱ amount >      ╲──── Yes ──→ "ငွေ မလောက်ပါ"
       ╲ balance?      ╱
        └──────┬──────┘
               │ No
        ┌──────▼──────┐
        │ balance -=  │
        │ amount      │
        │ print ✅    │
        └──────┬──────┘
               │
        ┌──────▼──────┐
        │    END      │
        └─────────────┘
```

---

## 🏋️ လေ့ကျင့်ခန်း / Practice Exercises

### Exercise 1: Variable Swap

Two variables need to swap values. Write the code:

```python
a = 10
b = 20
# Swap a and b so a=20, b=10
# Your code here:
___
```

<details>
<summary>✅ Answer / အဖြေ</summary>

```python
# Method 1: Pythonic
a, b = b, a

# Method 2: Classic (works in any language)
temp = a
a = b
b = temp
```

</details>

### Exercise 2: FizzBuzz (Classic!)

Write a program that prints numbers 1 to 30, but:
- If divisible by 3 → print "Fizz"
- If divisible by 5 → print "Buzz"
- If divisible by both 3 and 5 → print "FizzBuzz"
- Otherwise → print the number

<details>
<summary>✅ Answer / အဖြေ</summary>

```python
for i in range(1, 31):
    if i % 3 == 0 and i % 5 == 0:
        print("FizzBuzz")
    elif i % 3 == 0:
        print("Fizz")
    elif i % 5 == 0:
        print("Buzz")
    else:
        print(i)
```

</details>

### Exercise 3: Function Challenge

Write a function `calculate_average(scores)` that:
1. Takes a list of numbers
2. Returns the average
3. Returns 0 if the list is empty

<details>
<summary>✅ Answer / အဖြေ</summary>

```python
def calculate_average(scores):
    if len(scores) == 0:
        return 0
    return sum(scores) / len(scores)

# Test
print(calculate_average([80, 90, 70]))  # 80.0
print(calculate_average([]))            # 0
```

</details>

### Exercise 4: Pseudocode First!

Before coding, write pseudocode for this problem:

> "မြန်မာနိုင်ငံ အခွန် တွက်ချက်နည်း: ဝင်ငွေ သိန်း ၅၀ အောက် = 0%, ၅၀-၁၀၀ = ၅%, ၁၀၀ အထက် = ၁၀%"
>
> "Calculate Myanmar tax: income < 500K MMK = 0%, 500K-1M = 5%, > 1M = 10%"

<details>
<summary>✅ Answer / အဖြေ</summary>

```
START
  income = input("ဝင်ငွေ ထည့်ပါ")

  if income < 500000:
      tax = 0
  else if income <= 1000000:
      tax = income * 0.05
  else:
      tax = income * 0.10

  print("အခွန်: " + tax)
  print("ကျန်ငွေ: " + (income - tax))
END
```

</details>

---

## 📝 အနှစ်ချုပ် / Summary

| Concept | Myanmar | Key Syntax |
|---------|---------|-----------|
| Variable | ဒေတာ သေတ္တာ | `name = "value"` |
| Condition | ဆုံးဖြတ်ချက် | `if / elif / else` |
| Loop (for) | ထပ်ခါထပ်ခါ | `for item in list:` |
| Loop (while) | မှန်သရွေ့ | `while condition:` |
| Function | ထပ်သုံး အလုပ် | `def func(params):` |
| Pseudocode | ယုတ္တိ စဉ်းစားချက် | Plain language → code |

---

← [03 — Linux Essentials](../03-Linux-Essentials/README.md) | **Next → [05 — Git & GitHub](../05-Git-GitHub/README.md)**
