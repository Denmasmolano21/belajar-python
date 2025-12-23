# BAB 7: List (Array)

## 7.1 Membuat dan Akses List

### Apa itu List?

List adalah collection yang:

- **Ordered** - urutan terjaga
- **Changeable** - bisa diubah
- **Allow duplicates** - bisa ada nilai sama

```python
# Membuat list
buah = ["apel", "jeruk", "mangga"]
angka = [1, 2, 3, 4, 5]
campuran = ["Ali", 20, 3.5, True]
list_kosong = []

print(buah)      # ['apel', 'jeruk', 'mangga']
print(type(buah))  # <class 'list'>
```

### Akses Elemen

```python
# Index positif (dari awal)
buah = ["apel", "jeruk", "mangga", "pisang"]
print(buah[0])    # apel
print(buah[1])    # jeruk
print(buah[3])    # pisang

# Index negatif (dari akhir)
print(buah[-1])   # pisang
print(buah[-2])   # mangga
print(buah[-4])   # apel

# Error jika index diluar range
try:
    print(buah[10])  # IndexError
except IndexError:
    print("Index diluar range")
```

### Panjang List

```python
buah = ["apel", "jeruk", "mangga"]
print(len(buah))  # 3

if len(buah) > 0:
    print("List tidak kosong")

# Iterasi dengan len dan range
for i in range(len(buah)):
    print(f"{i}: {buah[i]}")
```

### List Slicing

```python
angka = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

# [start:end] - end tidak termasuk
print(angka[2:5])      # [2, 3, 4]
print(angka[0:3])      # [0, 1, 2]

# [:end] - dari awal
print(angka[:3])       # [0, 1, 2]

# [start:] - sampai akhir
print(angka[5:])       # [5, 6, 7, 8, 9]

# [start:end:step] - dengan step
print(angka[::2])      # [0, 2, 4, 6, 8]
print(angka[1::2])     # [1, 3, 5, 7, 9]
print(angka[::-1])     # [9, 8, 7, 6, 5, 4, 3, 2, 1, 0] (reverse)

# Negative indices
print(angka[-3:])      # [7, 8, 9]
print(angka[:-2])      # [0, 1, 2, 3, 4, 5, 6, 7]
```

---

## 7.2 Mengubah List

### Assign Ulang Elemen

```python
buah = ["apel", "jeruk", "mangga"]

# Ubah satu elemen
buah[0] = "pisang"
print(buah)  # ['pisang', 'jeruk', 'mangga']

# Ubah multiple elemen
buah[1:3] = ["nanas", "pepaya"]
print(buah)  # ['pisang', 'nanas', 'pepaya']
```

### Menghapus Elemen

```python
buah = ["apel", "jeruk", "mangga", "pisang"]

# del - menghapus berdasarkan index
del buah[1]
print(buah)  # ['apel', 'mangga', 'pisang']

# Menghapus multiple dengan slicing
buah = ["apel", "jeruk", "mangga", "pisang"]
del buah[1:3]
print(buah)  # ['apel', 'pisang']
```

---

## 7.3 List Methods

### append() - Tambah di Akhir

```python
buah = ["apel", "jeruk"]
buah.append("mangga")
print(buah)  # ['apel', 'jeruk', 'mangga']

# append() menambah 1 item
buah.append(["pisang", "nanas"])
print(buah)  # ['apel', 'jeruk', 'mangga', ['pisang', 'nanas']]
```

### extend() - Gabung List

```python
buah = ["apel", "jeruk"]
lebih_buah = ["mangga", "pisang"]

buah.extend(lebih_buah)
print(buah)  # ['apel', 'jeruk', 'mangga', 'pisang']

# Berbeda dengan append()
buah2 = ["apel", "jeruk"]
buah2.append(lebih_buah)
print(buah2)  # ['apel', 'jeruk', ['mangga', 'pisang']]
```

### insert() - Sisipkan di Posisi

```python
buah = ["apel", "jeruk", "mangga"]

# insert(index, item)
buah.insert(1, "pisang")
print(buah)  # ['apel', 'pisang', 'jeruk', 'mangga']

buah.insert(0, "nanas")
print(buah)  # ['nanas', 'apel', 'pisang', 'jeruk', 'mangga']
```

### remove() - Hapus Nilai Pertama

```python
buah = ["apel", "jeruk", "mangga", "jeruk"]

buah.remove("jeruk")  # Hapus "jeruk" yang pertama
print(buah)  # ['apel', 'mangga', 'jeruk']

# Akan error jika item tidak ada
buah.remove("pisang")  # ValueError: list.remove(x): x not in list
```

