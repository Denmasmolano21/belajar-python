# QUICK REFERENCE - PYTHON UNTUK PEMULA

Referensi cepat untuk semua konsep yang dipelajari di Modul Python Pemula.

---

## 🔤 VARIABEL DAN TIPE DATA

### Deklarasi Variabel

```python
nama = "Ali"           # String
umur = 20              # Integer
tinggi = 175.5         # Float
aktif = True           # Boolean
```

### Tipe Data

```python
type(10)               # <class 'int'>
type(3.14)             # <class 'float'>
type("hello")          # <class 'str'>
type(True)             # <class 'bool'>
```

### Konversi Tipe

```python
int("123")             # 123
float("3.14")          # 3.14
str(123)               # "123"
bool(1)                # True
```

---

## 🧮 OPERATOR

### Aritmatika

```python
a + b       # Penjumlahan
a - b       # Pengurangan
a * b       # Perkalian
a / b       # Pembagian (float)
a // b      # Pembagian bulat
a % b       # Modulo (sisa)
a ** b      # Pangkat
```

### Perbandingan

```python
a == b      # Sama dengan
a != b      # Tidak sama dengan
a > b       # Lebih besar dari
a < b       # Lebih kecil dari
a >= b      # Lebih besar atau sama
a <= b      # Lebih kecil atau sama
```

### Logika

```python
a and b     # DAN (keduanya harus True)
a or b      # ATAU (minimal satu True)
not a       # BUKAN (kebalikan)
```

### Assignment

```python
a = 5       # Assign
a += 3      # a = a + 3
a -= 2      # a = a - 2
a *= 4      # a = a * 4
a /= 2      # a = a / 2
```

---

## 📝 INPUT & OUTPUT

### Output

```python
print("Hello")              # Print ke konsol
print(10, 20)               # Multiple items
print(x, y, sep="-")        # Custom separator
print(x, end="")            # Tanpa newline
```

### String Formatting

```python
f"Nama: {nama}, Umur: {umur}"  # f-string (best)
"Nama: {}, Umur: {}".format(nama, umur)  # .format()
"Nama: %s, Umur: %d" % (nama, umur)  # % formatting
```

### Input

```python
input("Prompt: ")           # Input string
int(input("Angka: "))       # Input integer
float(input("Desimal: "))   # Input float
```

---

## ❓ KONDISIONAL

### if-else

```python
if kondisi:
    # kode jika True
elif kondisi2:
    # kode jika kondisi2 True
else:
    # kode jika semua False
```

### Ternary

```python
x if kondisi else y         # Conditional expression
```

---

## 🔄 LOOP

### while

```python
while kondisi:
    # kode yang diulang
    # update kondisi
```

### for

```python
for item in sequence:
    # kode yang diulang

for i in range(5):          # 0-4
for i in range(1, 6):       # 1-5
for i in range(0, 10, 2):   # 0,2,4,6,8
```

### Loop Control

```python
break           # Keluar dari loop
continue        # Skip ke iterasi berikutnya
```

---

## 📋 LIST

### Membuat dan Akses

```python
list1 = [1, 2, 3]           # Membuat list
list1[0]                    # Akses index 0
list1[-1]                   # Akses dari belakang
list1[1:3]                  # Slicing
len(list1)                  # Panjang list
```

### Methods

```python
list1.append(4)             # Tambah di akhir
list1.insert(0, 0)          # Sisipkan di index
list1.remove(2)             # Hapus nilai
list1.pop()                 # Hapus dan return
list1.sort()                # Urutkan ascending
list1.reverse()             # Balik urutan
list1.clear()               # Kosongkan
list1.copy()                # Salin list
```

### List Comprehension

```python
[x*2 for x in range(5)]     # [0, 2, 4, 6, 8]
[x for x in list1 if x > 2] # Filter
```

---

## 📚 TUPLE

### Membuat dan Akses

```python
tuple1 = (1, 2, 3)          # Immutable
tuple1[0]                   # Akses
len(tuple1)                 # Panjang

# Unpacking
x, y, z = (1, 2, 3)
```

### Methods (Limited)

```python
tuple1.count(1)             # Hitung jumlah
tuple1.index(2)             # Cari index
```

---

## 📖 DICTIONARY

### Membuat dan Akses

```python
dict1 = {"nama": "Ali", "umur": 20}
dict1["nama"]               # Akses dengan key
dict1.get("nama", "N/A")   # Akses aman dengan default
"nama" in dict1             # Cek key
```

### Methods

```python
dict1.keys()                # Semua key
dict1.values()              # Semua value
dict1.items()               # Key-value pairs
dict1.get(key, default)    # Akses aman
dict1.pop(key)              # Hapus dan return
dict1.update(dict2)         # Gabung dictionary
dict1.clear()               # Kosongkan
```

### Iterasi

```python
for key in dict1:           # Iterasi key
for value in dict1.values():  # Iterasi value
for key, value in dict1.items():  # Iterasi both
```

---

## 🔹 SET

### Membuat dan Akses

```python
set1 = {1, 2, 3}            # No duplicates
len(set1)                   # Jumlah item
1 in set1                   # Membership
```

### Methods

