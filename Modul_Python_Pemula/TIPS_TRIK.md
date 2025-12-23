# 💻 TIPS & TRIK CODING PYTHON

Kumpulan tips praktis untuk menjadi programmer Python yang lebih baik.

---

## 🎯 TIPS UMUM PROGRAMMING

### 1. Naming adalah Seni

```python
# BAD - nama tidak jelas
x = 10
y = 20
z = x + y

# GOOD - nama yang deskriptif
student_age = 20
student_height = 175
total_measurements = student_age + student_height
```

### 2. Keep It Simple (KISS)

```python
# BAD - terlalu kompleks
if x > 0 and y > 0 and z > 0 and x < 100 and y < 100 and z < 100:
    pass

# GOOD - jelas dan simple
if all(0 < val < 100 for val in [x, y, z]):
    pass
```

### 3. DRY (Don't Repeat Yourself)

```python
# BAD - repetisi
print("Nama:", nama)
print("Umur:", umur)
print("Kota:", kota)
print("Email:", email)

# GOOD - gunakan loop
for key, value in data.items():
    print(f"{key}: {value}")
```

### 4. Comment Bijak

```python
# BAD - comment yang obvious
x = 10  # Assign 10 ke x

# GOOD - comment yang menjelaskan "why"
# Gunakan 10 sebagai default page size untuk pagination
page_size = 10
```

### 5. Error Handling Sejak Awal

```python
# BAD - bisa crash
nilai = int(input("Nilai: "))

# GOOD - error handling
while True:
    try:
        nilai = int(input("Nilai: "))
        break
    except ValueError:
        print("Input harus angka!")
```

---

## 🚀 TIPS PERFORMANCE

### 1. List vs Generator (untuk data besar)

```python
# BAD - semua di memory
def buat_list():
    result = []
    for i in range(1000000):
        result.append(i * 2)
    return result

# GOOD - lazy evaluation
def buat_generator():
    for i in range(1000000):
        yield i * 2

# Gunakan generator
for num in buat_generator():
    print(num)
```

### 2. List Comprehension lebih cepat

```python
# BAD - loop manual
result = []
for i in range(10):
    result.append(i * 2)

# GOOD - list comprehension
result = [i * 2 for i in range(10)]
```

### 3. Avoid Repeated Function Calls

```python
# BAD - len() dipanggil setiap iterasi
for i in range(len(my_list)):
    print(my_list[i])

# GOOD - simpan nilai
list_length = len(my_list)
for i in range(list_length):
    print(my_list[i])

# BETTER - langsung iterate
for item in my_list:
    print(item)
```

### 4. Set lebih cepat untuk membership

```python
# BAD - list search O(n)
if item in my_list:
    pass

# GOOD - set search O(1)
my_set = set(my_list)
if item in my_set:
    pass
```

---

## 🛡️ TIPS DEBUGGING

### 1. Print Debugging

```python
def calculate(a, b):
    result = a + b
    print(f"DEBUG: a={a}, b={b}, result={result}")  # Debug line
    return result
```

### 2. Gunakan Python Debugger (pdb)

```python
import pdb

def complex_function(x):
    pdb.set_trace()  # Pause di sini
    y = x * 2
    z = y + 10
    return z

# Saat di debugger:
# n - next line
# s - step into function
# c - continue
# p variable - print variable
# l - list code
```

### 3. Assertions untuk Testing

```python
def calculate_age(birth_year):
    age = 2024 - birth_year
    assert age >= 0, "Tahun lahir tidak boleh di masa depan"
    assert age <= 150, "Umur tidak masuk akal"
    return age
```

### 4. Logging yang proper

```python
import logging

logging.basicConfig(level=logging.DEBUG)
logger = logging.getLogger(__name__)

def process_data(data):
    logger.debug(f"Memproses data: {data}")
    try:
        result = complex_calculation(data)
        logger.info("Proses berhasil")
        return result
    except Exception as e:
        logger.error(f"Proses gagal: {e}")
        raise
```

