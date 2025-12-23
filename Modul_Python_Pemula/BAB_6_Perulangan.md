# BAB 6: Struktur Kontrol - Perulangan (Loops)

## 6.1 Loop while

Loop `while` untuk mengulangi kode selama kondisi True:

```python
# Sintaks
while kondisi:
    # kode yang diulang
    # perbarui kondisi

# Contoh 1: Loop sederhana
counter = 1
while counter <= 5:
    print(counter)
    counter += 1

# Output:
# 1
# 2
# 3
# 4
# 5
```

### Contoh Program while

```python
# Program: Minta input sampai valid
while True:
    angka = int(input("Masukkan angka 1-10: "))
    if 1 <= angka <= 10:
        print(f"Anda memasukkan: {angka}")
        break  # Keluar dari loop
    else:
        print("Angka harus 1-10, coba lagi!")

# Program: Hitung mundur
countdown = 5
while countdown > 0:
    print(countdown)
    countdown -= 1
print("Blastoff!")
```

### Infinite Loop

Hati-hati dengan infinite loop (loop tanpa akhir)! Tekan Ctrl+C untuk menghentikan.

```python
# INFINITE LOOP - hindari!
while True:
    print("Ini akan terus berjalan...")  # Tidak akan pernah berhenti

# BENAR - punya kondisi berhenti
while True:
    user_input = input("Ketik 'exit' untuk keluar: ")
    if user_input == "exit":
        break
```

---

## 6.2 Loop for

Loop `for` untuk iterasi melalui sequence (list, string, range):

```python
# Sintaks
for item in sequence:
    # kode yang diulang

# Contoh 1: Loop melalui string
for huruf in "HELLO":
    print(huruf)

# Output:
# H
# E
# L
# L
# O

# Contoh 2: Loop melalui list
buah = ["apel", "jeruk", "mangga"]
for item in buah:
    print(item)

# Output:
# apel
# jeruk
# mangga
```

### Menggunakan range()

Fungsi `range()` untuk menghasilkan urutan angka:

```python
# range(stop)
for i in range(5):  # 0 sampai 4
    print(i)
# Output: 0 1 2 3 4

# range(start, stop)
for i in range(1, 6):  # 1 sampai 5
    print(i)
# Output: 1 2 3 4 5

# range(start, stop, step)
for i in range(0, 10, 2):  # 0 sampai 9, increment 2
    print(i)
# Output: 0 2 4 6 8

# range backwards
for i in range(5, 0, -1):
    print(i)
# Output: 5 4 3 2 1
```

### Contoh Program for

```python
# Tabel perkalian
print("TABEL PERKALIAN 5")
for i in range(1, 11):
    hasil = 5 * i
    print(f"5 x {i} = {hasil}")

# Menjumlahkan angka
total = 0
for angka in [10, 20, 30, 40, 50]:
    total += angka
print(f"Total: {total}")
```

---

## 6.3 Break dan Continue

### Break: Keluar dari Loop

```python
# Keluar dari loop lebih awal
for i in range(10):
    if i == 5:
        break  # Keluar dari loop
    print(i)

# Output: 0 1 2 3 4

# Contoh: Cari angka dalam list
angka_list = [2, 4, 6, 8, 10, 3, 5]
target = 8

for angka in angka_list:
    if angka == target:
        print(f"Ditemukan {target}")
        break
else:
    print(f"{target} tidak ditemukan")
```

### Continue: Skip Iterasi

```python
# Skip ke iterasi berikutnya
for i in range(10):
    if i == 5:
        continue  # Skip i=5, lanjut ke i=6
    print(i)

# Output: 0 1 2 3 4 6 7 8 9

# Contoh: Cetak angka ganjil saja
for i in range(1, 11):
    if i % 2 == 0:
        continue  # Skip angka genap
    print(i)

# Output: 1 3 5 7 9
```

### else pada Loop

Blok `else` dijalankan jika loop selesai tanpa `break`:

```python
# Else jika loop normal selesai
for i in range(5):
    if i == 10:
        break
else:
    print("Loop selesai normal")

# Output: Loop selesai normal

# Else tidak dijalankan jika ada break
for i in range(5):
    if i == 2:
        break
else:
    print("Loop selesai normal")  # Tidak dijalankan

# Output: (kosong)
```

---

## 6.4 Nested Loops (Loop Bersarang)

