# PROJECT 1: STUDENT MANAGEMENT SYSTEM

## 📌 Project Overview

**Tujuan**: Membuat sistem manajemen data mahasiswa dengan fitur tambah, tampil, cari, dan simpan data.

**Level**: ⭐⭐ (Beginner-Friendly)
**Duration**: 2-3 jam
**Key Skills**: List, Dict, Functions, File I/O, Menu-driven Program

---

## 🎯 Problem Statement

Anda diminta membuat program untuk manajemen data mahasiswa di suatu universitas. Program harus dapat:

- Menambah data mahasiswa baru
- Menampilkan semua data
- Mencari data mahasiswa
- Update data mahasiswa
- Hapus data mahasiswa
- Simpan data ke file

---

## 📋 Requirements Analysis

### Data Structure

```
Setiap mahasiswa memiliki:
- ID (unique identifier)
- Nama (string)
- NPM (student number)
- Semester (1-8)
- IPK (0-4)
- Program Studi (Teknik Informatika, etc)
- Status (Aktif/Tidak Aktif)
```

### Fitur Utama

1. **Add Student** - Input data mahasiswa baru
2. **View All** - Tampilkan semua mahasiswa
3. **Search** - Cari berdasarkan ID atau Nama
4. **Update** - Edit data mahasiswa
5. **Delete** - Hapus data mahasiswa
6. **Save** - Simpan ke file
7. **Load** - Baca dari file
8. **Statistics** - Tampilkan statistik (average IPK, jumlah per semester, dll)

### Validasi Input

- ID harus unique
- IPK harus 0-4
- Semester harus 1-8
- Nama tidak boleh kosong
- Cegah duplicate ID

---

## 🏗️ Program Design

### Data Organization

```python
# Opsi 1: List of Dictionary (RECOMMENDED)
students = [
    {
        'id': 1,
        'nama': 'Ali Saputra',
        'npm': '2024001',
        'semester': 3,
        'ipk': 3.5,
        'prodi': 'Teknik Informatika',
        'status': 'Aktif'
    },
    # ... more students
]

# Opsi 2: Dictionary with ID as key
students = {
    1: {'nama': 'Ali', ...},
    2: {'nama': 'Budi', ...},
}
```

**Pilih Opsi 1** (list of dict) karena lebih mudah untuk search & iterate.

### Functions Structure

```
main()                      # Entry point
├── load_data()           # Load dari file
├── display_menu()        # Tampilkan menu
├── add_student()         # Tambah mahasiswa
├── view_all_students()   # Tampilkan semua
├── search_student()      # Cari mahasiswa
├── update_student()      # Update data
├── delete_student()      # Hapus data
├── save_data()           # Simpan ke file
└── show_statistics()     # Statistik
```

### File Format

```
students_data.txt (format: CSV-like)
id,nama,npm,semester,ipk,prodi,status
1,Ali Saputra,2024001,3,3.5,Teknik Informatika,Aktif
2,Budi Rahman,2024002,2,3.2,Sistem Informasi,Aktif
```

---

## 💻 Step-by-Step Implementation

### Step 1: Setup & Main Function

```python
# File: student_management.py

students = []
FILENAME = "students_data.txt"

def main():
    """Main program loop"""
    load_data()  # Load existing data

    while True:
        display_menu()
        choice = input("Pilih menu (1-8): ").strip()

        if choice == '1':
            add_student()
        elif choice == '2':
            view_all_students()
        elif choice == '3':
            search_student()
        elif choice == '4':
            update_student()
        elif choice == '5':
            delete_student()
        elif choice == '6':
            save_data()
            print("✓ Data tersimpan!")
        elif choice == '7':
            show_statistics()
        elif choice == '8':
            save_data()
            print("Terima kasih! Program selesai.")
            break
        else:
            print("Pilihan tidak valid!")

        input("\nTekan Enter untuk lanjut...")

def display_menu():
    """Display main menu"""
    print("\n" + "="*40)
    print("  SISTEM MANAJEMEN MAHASISWA")
    print("="*40)
    print("1. Tambah Mahasiswa")
    print("2. Tampilkan Semua")
    print("3. Cari Mahasiswa")
    print("4. Update Data")
    print("5. Hapus Mahasiswa")
    print("6. Simpan Data")
    print("7. Statistik")
    print("8. Keluar")
    print("="*40)

if __name__ == "__main__":
    main()
```

### Step 2: Add Student Function

