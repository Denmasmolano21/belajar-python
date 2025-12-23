# BAB 9: Dictionary (Kamus/Pemetaan)

## 9.1 Membuat Dictionary

### Apa itu Dictionary?

Dictionary adalah collection dengan pasangan key-value:

- **Unordered** (Python 3.7+ menjaga urutan)
- **Changeable** - bisa diubah
- **No duplicates** - key tidak boleh duplikat

```python
# Membuat dictionary
siswa = {"nama": "Ali", "umur": 20, "kota": "Jakarta"}
print(siswa)
# {'nama': 'Ali', 'umur': 20, 'kota': 'Jakarta'}

# Dengan {}
data_kosong = {}

# Dengan dict()
data = dict(nama="Budi", umur=21, kota="Bandung")
print(data)
# {'nama': 'Budi', 'umur': 21, 'kota': 'Bandung'}

# Tipe data value bisa berbeda
campuran = {
    "nama": "Citra",
    "umur": 22,
    "nilai": 85.5,
    "aktif": True,
    "hobi": ["coding", "gaming"]
}
```

---

## 9.2 Akses Dictionary

### Akses dengan Key

```python
siswa = {"nama": "Ali", "umur": 20, "kota": "Jakarta"}

# Akses dengan []
print(siswa["nama"])   # Ali
print(siswa["umur"])   # 20
print(siswa["kota"])   # Jakarta

# KeyError jika key tidak ada
print(siswa["email"])  # KeyError: 'email'

# Akses dengan .get() - lebih aman
print(siswa.get("nama"))      # Ali
print(siswa.get("email"))     # None (tidak error)
print(siswa.get("email", "N/A"))  # N/A (default value)
```

### Mengubah Value

```python
siswa = {"nama": "Ali", "umur": 20}

# Update nilai
siswa["umur"] = 21
print(siswa)  # {'nama': 'Ali', 'umur': 21}

# Tambah key baru
siswa["kota"] = "Jakarta"
print(siswa)  # {'nama': 'Ali', 'umur': 21, 'kota': 'Jakarta'}

# Hapus dengan del
del siswa["kota"]
print(siswa)  # {'nama': 'Ali', 'umur': 21}
```

---

## 9.3 Dictionary Methods

### keys() - Semua Key

```python
siswa = {"nama": "Ali", "umur": 20, "kota": "Jakarta"}

keys = siswa.keys()
print(keys)     # dict_keys(['nama', 'umur', 'kota'])
print(list(keys))  # ['nama', 'umur', 'kota']

# Iterasi
for key in siswa.keys():
    print(key)
# nama
# umur
# kota
```

### values() - Semua Value

```python
siswa = {"nama": "Ali", "umur": 20, "kota": "Jakarta"}

values = siswa.values()
print(values)   # dict_values(['Ali', 20, 'Jakarta'])
print(list(values))  # ['Ali', 20, 'Jakarta']

# Iterasi
for value in siswa.values():
    print(value)
# Ali
# 20
# Jakarta
```

### items() - Pasangan Key-Value

```python
siswa = {"nama": "Ali", "umur": 20, "kota": "Jakarta"}

items = siswa.items()
print(items)  # dict_items([('nama', 'Ali'), ('umur', 20), ('kota', 'Jakarta')])

# Iterasi
for key, value in siswa.items():
    print(f"{key}: {value}")
# nama: Ali
# umur: 20
# kota: Jakarta
```

### get() - Akses Aman

```python
siswa = {"nama": "Ali", "umur": 20}

# Dengan default value
print(siswa.get("nama", "Unknown"))     # Ali
print(siswa.get("email", "Unknown"))    # Unknown

# Tanpa default
print(siswa.get("email"))               # None
```

### update() - Gabung Dictionary

```python
siswa1 = {"nama": "Ali", "umur": 20}
siswa2 = {"umur": 21, "kota": "Jakarta"}

siswa1.update(siswa2)
print(siswa1)  # {'nama': 'Ali', 'umur': 21, 'kota': 'Jakarta'}

# Update dengan dict() constructor
data = {}
data.update({"a": 1, "b": 2})
print(data)  # {'a': 1, 'b': 2}
```

### pop() - Hapus dan Return Value

```python
siswa = {"nama": "Ali", "umur": 20, "kota": "Jakarta"}

nilai = siswa.pop("umur")
print(nilai)  # 20
print(siswa)  # {'nama': 'Ali', 'kota': 'Jakarta'}

# Dengan default
nilai = siswa.pop("email", "N/A")
print(nilai)  # N/A
```

### clear() - Kosongkan Dictionary

```python
siswa = {"nama": "Ali", "umur": 20}
siswa.clear()
print(siswa)  # {}
```

### copy() - Salin Dictionary

```python
siswa_asli = {"nama": "Ali", "umur": 20}
siswa_copy = siswa_asli.copy()

siswa_copy["nama"] = "Budi"
print(siswa_asli)  # {'nama': 'Ali', 'umur': 20} - tidak berubah
print(siswa_copy)  # {'nama': 'Budi', 'umur': 20}
```

---

## 9.4 Nested Dictionary

Dictionary dalam dictionary:

