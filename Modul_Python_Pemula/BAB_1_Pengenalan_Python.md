# BAB 1: Pengenalan Python

## 1.1 Apa itu Python?

Python adalah bahasa pemrograman tingkat tinggi yang:

- **Mudah dipelajari** - Sintaks sederhana dan mirip dengan bahasa Inggris
- **Versatile** - Bisa digunakan untuk web, data science, AI, automation, dll
- **Populer** - Salah satu bahasa paling populer di industri
- **Open source** - Gratis dan community-driven

### Keunggulan Python:

✓ Syntax yang clean dan readable
✓ Dynamic typing
✓ Extensive standard library
✓ Cross-platform (Windows, Mac, Linux)
✓ Banyak community support

---

## 1.2 Instalasi Python

### Windows:

1. Kunjungi https://www.python.org/downloads/
2. Download Python 3.12 (atau versi terbaru)
3. Jalankan installer
4. **PENTING:** Centang "Add Python to PATH"
5. Klik "Install Now"

### Verifikasi Instalasi:

Buka Command Prompt/PowerShell dan ketik:

```
python --version
```

Jika muncul versi Python, instalasi berhasil! ✓

---

## 1.3 Program Pertama Anda

### Cara 1: Interactive Mode (Python REPL)

```bash
python
```

Kemudian ketik:

```python
print("Hello, World!")
```

**Output:**

```
Hello, World!
```

### Cara 2: File Python (.py)

1. Buat file `hello.py`
2. Ketik kode berikut:

```python
print("Hello, World!")
```

3. Jalankan di terminal:

```bash
python hello.py
```

---

## 1.4 Struktur Program Python

Setiap program Python memiliki struktur:

```python
# Komentar - ini tidak akan dijalankan

# Import libraries (jika diperlukan)
import math

# Define functions (definisikan fungsi)
def greet(name):
    return f"Hello, {name}!"

# Main code (kode utama)
message = greet("Alice")
print(message)
```

---

## 1.5 Komentar dalam Python

Komentar adalah teks yang tidak dieksekusi, berguna untuk penjelasan:

```python
# Ini komentar single line

"""
Ini komentar multi-line
Bisa memanjang ke beberapa baris
Berguna untuk dokumentasi
"""

'''
Ini juga komentar multi-line
Menggunakan single quote
'''
```

**Praktik terbaik:**

- Gunakan komentar untuk penjelasan logika yang kompleks
- Jangan komentari kode yang obvious
- Perbarui komentar ketika kode berubah

---

## 1.6 IDE dan Text Editor Pilihan

### VS Code (Recommended)

```
1. Download VS Code dari https://code.visualstudio.com/
2. Install extension "Python" oleh Microsoft
3. Buat file .py dan jalankan dengan Ctrl+F5
```

### PyCharm

```
Community edition gratis
Full IDE untuk Python development
```

### Thonny

```
IDE sederhana, cocok untuk pemula
Bisa download dari https://thonny.org/
```

---

## 📝 Latihan Praktis BAB 1

### Latihan 1: Hello World

**Tugas:** Buat program yang mencetak "Selamat datang di Python!"

```python
# Ketik kode Anda di sini
```

### Latihan 2: Intro Diri

**Tugas:** Buat program yang mencetak:

```
Nama saya adalah [nama]
Saya mahasiswa semester 1
```

**Solusi:** Lihat file `solusi_bab1.py`

---

## 🔑 Poin Penting BAB 1

✓ Python adalah bahasa pemrograman yang mudah dipelajari
✓ Instalasi Python sangat mudah
✓ `print()` adalah fungsi pertama yang kita pelajari
✓ Python bisa dijalankan dalam mode interactive atau file
✓ Komentar penting untuk dokumentasi code

---

## 📚 Referensi:

- https://www.w3schools.com/python/python_getstarted.asp
- https://docs.python.org/3/tutorial/interpreter.html