```python
def add_student():
    """Add new student"""
    print("\n--- TAMBAH MAHASISWA BARU ---")

    # Validasi ID
    while True:
        try:
            student_id = int(input("ID: "))
            if any(s['id'] == student_id for s in students):
                print("❌ ID sudah digunakan!")
                continue
            break
        except ValueError:
            print("❌ ID harus angka!")

    # Input data
    nama = input("Nama: ").strip()
    if not nama:
        print("❌ Nama tidak boleh kosong!")
        return

    npm = input("NPM: ").strip()

    # Validasi semester
    while True:
        try:
            semester = int(input("Semester (1-8): "))
            if not (1 <= semester <= 8):
                print("❌ Semester harus 1-8!")
                continue
            break
        except ValueError:
            print("❌ Semester harus angka!")

    # Validasi IPK
    while True:
        try:
            ipk = float(input("IPK (0-4): "))
            if not (0 <= ipk <= 4):
                print("❌ IPK harus 0-4!")
                continue
            break
        except ValueError:
            print("❌ IPK harus angka desimal!")

    prodi = input("Program Studi: ").strip()
    status = input("Status (Aktif/Tidak Aktif): ").strip()

    # Tambah ke list
    student = {
        'id': student_id,
        'nama': nama,
        'npm': npm,
        'semester': semester,
        'ipk': ipk,
        'prodi': prodi,
        'status': status
    }

    students.append(student)
    print("✓ Mahasiswa berhasil ditambahkan!")
```

### Step 3: View All Students

```python
def view_all_students():
    """Display all students"""
    if not students:
        print("❌ Belum ada data mahasiswa!")
        return

    print("\n--- DATA MAHASISWA ---")
    print(f"{'ID':<5} {'Nama':<20} {'NPM':<10} {'Sem':<3} {'IPK':<5} {'Status':<10}")
    print("-" * 60)

    for student in students:
        print(f"{student['id']:<5} {student['nama']:<20} {student['npm']:<10} "
              f"{student['semester']:<3} {student['ipk']:<5.1f} {student['status']:<10}")
```

### Step 4: Search Student

```python
def search_student():
    """Search student by ID or name"""
    print("\n--- CARI MAHASISWA ---")
    print("1. Cari berdasarkan ID")
    print("2. Cari berdasarkan Nama")
    choice = input("Pilih (1-2): ").strip()

    if choice == '1':
        try:
            student_id = int(input("Masukkan ID: "))
            found = next((s for s in students if s['id'] == student_id), None)
            if found:
                print_student_detail(found)
            else:
                print("❌ Mahasiswa tidak ditemukan!")
        except ValueError:
            print("❌ ID harus angka!")

    elif choice == '2':
        nama = input("Masukkan Nama: ").strip().lower()
        results = [s for s in students if nama in s['nama'].lower()]
        if results:
            print(f"\n--- Hasil Pencarian ({len(results)} ditemukan) ---")
            for student in results:
                print_student_detail(student)
        else:
            print("❌ Tidak ada hasil!")

def print_student_detail(student):
    """Print single student detail"""
    print(f"\nID        : {student['id']}")
    print(f"Nama      : {student['nama']}")
    print(f"NPM       : {student['npm']}")
    print(f"Semester  : {student['semester']}")
    print(f"IPK       : {student['ipk']}")
    print(f"Prodi     : {student['prodi']}")
    print(f"Status    : {student['status']}")
```

### Step 5: File Operations

```python
def save_data():
    """Save data to file"""
    try:
        with open(FILENAME, 'w') as f:
            f.write("id,nama,npm,semester,ipk,prodi,status\n")
            for s in students:
                f.write(f"{s['id']},{s['nama']},{s['npm']},{s['semester']},"
                        f"{s['ipk']},{s['prodi']},{s['status']}\n")
    except Exception as e:
        print(f"❌ Error menyimpan: {e}")

def load_data():
    """Load data from file"""
    global students
    try:
        with open(FILENAME, 'r') as f:
            lines = f.readlines()[1:]  # Skip header
            for line in lines:
                parts = line.strip().split(',')
                if len(parts) == 7:
                    student = {
                        'id': int(parts[0]),
                        'nama': parts[1],
                        'npm': parts[2],
                        'semester': int(parts[3]),
                        'ipk': float(parts[4]),
                        'prodi': parts[5],
                        'status': parts[6]
                    }
                    students.append(student)
        print(f"✓ Loaded {len(students)} mahasiswa dari file")
    except FileNotFoundError:
        print("ℹ File belum ada, dimulai dari data kosong")
```

---

## 📊 Complete Code

Kode lengkap siap dijalankan:

