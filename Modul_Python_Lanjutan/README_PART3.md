# PART 3: OBJECT-ORIENTED PROGRAMMING (OOP)

## 📚 Overview

**Tujuan**: Memahami konsep OOP dan implementasinya dalam Python untuk membuat code yang lebih terstruktur, reusable, dan maintainable.

**Total Topics**: 6 modules
**Duration**: 8-10 jam
**Prerequisite**: Part 1 & 2 Completed

---

## 🎯 OOP Concept Path

```
TOPIC 1: Classes & Objects
    ├─ Class definition
    ├─ Objects creation
    └─ Instance variables

TOPIC 2: Attributes & Methods
    ├─ Instance methods
    ├─ Class variables
    └─ Method types (__init__, self)

TOPIC 3: Inheritance
    ├─ Parent & Child classes
    ├─ Method overriding
    └─ Multiple inheritance

TOPIC 4: Polymorphism & Encapsulation
    ├─ Polymorphism concept
    ├─ Encapsulation (private/public)
    └─ Abstraction

TOPIC 5: Special Methods
    ├─ Magic methods (__str__, __repr__)
    ├─ Operator overloading
    └─ Context managers

TOPIC 6: Abstract Classes & Interfaces
    ├─ ABC (Abstract Base Class)
    ├─ Interface patterns
    └─ Design patterns
```

---

## 📋 Topic Details

### TOPIC 1: Classes & Objects

**Konsep Dasar**:

- Class: Blueprint untuk membuat objects
- Object: Instance dari class
- Attributes: Data yang disimpan object

**Contoh**:

```python
# Define class
class Student:
    def __init__(self, name, npm, gpa):
        self.name = name
        self.npm = npm
        self.gpa = gpa

# Create objects (instances)
student1 = Student("Ahmad", "20001", 3.5)
student2 = Student("Budi", "20002", 3.8)

# Access attributes
print(student1.name)  # Output: Ahmad
```

---

### TOPIC 2: Attributes & Methods

**Methods**:

- Functions yang belong ke class
- Self parameter untuk access object attributes

**Contoh**:

```python
class Student:
    university = "ITB"  # Class variable (shared by all instances)

    def __init__(self, name, npm, gpa):
        self.name = name  # Instance variable
        self.npm = npm
        self.gpa = gpa

    def display_info(self):  # Instance method
        return f"{self.name} ({self.npm}): {self.gpa}"

    @classmethod
    def create_batch(cls, count):  # Class method
        return [cls(f"Student{i}", f"2000{i}", 3.0) for i in range(count)]

    @staticmethod
    def is_excellent(gpa):  # Static method
        return gpa >= 3.5

# Usage
print(Student.university)  # ITB
student = Student("Ahmad", "20001", 3.8)
print(student.display_info())
print(Student.is_excellent(3.8))  # True
```

---

### TOPIC 3: Inheritance

**Konsep**:

- Child class mewarisi attributes & methods dari parent class
- Reusability & code organization

**Contoh**:

```python
# Parent class
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def display(self):
        print(f"{self.name}, {self.age} tahun")

# Child class
class Student(Person):
    def __init__(self, name, age, npm, gpa):
        super().__init__(name, age)  # Call parent __init__
        self.npm = npm
        self.gpa = gpa

    def display(self):  # Override parent method
        super().display()
        print(f"NPM: {self.npm}, GPA: {self.gpa}")

# Usage
student = Student("Ahmad", 20, "20001", 3.5)
student.display()
# Output:
# Ahmad, 20 tahun
# NPM: 20001, GPA: 3.5
```

---

### TOPIC 4: Polymorphism & Encapsulation

**Polymorphism**: Same method name, different behavior

```python
class Animal:
    def sound(self):
        pass

class Dog(Animal):
    def sound(self):
        return "Woof"

class Cat(Animal):
    def sound(self):
        return "Meow"

# Usage
animals = [Dog(), Cat()]
for animal in animals:
    print(animal.sound())  # Different outputs
```

**Encapsulation**: Hide internal details

```python
class BankAccount:
    def __init__(self, owner, balance):
        self.owner = owner
        self.__balance = balance  # Private attribute (name mangling)

    def deposit(self, amount):
        if amount > 0:
            self.__balance += amount

    def get_balance(self):
        return self.__balance
```

---

### TOPIC 5: Special Methods

**Magic Methods**:

```python
class Student:
    def __init__(self, name, gpa):
        self.name = name
        self.gpa = gpa

    def __str__(self):  # String representation (for users)
        return f"{self.name}: {self.gpa}"

    def __repr__(self):  # Official representation (for developers)
        return f"Student('{self.name}', {self.gpa})"

    def __eq__(self, other):  # Equality operator
        return self.gpa == other.gpa

    def __lt__(self, other):  # Less than operator
        return self.gpa < other.gpa

    def __len__(self):  # len() function
        return len(self.name)

# Usage
s1 = Student("Ahmad", 3.8)
print(str(s1))  # Ahmad: 3.8
print(repr(s1))  # Student('Ahmad', 3.8)
print(s1 == Student("Budi", 3.8))  # True
```

---

### TOPIC 6: Abstract Classes & Design Patterns

**Abstract Base Class**:

```python
from abc import ABC, abstractmethod

class Shape(ABC):  # Abstract class
    @abstractmethod
    def area(self):
        pass

class Circle(Shape):
    def __init__(self, radius):
        self.radius = radius

    def area(self):
        return 3.14 * self.radius ** 2

class Square(Shape):
    def __init__(self, side):
        self.side = side

    def area(self):
        return self.side ** 2

# Usage
shapes = [Circle(5), Square(4)]
for shape in shapes:
    print(f"Area: {shape.area()}")
```

---

## 🧪 Praktik: Design Patterns

### Pattern 1: Singleton

```python
class Database:
    _instance = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance

db1 = Database()
db2 = Database()
print(db1 is db2)  # True
```

### Pattern 2: Factory

```python
class Animal:
    @staticmethod
    def create(animal_type):
        if animal_type == 'dog':
            return Dog()
        elif animal_type == 'cat':
            return Cat()

animal = Animal.create('dog')
```

---

## 📊 OOP Benefits

✓ **Code Reusability** - Inheritance & composition
✓ **Modularity** - Organized code structure
✓ **Maintainability** - Easier to update & debug
✓ **Extensibility** - Easy to add new features
✓ **Scalability** - Better for large projects

---

## ✅ Setelah Part 3

Anda sudah siap untuk:

- ✓ Part 4: Complex Projects menggunakan OOP
- ✓ Production-level code development
- ✓ Framework seperti Django, Flask

---

**PART 3: Object-Oriented Programming**
**Next**: Part 4 - Complex Projects
