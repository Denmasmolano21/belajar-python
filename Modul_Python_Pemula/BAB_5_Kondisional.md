# BAB 5: Struktur Kontrol - Kondisional (if/else)

## 5.1 Pernyataan if

Kondisional `if` untuk menjalankan kode jika kondisi benar:

```python
# Sintaks dasar
if kondisi:
    # blok kode jika kondisi True
    # kode di indent (4 spasi atau 1 tab)

# Contoh
x = 10
if x > 5:
    print("x lebih besar dari 5")
    print("Ini akan dijalankan")
# Output:
# x lebih besar dari 5
# Ini akan dijalankan

# Jika kondisi False, blok tidak dijalankan
y = 3
if y > 5:
    print("y lebih besar dari 5")  # Tidak dijalankan
```

### Perhatian: Indentation

Python sangat sensitif terhadap indentation (spasi di awal baris):

```python
# BENAR
if True:
    print("Dengan indentation")

# SALAH - akan error
if True:
print("Tanpa indentation")  # IndentationError

# BENAR - kode setelah if tanpa indent
if True:
    print("Dalam blok if")
print("Diluar blok if")
```

---

## 5.2 Pernyataan if-else

Menjalankan kode yang berbeda jika kondisi True atau False:

```python
# Sintaks
if kondisi:
    # kode jika True
else:
    # kode jika False

# Contoh
nilai = 70
if nilai >= 60:
    print("Anda lulus!")
else:
    print("Anda tidak lulus")
# Output: Anda lulus!

# Contoh 2
umur = 15
if umur >= 18:
    print("Anda dewasa")
else:
    print("Anda masih remaja")
# Output: Anda masih remaja
```

---

## 5.3 Pernyataan elif

Kondisi multiple dengan `elif` (else if):

```python
# Sintaks
if kondisi1:
    # kode jika kondisi1 True
elif kondisi2:
    # kode jika kondisi1 False dan kondisi2 True
elif kondisi3:
    # kode jika kondisi1 dan 2 False, kondisi3 True
else:
    # kode jika semua kondisi False

# Contoh: Kategori nilai
nilai = 75
if nilai >= 85:
    grade = "A"
elif nilai >= 75:
    grade = "B"
elif nilai >= 65:
    grade = "C"
elif nilai >= 55:
    grade = "D"
else:
    grade = "E"

print(f"Grade Anda: {grade}")
# Output: Grade Anda: B
```

### Contoh: Kategori Usia

```python
umur = 25

if umur < 13:
    kategori = "Anak-anak"
elif umur < 18:
    kategori = "Remaja"
elif umur < 60:
    kategori = "Dewasa"
else:
    kategori = "Lansia"

print(f"Kategori umur {umur}: {kategori}")
# Output: Kategori umur 25: Dewasa
```

---

## 5.4 Nested if (if bersarang)

Kondisional dalam kondisional:

```python
# Cek apakah nilai lulus dan kategori
nilai = 75
umur = 20

if nilai >= 60:
    print("Anda lulus")

    if umur >= 18:
        print("Anda adalah mahasiswa baru")
    else:
        print("Anda masih di bawah umur")
else:
    print("Anda tidak lulus")

# Output:
# Anda lulus
# Anda adalah mahasiswa baru
```

### Contoh: Validasi Input

```python
# Cek apakah tahun adalah tahun kabisat
tahun = 2024

if tahun % 4 == 0:
    if tahun % 100 == 0:
        if tahun % 400 == 0:
            print(f"{tahun} adalah tahun kabisat")
        else:
            print(f"{tahun} bukan tahun kabisat")
    else:
        print(f"{tahun} adalah tahun kabisat")
else:
    print(f"{tahun} bukan tahun kabisat")
```

---

## 5.5 Operator Ternary (Conditional Expression)

Conditional if-else dalam satu baris:

```python
# Sintaks
nilai = kondisi_true_value if kondisi else kondisi_false_value

# Contoh
umur = 20
status = "Dewasa" if umur >= 18 else "Anak-anak"
print(status)  # Dewasa

# Contoh 2
nilai = 75
hasil = "Lulus" if nilai >= 60 else "Tidak lulus"
print(hasil)  # Lulus

# Contoh 3 - lebih kompleks
x = 5
y = 10
max_val = x if x > y else y
print(f"Nilai terbesar: {max_val}")  # 10
```

---

## 5.6 Pass Statement

Placeholder kosong, berguna untuk struktur yang belum diimplementasi:

