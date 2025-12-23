# SOLUSI LATIHAN - BAB 1 sampai BAB 10

## BAB 1: Pengenalan Python

### Solusi Latihan 1: Hello World

```python
print("Selamat datang di Python!")
```

### Solusi Latihan 2: Intro Diri

```python
print("Nama saya adalah Ali")
print("Saya mahasiswa semester 1")
```

---

## BAB 2: Variabel dan Tipe Data

### Solusi Latihan 1: Variabel dan Input

```python
nama = "Budi"
umur = 20

print(f"Nama: {nama}")
print(f"Umur: {umur}")
```

### Solusi Latihan 2: Konversi Tipe

```python
angka_string = "25"
angka_int = int(angka_string)
hasil = angka_int + 5

print(f"Hasil: {hasil}")
# Output: Hasil: 30
```

### Solusi Latihan 3: String Operation

```python
nama_depan = "Muhammad"
nama_belakang = "Ali"

nama_lengkap = nama_depan + " " + nama_belakang
nama_uppercase = nama_lengkap.upper()

print(nama_uppercase)
# Output: MUHAMMAD ALI
```

---

## BAB 3: Operator dan Ekspresi

### Solusi Latihan 1: Operator Aritmatika

```python
print("=== KALKULATOR DASAR ===")
angka1 = int(input("Angka pertama: "))
angka2 = int(input("Angka kedua: "))

print(f"Penjumlahan: {angka1 + angka2}")
print(f"Pengurangan: {angka1 - angka2}")
print(f"Perkalian: {angka1 * angka2}")
print(f"Pembagian: {angka1 / angka2}")
```

### Solusi Latihan 2: Perbandingan

```python
angka1 = int(input("Angka 1: "))
angka2 = int(input("Angka 2: "))

print(f"Sama? {angka1 == angka2}")
print(f"Angka 1 lebih besar? {angka1 > angka2}")
print(f"Keduanya positif? {angka1 > 0 and angka2 > 0}")
```

### Solusi Latihan 3: Logika

```python
x = int(input("x: "))
y = int(input("y: "))
z = int(input("z: "))

print(f"x dalam range 0-100? {0 <= x <= 100}")
print(f"y > 50 atau y < -50? {y > 50 or y < -50}")
print(f"z tidak negatif? {not z < 0}")
```

---

## BAB 4: Input dan Output

### Solusi Latihan 1: Greeting Program

```python
nama = input("Siapa nama Anda? ")
kota = input("Dari kota mana? ")

print(f"Halo, {nama} dari {kota}!")
```

### Solusi Latihan 2: Konversi Suhu

```python
celsius = float(input("Suhu Celsius: "))
fahrenheit = (celsius * 9/5) + 32

print(f"{celsius}°C = {fahrenheit}°F")
```

### Solusi Latihan 3: Perhitungan Luas

```python
panjang = float(input("Panjang: "))
lebar = float(input("Lebar: "))

luas = panjang * lebar
keliling = 2 * (panjang + lebar)

print(f"Luas: {luas} satuan²")
print(f"Keliling: {keliling} satuan")
```

---

## BAB 5: Kondisional

### Solusi Latihan 1: Cek Bilangan Positif/Negatif

```python
angka = int(input("Masukkan bilangan: "))

if angka > 0:
    print(f"{angka} adalah bilangan POSITIF")
elif angka < 0:
    print(f"{angka} adalah bilangan NEGATIF")
else:
    print("Bilangan tersebut adalah NOL")
```

### Solusi Latihan 2: Sistem Kategori Berat

```python
berat = float(input("Berat badan (kg): "))

if berat < 50:
    kategori = "Ringan"
elif berat <= 70:
    kategori = "Normal"
elif berat <= 90:
    kategori = "Berat"
else:
    kategori = "Sangat Berat"

print(f"Kategori: {kategori}")
```

### Solusi Latihan 3: Cek Hari

```python
hari_num = int(input("Masukkan angka 1-7: "))

hari = {
    1: "Senin",
    2: "Selasa",
    3: "Rabu",
    4: "Kamis",
    5: "Jumat",
    6: "Sabtu",
    7: "Minggu"
}

if 1 <= hari_num <= 7:
    nama_hari = hari[hari_num]
    print(f"Hari: {nama_hari}")

    if hari_num <= 5:
        print("Status: Hari kerja")
    else:
        print("Status: Weekend")
else:
    print("Angka harus 1-7!")
```

