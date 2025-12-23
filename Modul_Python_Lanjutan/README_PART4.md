# PART 4: COMPLEX PROJECTS WITH OOP

## 📚 Overview

**Tujuan**: Membuat aplikasi kompleks menggunakan konsep OOP, design patterns, dan best practices.

**Total Projects**: 3 projects
**Duration**: 10-12 jam
**Prerequisite**: Part 1, 2, 3 Completed

---

## 🎯 Projects Overview

```
PROJECT 5: Bank Management System
    ├─ OOP: Classes, inheritance, polymorphism
    ├─ Features: Account, Transactions, Reports
    └─ Concepts: Encapsulation, validation, persistence

PROJECT 6: E-Commerce Manager
    ├─ OOP: Multiple classes, relationships
    ├─ Features: Products, Carts, Orders, Inventory
    └─ Concepts: Data structures, business logic

PROJECT 7: Task Management System
    ├─ OOP: Complex relationships, design patterns
    ├─ Features: Tasks, Projects, Users, Notifications
    └─ Concepts: Factory pattern, observer pattern
```

---

## 🏦 PROJECT 5: BANK MANAGEMENT SYSTEM

### Requirements

```
Classes Needed:
- Account (account_number, owner, balance, account_type)
- Transaction (transaction_type, amount, date, balance_after)
- Bank (manages accounts, transactions)

Features:
- Create account
- Deposit/Withdraw
- Transfer money
- Check balance
- Transaction history
- Interest calculation
- Account closure
```

### Class Architecture

```python
class Account:
    """Bank account base class"""
    def __init__(self, account_number, owner, initial_balance=0):
        self.account_number = account_number
        self.owner = owner
        self.__balance = initial_balance
        self.transactions = []

    def deposit(self, amount):
        """Add money to account"""
        if amount > 0:
            self.__balance += amount
            self._record_transaction("DEPOSIT", amount)
            return True
        return False

    def withdraw(self, amount):
        """Withdraw money from account"""
        if amount > 0 and amount <= self.__balance:
            self.__balance -= amount
            self._record_transaction("WITHDRAW", amount)
            return True
        return False

    def transfer(self, other_account, amount):
        """Transfer to another account"""
        if self.withdraw(amount):
            other_account.deposit(amount)
            return True
        return False

    def _record_transaction(self, trans_type, amount):
        """Record transaction history"""
        self.transactions.append({
            'type': trans_type,
            'amount': amount,
            'balance_after': self.__balance,
            'date': datetime.now().isoformat()
        })

    def get_balance(self):
        return self.__balance

class SavingsAccount(Account):
    """Savings account with interest"""
    def __init__(self, account_number, owner, initial_balance=0):
        super().__init__(account_number, owner, initial_balance)
        self.interest_rate = 0.02  # 2% per year

    def apply_interest(self):
        """Apply monthly interest"""
        interest = self.get_balance() * (self.interest_rate / 12)
        self.deposit(interest)

class CheckingAccount(Account):
    """Checking account with transaction limit"""
    def __init__(self, account_number, owner, initial_balance=0):
        super().__init__(account_number, owner, initial_balance)
        self.transaction_limit = 10

    def can_transact(self):
        """Check if transaction limit reached"""
        monthly_transactions = len(self.transactions)
        return monthly_transactions < self.transaction_limit

class Bank:
    """Bank manager"""
    def __init__(self, bank_name):
        self.bank_name = bank_name
        self.accounts = {}

    def create_account(self, account_type, account_number, owner):
        """Create new account"""
        if account_type == "savings":
            account = SavingsAccount(account_number, owner)
        elif account_type == "checking":
            account = CheckingAccount(account_number, owner)

        self.accounts[account_number] = account
        return account

    def get_account(self, account_number):
        """Get account by number"""
        return self.accounts.get(account_number)

    def total_deposits(self):
        """Total deposits in bank"""
        return sum(acc.get_balance() for acc in self.accounts.values())
```

### Usage Example

```python
# Create bank
bank = Bank("Bank Indonesia")

# Create accounts
account1 = bank.create_account("savings", "ACC001", "Ahmad")
account2 = bank.create_account("checking", "ACC002", "Budi")

# Operations
account1.deposit(1000000)
account2.deposit(500000)
account1.transfer(account2, 100000)
account1.apply_interest()

# Reports
print(f"Balance {account1.account_number}: Rp {account1.get_balance():,.0f}")
print(f"Total bank deposits: Rp {bank.total_deposits():,.0f}")
```

---

## 🛒 PROJECT 6: E-COMMERCE MANAGER

### Class Architecture