```python
# if tanpa isi akan error
if True:
    # IndentationError: expected an indented block

# Gunakan pass
if True:
    pass  # Tidak melakukan apa-apa

# Contoh praktis: placeholder untuk fungsi
def fungsi_nanti():
    pass

# Placeholder untuk if
if kondisi_kompleks:
    pass
else:
    print("Ini akan diimplementasi nanti")
```

---

## 5.7 Contoh Program Lengkap

### Program 1: Kalkulator Bilangan Genap/Ganjil

```python
print("=== CEK BILANGAN GENAP/GANJIL ===")

angka = int(input("Masukkan bilangan: "))

if angka % 2 == 0:
    print(f"{angka} adalah bilangan GENAP")
else:
    print(f"{angka} adalah bilangan GANJIL")
```

### Program 2: Sistem Grade

```python
print("=== SISTEM PENILAIAN ===")

nilai = int(input("Masukkan nilai (0-100): "))

# Validasi input
if nilai < 0 or nilai > 100:
    print("Nilai harus antara 0-100!")
elif nilai >= 85:
    grade = "A"
    keterangan = "Sangat Memuaskan"
elif nilai >= 75:
    grade = "B"
    keterangan = "Memuaskan"
elif nilai >= 65:
    grade = "C"
    keterangan = "Cukup"
elif nilai >= 55:
    grade = "D"
    keterangan = "Kurang"
else:
    grade = "E"
    keterangan = "Sangat Kurang"

print(f"\nNilai Anda: {nilai}")
print(f"Grade: {grade}")
print(f"Keterangan: {keterangan}")
```

### Program 3: Aplikasi Login Sederhana

```python
print("=== LOGIN ===")

username = input("Username: ")
password = input("Password: ")

# Hardcoded credentials (untuk pembelajaran)
USERNAME_BENAR = "admin"
PASSWORD_BENAR = "12345"

if username == USERNAME_BENAR:
    if password == PASSWORD_BENAR:
        print("Login berhasil!")
        print(f"Selamat datang, {username}")
    else:
        print("Password salah!")
else:
    print("Username tidak ditemukan!")
```

### Program 4: Program Diskon

```python
print("=== HITUNG DISKON ===")

harga = float(input("Harga barang: Rp"))
pembelian = float(input("Jumlah pembelian: "))

total = harga * pembelian

# Hitung diskon berdasarkan total
if total >= 1000000:
    diskon = 0.20  # 20%
    keterangan = "Diskon besar"
elif total >= 500000:
    diskon = 0.10  # 10%
    keterangan = "Diskon sedang"
elif total >= 100000:
    diskon = 0.05  # 5%
    keterangan = "Diskon kecil"
else:
    diskon = 0.00  # Tidak ada diskon
    keterangan = "Tidak ada diskon"

potongan = total * diskon
harga_akhir = total - potongan

print("\n--- DETAIL PEMBELIAN ---")
print(f"Total sebelum diskon: Rp{total:,.0f}")
print(f"Status: {keterangan}")
print(f"Potongan diskon: Rp{potongan:,.0f}")
print(f"Total akhir: Rp{harga_akhir:,.0f}")
```

---

## 📝 Latihan Praktis BAB 5

### Latihan 1: Cek Bilangan Positif/Negatif

**Tugas:** Program yang:

1. Input sebuah bilangan
2. Cetak apakah bilangan positif, negatif, atau nol

```python
# Ketik kode Anda di sini
```

### Latihan 2: Sistem Kategori Berat

**Tugas:** Program yang:

1. Input berat badan (kg)
2. Cetak kategori:
   - < 50 kg: Ringan
   - 50-70 kg: Normal
   - 70-90 kg: Berat
   - > 90 kg: Sangat Berat

### Latihan 3: Cek Hari

**Tugas:** Program yang:

1. Input angka 1-7
2. Cetak nama hari
3. Cetak apakah hari kerja atau weekend

**Solusi:** Lihat file `solusi_bab5.py`

---

## 🔑 Poin Penting BAB 5

✓ `if` untuk kondisional
✓ `else` untuk alternatif
✓ `elif` untuk multiple kondisi
✓ Indentation sangat penting di Python
✓ Nested if untuk kondisi kompleks
✓ Operator ternary untuk kondisional sederhana

---

## 📚 Referensi:

- https://www.w3schools.com/python/python_conditions.asp
- https://docs.python.org/3/tutorial/controlflow.html
