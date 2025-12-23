# PART 2: PYTHON STANDARD LIBRARY MODULES

## 📚 Overview

**Tujuan**: Mempelajari modul-modul penting dalam Python standard library untuk manipulasi file, tanggal, randomization, data processing, dan mathematical operations.

**Total Files**: 6 modules
**Duration**: 6-8 jam
**Prerequisite**: Menyelesaikan Part 1 Projects

---

## 🎯 Learning Path

```
├── MODUL 1: OS Module
│   └── File & Directory Operations
├── MODUL 2: Datetime Module
│   └── Date, Time & Timestamp
├── MODUL 3: Random Module
│   └── Random Selection & Generation
├── MODUL 4: JSON Module
│   └── JSON Data Processing
├── MODUL 5: CSV Module
│   └── CSV File Operations
└── MODUL 6: Math & Statistics
    └── Mathematical & Statistical Functions
```

---

## 📋 Modul Details

### MODUL 1: OS Module

**Pembelajaran**: File paths, directory operations, file existence checks, environment variables

**Key Functions**:

- `os.path.join()` - Combine paths
- `os.listdir()` - List directory contents
- `os.mkdir()` / `os.makedirs()` - Create folders
- `os.path.exists()` - Check existence
- `os.remove()` - Delete files
- `os.rename()` - Rename files

**Practical Usage**:

```python
import os

# Get current directory
current = os.getcwd()

# List files
files = os.listdir(current)

# Create directory if not exists
if not os.path.exists('data'):
    os.makedirs('data')

# Join paths properly
filepath = os.path.join('data', 'myfile.txt')
```

---

### MODUL 2: Datetime Module

**Pembelajaran**: Working with dates, times, timestamps, and time calculations

**Key Classes**:

- `datetime.date()` - Date objects
- `datetime.time()` - Time objects
- `datetime.datetime()` - Combined date & time
- `datetime.timedelta()` - Time differences

**Practical Usage**:

```python
from datetime import datetime, timedelta

# Current date and time
now = datetime.now()
print(now.strftime("%Y-%m-%d %H:%M:%S"))

# Calculate days ago
one_week_ago = datetime.now() - timedelta(days=7)

# Parse date string
date_obj = datetime.strptime("2025-12-23", "%Y-%m-%d")

# Age calculation
birth_date = datetime(2000, 1, 15)
age = (datetime.now() - birth_date).days // 365
```

---

### MODUL 3: Random Module

**Pembelajaran**: Generate random numbers, select random items, shuffle lists

**Key Functions**:

- `random.randint()` - Random integer
- `random.choice()` - Random selection
- `random.shuffle()` - Shuffle list
- `random.sample()` - Random sample without replacement
- `random.uniform()` - Random float

**Practical Usage**:

```python
import random

# Random integer between 1-100
num = random.randint(1, 100)

# Random choice from list
color = random.choice(['red', 'green', 'blue'])

# Shuffle list
numbers = [1, 2, 3, 4, 5]
random.shuffle(numbers)

# Random sample (lottery)
lottery = random.sample(range(1, 50), 6)
```

---

### MODUL 4: JSON Module

**Pembelajaran**: Read, write, and parse JSON data

**Key Functions**:

- `json.loads()` - Parse JSON string
- `json.dumps()` - Convert to JSON string
- `json.load()` - Read JSON file
- `json.dump()` - Write JSON file

**Practical Usage**:

```python
import json

# Dictionary to JSON
data = {'name': 'Ahmad', 'age': 20, 'courses': ['Python', 'Web']}
json_str = json.dumps(data)

# Save to file
with open('data.json', 'w') as f:
    json.dump(data, f, indent=2)

# Read from file
with open('data.json', 'r') as f:
    loaded_data = json.load(f)
```

---

### MODUL 5: CSV Module

**Pembelajaran**: Work with CSV files for data import/export

**Key Functions**:

- `csv.reader()` - Read CSV file
- `csv.writer()` - Write CSV file
- `csv.DictReader()` - Read as dictionaries
- `csv.DictWriter()` - Write dictionaries

**Practical Usage**:

```python
import csv

# Write CSV
with open('students.csv', 'w', newline='') as f:
    writer = csv.writer(f)
    writer.writerow(['Name', 'NPM', 'GPA'])
    writer.writerow(['Ahmad', '20001', '3.5'])

# Read CSV
with open('students.csv', 'r') as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(f"{row['Name']}: {row['GPA']}")
```

---

### MODUL 6: Math & Statistics

**Pembelajaran**: Mathematical calculations and statistical analysis

**Key Functions**:

- `math.sqrt()` - Square root
- `math.ceil()` / `math.floor()` - Rounding
- `statistics.mean()` - Average
- `statistics.median()` - Median
- `statistics.stdev()` - Standard deviation

**Practical Usage**:

```python
import math
import statistics

# Math functions
sqrt = math.sqrt(16)  # 4
pi = math.pi

# Statistics
grades = [85, 90, 78, 92, 88]
avg = statistics.mean(grades)
median = statistics.median(grades)
stdev = statistics.stdev(grades)

print(f"Average: {avg:.1f}")
print(f"Std Dev: {stdev:.1f}")
```

---

## 🧪 Praktik: Integrasi Modules

### Project: Student Data Manager

Menggunakan semua modules untuk membuat aplikasi:

```python
import os
import json
import csv
from datetime import datetime
import statistics

# Struktur:
# - Menggunakan os untuk file management
# - JSON untuk backup data
# - CSV untuk export laporan
# - Datetime untuk tracking
# - Statistics untuk analisis nilai
```

---

## ✅ Completion

Setelah Part 2, Anda siap untuk:

- ✓ Part 3: Object-Oriented Programming
- ✓ Part 4: Complex Projects using OOP

---

**PART 2: Standard Library Overview**
**Next**: Part 3 - Object-Oriented Programming