```python
# ============================================
# STUDENT MANAGEMENT SYSTEM
# ============================================

students = []
FILENAME = "students_data.txt"

def main():
    load_data()

    while True:
        display_menu()
        choice = input("Pilih menu (1-8): ").strip()

        if choice == '1':
            add_student()
        elif choice == '2':
            view_all_students()
        elif choice == '3':
            search_student()
        elif choice == '4':
            update_student()
        elif choice == '5':
            delete_student()
        elif choice == '6':
            save_data()
            print("✓ Data tersimpan!")
        elif choice == '7':
            show_statistics()
        elif choice == '8':
            save_data()
            print("Terima kasih! Program selesai.")
            break
        else:
            print("❌ Pilihan tidak valid!")

        input("\nTekan Enter untuk lanjut...")

def display_menu():
    print("\n" + "="*40)
    print("  SISTEM MANAJEMEN MAHASISWA")
    print("="*40)
    print("1. Tambah Mahasiswa")
    print("2. Tampilkan Semua")
    print("3. Cari Mahasiswa")
    print("4. Update Data")
    print("5. Hapus Mahasiswa")
    print("6. Simpan Data")
    print("7. Statistik")
    print("8. Keluar")
    print("="*40)

def add_student():
    print("\n--- TAMBAH MAHASISWA BARU ---")

    # Validate ID
    while True:
        try:
            student_id = int(input("ID: "))
            if any(s['id'] == student_id for s in students):
                print("❌ ID sudah digunakan!")
                continue
            break
        except ValueError:
            print("❌ ID harus angka!")

    # Input data
    nama = input("Nama: ").strip()
    if not nama:
        print("❌ Nama tidak boleh kosong!")
        return

    npm = input("NPM: ").strip()

    # Validate semester
    while True:
        try:
            semester = int(input("Semester (1-8): "))
            if not (1 <= semester <= 8):
                print("❌ Semester harus 1-8!")
                continue
            break
        except ValueError:
            print("❌ Semester harus angka!")

    # Validate IPK
    while True:
        try:
            ipk = float(input("IPK (0-4): "))
            if not (0 <= ipk <= 4):
                print("❌ IPK harus 0-4!")
                continue
            break
        except ValueError:
            print("❌ IPK harus angka desimal!")

    prodi = input("Program Studi: ").strip()
    status = input("Status (Aktif/Tidak Aktif): ").strip()

    student = {
        'id': student_id,
        'nama': nama,
        'npm': npm,
        'semester': semester,
        'ipk': ipk,
        'prodi': prodi,
        'status': status
    }

    students.append(student)
    print("✓ Mahasiswa berhasil ditambahkan!")

def view_all_students():
    if not students:
        print("❌ Belum ada data mahasiswa!")
        return

    print("\n--- DATA MAHASISWA ---")
    print(f"{'ID':<5} {'Nama':<20} {'NPM':<10} {'Sem':<3} {'IPK':<5} {'Status':<10}")
    print("-" * 60)

    for student in students:
        print(f"{student['id']:<5} {student['nama']:<20} {student['npm']:<10} "
              f"{student['semester']:<3} {student['ipk']:<5.1f} {student['status']:<10}")

def search_student():
    print("\n--- CARI MAHASISWA ---")
    print("1. Cari berdasarkan ID")
    print("2. Cari berdasarkan Nama")
    choice = input("Pilih (1-2): ").strip()

    if choice == '1':
        try:
            student_id = int(input("Masukkan ID: "))
            found = next((s for s in students if s['id'] == student_id), None)
            if found:
                print_student_detail(found)
            else:
                print("❌ Mahasiswa tidak ditemukan!")
        except ValueError:
            print("❌ ID harus angka!")

    elif choice == '2':
        nama = input("Masukkan Nama: ").strip().lower()
        results = [s for s in students if nama in s['nama'].lower()]
        if results:
            print(f"\n--- Hasil Pencarian ({len(results)} ditemukan) ---")
            for student in results:
                print_student_detail(student)
        else:
            print("❌ Tidak ada hasil!")

def print_student_detail(student):
    print(f"\nID        : {student['id']}")
    print(f"Nama      : {student['nama']}")
    print(f"NPM       : {student['npm']}")
    print(f"Semester  : {student['semester']}")
    print(f"IPK       : {student['ipk']}")
    print(f"Prodi     : {student['prodi']}")
    print(f"Status    : {student['status']}")

def update_student():
    print("\n--- UPDATE DATA ---")
    try:
        student_id = int(input("Masukkan ID: "))
        student = next((s for s in students if s['id'] == student_id), None)
        if not student:
            print("❌ Mahasiswa tidak ditemukan!")
            return

        print("Masukkan data baru (tekan Enter untuk skip):")

        new_nama = input(f"Nama [{student['nama']}]: ").strip()
        if new_nama:
            student['nama'] = new_nama

        new_ipk = input(f"IPK [{student['ipk']}]: ").strip()
        if new_ipk:
            student['ipk'] = float(new_ipk)

        new_semester = input(f"Semester [{student['semester']}]: ").strip()
        if new_semester:
            student['semester'] = int(new_semester)

        new_status = input(f"Status [{student['status']}]: ").strip()
        if new_status:
            student['status'] = new_status

        print("✓ Data berhasil diupdate!")
    except ValueError:
        print("❌ Input tidak valid!")

def delete_student():
    print("\n--- HAPUS MAHASISWA ---")
    try:
        student_id = int(input("Masukkan ID: "))
        student = next((s for s in students if s['id'] == student_id), None)
        if not student:
            print("❌ Mahasiswa tidak ditemukan!")
            return

        print(f"Yakin hapus {student['nama']}? (y/n): ", end="")
        if input().lower() == 'y':
            students.remove(student)
            print("✓ Data berhasil dihapus!")
        else:
            print("Dibatalkan")
    except ValueError:
        print("❌ ID harus angka!")

def save_data():
    try:
        with open(FILENAME, 'w') as f:
            f.write("id,nama,npm,semester,ipk,prodi,status\n")
            for s in students:
                f.write(f"{s['id']},{s['nama']},{s['npm']},{s['semester']},"
                        f"{s['ipk']},{s['prodi']},{s['status']}\n")
    except Exception as e:
        print(f"❌ Error: {e}")

def load_data():
    global students
    try:
        with open(FILENAME, 'r') as f:
            lines = f.readlines()[1:]
            for line in lines:
                parts = line.strip().split(',')
                if len(parts) == 7:
                    student = {
                        'id': int(parts[0]),
                        'nama': parts[1],
                        'npm': parts[2],
                        'semester': int(parts[3]),
                        'ipk': float(parts[4]),
                        'prodi': parts[5],
                        'status': parts[6]
                    }
                    students.append(student)
    except FileNotFoundError:
        pass

def show_statistics():
    if not students:
        print("❌ Belum ada data!")
        return

    print("\n--- STATISTIK ---")
    print(f"Total Mahasiswa: {len(students)}")

    active = sum(1 for s in students if s['status'] == 'Aktif')
    print(f"Aktif: {active}")

    avg_ipk = sum(s['ipk'] for s in students) / len(students)
    print(f"Rata-rata IPK: {avg_ipk:.2f}")

    highest_ipk = max(students, key=lambda s: s['ipk'])
    print(f"IPK Tertinggi: {highest_ipk['nama']} ({highest_ipk['ipk']})")

if __name__ == "__main__":
    main()
```