---

## BAB 6: Perulangan

### Solusi Latihan 1: Hitung Mundur

```python
for i in range(10, 0, -1):
    print(i)
print("Blastoff!")
```

### Solusi Latihan 2: Jumlah Bilangan

```python
jumlah = int(input("Berapa angka yang akan dijumlahkan? "))
total = 0

for i in range(jumlah):
    angka = int(input(f"Angka {i+1}: "))
    total += angka

print(f"Total: {total}")
```

### Solusi Latihan 3: Menu Loop

```python
while True:
    print("\n=== MENU ===")
    print("1. Hitung luas persegi")
    print("2. Hitung luas segitiga")
    print("3. Keluar")

    pilihan = input("Pilih menu (1-3): ")

    if pilihan == "1":
        sisi = float(input("Panjang sisi: "))
        luas = sisi * sisi
        print(f"Luas persegi: {luas}")

    elif pilihan == "2":
        alas = float(input("Alas: "))
        tinggi = float(input("Tinggi: "))
        luas = 0.5 * alas * tinggi
        print(f"Luas segitiga: {luas}")

    elif pilihan == "3":
        print("Terima kasih!")
        break

    else:
        print("Pilihan tidak valid!")
```

---

## BAB 7: List

### Solusi Latihan 1: Operasi List

```python
nilai = [85, 90, 78, 92]
nilai.append(88)
nilai.sort()

print(f"Nilai terurut: {nilai}")
```

### Solusi Latihan 2: Filter dan Sort

```python
angka = [12, 5, 23, 8, 45, 3, 67, 2]
genap = [x for x in angka if x % 2 == 0]
genap.sort(reverse=True)

print(f"Angka genap (descending): {genap}")
```

### Solusi Latihan 3: Program Manajemen List

```python
teman = []

while True:
    print("\n=== DAFTAR TEMAN ===")
    print("1. Tambah teman")
    print("2. Lihat teman")
    print("3. Hapus teman")
    print("4. Urutkan")
    print("5. Keluar")

    pilihan = input("Pilih (1-5): ")

    if pilihan == "1":
        nama = input("Nama teman: ")
        teman.append(nama)
        print(f"{nama} ditambahkan")

    elif pilihan == "2":
        if teman:
            print("Daftar teman:")
            for i, t in enumerate(teman, 1):
                print(f"{i}. {t}")
        else:
            print("Belum ada teman")

    elif pilihan == "3":
        nama = input("Nama teman yang dihapus: ")
        if nama in teman:
            teman.remove(nama)
            print(f"{nama} dihapus")
        else:
            print("Teman tidak ditemukan")

    elif pilihan == "4":
        teman.sort()
        print("Teman diurutkan alfabetis")

    elif pilihan == "5":
        break
```

---

## BAB 8: Fungsi

### Solusi Latihan 1: Fungsi Dasar

```python
def hitung_luas_persegi_panjang(panjang, lebar):
    return panjang * lebar

p = float(input("Panjang: "))
l = float(input("Lebar: "))
luas = hitung_luas_persegi_panjang(p, l)

print(f"Luas: {luas}")
```

### Solusi Latihan 2: Default Parameter

```python
def sapa(nama, sapaan="Halo"):
    return f"{sapaan}, {nama}!"

print(sapa("Ali"))
print(sapa("Budi", "Selamat pagi"))
```

### Solusi Latihan 3: Program Converter

