# BAB 10: Tuple dan Set

## 10.1 Tuple

### Apa itu Tuple?

Tuple adalah collection yang:

- **Ordered** - urutan terjaga
- **Immutable** - tidak bisa diubah (tidak bisa add, remove, change)
- **Allow duplicates** - bisa ada nilai sama

```python
# Membuat tuple
buah = ("apel", "jeruk", "mangga")
print(buah)  # ('apel', 'jeruk', 'mangga')
print(type(buah))  # <class 'tuple'>

# Single item tuple (perlu koma)
single = ("apel",)
print(type(single))  # <class 'tuple'>

# Tanpa koma akan menjadi string
single_wrong = ("apel")
print(type(single_wrong))  # <class 'str'>

# Empty tuple
kosong = ()

# Dengan tuple()
data = tuple([1, 2, 3])
print(data)  # (1, 2, 3)
```

### Akses Tuple

```python
buah = ("apel", "jeruk", "mangga", "pisang")

# Index positif
print(buah[0])   # apel
print(buah[2])   # mangga

# Index negatif
print(buah[-1])  # pisang

# Slicing
print(buah[1:3])   # ('jeruk', 'mangga')
print(buah[:2])    # ('apel', 'jeruk')
print(buah[::2])   # ('apel', 'mangga')

# Panjang
print(len(buah))  # 4
```

### Tuple tidak bisa diubah

```python
buah = ("apel", "jeruk", "mangga")

# Tidak bisa assign
buah[0] = "pisang"  # TypeError: 'tuple' object does not support item assignment

# Tidak bisa append
buah.append("pisang")  # AttributeError: 'tuple' object has no attribute 'append'

# Tidak bisa delete
del buah[0]  # TypeError: 'tuple' object doesn't support item deletion
```

### Tuple Methods

```python
buah = ("apel", "jeruk", "mangga", "jeruk")

# count() - hitung jumlah item
print(buah.count("jeruk"))  # 2
print(buah.count("apel"))   # 1

# index() - cari index item
print(buah.index("jeruk"))  # 1 (yang pertama)
print(buah.index("mangga"))  # 2
```

### Unpacking Tuple

```python
# Assign multiple variabel dari tuple
buah = ("apel", "jeruk", "mangga")
x, y, z = buah
print(x)  # apel
print(y)  # jeruk
print(z)  # mangga

# Dengan *
data = (1, 2, 3, 4, 5)
a, *middle, z = data
print(a)       # 1
print(middle)  # [2, 3, 4]
print(z)       # 5

# Swap variabel
x = 5
y = 10
x, y = y, x
print(x, y)  # 10 5
```

### Loop Tuple

```python
buah = ("apel", "jeruk", "mangga")

# For loop
for item in buah:
    print(item)

# With index
for i in range(len(buah)):
    print(f"{i}: {buah[i]}")

# enumerate
for index, value in enumerate(buah):
    print(f"{index}: {value}")
```

---

## 10.2 Set

### Apa itu Set?

Set adalah collection yang:

- **Unordered** - urutan tidak terjaga
- **Unchangeable** - tidak bisa ubah item (tapi bisa add/remove)
- **Unique** - tidak ada duplikat (otomatis dihapus)
- **Unindexed** - tidak punya index

```python
# Membuat set
warna = {"merah", "hijau", "biru"}
print(warna)  # {'hijau', 'merah', 'biru'} (urutan random)
print(type(warna))  # <class 'set'>

# Dengan duplikat - duplikat otomatis dihapus
warna = {"merah", "hijau", "biru", "merah", "hijau"}
print(warna)  # {'hijau', 'merah', 'biru'}

# Empty set (harus pakai set())
kosong = set()

# Dengan set()
data = set([1, 2, 3, 2, 1])
print(data)  # {1, 2, 3}
```

### Akses Set

```python
warna = {"merah", "hijau", "biru"}

# Tidak bisa akses dengan index (unindexed)
print(warna[0])  # TypeError: 'set' object is not subscriptable

# Cek membership dengan in
print("merah" in warna)   # True
print("kuning" in warna)  # False

# Panjang
print(len(warna))  # 3

# Loop
for item in warna:
    print(item)
```

### Set Methods

```python
# add() - tambah item
warna = {"merah", "hijau"}
warna.add("biru")
print(warna)  # {'hijau', 'merah', 'biru'}

# remove() - hapus item (error jika tidak ada)
warna.remove("merah")
print(warna)  # {'hijau', 'biru'}

warna.remove("kuning")  # KeyError: 'kuning'

# discard() - hapus item (tidak error jika tidak ada)
warna = {"merah", "hijau", "biru"}
warna.discard("kuning")  # Tidak error
print(warna)  # {'hijau', 'merah', 'biru'}

# pop() - hapus dan return item random
warna = {"merah", "hijau", "biru"}
item = warna.pop()
print(item)  # Item random
print(warna)  # Berkurang 1 item

# clear() - kosongkan set
warna.clear()
print(warna)  # set()

# copy() - salin set
warna1 = {"merah", "hijau"}
warna2 = warna1.copy()
warna2.add("biru")
print(warna1)  # {'merah', 'hijau'}
print(warna2)  # {'merah', 'hijau', 'biru'}
```

### Set Operations (Operasi Matematika Set)