```python
class Product:
    """Product in store"""
    def __init__(self, product_id, name, price, stock):
        self.product_id = product_id
        self.name = name
        self.price = price
        self.stock = stock

    def decrease_stock(self, quantity):
        if quantity <= self.stock:
            self.stock -= quantity
            return True
        return False

class Cart:
    """Shopping cart"""
    def __init__(self, customer_id):
        self.customer_id = customer_id
        self.items = []  # List of (product, quantity)

    def add_item(self, product, quantity):
        """Add product to cart"""
        self.items.append((product, quantity))

    def calculate_total(self):
        """Calculate cart total"""
        return sum(product.price * quantity
                   for product, quantity in self.items)

    def clear(self):
        """Clear cart"""
        self.items = []

class Order:
    """Customer order"""
    def __init__(self, order_id, customer, cart):
        self.order_id = order_id
        self.customer = customer
        self.items = cart.items.copy()
        self.total = cart.calculate_total()
        self.status = "Pending"
        self.date = datetime.now().isoformat()

    def process(self):
        """Process order - reduce stock"""
        for product, quantity in self.items:
            product.decrease_stock(quantity)
        self.status = "Processed"

class Store:
    """E-commerce store"""
    def __init__(self, store_name):
        self.store_name = store_name
        self.products = {}
        self.orders = []

    def add_product(self, product):
        self.products[product.product_id] = product

    def create_order(self, customer_id, cart):
        """Create and process order"""
        order = Order(f"ORD{len(self.orders)+1}", customer_id, cart)
        order.process()
        self.orders.append(order)
        return order

    def get_inventory(self):
        """Get inventory report"""
        return {p.name: p.stock for p in self.products.values()}
```

### Usage

```python
# Setup store
store = Store("TechShop")

# Add products
p1 = Product("P001", "Laptop", 8000000, 10)
p2 = Product("P002", "Mouse", 200000, 50)
store.add_product(p1)
store.add_product(p2)

# Customer shopping
cart = Cart("CUST001")
cart.add_item(p1, 1)
cart.add_item(p2, 2)

# Create order
order = store.create_order("CUST001", cart)
print(f"Order total: Rp {order.total:,.0f}")
print(f"Inventory: {store.get_inventory()}")
```

---

## 📝 PROJECT 7: TASK MANAGEMENT SYSTEM

### Advanced Features

```python
class Task:
    def __init__(self, task_id, title, priority):
        self.task_id = task_id
        self.title = title
        self.priority = priority
        self.status = "Todo"
        self.assignee = None

    def complete(self):
        self.status = "Done"

class Project:
    def __init__(self, project_id, name, owner):
        self.project_id = project_id
        self.name = name
        self.owner = owner
        self.tasks = []

    def add_task(self, task):
        self.tasks.append(task)

    def get_progress(self):
        if not self.tasks:
            return 0
        completed = sum(1 for t in self.tasks if t.status == "Done")
        return (completed / len(self.tasks)) * 100

class Team:
    def __init__(self, team_name):
        self.team_name = team_name
        self.members = []
        self.projects = []

    def add_member(self, member):
        self.members.append(member)

    def create_project(self, project_id, name):
        project = Project(project_id, name, self)
        self.projects.append(project)
        return project

    def get_team_progress(self):
        """Overall team progress"""
        if not self.projects:
            return 0
        avg_progress = sum(p.get_progress() for p in self.projects) / len(self.projects)
        return avg_progress
```

---

## 🎯 Key Learnings from Part 4

✓ **Class design & relationships**
✓ **Inheritance & polymorphism in practice**
✓ **Encapsulation & data protection**
✓ **Business logic implementation**
✓ **Code organization & architecture**
✓ **Error handling & validation**
✓ **Data persistence (JSON/CSV)**

---

## 🚀 After Part 4

You are ready for:

- ✓ Web frameworks (Django, Flask)
- ✓ Database development (SQLAlchemy)
- ✓ Production code development
- ✓ Contributing to open source
- ✓ Building complete applications

---

## 📊 Learning Progress

```
PART 1: Projects (4 projects)
  └─ Basic programming concepts

PART 2: Standard Library (6 modules)
  └─ File I/O, Datetime, JSON, CSV

PART 3: OOP (6 topics)
  └─ Classes, Inheritance, Polymorphism

PART 4: Complex Projects (3 projects)
  └─ Real-world applications with OOP

═══════════════════════════════════════
✓ READY FOR PROFESSIONAL DEVELOPMENT
═══════════════════════════════════════
```

---

**PART 4: Complex Projects**
**Module Complete! 🎉**

Next Step: Build your own projects!