```python
def celsius_to_fahrenheit(c):
    return (c * 9/5) + 32

def fahrenheit_to_celsius(f):
    return (f - 32) * 5/9

def kilometer_to_miles(km):
    return km * 0.621371

def miles_to_kilometer(miles):
    return miles / 0.621371

while True:
    print("\n=== CONVERTER ===")
    print("1. Celsius ke Fahrenheit")
    print("2. Fahrenheit ke Celsius")
    print("3. Kilometer ke Miles")
    print("4. Miles ke Kilometer")
    print("5. Keluar")

    pilihan = input("Pilih (1-5): ")

    if pilihan == "1":
        c = float(input("Celsius: "))
        f = celsius_to_fahrenheit(c)
        print(f"{c}°C = {f:.2f}°F")

    elif pilihan == "2":
        f = float(input("Fahrenheit: "))
        c = fahrenheit_to_celsius(f)
        print(f"{f}°F = {c:.2f}°C")

    elif pilihan == "3":
        km = float(input("Kilometer: "))
        miles = kilometer_to_miles(km)
        print(f"{km} km = {miles:.2f} miles")

    elif pilihan == "4":
        miles = float(input("Miles: "))
        km = miles_to_kilometer(miles)
        print(f"{miles} miles = {km:.2f} km")

    elif pilihan == "5":
        break
```

---

## BAB 9: Dictionary

### Solusi Latihan 1: Dictionary Profil

```python
profil = {
    "nama": "Ali",
    "umur": 20,
    "kota": "Jakarta",
    "universitas": "ITB"
}

profil["umur"] = 21
profil["jurusan"] = "Teknik Informatika"

print("=== PROFIL ===")
for key, value in profil.items():
    print(f"{key}: {value}")
```

### Solusi Latihan 2: Kamus Bahasa

```python
kamus = {
    "hello": "halo",
    "goodbye": "selamat tinggal",
    "friend": "teman",
    "house": "rumah"
}

def cari_terjemahan(kata):
    if kata in kamus:
        return kamus[kata]
    return "Kata tidak ditemukan"

def tambah_kata(inggris, indonesia):
    kamus[inggris] = indonesia
    print(f"Kata '{inggris}' ditambahkan")

# Main
print(cari_terjemahan("hello"))
tambah_kata("water", "air")
```

### Solusi Latihan 3: Sistem Nilai

```python
def input_nilai():
    nilai_dict = {}
    jumlah = int(input("Berapa mata pelajaran? "))

    for i in range(jumlah):
        mata = input(f"Nama mata pelajaran {i+1}: ")
        nilai = int(input(f"Nilai {mata}: "))
        nilai_dict[mata] = nilai

    return nilai_dict

def hitung_rata_rata(nilai_dict):
    return sum(nilai_dict.values()) / len(nilai_dict)

def tentukan_grade(rata_rata):
    if rata_rata >= 85:
        return "A"
    elif rata_rata >= 75:
        return "B"
    elif rata_rata >= 65:
        return "C"
    else:
        return "D"

# Program
nilai = input_nilai()
rata_rata = hitung_rata_rata(nilai)
grade = tentukan_grade(rata_rata)

print(f"\nRata-rata: {rata_rata:.2f}")
print(f"Grade: {grade}")
```

---

## BAB 10: Tuple dan Set

### Solusi Latihan 1: Tuple Koordinat

```python
import math

koordinat = (3, 4, 5)
x, y, z = koordinat

jarak = math.sqrt(x**2 + y**2 + z**2)
print(f"Jarak dari origin: {jarak:.2f}")
```

### Solusi Latihan 2: Set Operasi

```python
set1 = set(input("Set 1 (pisahkan spasi): ").split())
set2 = set(input("Set 2 (pisahkan spasi): ").split())

print(f"Union: {set1 | set2}")
print(f"Intersection: {set1 & set2}")
print(f"Difference: {set1 - set2}")
```

### Solusi Latihan 3: Analisis Data

```python
angka_input = input("Masukkan angka (pisahkan koma): ")
angka_list = [int(x.strip()) for x in angka_input.split(",")]
angka_set = set(angka_list)

print(f"List original: {angka_list}")
print(f"Nilai unik: {sorted(angka_set)}")
print(f"Minimal: {min(angka_set)}")
print(f"Maksimal: {max(angka_set)}")
print(f"Rata-rata: {sum(angka_set) / len(angka_set):.2f}")
```

---

## 🎉 Selesai!

Anda telah menyelesaikan semua latihan dari BAB 1 sampai BAB 10. Selamat!

Langkah selanjutnya:

1. Praktik lebih banyak dengan membuat project sendiri
2. Pelajari module Python (os, datetime, random, dll)
3. Lanjut ke Object-Oriented Programming (OOP)
4. Buat project yang lebih kompleks