---

## 🧪 Testing

### Test Cases

```
Test 1: Add Student
├── Input: ID=1, Nama=Ali, dll
└── Expected: ✓ Ditambahkan

Test 2: Duplicate ID
├── Input: ID yang sudah ada
└── Expected: ❌ ID sudah digunakan

Test 3: Invalid IPK
├── Input: IPK=5
└── Expected: ❌ IPK harus 0-4

Test 4: Search
├── Input: Nama yang ada
└── Expected: ✓ Ditemukan data

Test 5: Update
├── Input: Update nama & IPK
└── Expected: ✓ Data terupdate

Test 6: Save & Load
├── Input: Save data, close, open lagi
└── Expected: ✓ Data persisten
```

---

## 🚀 Enhancement Ideas

1. **Export ke CSV**

   - Tambah opsi menu untuk export to CSV file

2. **Sort Students**

   - Urutkan berdasarkan nama, IPK, semester

3. **Filter by Semester**

   - Tampilkan hanya mahasiswa semester tertentu

4. **Grade Statistics**

   - Hitung berapa A, B, C, D berdasarkan IPK

5. **GUI dengan Tkinter**

   - Buat versi GUI (belajar di modul lanjut)

6. **Database**
   - Gunakan SQLite atau MySQL (lanjutan)

---

## ✅ Completion Checklist

```
☐ Bisa menjalankan program tanpa error
☐ Semua menu (1-8) berfungsi
☐ Validasi input bekerja
☐ Data persisten (save/load bekerja)
☐ Search berfungsi dengan baik
☐ Statistik menampilkan data akurat
☐ Code well-documented
☐ Udah try enhancement minimal 1 fitur
```

Selamat! Anda sudah menyelesaikan PROJECT 1! 🎉

---

**PROJECT 1: Student Management System**
**Difficulty**: ⭐⭐ | **Duration**: 2-3 hours
**Next**: PROJECT 2 - Note Taking App
