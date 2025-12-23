# PROJECT 2: NOTE-TAKING APP

## 📌 Overview

**Tujuan**: Membuat aplikasi catatan dengan fitur create, read, update, delete, dan file storage.

**Level**: ⭐⭐ (Intermediate)
**Duration**: 2-3 jam
**Key Skills**: String processing, File I/O, Search & Filter

---

## 🎯 Requirements

### Data Structure

```
Setiap note memiliki:
- ID (unique)
- Title
- Content
- Date Created
- Date Modified
- Category (Personal, Work, Study)
- Status (Active/Archived)
```

### Fitur Utama

1. **Create Note** - Buat catatan baru
2. **View Notes** - Lihat semua catatan
3. **Read Note** - Baca isi catatan
4. **Edit Note** - Ubah judul/isi
5. **Delete Note** - Hapus catatan
6. **Search** - Cari berdasarkan keyword
7. **Filter by Category** - Tampilkan per kategori
8. **Archive** - Arsipkan catatan lama

---

## 💻 Implementation Highlights

### Key Concepts

- String methods: `find()`, `replace()`, `strip()`
- List comprehension untuk search & filter
- Datetime untuk timestamp
- File operations: read, write, append

### Code Example

```python
import datetime

notes = []
FILENAME = "notes_data.txt"

def create_note():
    """Create new note"""
    title = input("Judul: ").strip()
    content = input("Isi catatan:\n").strip()
    category = input("Kategori (Personal/Work/Study): ").strip()

    note = {
        'id': len(notes) + 1,
        'title': title,
        'content': content,
        'category': category,
        'created': datetime.datetime.now().strftime("%Y-%m-%d %H:%M"),
        'modified': datetime.datetime.now().strftime("%Y-%m-%d %H:%M"),
        'status': 'Active'
    }

    notes.append(note)
    print("✓ Catatan berhasil disimpan!")

def search_notes():
    """Search notes by keyword"""
    keyword = input("Cari kata kunci: ").strip().lower()
    results = [n for n in notes
               if keyword in n['title'].lower() or
                  keyword in n['content'].lower()]

    if results:
        for note in results:
            print(f"\n[{note['id']}] {note['title']} ({note['category']})")
    else:
        print("❌ Tidak ada hasil pencarian!")

def display_note(note):
    """Display single note"""
    print(f"\n{'='*50}")
    print(f"Judul    : {note['title']}")
    print(f"Kategori : {note['category']}")
    print(f"Dibuat   : {note['created']}")
    print(f"Diubah   : {note['modified']}")
    print(f"Status   : {note['status']}")
    print(f"{'='*50}")
    print(f"Isi:\n{note['content']}")
    print(f"{'='*50}")
```

---

## 📋 Full Project Features

### Advanced Features

- **Syntax Highlighting** untuk format text (bold, italic)
- **Word Count** - Hitung jumlah kata
- **Tags** - Kelompokkan catatan dengan tags
- **Export** - Export ke PDF atau HTML
- **Reminder** - Set reminder untuk catatan penting

### File Format

```
# notes_data.txt
id|title|content|category|created|modified|status
1|Python Tips|...content...|Study|2025-12-23 10:30|2025-12-23 14:45|Active
```

---

## 🧪 Testing

```
✓ Create note dengan berbagai kategori
✓ Search menggunakan berbagai keyword
✓ Edit note dan lihat timestamp berubah
✓ Archive note yang tidak aktif
✓ Data persisten saat close & open
```

---

## 🚀 Enhancement Ideas

1. Rich text editor (bold, italic, underline)
2. Categories management (add, delete custom categories)
3. Export to PDF/Markdown
4. Sync dengan cloud storage
5. GUI dengan tkinter

---

**PROJECT 2: Note-Taking App**
**Next**: PROJECT 3 - Budget Tracker

---

# PROJECT 3: BUDGET TRACKER

## 📌 Overview

**Tujuan**: Membuat aplikasi pencatatan keuangan dengan fitur expense tracking, kategori, dan laporan.

**Level**: ⭐⭐⭐ (Intermediate)
**Duration**: 3-4 jam
**Key Skills**: Data structures, Calculations, Statistics, Report generation

---

## 🎯 Requirements

### Data Structure

```
Setiap transaksi memiliki:
- ID
- Date
- Type (Income/Expense)
- Category (Food, Transport, Entertainment, etc)
- Amount
- Description
- Payment Method (Cash, Card, E-wallet)
```

### Fitur Utama

1. **Add Transaction** - Tambah income/expense
2. **View Transactions** - Lihat semua transaksi
3. **By Date Range** - Filter berdasarkan tanggal
4. **By Category** - Lihat per kategori
5. **Monthly Report** - Laporan bulanan
6. **Statistics** - Total income, expense, balance
7. **Budget Alert** - Peringatan budget terlampaui
8. **Export Report** - Export ke file

---

## 💻 Implementation

### Key Concepts

