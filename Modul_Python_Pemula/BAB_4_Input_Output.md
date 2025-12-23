# BAB 4: Input dan Output

## 4.1 Output dengan print()

Fungsi `print()` adalah cara utama untuk menampilkan output ke konsol:

```python
# Print string
print("Hello, World!")

# Print integer
print(42)

# Print float
print(3.14)

# Print boolean
print(True)

# Print variabel
nama = "Ali"
umur = 20
print(nama)
print(umur)
```

### Print Multiple Items

```python
# Pisahkan dengan koma
print("Nama:", "Budi", "Umur:", 25)
# Output: Nama: Budi Umur: 25

# Tanpa separator
print("Hello", "World", sep="")
# Output: HelloWorld

# Dengan separator custom
print("A", "B", "C", sep="-")
# Output: A-B-C

# Dengan line ending custom (default \n)
print("Line 1", end="")
print("Line 2")
# Output: Line 1Line 2
```

---

## 4.2 String Formatting

### Metode 1: Format dengan +

```python
nama = "Siti"
umur = 19
print("Nama: " + nama + ", Umur: " + str(umur))
# Output: Nama: Siti, Umur: 19

# Catatan: Perlu konversi int ke string dengan str()
```

### Metode 2: Format dengan %

```python
nama = "Rudi"
nilai = 85.5

# %s untuk string
# %d untuk integer
# %f untuk float
hasil = "Nama: %s, Nilai: %f" % (nama, nilai)
print(hasil)
# Output: Nama: Rudi, Nilai: 85.500000

# Kontrol desimal
hasil2 = "Nilai: %.2f" % nilai
print(hasil2)
# Output: Nilai: 85.50
```

### Metode 3: Format dengan .format() (recommended)

```python
nama = "Maya"
nilai = 92.5

# Positional argument
hasil = "Nama: {}, Nilai: {}".format(nama, nilai)
print(hasil)
# Output: Nama: Maya, Nilai: 92.5

# Named argument
hasil2 = "Nama: {name}, Nilai: {score}".format(name="Nino", score=88)
print(hasil2)
# Output: Nama: Nino, Nilai: 88

# Kontrol format
hasil3 = "Nilai: {:.2f}".format(nilai)
print(hasil3)
# Output: Nilai: 92.50
```

### Metode 4: f-String (Python 3.6+, RECOMMENDED)

```python
nama = "Yuki"
nilai = 95
kota = "Jakarta"

# Simple f-string
print(f"Nama: {nama}")
# Output: Nama: Yuki

# Dengan multiple variables
print(f"Nama: {nama}, Nilai: {nilai}, Kota: {kota}")
# Output: Nama: Yuki, Nilai: 95, Kota: Jakarta

# Dengan expression
umur = 20
print(f"Tahun depan saya berumur {umur + 1}")
# Output: Tahun depan saya berumur 21

# Kontrol format
pi = 3.14159
print(f"Pi: {pi:.2f}")
# Output: Pi: 3.14
```

---

## 4.3 Input dari User

Fungsi `input()` untuk menerima input dari keyboard:

```python
# Input string
nama = input("Siapa nama Anda? ")
print(f"Halo, {nama}!")

# Input: Siapa nama Anda? Budi
# Output: Halo, Budi!
```

### Input Numerik

```python
# input() selalu mengembalikan string
# Perlu konversi ke int atau float

# Input integer
umur_str = input("Berapa umur Anda? ")
umur = int(umur_str)
print(f"Tahun depan Anda berumur {umur + 1}")

# Lebih singkat: langsung convert
nilai = int(input("Masukkan nilai: "))
print(f"Nilai Anda: {nilai}")

# Input float
tinggi = float(input("Berapa tinggi badan (meter)? "))
print(f"Tinggi Anda: {tinggi} meter")
```

### Multiple Input

```python
# Metode 1: Terpisah
print("Masukkan nama dan umur Anda")
nama = input("Nama: ")
umur = int(input("Umur: "))
print(f"{nama} berumur {umur}")

# Metode 2: Satu baris (dengan split)
data = input("Masukkan nama dan umur (pisahkan spasi): ").split()
nama = data[0]
umur = int(data[1])
print(f"{nama} berumur {umur}")

# Input: Ali 25
# Output: Ali berumur 25
```

---

## 4.4 Contoh Program Lengkap

### Program 1: Kalkulator Sederhana

```python
print("=== KALKULATOR SEDERHANA ===")

# Input
num1 = float(input("Masukkan angka pertama: "))
num2 = float(input("Masukkan angka kedua: "))
operator = input("Masukkan operator (+, -, *, /): ")

# Proses
if operator == "+":
    hasil = num1 + num2
elif operator == "-":
    hasil = num1 - num2
elif operator == "*":
    hasil = num1 * num2
elif operator == "/":
    if num2 != 0:
        hasil = num1 / num2
    else:
        hasil = "Tidak bisa bagi dengan 0"
else:
    hasil = "Operator tidak valid"

# Output
print(f"{num1} {operator} {num2} = {hasil}")
```

### Program 2: Biodata Mahasiswa

```python
print("=== FORM BIODATA ===")

nama = input("Nama: ")
npm = input("NPM: ")
semester = int(input("Semester: "))
gpa = float(input("IPK: "))

print("\n=== DATA ANDA ===")
print(f"Nama        : {nama}")
print(f"NPM         : {npm}")
print(f"Semester    : {semester}")
print(f"IPK         : {gpa:.2f}")

if gpa >= 3.5:
    status = "Cum Laude"
elif gpa >= 3.0:
    status = "Sangat Memuaskan"
else:
    status = "Memuaskan"

print(f"Status      : {status}")
```

### Program 3: Perhitungan BMI

```python
print("=== KALKULATOR BMI ===")

nama = input("Nama: ")
berat = float(input("Berat badan (kg): "))
tinggi = float(input("Tinggi badan (m): "))

# Hitung BMI
bmi = berat / (tinggi ** 2)

print(f"\n{nama}, BMI Anda: {bmi:.2f}")

if bmi < 18.5:
    kategori = "Kurus"
elif bmi < 25:
    kategori = "Normal"
elif bmi < 30:
    kategori = "Overweight"
else:
    kategori = "Obese"

print(f"Kategori: {kategori}")
```

---

## 📝 Latihan Praktis BAB 4

### Latihan 1: Greeting Program

**Tugas:** Buatlah program yang:

1. Input nama dan kota asal
2. Cetak dengan format: "Halo, [nama] dari [kota]!"

```python
# Ketik kode Anda di sini
```

### Latihan 2: Konversi Suhu

**Tugas:** Buatlah program yang:

1. Input suhu dalam Celsius
2. Konversi ke Fahrenheit: F = (C × 9/5) + 32
3. Cetak hasil dengan format yang rapi

### Latihan 3: Perhitungan Luas

**Tugas:** Buatlah program yang:

1. Input panjang dan lebar persegi panjang
2. Hitung luas dan keliling
3. Cetak hasilnya dengan f-string

**Solusi:** Lihat file `solusi_bab4.py`

---

## 🔑 Poin Penting BAB 4

✓ `print()` untuk menampilkan output
✓ f-string adalah metode formatting terbaik
✓ `input()` selalu mengembalikan string
✓ Konversi tipe penting saat menerima input numerik
✓ Gunakan format string untuk output yang rapi

---

## 📚 Referensi:

- https://www.w3schools.com/python/python_string_formatting.asp
- https://www.w3schools.com/python/python_user_input.asp
- https://docs.python.org/3/tutorial/inputoutput.html