---

## 📚 TIPS DOKUMENTASI

### 1. Docstring yang Baik

```python
def calculate_bmi(weight, height):
    """
    Hitung Body Mass Index.

    Args:
        weight (float): Berat badan dalam kg
        height (float): Tinggi badan dalam meter

    Returns:
        float: Nilai BMI

    Raises:
        ValueError: Jika weight atau height negatif

    Example:
        >>> calculate_bmi(70, 1.75)
        22.86
    """
    if weight < 0 or height < 0:
        raise ValueError("Weight dan height harus positif")

    return weight / (height ** 2)
```

### 2. Type Hints

```python
def greet(name: str, age: int) -> str:
    """
    Args:
        name: Nama orang (string)
        age: Umur orang (integer)

    Returns:
        Greeting message (string)
    """
    return f"Halo {name}, umur Anda {age} tahun"
```

### 3. README yang Jelas

```markdown
# Project Nama

## Deskripsi

Penjelasan singkat project

## Requirements

- Python 3.8+
- Library X, Y, Z

## Installation

python -m pip install -r requirements.txt

## Usage

python main.py

## Examples

...

## License

MIT
```

---

## 🔐 TIPS SECURITY & BEST PRACTICES

### 1. Input Validation

```python
# BAD
user_input = input("ID: ")
query = f"SELECT * FROM users WHERE id = {user_input}"  # SQL Injection!

# GOOD
user_input = int(input("ID: "))  # Validate type
if 1 <= user_input <= 1000:      # Validate range
    query = f"SELECT * FROM users WHERE id = ?"  # Parameterized
```

### 2. Don't Hardcode Secrets

```python
# BAD
API_KEY = "sk_live_12345678"
PASSWORD = "admin123"

# GOOD
import os
from dotenv import load_dotenv

load_dotenv()
API_KEY = os.getenv("API_KEY")
PASSWORD = os.getenv("PASSWORD")
```

### 3. Use Constants

```python
# BAD
if age > 18:  # What is 18?
    pass

# GOOD
LEGAL_AGE = 18
if age > LEGAL_AGE:
    pass
```

---

## 🎨 TIPS CODING STYLE (PEP 8)

### 1. Spacing

```python
# BAD
x=1+2
if x==3:pass

# GOOD
x = 1 + 2
if x == 3:
    pass
```

### 2. Line Length

```python
# BAD - terlalu panjang
result = function1() + function2() + function3() + function4() + function5()

# GOOD - break ke line baru
result = (
    function1() +
    function2() +
    function3() +
    function4() +
    function5()
)
```

### 3. Import Order

```python
# Standard library
import os
import sys
from datetime import datetime

# Third party
import pandas as pd
import numpy as np

# Local application
from my_module import my_function
```

---

## ⚡ TIPS PYTHON-SPECIFIC

### 1. Enumerate instead of range(len())

```python
# BAD
for i in range(len(items)):
    print(i, items[i])

# GOOD
for i, item in enumerate(items):
    print(i, item)
```

### 2. Zip untuk parallel iteration

```python
# BAD
names = ["Ali", "Budi", "Citra"]
ages = [20, 21, 19]
for i in range(len(names)):
    print(names[i], ages[i])

# GOOD
for name, age in zip(names, ages):
    print(name, age)
```

### 3. Dict.get() dengan default

```python
# BAD
if "key" in my_dict:
    value = my_dict["key"]
else:
    value = "default"

# GOOD
value = my_dict.get("key", "default")
```

### 4. Conditional dalam assignment

```python
# BAD
if age >= 18:
    status = "adult"
else:
    status = "minor"

# GOOD
status = "adult" if age >= 18 else "minor"
```

### 5. F-string adalah yang terbaik

```python
# BAD
message = "Nama: " + name + ", Umur: " + str(age)

# GOOD
message = f"Nama: {name}, Umur: {age}"
```