```python
set1.add(4)                 # Tambah item
set1.remove(1)              # Hapus (error jika tidak ada)
set1.discard(1)             # Hapus (no error)
set1.pop()                  # Hapus random
set1.clear()                # Kosongkan
set1.copy()                 # Salin
```

### Set Operations

```python
set1 | set2                 # Union
set1 & set2                 # Intersection
set1 - set2                 # Difference
set1 ^ set2                 # Symmetric difference
```

---

## 🎯 FUNGSI

### Definisi

```python
def nama_fungsi():
    return nilai

def fungsi_parameter(a, b):
    return a + b

def fungsi_default(x=10):
    return x * 2

def fungsi_multiple(*args):
    for arg in args:
        print(arg)

def fungsi_kwargs(**kwargs):
    for key, value in kwargs.items():
        print(f"{key}: {value}")
```

### Pemanggilan

```python
nama_fungsi()               # Tanpa parameter
fungsi_parameter(1, 2)     # Dengan parameter
fungsi_default()            # Pakai default
fungsi_default(20)         # Override default
fungsi_multiple(1, 2, 3)   # Multiple args
fungsi_kwargs(nama="Ali", umur=20)  # Keyword args
```

---

## 🔤 STRING

### Methods

```python
str1.upper()                # UPPERCASE
str1.lower()                # lowercase
str1.capitalize()           # Capitalize
str1.strip()                # Hapus whitespace
str1.replace(old, new)      # Ganti karakter
str1.split()                # Pecah menjadi list
str1.join(list)             # Gabung list
str1.find(substring)        # Cari index
str1.startswith(prefix)    # Cek prefix
str1.endswith(suffix)       # Cek suffix
```

### Indexing & Slicing

```python
str1[0]                     # Karakter pertama
str1[-1]                    # Karakter terakhir
str1[1:4]                   # Substring
len(str1)                   # Panjang string
```

---

## 🔐 USEFUL FUNCTIONS

```python
len(x)                      # Panjang
max(x)                      # Nilai terbesar
min(x)                      # Nilai terkecil
sum(x)                      # Jumlah total
abs(x)                      # Nilai absolut
round(x)                    # Pembulatan
sorted(x)                   # Urutkan
reversed(x)                 # Balik urutan
enumerate(x)                # Index + value
zip(x, y)                   # Gabung sequence
range(start, stop, step)   # Urutan angka
type(x)                     # Tipe data
isinstance(x, type)         # Cek instance
```

---

## 📊 DATA STRUCTURE COMPARISON

| Operasi   | List | Tuple | Dict    | Set |
| --------- | ---- | ----- | ------- | --- |
| Indexed   | ✓    | ✓     | ✓ (key) | ✗   |
| Ordered   | ✓    | ✓     | ✓\*     | ✗   |
| Mutable   | ✓    | ✗     | ✓       | ✓   |
| Duplicate | ✓    | ✓     | ✗ (key) | ✗   |
| Syntax    | []   | ()    | {}      | {}  |

\*Python 3.7+ maintains insertion order

---

## 🎓 BEST PRACTICES

### Naming Convention (PEP 8)

```python
variable_name = 10          # lowercase with underscore
CONSTANT_VALUE = 100        # UPPERCASE
ClassName                   # PascalCase
def function_name():        # lowercase with underscore
    pass
```

### Comments

```python
# Single line comment

"""
Multi-line comment / docstring
Berguna untuk dokumentasi fungsi
"""

def fungsi():
    """Deskripsi fungsi"""
    pass
```

### Code Style

```python
# Good
if x > 5:
    print(x)

# Bad (no space)
if x>5:
    print(x)

# Multiline
panjang_variable_name = (
    nilai1 + nilai2 +
    nilai3 + nilai4
)
```

---

## 🚀 COMMON PATTERNS

### Check & Add to List

```python
if item not in list1:
    list1.append(item)
```

### Dictionary Iteration

```python
for key, value in dict1.items():
    print(f"{key}: {value}")
```

### List Filtering

```python
filtered = [x for x in list1 if condition(x)]
```

### Multiple Variable Assignment

```python
x, y = y, x                 # Swap
a, *middle, z = list1       # Unpack
```

### Try-Except (Basic)

```python
try:
    int("abc")
except ValueError:
    print("Invalid number")
```

---

## 🎯 DEBUGGING TIPS

```python
# Print debug
print(f"Debug: {variable}")

# Type check
print(type(variable))

# Value check
print(variable)

# List all
print(dir(object))

# Help
help(function)
```

---

## 📌 REMEMBER

1. **Indentation matters** - Python uses indentation for code blocks
2. **Type matters** - Wrong type can cause errors
3. **Names matter** - Use clear, descriptive names
4. **Comments matter** - Explain the "why", not the "what"
5. **Testing matters** - Test your code with various inputs
6. **Practice matters** - The only way to learn is by doing

---

## 📚 QUICK LINKS

- Python Docs: https://docs.python.org/3/
- W3Schools: https://www.w3schools.com/python/
- PEP 8: https://www.python.org/dev/peps/pep-0008/

---

**Last Updated:** Desember 2025
**Gunakan sebagai referensi cepat saat coding!**
