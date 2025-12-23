# BAB 3: Operator dan Ekspresi

## 3.1 Operator Aritmatika

Operator untuk operasi matematika:

```python
x = 10
y = 3

# Penjumlahan
print(x + y)   # 13

# Pengurangan
print(x - y)   # 7

# Perkalian
print(x * y)   # 30

# Pembagian (hasil float)
print(x / y)   # 3.3333...

# Pembagian bulat (floor division)
print(x // y)  # 3

# Modulo (sisa pembagian)
print(x % y)   # 1

# Pangkat (exponentiation)
print(x ** 2)  # 100
```

### Prioritas Operator (Order of Operations)

Dalam Python, urutan perhitungan mengikuti aturan PEMDAS:

```python
hasil = 10 + 5 * 2   # Perkalian dulu: 10 + 10 = 20
print(hasil)

# Gunakan kurung untuk mengontrol urutan
hasil2 = (10 + 5) * 2  # Penjumlahan dulu: 15 * 2 = 30
print(hasil2)
```

---

## 3.2 Operator Perbandingan (Comparison)

Operator untuk membandingkan dua nilai. Hasilnya boolean (True/False):

```python
x = 10
y = 20

# Sama dengan
print(x == y)   # False

# Tidak sama dengan
print(x != y)   # True

# Lebih besar dari
print(x > y)    # False

# Lebih kecil dari
print(x < y)    # True

# Lebih besar atau sama dengan
print(x >= y)   # False

# Lebih kecil atau sama dengan
print(x <= y)   # True
```

**Tabel Operator Perbandingan:**
| Operator | Makna | Contoh |
|----------|-------|--------|
| == | Sama dengan | 5 == 5 → True |
| != | Tidak sama dengan | 5 != 3 → True |
| > | Lebih besar dari | 10 > 5 → True |
| < | Lebih kecil dari | 5 < 10 → True |
| >= | >= | 5 >= 5 → True |
| <= | <= | 5 <= 10 → True |

---

## 3.3 Operator Logika

Operator untuk kombinasi kondisi:

### AND (dan)

```python
x = 5
y = 10

# AND - kedua kondisi harus TRUE
print(x > 0 and y > 0)      # True
print(x > 10 and y > 0)     # False (x tidak > 10)
print(x < 0 and y > 0)      # False (x < 0)

# Tabel kebenaran AND
print(True and True)   # True
print(True and False)  # False
print(False and True)  # False
print(False and False) # False
```

### OR (atau)

```python
x = 5
y = 10

# OR - minimal satu kondisi harus TRUE
print(x > 10 or y > 0)      # True (y > 0 benar)
print(x > 10 or y < 0)      # False (keduanya salah)
print(x > 0 or y > 0)       # True (kedua benar)

# Tabel kebenaran OR
print(True or True)   # True
print(True or False)  # True
print(False or True)  # True
print(False or False) # False
```

### NOT (bukan)

```python
# NOT - membalikkan nilai kebenaran
print(not True)   # False
print(not False)  # True

x = 10
print(not x > 5)  # False (karena x > 5 adalah True)
print(not x < 5)  # True (karena x < 5 adalah False)
```

### Kombinasi Operator Logika

```python
x = 5
y = 10
z = 3

# Kombinasi AND dan OR
print((x > 0 and y > 0) or z < 0)  # True
print(x > 0 and (y > 20 or z > 0)) # True
```

---

## 3.4 Operator Assignment (Penugasan)

Operator untuk memberikan nilai kepada variabel:

```python
# Assignment dasar
x = 10

# +=  (tambah lalu assign)
x += 5   # x = x + 5  → x = 15

# -=  (kurang lalu assign)
x -= 3   # x = x - 3  → x = 12

# *=  (kali lalu assign)
x *= 2   # x = x * 2  → x = 24

# /=  (bagi lalu assign)
x /= 4   # x = x / 4  → x = 6.0

# //= (bagi bulat lalu assign)
x = 17
x //= 5  # x = x // 5 → x = 3

# %=  (modulo lalu assign)
x = 17
x %= 5   # x = x % 5  → x = 2

# **= (pangkat lalu assign)
x = 2
x **= 3  # x = x ** 3 → x = 8
```

---

## 3.5 Operator Identitas (is / is not)

Untuk memeriksa apakah variabel merujuk object yang sama:

```python
x = 5
y = 5
z = x

print(x is y)      # True (nilai sama, object ID sama)
print(x is not z)  # False (x dan z object yang sama)

# Dengan list (akan berbeda)
list1 = [1, 2, 3]
list2 = [1, 2, 3]

print(list1 is list2)  # False (object berbeda)
print(list1 == list2)  # True (isi sama)
```

---

## 3.6 Operator Membership (in / not in)

Untuk memeriksa ada atau tidaknya nilai dalam sequence:

```python
# String
text = "Hello World"
print("H" in text)        # True
print("h" in text)        # False (case-sensitive)
print("xyz" not in text)  # True

# List
numbers = [1, 2, 3, 4, 5]
print(3 in numbers)       # True
print(10 in numbers)      # False
print(10 not in numbers)  # True
```

---

## 📝 Latihan Praktis BAB 3

### Latihan 1: Operator Aritmatika

**Tugas:** Buatlah program yang:

1. Menerima 2 angka dari user
2. Hitung hasil penjumlahan, pengurangan, perkalian, pembagian
3. Cetak semua hasil

```python
# Ketik kode Anda di sini
```

### Latihan 2: Perbandingan

**Tugas:** Buatlah program yang membandingkan 2 angka dan cetak:

- Apakah sama?
- Mana yang lebih besar?
- Apakah keduanya positif?

### Latihan 3: Logika

**Tugas:** Buatlah program yang mengecek:

1. Apakah nilai x dalam range 0-100? (gunakan AND)
2. Apakah nilai y lebih besar dari 50 ATAU lebih kecil dari -50?
3. Apakah nilai z TIDAK negatif?

**Solusi:** Lihat file `solusi_bab3.py`

---

## 🔑 Poin Penting BAB 3

✓ Operator aritmatika: +, -, _, /, //, %, \*\*
✓ Operator perbandingan menghasilkan boolean
✓ Operator logika: and, or, not
✓ Operator assignment: =, +=, -=, _=, /=, dll
✓ Operator membership: in, not in
✓ Perhatikan prioritas operator dalam ekspresi kompleks

---

## 📚 Referensi:

- https://www.w3schools.com/python/python_operators.asp
- https://www.w3schools.com/python/python_math.asp