---

## 📱 TIPS PROBLEM SOLVING

### 1. Breakdown Problem

```
Problem: "Buat program yang menampilkan bilangan prima 1-100"

Breakdown:
1. Buat fungsi untuk cek bilangan prima
2. Loop dari 1 sampai 100
3. Cek setiap bilangan dengan fungsi
4. Print bilangan prima
```

### 2. Start Simple

```python
# Mulai dari yang simple
def is_prime(n):
    if n < 2:
        return False
    return True  # Temporary, nanti improve

# Buat jalan dulu, baru optimize
for i in range(2, 100):
    if is_prime(i):
        print(i)

# Kemudian improve is_prime()
def is_prime(n):
    if n < 2:
        return False
    for i in range(2, int(n**0.5) + 1):
        if n % i == 0:
            return False
    return True
```

### 3. Test dengan banyak case

```python
def calculate_discount(price, discount_percent):
    return price * (1 - discount_percent / 100)

# Test banyak kasus
test_cases = [
    (100, 10, 90),      # Normal
    (100, 0, 100),      # No discount
    (100, 100, 0),      # Full discount
    (0, 50, 0),         # Zero price
    (100, -10, 110),    # Negative discount (edge case)
]

for price, discount, expected in test_cases:
    result = calculate_discount(price, discount)
    assert result == expected, f"Failed: {price}, {discount}"
    print("✓ Passed")
```

---

## 🎓 TIPS LEARNING

### 1. Buat Personal Cheat Sheet

Buat file notes berisi:

- Konsep yang sering lupa
- Contoh code yang sering digunakan
- Syntaks yang tricky

### 2. Baca Code Orang Lain

- GitHub repository
- Stack Overflow answers
- Open source projects

### 3. Latihan Rutin

```python
# 5-10 menit setiap hari lebih baik dari 5 jam sekali seminggu
# Buat habit coding harian

# Daily coding challenge
# - Leet Code
# - HackerRank
# - Codewars
```

### 4. Dokumentasi Adalah Teman

```python
# Jangan ragu buka dokumentasi
help(function_name)
dir(object)

# Search di Google/Stack Overflow
# Sering ada jawaban untuk problem yang sama
```

---

## 🚨 COMMON MISTAKES TO AVOID

### 1. Mutable Default Arguments

```python
# BAD - list akan terus bertambah
def append_to(element, to=[]):
    to.append(element)
    return to

# GOOD
def append_to(element, to=None):
    if to is None:
        to = []
    to.append(element)
    return to
```

### 2. Late Binding di Loop

```python
# BAD - semua closure mereferensi i yang sama
functions = []
for i in range(3):
    functions.append(lambda x: x + i)

# GOOD - gunakan default argument
functions = []
for i in range(3):
    functions.append(lambda x, i=i: x + i)
```

### 3. Comparing dengan 'is' bukan '=='

```python
# BAD
if x is 5:  # Wrong!
    pass

# GOOD
if x == 5:  # Correct
    pass

# 'is' hanya untuk None, True, False
if x is None:
    pass
```

### 4. Mutable Objects Behavior

```python
# BAD - tidak sadar list dibagi reference
list1 = [1, 2, 3]
list2 = list1
list2.append(4)
print(list1)  # [1, 2, 3, 4] - list1 ikut berubah!

# GOOD - copy jika perlu independent
list2 = list1.copy()
list2.append(4)
print(list1)  # [1, 2, 3] - tetap aman
```

---

## 🎉 KESIMPULAN

Ingat:

1. **Clean code** - lebih penting daripada clever code
2. **Readable** - harus bisa dipahami 6 bulan kemudian
3. **Testable** - mudah ditest dengan banyak case
4. **Maintainable** - mudah diupdate dan difix
5. **Documented** - jelas penjelasannya

**Happy Coding! 🚀**

---

**Last Updated:** Desember 2025
**Tips & Tricks for Better Python Programming**