### pop() - Hapus dan Return Elemen

```python
buah = ["apel", "jeruk", "mangga"]

item = buah.pop()      # Hapus elemen terakhir
print(item)            # mangga
print(buah)            # ['apel', 'jeruk']

item = buah.pop(0)     # Hapus elemen index 0
print(item)            # apel
print(buah)            # ['jeruk']
```

### clear() - Kosongkan List

```python
buah = ["apel", "jeruk", "mangga"]
buah.clear()
print(buah)  # []
```

### sort() - Urutkan List

```python
# Urutkan ascending (default)
angka = [3, 1, 4, 1, 5, 9]
angka.sort()
print(angka)  # [1, 1, 3, 4, 5, 9]

# Urutkan descending
angka.sort(reverse=True)
print(angka)  # [9, 5, 4, 3, 1, 1]

# String
buah = ["mangga", "apel", "jeruk"]
buah.sort()
print(buah)  # ['apel', 'jeruk', 'mangga']

# Case sensitive
words = ["Apel", "apel", "APEL"]
words.sort()
print(words)  # ['APEL', 'Apel', 'apel']
```

### reverse() - Balik Urutan

```python
buah = ["apel", "jeruk", "mangga"]
buah.reverse()
print(buah)  # ['mangga', 'jeruk', 'apel']

angka = [1, 2, 3, 4, 5]
angka.reverse()
print(angka)  # [5, 4, 3, 2, 1]
```

### index() - Cari Index Item

```python
buah = ["apel", "jeruk", "mangga"]

i = buah.index("jeruk")
print(i)  # 1

# Akan error jika item tidak ada
i = buah.index("pisang")  # ValueError
```

### count() - Hitung Jumlah Item

```python
buah = ["apel", "jeruk", "mangga", "jeruk", "apel", "apel"]

print(buah.count("apel"))   # 3
print(buah.count("jeruk"))  # 2
print(buah.count("pisang")) # 0
```

### copy() - Salin List

```python
buah_asli = ["apel", "jeruk", "mangga"]
buah_copy = buah_asli.copy()

buah_copy[0] = "pisang"
print(buah_asli)  # ['apel', 'jeruk', 'mangga'] - tidak berubah
print(buah_copy)  # ['pisang', 'jeruk', 'mangga']

# Tanpa copy, mereferensi object yang sama
buah_ref = buah_asli
buah_ref[0] = "pisang"
print(buah_asli)  # ['pisang', 'jeruk', 'mangga'] - berubah!
```

---

## 7.4 Iterasi List

```python
buah = ["apel", "jeruk", "mangga"]

# For loop
for item in buah:
    print(item)

# With index
for i in range(len(buah)):
    print(f"{i}: {buah[i]}")

# enumerate() - mendapat index dan value
for index, value in enumerate(buah):
    print(f"{index}: {value}")
```

---

## 7.5 List Comprehension

Cara singkat membuat list:

```python
# Membuat list angka 1-5
angka = [i for i in range(1, 6)]
print(angka)  # [1, 2, 3, 4, 5]

# Dengan operasi
kuadrat = [i**2 for i in range(1, 6)]
print(kuadrat)  # [1, 4, 9, 16, 25]

# Dengan kondisi
genap = [i for i in range(1, 11) if i % 2 == 0]
print(genap)  # [2, 4, 6, 8, 10]

# String
huruf = [char for char in "HELLO"]
print(huruf)  # ['H', 'E', 'L', 'L', 'O']
```

---

## 📝 Latihan Praktis BAB 7

### Latihan 1: Operasi List Dasar

**Tugas:**

1. Buat list nilai mahasiswa
2. Tambahkan nilai baru
3. Urutkan dan cetak

### Latihan 2: Filter dan Sort

**Tugas:**

1. Buat list angka random
2. Filter hanya angka genap menggunakan list comprehension
3. Urutkan descending

### Latihan 3: Program Manajemen List

**Tugas:** Program yang bisa:

1. Input nama teman
2. Lihat daftar teman
3. Hapus teman
4. Urutkan alfabetis

**Solusi:** Lihat file `solusi_bab7.py`

---

## 🔑 Poin Penting BAB 7

✓ List adalah ordered, changeable collection
✓ Index: positif (awal) dan negatif (akhir)
✓ Slicing untuk mengambil bagian list
✓ Methods penting: append, extend, insert, remove, pop, sort
✓ List comprehension untuk membuat list singkat
✓ for loop untuk iterasi

---

## 📚 Referensi:

- https://www.w3schools.com/python/python_lists.asp
- https://docs.python.org/3/tutorial/datastructures.html#more-on-lists
