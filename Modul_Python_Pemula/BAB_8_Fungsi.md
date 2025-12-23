# BAB 8: Fungsi (Functions)

## 8.1 Mendefinisikan Fungsi

### Apa itu Fungsi?

Fungsi adalah blok kode yang dapat digunakan kembali (reusable). Seperti "mesin kecil" yang menjalankan tugas tertentu.

```python
# Sintaks dasar
def nama_fungsi():
    # kode yang akan dijalankan
    pass

# Contoh
def sapa():
    print("Halo, selamat datang!")

# Panggil fungsi
sapa()
# Output: Halo, selamat datang!

# Bisa dipanggil berkali-kali
sapa()
sapa()
```

---

## 8.2 Parameter dan Argumen

### Parameter: Variabel dalam Definisi

```python
# Fungsi dengan parameter
def sapa(nama):
    print(f"Halo, {nama}!")

# Panggil dengan argumen
sapa("Ali")      # Output: Halo, Ali!
sapa("Budi")     # Output: Halo, Budi!

# Lebih dari satu parameter
def tambah(a, b):
    print(f"{a} + {b} = {a + b}")

tambah(5, 3)     # Output: 5 + 3 = 8
```

### Default Parameter

```python
# Parameter dengan nilai default
def sapa(nama="Teman"):
    print(f"Halo, {nama}!")

sapa()           # Output: Halo, Teman! (pakai default)
sapa("Ani")      # Output: Halo, Ani! (pakai argumen)

# Multiple default
def info(nama="?", umur=0, kota="?"):
    print(f"{nama}, {umur} tahun, dari {kota}")

info()                            # Pakai semua default
info("Ali")                       # Nama custom, umur dan kota default
info("Budi", 25)                 # Nama dan umur custom
info("Citra", 22, "Jakarta")     # Semua custom
```

### Arbitrary Arguments (\*args)

```python
# *args untuk unlimited positional arguments
def jumlahkan(*angka):
    total = 0
    for num in angka:
        total += num
    return total

print(jumlahkan(1, 2, 3))        # 6
print(jumlahkan(1, 2, 3, 4, 5))  # 15
print(jumlahkan(10, 20))         # 30

# Kombinasi parameter dan *args
def cetak_info(nama, *hobi):
    print(f"Nama: {nama}")
    print(f"Hobi: {', '.join(hobi)}")

cetak_info("Ali", "coding", "gaming", "membaca")
# Output:
# Nama: Ali
# Hobi: coding, gaming, membaca
```

### Keyword Arguments (\*\*kwargs)

```python
# **kwargs untuk keyword arguments
def profil(**info):
    for key, value in info.items():
        print(f"{key}: {value}")

profil(nama="Ali", umur=20, kota="Jakarta", universitas="ITB")
# Output:
# nama: Ali
# umur: 20
# kota: Jakarta
# universitas: ITB
```

---

## 8.3 Return Value

Fungsi bisa mengembalikan hasil dengan `return`:

```python
# Fungsi dengan return
def tambah(a, b):
    return a + b

hasil = tambah(5, 3)
print(hasil)  # 8

# Multiple return
def operasi(a, b):
    penjumlahan = a + b
    pengurangan = a - b
    perkalian = a * b
    return penjumlahan, pengurangan, perkalian

hasil1, hasil2, hasil3 = operasi(10, 5)
print(hasil1, hasil2, hasil3)  # 15, 5, 50

# Return dapat diletakkan di mana saja
def cek_angka(n):
    if n > 0:
        return "Positif"
    elif n < 0:
        return "Negatif"
    else:
        return "Nol"

print(cek_angka(10))   # Positif
print(cek_angka(-5))   # Negatif
print(cek_angka(0))    # Nol
```

---

## 8.4 Scope Variabel

### Local vs Global Scope

```python
# Global scope - bisa diakses di mana saja
nama_global = "Ali"

def fungsi():
    # Local scope - hanya bisa diakses dalam fungsi
    nama_lokal = "Budi"
    print(nama_global)  # Bisa akses global
    print(nama_lokal)   # Bisa akses lokal

fungsi()
print(nama_global)      # Bisa akses global
print(nama_lokal)       # Error! nama_lokal tidak ada di scope ini
```

### Mengubah Global Variable

```python
counter = 0

def tambah_counter():
    global counter  # Deklarasi untuk mengubah global variable
    counter += 1

print(counter)       # 0
tambah_counter()
print(counter)       # 1
tambah_counter()
print(counter)       # 2

# Tanpa global, membuat local variable
counter = 0
def salah():
    counter += 1  # UnboundLocalError - counter lokal tidak terdefinisi

salah()  # Error!
```

---

## 8.5 Contoh Program Lengkap

### Program 1: Kalkulator dengan Fungsi

```python
def tambah(a, b):
    return a + b

def kurang(a, b):
    return a - b

def kali(a, b):
    return a * b

def bagi(a, b):
    if b == 0:
        return "Tidak bisa bagi dengan 0"
    return a / b

print("=== KALKULATOR ===")
a = float(input("Angka pertama: "))
b = float(input("Angka kedua: "))
op = input("Operator (+, -, *, /): ")

if op == "+":
    print(f"Hasil: {tambah(a, b)}")
elif op == "-":
    print(f"Hasil: {kurang(a, b)}")
elif op == "*":
    print(f"Hasil: {kali(a, b)}")
elif op == "/":
    print(f"Hasil: {bagi(a, b)}")
else:
    print("Operator tidak valid")
```