Loop dalam loop:

```python
# Nested loop - tabel perkalian
for i in range(1, 4):
    for j in range(1, 4):
        print(f"{i} x {j} = {i*j}", end="  ")
    print()  # Baris baru

# Output:
# 1 x 1 = 1  1 x 2 = 2  1 x 3 = 3
# 2 x 1 = 2  2 x 2 = 4  2 x 3 = 6
# 3 x 1 = 3  3 x 2 = 6  3 x 3 = 9

# Bintang membentuk pola
for i in range(1, 4):
    for j in range(i):
        print("*", end="")
    print()

# Output:
# *
# **
# ***
```

### Contoh Program: Persegi

```python
# Persegi dengan bintang
ukuran = 5
for i in range(ukuran):
    for j in range(ukuran):
        print("*", end=" ")
    print()

# Output:
# * * * * *
# * * * * *
# * * * * *
# * * * * *
# * * * * *
```

---

## 6.5 Contoh Program Lengkap

### Program 1: Kalkulator Repetisi

```python
print("=== KALKULATOR DENGAN LOOP ===")

while True:
    print("\n1. Hitung penjumlahan")
    print("2. Hitung perkalian")
    print("3. Keluar")

    pilihan = input("Pilih menu (1-3): ")

    if pilihan == "1":
        jumlah = int(input("Berapa angka yang akan dijumlahkan? "))
        total = 0
        for i in range(jumlah):
            angka = int(input(f"Angka {i+1}: "))
            total += angka
        print(f"Total: {total}")

    elif pilihan == "2":
        hasil = 1
        batas = int(input("Hitung factorial dari? "))
        for i in range(1, batas + 1):
            hasil *= i
        print(f"{batas}! = {hasil}")

    elif pilihan == "3":
        print("Terima kasih, sampai jumpa!")
        break

    else:
        print("Pilihan tidak valid!")
```

### Program 2: Deret Fibonacci

```python
print("=== DERET FIBONACCI ===")

n = int(input("Berapa banyak deret Fibonacci? "))

a, b = 0, 1
print(f"Fibonacci {n} bilangan pertama:")

for i in range(n):
    print(a, end=" ")
    a, b = b, a + b

print()
```

### Program 3: Tabel Perkalian Interactive

```python
print("=== TABEL PERKALIAN ===")

angka = int(input("Tabel perkalian untuk angka berapa? "))

print(f"\nTabel perkalian {angka}:")
for i in range(1, 11):
    hasil = angka * i
    print(f"{angka} x {i:2d} = {hasil:3d}")
```

### Program 4: Cek Bilangan Prima

```python
print("=== CEK BILANGAN PRIMA ===")

angka = int(input("Masukkan angka: "))

if angka < 2:
    print(f"{angka} bukan bilangan prima")
else:
    is_prima = True
    for i in range(2, angka):
        if angka % i == 0:
            is_prima = False
            break

    if is_prima:
        print(f"{angka} adalah bilangan PRIMA")
    else:
        print(f"{angka} bukan bilangan prima")
```

---

## 📝 Latihan Praktis BAB 6

### Latihan 1: Hitung Mundur

**Tugas:** Program yang menampilkan hitung mundur dari 10 ke 1

```python
# Ketik kode Anda di sini
```

### Latihan 2: Jumlah Bilangan

**Tugas:** Program yang:

1. Input berapa angka yang akan dijumlahkan
2. Loop untuk input angka
3. Hitung dan cetak total

### Latihan 3: Menu Loop

**Tugas:** Program dengan menu:

1. Hitung luas persegi
2. Hitung luas segitiga
3. Keluar

- Loop sampai user memilih exit

**Solusi:** Lihat file `solusi_bab6.py`

---

## 🔑 Poin Penting BAB 6

✓ `while` loop: untuk kondisi tertentu
✓ `for` loop: untuk iterasi sequence
✓ `range()` untuk membuat urutan angka
✓ `break` untuk keluar loop
✓ `continue` untuk skip iterasi
✓ Nested loops untuk pola kompleks
✓ `else` pada loop jika selesai normal

---

## 📚 Referensi:

- https://www.w3schools.com/python/python_while_loops.asp
- https://www.w3schools.com/python/python_for_loops.asp
- https://docs.python.org/3/tutorial/controlflow.html#break-and-continue-statements-and-else-clauses-on-loops
