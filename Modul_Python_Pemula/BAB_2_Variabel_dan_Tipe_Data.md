# BAB 2: Variabel dan Tipe Data

## 2.1 Variabel

### Apa itu Variabel?

Variabel adalah "kotak" yang menyimpan nilai. Seperti tempat penyimpanan data dalam memori.

```python
# Membuat variabel
nama = "Budi"
umur = 20
tinggi = 175.5

# Mengakses variabel
print(nama)   # Output: Budi
print(umur)   # Output: 20
print(tinggi) # Output: 175.5
```

### Penamaan Variabel (Naming Convention)

**Aturan yang HARUS dipatuhi:**

- Mulai dengan huruf (a-z, A-Z) atau underscore (\_)
- Berisi huruf, angka, atau underscore
- Jangan mulai dengan angka
- Case-sensitive (`nama` ≠ `Nama`)

**Konvensi Python (PEP 8):**

```python
# ✓ BENAR
nama_mahasiswa = "Ali"
umur_sekarang = 20
_internal_var = "private"
KONSTANTA_PI = 3.14

# ✗ SALAH
2nama = "Ali"           # Dimulai dengan angka
nama-mahasiswa = "Ali"  # Menggunakan dash
nama mahasiswa = "Ali"  # Menggunakan spasi
```

### Multiple Assignment

```python
# Assign multiple variables sekaligus
x, y, z = 1, 2, 3
print(x)  # 1
print(y)  # 2
print(z)  # 3

# Assign nilai yang sama ke multiple variables
a = b = c = 10
print(a)  # 10
print(b)  # 10
print(c)  # 10
```

---

## 2.2 Tipe Data Dasar

### 2.2.1 Integer (int)

Bilangan bulat tanpa desimal:

```python
angka1 = 100
angka2 = -50
angka3 = 0

print(type(angka1))  # <class 'int'>

# Operasi
hasil = 10 + 20
print(hasil)  # 30
```

### 2.2.2 Float (float)

Bilangan dengan desimal:

```python
harga = 19.99
tinggi = 1.75
pi = 3.14159

print(type(harga))  # <class 'float'>

# Operasi
volume = 3.5 * 2.0
print(volume)  # 7.0
```

### 2.2.3 String (str)

Teks / urutan karakter:

```python
nama = "Alice"
kota = 'Jakarta'
alamat = """Jln. Merdeka
Jakarta Pusat"""

print(type(nama))  # <class 'str'>

# String bisa dibuat dengan single quote, double quote, atau triple quote
```

### 2.2.4 Boolean (bool)

Nilai kebenaran (True/False):

```python
is_student = True
is_passed = False

print(type(is_student))  # <class 'bool'>

# Boolean dari kondisi
x = 5
y = 3
hasil = x > y  # True
print(hasil)
```

---

## 2.3 Type Casting (Konversi Tipe Data)

### Konversi ke Integer:

```python
angka_string = "123"
angka_int = int(angka_string)
print(type(angka_int))  # <class 'int'>

float_num = 3.14
int_num = int(float_num)
print(int_num)  # 3 (desimal hilang)
```

### Konversi ke Float:

```python
angka_int = 5
angka_float = float(angka_int)
print(angka_float)  # 5.0

angka_string = "3.14"
angka_float = float(angka_string)
print(angka_float)  # 3.14
```

### Konversi ke String:

```python
angka = 42
string_angka = str(angka)
print(type(string_angka))  # <class 'str'>

bool_value = True
string_bool = str(bool_value)
print(string_bool)  # "True"
```

### Konversi ke Boolean:

```python
print(bool(1))        # True
print(bool(0))        # False
print(bool(""))       # False (string kosong)
print(bool("hello"))  # True
print(bool([]))       # False (list kosong)
print(bool([1, 2]))   # True
```

---

## 2.4 Operasi String

### String Concatenation (Penggabungan)

```python
nama_depan = "Muhammad"
nama_belakang = "Ali"

# Metode 1: Menggunakan +
nama_lengkap = nama_depan + " " + nama_belakang
print(nama_lengkap)  # Muhammad Ali

# Metode 2: String formatting
nama = "Budi"
umur = 20
kalimat = f"Nama saya {nama} dan saya berumur {umur} tahun"
print(kalimat)
```

### String Indexing (Pengaksesan Karakter)

```python
text = "PYTHON"
print(text[0])   # P
print(text[1])   # Y
print(text[-1])  # N (dari belakang)
print(text[-2])  # O

# String slicing
print(text[0:3])   # PYT
print(text[2:5])   # THO
print(text[::2])   # PTO (setiap 2 karakter)
```

### String Methods

```python
text = "Hello World"

# Mengubah case
print(text.upper())        # HELLO WORLD
print(text.lower())        # hello world
print(text.capitalize())   # Hello world

# Menghapus whitespace
text2 = "  hello  "
print(text2.strip())       # "hello"

# Mengganti karakter
print(text.replace("World", "Python"))  # Hello Python

# Memecah string
words = text.split(" ")    # ["Hello", "World"]

# Panjang string
print(len(text))           # 11
```

---

## 2.5 Melihat Tipe Data

```python
# Gunakan fungsi type()
x = 10
print(type(x))  # <class 'int'>

y = "hello"
print(type(y))  # <class 'str'>

z = True
print(type(z))  # <class 'bool'>
```

---

## 📝 Latihan Praktis BAB 2

### Latihan 1: Variabel dan Input

**Tugas:** Buat program yang:

1. Menyimpan nama Anda dalam variabel
2. Menyimpan umur Anda dalam variabel
3. Mencetak kedua informasi tersebut

```python
# Ketik kode Anda di sini
```

### Latihan 2: Konversi Tipe

**Tugas:** Konversi string "25" menjadi integer, tambahkan 5, lalu cetak hasilnya

### Latihan 3: String Operation

**Tugas:**

1. Buat 2 string untuk nama depan dan belakang
2. Gabungkan keduanya
3. Ubah menjadi uppercase
4. Cetak hasilnya

**Solusi:** Lihat file `solusi_bab2.py`

---

## 🔑 Poin Penting BAB 2

✓ Variabel menyimpan nilai dalam memori
✓ Tipe data dasar: int, float, str, bool
✓ Type casting mengkonversi antar tipe
✓ String memiliki banyak method berguna
✓ `type()` melihat tipe data suatu variabel

---

## 📚 Referensi:

- https://www.w3schools.com/python/python_variables.asp
- https://www.w3schools.com/python/python_datatypes.asp
- https://www.w3schools.com/python/python_strings.asp