```python
from datetime import datetime, timedelta
import json

transactions = []

def add_transaction():
    """Add new transaction"""
    trans_type = input("Tipe (Income/Expense): ").strip()
    category = input("Kategori: ").strip()
    amount = float(input("Jumlah: "))
    date = input("Tanggal (YYYY-MM-DD) [Enter for today]: ").strip()

    if not date:
        date = datetime.now().strftime("%Y-%m-%d")

    description = input("Deskripsi: ").strip()

    transaction = {
        'id': len(transactions) + 1,
        'date': date,
        'type': trans_type,
        'category': category,
        'amount': amount,
        'description': description
    }

    transactions.append(transaction)
    print(f"✓ Transaksi berhasil dicatat!")

def monthly_report():
    """Generate monthly report"""
    month = input("Bulan (MM): ").strip()
    year = input("Tahun (YYYY): ").strip()

    period = f"{year}-{month}"

    income = sum(t['amount'] for t in transactions
                 if t['date'].startswith(period) and t['type'] == 'Income')
    expense = sum(t['amount'] for t in transactions
                  if t['date'].startswith(period) and t['type'] == 'Expense')

    print(f"\n--- Laporan {month}/{year} ---")
    print(f"Total Income   : Rp {income:,.0f}")
    print(f"Total Expense  : Rp {expense:,.0f}")
    print(f"Balance        : Rp {income - expense:,.0f}")

def category_summary():
    """Show expense by category"""
    print("\n--- Pengeluaran per Kategori ---")

    categories = {}
    for t in transactions:
        if t['type'] == 'Expense':
            if t['category'] not in categories:
                categories[t['category']] = 0
            categories[t['category']] += t['amount']

    for cat, total in sorted(categories.items(), key=lambda x: x[1], reverse=True):
        percentage = (total / sum(categories.values())) * 100
        print(f"{cat:<20} : Rp {total:>10,.0f} ({percentage:>5.1f}%)")
```

### Advanced Features

- Pie chart visualization
- Budget planning & alerts
- Recurring expenses
- Multiple wallets/accounts
- Debt tracking

---

## 🧪 Testing

```
✓ Income dan expense tercatat dengan benar
✓ Laporan bulanan menunjukkan balance akurat
✓ Kategori summary correct
✓ Data persisten
```

---

**PROJECT 3: Budget Tracker**
**Difficulty**: ⭐⭐⭐
**Next**: PROJECT 4 - Todo List

---

# PROJECT 4: TODO LIST APPLICATION

## 📌 Overview

**Tujuan**: Membuat aplikasi todo list dengan fitur lengkap, deadline, priority, dan JSON storage.

**Level**: ⭐⭐⭐ (Intermediate-Advanced)
**Duration**: 3-4 jam
**Key Skills**: JSON, Datetime, Complete Application

---

## 🎯 Requirements

### Data Structure

```
Setiap task memiliki:
- ID
- Title
- Description
- Priority (High/Medium/Low)
- Category
- Deadline
- Status (Todo/In Progress/Done)
- Date Created
- Date Completed
```

### Fitur Utama

1. **Add Task** - Tambah task baru
2. **View Tasks** - Tampilkan semua (dengan filter status)
3. **Mark as Done** - Tandai task selesai
4. **Edit Task** - Ubah title/deadline
5. **Delete Task** - Hapus task
6. **Priority View** - Tampilkan per priority
7. **Due Date Alert** - Peringatan deadline
8. **Statistics** - Jumlah task per status

---

## 💻 Implementation

### Key Concepts

```python
import json
from datetime import datetime

tasks = []
FILENAME = "tasks.json"

def add_task():
    """Add new task"""
    title = input("Task: ").strip()
    description = input("Deskripsi: ").strip()
    priority = input("Priority (High/Medium/Low): ").strip()
    deadline = input("Deadline (YYYY-MM-DD): ").strip()
    category = input("Kategori (Work/Personal/Study): ").strip()

    task = {
        'id': len(tasks) + 1,
        'title': title,
        'description': description,
        'priority': priority,
        'category': category,
        'deadline': deadline,
        'status': 'Todo',
        'created': datetime.now().isoformat(),
        'completed': None
    }

    tasks.append(task)
    save_tasks()
    print("✓ Task berhasil ditambahkan!")

def save_tasks():
    """Save to JSON file"""
    with open(FILENAME, 'w') as f:
        json.dump(tasks, f, indent=2)

def load_tasks():
    """Load from JSON file"""
    global tasks
    try:
        with open(FILENAME, 'r') as f:
            tasks = json.load(f)
    except FileNotFoundError:
        tasks = []

def show_overdue():
    """Show tasks yang sudah deadline"""
    today = datetime.now().strftime("%Y-%m-%d")
    overdue = [t for t in tasks
               if t['deadline'] < today and t['status'] != 'Done']

    if overdue:
        print("\n⚠️  TASKS YANG SUDAH DEADLINE:")
        for task in overdue:
            days_late = (datetime.now() - datetime.fromisoformat(task['deadline'])).days
            print(f"- {task['title']} ({days_late} hari terlambat)")

def view_by_priority():
    """Show tasks grouped by priority"""
    for priority in ['High', 'Medium', 'Low']:
        tasks_by_priority = [t for t in tasks if t['priority'] == priority]
        if tasks_by_priority:
            print(f"\n{priority} Priority:")
            for task in tasks_by_priority:
                status_emoji = "✓" if task['status'] == 'Done' else "○"
                print(f"  {status_emoji} [{task['id']}] {task['title']}")
```

### Advanced Features

- Recurring tasks
- Subtasks
- Collaboration features
- Notification system
- Pomodoro timer integration

---

## 📊 Project Progression

```
PROJECT 1 (Student Management)
    ↓ Learn: List, Dict, File I/O, Functions

PROJECT 2 (Note Taking)
    ↓ Learn: String methods, Text processing

PROJECT 3 (Budget Tracker)
    ↓ Learn: Calculations, Statistics, Data analysis

PROJECT 4 (Todo List)
    ↓ Learn: JSON, Datetime, Complete application

READY FOR:
    → Part 2 (Standard Library)
    → Part 3 (OOP)
    → Part 4 (Complex Projects)
```

---

## ✅ Setelah PROJECT 4

Anda sudah siap untuk:

- ✓ Part 2: Module Python (os, json, datetime, csv, etc)
- ✓ Part 3: Object-Oriented Programming
- ✓ Part 4: Complex Projects dengan OOP

**Congratulations! 🎉**

---

**PROJECT 2-4 Summary**
**Created**: Desember 2025