```python
# Union (gabungan)
set1 = {"a", "b", "c"}
set2 = {"c", "d", "e"}
union = set1 | set2
print(union)  # {'a', 'b', 'c', 'd', 'e'}

# Intersection (irisan)
intersection = set1 & set2
print(intersection)  # {'c'}

# Difference (selisih)
difference = set1 - set2
print(difference)  # {'a', 'b'}

# Symmetric Difference (XOR)
sym_diff = set1 ^ set2
print(sym_diff)  # {'a', 'b', 'd', 'e'}

# Methods equivalent
print(set1.union(set2))            # {'a', 'b', 'c', 'd', 'e'}
print(set1.intersection(set2))     # {'c'}
print(set1.difference(set2))       # {'a', 'b'}
print(set1.symmetric_difference(set2))  # {'a', 'b', 'd', 'e'}

# Update set dengan union
set1.update(set2)
print(set1)  # {'a', 'b', 'c', 'd', 'e'}
```

### Subset dan Superset

```python
set1 = {1, 2, 3}
set2 = {1, 2}
set3 = {1, 2, 3, 4}

# Subset - apakah set2 bagian dari set1?
print(set2.issubset(set1))   # True
print(set1.issubset(set3))   # True

# Superset - apakah set1 mengandung set2?
print(set1.issuperset(set2)) # True
print(set3.issuperset(set1)) # True

# Disjoint - apakah tidak ada irisan?
print(set1.isdisjoint(set2))  # False (ada irisan)
print({4, 5}.isdisjoint(set1))  # True (tidak ada irisan)
```

---

## 10.3 Tuple vs List vs Set

| Karakteristik | Tuple | List | Set |
| ------------- | ----- | ---- | --- |
| Ordered       | ✓     | ✓    | ✗   |
| Mutable       | ✗     | ✓    | ✓   |
| Indexed       | ✓     | ✓    | ✗   |
| Duplikat      | ✓     | ✓    | ✗   |
| Syntax        | ()    | []   | {}  |

```python
# Tuple - immutable, ordered
t = (1, 2, 3)
t[0] = 10  # Error!

# List - mutable, ordered
l = [1, 2, 3]
l[0] = 10  # OK: [10, 2, 3]

# Set - mutable, unordered, unique
s = {1, 2, 3}
s.add(4)   # OK: {1, 2, 3, 4}
s.add(2)   # OK (duplikat diabaikan): {1, 2, 3, 4}
s[0]       # Error! (tidak indexed)
```

---

## 10.4 Contoh Program Lengkap

### Program 1: Analisis Nilai

```python
def analisis_nilai(nilai_list):
    """Analisis nilai siswa"""
    nilai_set = set(nilai_list)  # Hilangkan duplikat

    print(f"Semua nilai: {sorted(nilai_set)}")
    print(f"Nilai tertinggi: {max(nilai_set)}")
    print(f"Nilai terendah: {min(nilai_set)}")
    print(f"Rata-rata: {sum(nilai_set) / len(nilai_set):.1f}")
    print(f"Jumlah nilai unik: {len(nilai_set)}")

nilai = [85, 90, 85, 88, 92, 85, 88, 90]
analisis_nilai(nilai)
```

### Program 2: Anggota Klub

```python
# Anggota klub olahraga
klub_bola = {"Ali", "Budi", "Citra", "Doni"}
klub_basket = {"Citra", "Edi", "Fitri", "Doni"}
klub_tenis = {"Ali", "Budi", "Fitri"}

# Anggota semua klub (union)
semua_anggota = klub_bola | klub_basket | klub_tenis
print(f"Semua anggota: {semua_anggota}")

# Anggota di klub bola DAN basket
bersama = klub_bola & klub_basket
print(f"Anggota bola dan basket: {bersama}")

# Anggota hanya di bola
hanya_bola = klub_bola - klub_basket - klub_tenis
print(f"Hanya di bola: {hanya_bola}")

# Anggota basket saja (tidak di bola)
hanya_basket = klub_basket - klub_bola
print(f"Hanya di basket: {hanya_basket}")
```

### Program 3: Koordinat Unique

```python
def tampilkan_koordinat_unik(koordinat_list):
    """Tampilkan koordinat unik dari list"""
    koordinat_set = set(koordinat_list)

    print(f"Total koordinat input: {len(koordinat_list)}")
    print(f"Koordinat unik: {len(koordinat_set)}")
    print(f"Koordinat yang duplikat: {len(koordinat_list) - len(koordinat_set)}")
    print(f"Daftar unik: {sorted(koordinat_set)}")

# Data koordinat dengan duplikat
koordinat = [
    (0, 0), (1, 1), (0, 0),
    (2, 2), (1, 1), (3, 3),
    (0, 0), (2, 2)
]

tampilkan_koordinat_unik(koordinat)
```

---

## 📝 Latihan Praktis BAB 10

### Latihan 1: Tuple Koordinat

**Tugas:**

1. Buat tuple dengan koordinat (x, y, z)
2. Unpack ke 3 variabel
3. Hitung jarak dari origin menggunakan formula

### Latihan 2: Set Operasi

**Tugas:**

1. Buat 2 set dari input user
2. Hitung union, intersection, difference
3. Cetak hasilnya

### Latihan 3: Analisis Data

**Tugas:** Program yang:

1. Input list angka dengan duplikat
2. Konversi ke set untuk lihat unik
3. Hitung statistik (min, max, avg)
4. Tampilkan dalam format rapi

**Solusi:** Lihat file `solusi_bab10.py`

---

## 🔑 Poin Penting BAB 10

✓ Tuple adalah immutable sequence
✓ Set adalah unordered collection tanpa duplikat
✓ Tuple untuk data yang tidak boleh berubah
✓ Set berguna untuk operasi matematika dan unique values
✓ Set operations: union, intersection, difference
✓ Tuple unpacking untuk assign multiple variabel

---

## 📚 Referensi:

- https://www.w3schools.com/python/python_tuples.asp
- https://www.w3schools.com/python/python_sets.asp
- https://docs.python.org/3/tutorial/datastructures.html