```python
# Struktur data kompleks
sekolah = {
    "siswa1": {
        "nama": "Ali",
        "umur": 20,
        "nilai": 85
    },
    "siswa2": {
        "nama": "Budi",
        "umur": 19,
        "nilai": 92
    }
}

# Akses nested dictionary
print(sekolah["siswa1"]["nama"])  # Ali
print(sekolah["siswa2"]["nilai"]) # 92

# Update nested
sekolah["siswa1"]["nilai"] = 88
```

---

## 9.5 Iterasi Dictionary

```python
siswa = {"nama": "Ali", "umur": 20, "kota": "Jakarta"}

# Iterasi semua key (default)
for key in siswa:
    print(key)

# Iterasi value
for value in siswa.values():
    print(value)

# Iterasi key-value
for key, value in siswa.items():
    print(f"{key}: {value}")

# Dengan enumerate
for index, (key, value) in enumerate(siswa.items()):
    print(f"{index}: {key} = {value}")
```

---

## 9.6 Contoh Program Lengkap

### Program 1: Manajemen Kontak

```python
kontak = {}

def tambah_kontak(nama, nomor, email):
    kontak[nama] = {"nomor": nomor, "email": email}
    print(f"Kontak {nama} ditambahkan")

def lihat_kontak(nama):
    if nama in kontak:
        print(f"Nama: {nama}")
        print(f"Nomor: {kontak[nama]['nomor']}")
        print(f"Email: {kontak[nama]['email']}")
    else:
        print("Kontak tidak ditemukan")

def hapus_kontak(nama):
    if nama in kontak:
        del kontak[nama]
        print(f"Kontak {nama} dihapus")
    else:
        print("Kontak tidak ditemukan")

# Main program
tambah_kontak("Ali", "081234567", "ali@email.com")
tambah_kontak("Budi", "082345678", "budi@email.com")

lihat_kontak("Ali")
lihat_kontak("Citra")

hapus_kontak("Ali")
```

### Program 2: Nilai Mahasiswa

```python
def hitung_rata_rata(nilai_dict):
    """Hitung rata-rata dari dictionary nilai"""
    if not nilai_dict:
        return 0
    return sum(nilai_dict.values()) / len(nilai_dict)

def tentukan_grade(rata_rata):
    """Tentukan grade dari nilai rata-rata"""
    if rata_rata >= 85:
        return "A"
    elif rata_rata >= 75:
        return "B"
    elif rata_rata >= 65:
        return "C"
    else:
        return "D"

# Data mahasiswa
mahasiswa = {
    "Ali": {"mtk": 85, "bing": 90, "ipa": 88},
    "Budi": {"mtk": 75, "bing": 80, "ipa": 78},
    "Citra": {"mtk": 92, "bing": 88, "ipa": 95}
}

# Hitung dan tampilkan
for nama, nilai in mahasiswa.items():
    rata_rata = hitung_rata_rata(nilai)
    grade = tentukan_grade(rata_rata)
    print(f"{nama}: Rata-rata {rata_rata:.1f} (Grade {grade})")
```

### Program 3: Inventory Toko

```python
barang = {
    "apel": {"harga": 5000, "stok": 10},
    "jeruk": {"harga": 8000, "stok": 15},
    "mangga": {"harga": 12000, "stok": 8}
}

def lihat_inventory():
    print("=== INVENTORY ===")
    for nama, data in barang.items():
        print(f"{nama}: Rp{data['harga']}, Stok: {data['stok']}")

def beli_barang(nama, jumlah):
    if nama in barang:
        if barang[nama]['stok'] >= jumlah:
            total = barang[nama]['harga'] * jumlah
            barang[nama]['stok'] -= jumlah
            print(f"Berhasil membeli {jumlah} {nama}")
            print(f"Total: Rp{total}")
        else:
            print(f"Stok tidak cukup. Stok tersedia: {barang[nama]['stok']}")
    else:
        print("Barang tidak ditemukan")

# Jalankan
lihat_inventory()
print()
beli_barang("apel", 3)
print()
lihat_inventory()
```

---

## 📝 Latihan Praktis BAB 9

### Latihan 1: Dictionary Profil

**Tugas:**

1. Buat dictionary dengan biodata pribadi
2. Update beberapa field
3. Tampilkan semua data dengan loop

### Latihan 2: Kamus Bahasa

**Tugas:**

1. Buat dictionary kamus (english: indonesia)
2. Buat fungsi untuk cari terjemahan
3. Buat fungsi untuk tambah kata baru

### Latihan 3: Sistem Nilai

**Tugas:** Program yang bisa:

1. Input nilai multiple mata pelajaran
2. Hitung rata-rata
3. Tentukan grade
4. Simpan dalam dictionary

**Solusi:** Lihat file `solusi_bab9.py`

---

## 🔑 Poin Penting BAB 9

✓ Dictionary adalah key-value pair collection
✓ Akses dengan key atau .get() method
✓ Methods: keys(), values(), items(), get(), pop(), update()
✓ Dapat nested untuk struktur kompleks
✓ Iterasi dengan for loop
✓ Flexible untuk berbagai struktur data

---

## 📚 Referensi:

- https://www.w3schools.com/python/python_dictionaries.asp
- https://docs.python.org/3/tutorial/datastructures.html#dictionaries
