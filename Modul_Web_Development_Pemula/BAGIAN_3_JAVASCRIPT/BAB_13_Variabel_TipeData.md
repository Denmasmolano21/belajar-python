# BAB 13: Variabel & Tipe Data JavaScript

## 🎯 Objektif Pembelajaran

Setelah menyelesaikan BAB ini, Anda akan:

- ✅ Memahami var, let, dan const
- ✅ Mengerti scope dan hoisting
- ✅ Menguasai tipe data JavaScript
- ✅ Bisa melakukan type coercion
- ✅ Menggunakan template literals dengan baik

---

## 13.1 Variabel (var, let, const)

### Var (Hindari)

```javascript
var name = 'John'
var age = 30

// Masalah: Function scope, bukan block scope
function test() {
  if (true) {
    var x = 10
  }
  console.log(x) // 10 (tidak aman!)
}
```

### Let (Modern - Block Scope)

```javascript
let name = 'John'
name = 'Jane' // Bisa diubah

// Block scope
if (true) {
  let x = 10
}
console.log(x) // ReferenceError (aman!)
```

### Const (Recommended - Immutable)

```javascript
const name = 'John'
name = 'Jane' // ❌ Error

// Tapi properties bisa diubah
const person = { name: 'John' }
person.name = 'Jane' // ✅ Bisa

// Tidak bisa reassign tapi bisa mutate
const arr = [1, 2, 3]
arr.push(4) // ✅ Bisa
arr = [] // ❌ Error
```

### Best Practice

```javascript
// Gunakan const by default
const name = 'John'

// Gunakan let jika perlu reassign
let count = 0
count++

// Hindari var
// var old = "don't use";
```

---

## 13.2 Scope

### Global Scope

```javascript
const globalVar = "I'm global"

function test() {
  console.log(globalVar) // "I'm global"
}
```

### Function Scope

```javascript
function test() {
  const localVar = "I'm local"
  console.log(localVar) // "I'm local"
}

console.log(localVar) // ❌ ReferenceError
```

### Block Scope

```javascript
{
  const x = 10
}
console.log(x) // ❌ ReferenceError

if (true) {
  let y = 20
}
console.log(y) // ❌ ReferenceError
```

---

## 13.3 Tipe Data Primitif

### String

```javascript
const str1 = 'Hello'
const str2 = 'Hello'
const str3 = `Hello`

// Methods
str1.length // 5
str1.toUpperCase() // "HELLO"
str1.toLowerCase() // "hello"
str1.charAt(0) // "H"
str1.indexOf('l') // 2
str1.slice(0, 2) // "He"
str1.split('') // ["H", "e", "l", "l", "o"]
```

### Number

```javascript
const int = 42
const float = 3.14
const negative = -10

// Methods
;(3.14159).toFixed(2) // "3.14"
parseInt('42') // 42
parseFloat('3.14') // 3.14
isNaN('hello') // true
isFinite(100) // true
```

### Boolean

```javascript
const isTrue = true
const isFalse = false

// Falsy values
false, 0, '', null, undefined, NaN

// Truthy values
true, 1, 'text', [], {}, function () {}
```

### Null & Undefined

```javascript
let x = null // Intentional empty
let y // Unintentional empty (undefined)
let z = undefined // Explicit undefined

x === null // true
y === undefined // true
```

---

## 13.4 Tipe Data Complex

### Array

```javascript
const arr = [1, 2, 3, 'four', true]

arr[0] // 1
arr.length // 5
arr.push(5) // [1, 2, 3, "four", true, 5]
arr.pop() // Remove last
arr.shift() // Remove first
arr.unshift(0) // Add to start

// Methods
arr.map((x) => x * 2)
arr.filter((x) => x > 2)
arr.find((x) => x === 3)
arr.includes(2) // true
arr.join(',') // "1,2,3,four,true"
```

### Object

```javascript
const person = {
  name: 'John',
  age: 30,
  city: 'NYC',
  greet() {
    return `Hi, I'm ${this.name}`
  },
}

person.name // "John"
person['age'] // 30
person.greet() // "Hi, I'm John"

// Modification
person.name = 'Jane'
person.email = 'jane@example.com'
delete person.city

// Methods
Object.keys(person) // ["name", "age", "greet", "email"]
Object.values(person) // ["Jane", 30, fn, "jane@example.com"]
Object.entries(person) // [["name", "Jane"], ...]
```

---

## 13.5 Type Coercion

### Implicit Coercion

```javascript
// String coercion
'5' + 3 // "53" (string)
'5' - 3 // 2 (number)

// Number coercion
true + 1 // 2
false + 1 // 1
'10' * '2' // 20

// Truthy/Falsy
if ('hello') {
  // true
  console.log('Truthy')
}

if (0) {
  // false
  console.log("Won't print")
}
```

### Explicit Coercion

```javascript
// To String
String(123) // "123"
;(123).toString() // "123"
123 + '' // "123"

// To Number
Number('123') // 123
parseInt('123') // 123
parseFloat('3.14') // 3.14
;+'123' // 123

// To Boolean
Boolean(0) // false
Boolean(1) // true
!!1 // true
```

---

## 13.6 Template Literals

### Interpolation

```javascript
const name = 'John'
const age = 30

const message = `Hello, ${name}!`
// "Hello, John!"

const info = `${name} is ${age} years old`
// "John is 30 years old"

const result = `${5 + 3}`
// "8"
```

### Multi-line

```javascript
const html = `
  <div>
    <h1>Title</h1>
    <p>Paragraph</p>
  </div>
`
```

---

## 13.7 Destructuring

### Array Destructuring

```javascript
const arr = [1, 2, 3]
const [a, b, c] = arr
console.log(a) // 1
console.log(b) // 2

const [x, , z] = arr // Skip second
```

### Object Destructuring

```javascript
const person = { name: 'John', age: 30 }
const { name, age } = person
console.log(name) // "John"

const { name: personName } = person // Rename
```

---

## 🔨 Latihan 13.1: Variabel & Tipe Data

### Tugas

Buat script yang menggunakan berbagai tipe data.

### Code

```javascript
// Variables
const name = 'Alice'
let age = 25
const city = 'Tokyo'

// String
console.log(`${name} is ${age} and lives in ${city}`)

// Array
const hobbies = ['reading', 'coding', 'gaming']
console.log(hobbies[0]) // "reading"
hobbies.push('swimming')
console.log(hobbies.length) // 4

// Object
const person = {
  name: 'Bob',
  age: 30,
  email: 'bob@example.com',
  greet() {
    return `Hello, I'm ${this.name}`
  },
}

console.log(person.greet())
console.log(Object.keys(person))

// Array of Objects
const people = [
  { name: 'Alice', age: 25 },
  { name: 'Bob', age: 30 },
  { name: 'Charlie', age: 35 },
]

people.forEach((p) => {
  console.log(`${p.name}: ${p.age}`)
})
```

---

## 🔨 Latihan 13.2: Template Literals

### Tugas

Buat HTML template menggunakan template literals.

### Code

```javascript
const products = [
  { id: 1, name: 'Laptop', price: 999 },
  { id: 2, name: 'Phone', price: 599 },
  { id: 3, name: 'Tablet', price: 399 },
]

// Generate HTML
const html = `
  <div class="products">
    ${products
      .map(
        (p) => `
      <div class="product-card">
        <h3>${p.name}</h3>
        <p>Price: $${p.price}</p>
      </div>
    `
      )
      .join('')}
  </div>
`

console.log(html)
document.body.innerHTML = html
```

---

[← Kembali ke BAB 12](BAB_12_Pengenalan_JavaScript.md) | [INDEX](../INDEX.md)