### Program 2: Program Grade dengan Fungsi

```python
def hitung_nilai_akhir(nilai_kehadiran, nilai_tugas, nilai_ujian):
    """
    Hitung nilai akhir dengan bobot:
    - Kehadiran: 10%
    - Tugas: 30%
    - Ujian: 60%
    """
    return (nilai_kehadiran * 0.1 +
            nilai_tugas * 0.3 +
            nilai_ujian * 0.6)

def tentukan_grade(nilai):
    if nilai >= 85:
        return "A"
    elif nilai >= 75:
        return "B"
    elif nilai >= 65:
        return "C"
    elif nilai >= 55:
        return "D"
    else:
        return "E"

# Program utama
nama = input("Nama mahasiswa: ")
kehadiran = int(input("Nilai kehadiran (0-100): "))
tugas = int(input("Nilai tugas (0-100): "))
ujian = int(input("Nilai ujian (0-100): "))

nilai_akhir = hitung_nilai_akhir(kehadiran, tugas, ujian)
grade = tentukan_grade(nilai_akhir)

print(f"\n--- HASIL ---")
print(f"Nama: {nama}")
print(f"Nilai Akhir: {nilai_akhir:.2f}")
print(f"Grade: {grade}")
```

### Program 3: Validasi Input dengan Fungsi

```python
def adalah_angka(text):
    """Cek apakah text adalah angka"""
    try:
        float(text)
        return True
    except ValueError:
        return False

def input_angka(prompt):
    """Input dengan validasi angka"""
    while True:
        nilai = input(prompt)
        if adalah_angka(nilai):
            return float(nilai)
        else:
            print("Harus angka! Coba lagi.")

def keliling_lingkaran(r):
    """Hitung keliling lingkaran"""
    return 2 * 3.14 * r

def luas_lingkaran(r):
    """Hitung luas lingkaran"""
    return 3.14 * r ** 2

# Program
print("=== KALKULATOR LINGKARAN ===")
radius = input_angka("Radius: ")

print(f"Keliling: {keliling_lingkaran(radius):.2f}")
print(f"Luas: {luas_lingkaran(radius):.2f}")
```

### Program 4: Game Tebak Angka

```python
import random

def mainkan_tebak_angka():
    """Main game tebak angka"""
    angka_rahasia = random.randint(1, 100)
    percobaan = 0
    tebakan = None

    print("=== TEBAK ANGKA ===")
    print("Saya memikirkan angka 1-100")

    while tebakan != angka_rahasia:
        tebakan = int(input("Tebakan Anda: "))
        percobaan += 1

        if tebakan < angka_rahasia:
            print("Terlalu rendah! Coba lagi.")
        elif tebakan > angka_rahasia:
            print("Terlalu tinggi! Coba lagi.")
        else:
            print(f"\n🎉 Benar! Angkanya {angka_rahasia}")
            print(f"Anda membutuhkan {percobaan} percobaan")

# Panggil game
mainkan_tebak_angka()

# Main lagi?
ulang = input("Main lagi? (y/n): ")
if ulang.lower() == 'y':
    mainkan_tebak_angka()
```

---

## 8.6 Docstring

Dokumentasi fungsi:

```python
def hitung_luas_persegi(sisi):
    """
    Hitung luas persegi.

    Args:
        sisi: panjang sisi persegi

    Returns:
        Luas persegi (sisi * sisi)
    """
    return sisi * sisi

# Akses docstring
print(hitung_luas_persegi.__doc__)
help(hitung_luas_persegi)
```

---

## 📝 Latihan Praktis BAB 8

### Latihan 1: Fungsi Dasar

**Tugas:** Buat fungsi yang:

1. Menerima 2 parameter (panjang dan lebar)
2. Hitung dan return luas persegi panjang
3. Panggil fungsi dan cetak hasilnya

### Latihan 2: Fungsi dengan Default Parameter

**Tugas:** Buat fungsi yang:

1. Menerima nama (required) dan sapaan (default "Halo")
2. Return hasil kombinasi
3. Panggil dengan dan tanpa parameter default

### Latihan 3: Program Converter

**Tugas:** Buat program dengan fungsi:

1. `celsius_to_fahrenheit()` - konversi suhu
2. `kilometer_to_miles()` - konversi jarak
3. Menu untuk pilih konversi
4. Input dan output

**Solusi:** Lihat file `solusi_bab8.py`

---

## 🔑 Poin Penting BAB 8

✓ Fungsi adalah kode reusable
✓ Parameter dan argumen untuk input fungsi
✓ `return` untuk output fungsi
✓ Local scope vs global scope
✓ Default parameter untuk nilai default
✓ \*args dan \*\*kwargs untuk arguments unlimited
✓ Docstring untuk dokumentasi

---

## 📚 Referensi:

- https://www.w3schools.com/python/python_functions.asp
- https://docs.python.org/3/tutorial/controlflow.html#defining-functions
