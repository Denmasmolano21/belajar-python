# BAB 12: Pengenalan JavaScript

## 🎯 Objektif Pembelajaran

Setelah menyelesaikan BAB ini, Anda akan:

- ✅ Memahami apa itu JavaScript dan fungsinya
- ✅ Bisa menambahkan JavaScript ke HTML
- ✅ Memahami cara kerja browser JavaScript engine
- ✅ Bisa menggunakan console dan DevTools
- ✅ Membuat website dengan interaksi sederhana

---

## 12.1 Apa itu JavaScript?

**JavaScript** adalah bahasa pemrograman untuk web browser.

JavaScript membuat website:

- 🎯 **Interaktif** - Merespons user action
- 🔄 **Dynamic** - Mengubah konten secara real-time
- 📡 **Communicative** - Berkomunikasi dengan server
- ⚡ **Responsive** - Memberikan feedback instan

### Analogi JavaScript

```
HTML  = Skeleton (kerangka)
CSS   = Skin & Clothes (penampilan)
JavaScript = Brain & Muscles (otak & gerakan)
```

### JavaScript di Browser vs Node.js

```javascript
// JavaScript di Browser → Untuk user interaction
document.getElementById('btn').addEventListener('click', () => {
  alert('Button clicked!')
})

// JavaScript di Node.js → Untuk backend
const fs = require('fs')
fs.writeFileSync('file.txt', 'content')
```

Modul ini fokus pada **JavaScript di Browser**.

---

## 12.2 Sejarah JavaScript

| Tahun | Peristiwa                                |
| ----- | ---------------------------------------- |
| 1995  | Brendan Eich menciptakan JavaScript      |
| 1997  | JavaScript menjadi standard (ECMAScript) |
| 2009  | ES5 dengan fitur significant             |
| 2015  | ES6 (ES2015) - Major update              |
| 2021+ | Yearly updates (ES2021, ES2022, etc)     |

**Sekarang kita menggunakan ES6+ (modern JavaScript)**

---

## 12.3 JavaScript di Browser

### Bagaimana Browser Menjalankan JavaScript?

```
1. Browser load HTML file
2. Browser parse HTML & CSS
3. Browser jalankan JavaScript
4. JavaScript bisa ubah HTML & CSS
5. Browser re-render halaman
```

### JavaScript Engine

Setiap browser punya JavaScript engine:

- Chrome → V8
- Firefox → SpiderMonkey
- Safari → JavaScriptCore

---

## 12.4 DOM (Document Object Model)

### Apa itu DOM?

DOM adalah representation dari HTML dalam bentuk tree/object yang bisa dimanipulasi dengan JavaScript.

### DOM Tree

```html
<html>
  <head>
    <title>My Page</title>
  </head>
  <body>
    <h1>Hello</h1>
    <p>Paragraph</p>
  </body>
</html>
```

Dalam bentuk tree:

```
html
├── head
│   └── title: "My Page"
└── body
    ├── h1: "Hello"
    └── p: "Paragraph"
```

### Akses DOM dengan JavaScript

```javascript
// Akses element
const heading = document.getElementById('myHeading')

// Ubah content
heading.textContent = 'New text'

// Ubah style
heading.style.color = 'red'
```

---

## 12.5 Cara Menambahkan JavaScript

### Cara 1: Inline JavaScript

JavaScript langsung di tag HTML:

```html
<button onclick="alert('Hello!')">Click me</button>
```

**Kekurangan:** Tidak scalable, mixing logic dengan HTML

---

### Cara 2: Internal JavaScript

JavaScript di tag `<script>` di `<head>` atau `<body>`:

```html
<!DOCTYPE html>
<html>
  <head>
    <script>
      console.log('Script di head')
    </script>
  </head>
  <body>
    <button id="myBtn">Click me</button>

    <script>
      document.getElementById('myBtn').addEventListener('click', () => {
        alert('Button clicked!')
      })
    </script>
  </body>
</html>
```

---

### Cara 3: External JavaScript

JavaScript di file terpisah (best practice):

**HTML file:**

```html
<!DOCTYPE html>
<html>
  <head>
    <title>My Page</title>
  </head>
  <body>
    <button id="myBtn">Click me</button>

    <!-- Load external JS file -->
    <script src="script.js"></script>
  </body>
</html>
```

**script.js file:**

```javascript
document.getElementById('myBtn').addEventListener('click', () => {
  alert('Button clicked!')
})
```

### Rekomendasi

✅ **Gunakan External JavaScript untuk production**

---

## 12.6 Console & Developer Tools

### Membuka Console

1. Tekan **F12** atau **Ctrl+Shift+I**
2. Pilih tab **Console**
3. Sekarang Anda bisa tulis JavaScript!

### Console Methods

```javascript
console.log('Log message') // Informasi
console.warn('Warning message') // Peringatan (kuning)
console.error('Error message') // Error (merah)
console.info('Info message') // Informasi
console.table(arrayOrObject) // Tampil sebagai table
console.clear() // Clear console
```

### Debugging dengan Console

```javascript
const name = 'John'
const age = 30

console.log(name) // "John"
console.log(age) // 30
console.log(`${name} is ${age}`) // "John is 30"
console.log({ name, age }) // {name: "John", age: 30}
```

### Tanda Error di Console

Jika ada error, console akan tampil merah dengan message dan line number.

---

## 12.7 Alert, Confirm, Prompt

### Alert

Menampilkan message dan tombol OK:

```javascript
alert('Hello, World!')
```

Gunakan untuk: Informasi penting

---

### Confirm

Menampilkan message dengan tombol OK dan Cancel:

```javascript
const result = confirm('Apakah Anda yakin?')

if (result) {
  console.log('User clicked OK')
} else {
  console.log('User clicked Cancel')
}
```

Gunakan untuk: Konfirmasi action

---

### Prompt

Menampilkan message dengan input field:

```javascript
const name = prompt('Siapa nama Anda?')
console.log(`Hello, ${name}!`)

// Dengan default value
const age = prompt('Berapa umur Anda?', '18')
```

Gunakan untuk: Input simple dari user

---

## 🔨 Latihan 12.1: Script JavaScript Pertama

### Tugas

Buat halaman HTML dengan JavaScript yang menampilkan alert.

### Code

**index.html:**

```html
<!DOCTYPE html>
<html>
  <head>
    <title>First JavaScript</title>
  </head>
  <body>
    <h1>Welcome to JavaScript!</h1>
    <p>Open console (F12) to see messages</p>

    <button id="alertBtn">Show Alert</button>
    <button id="confirmBtn">Show Confirm</button>
    <button id="promptBtn">Show Prompt</button>

    <script src="script.js"></script>
  </body>
</html>
```

**script.js:**

```javascript
// Alert Button
document.getElementById('alertBtn').addEventListener('click', () => {
  alert('Hello! This is an alert message!')
})

// Confirm Button
document.getElementById('confirmBtn').addEventListener('click', () => {
  const result = confirm('Do you like JavaScript?')
  if (result) {
    alert('Great! JavaScript is awesome!')
  } else {
    alert("That's okay, keep learning!")
  }
})

// Prompt Button
document.getElementById('promptBtn').addEventListener('click', () => {
  const name = prompt('What is your name?')
  if (name) {
    alert(`Hello, ${name}!`)
  }
})

// Console messages
console.log('JavaScript file loaded!')
console.log('Open DevTools to see this message')
```

---

## 🔨 Latihan 12.2: Menggunakan Developer Tools

### Tugas

Eksplorasi Developer Tools dan test JavaScript di console.

### Langkah-Langkah

1. **Buka halaman HTML dari Latihan 12.1**

2. **Tekan F12** untuk buka DevTools

3. **Ke tab Console**

4. **Ketik di console:**

   ```javascript
   // Basic
   console.log('Hello')

   // Variable
   let name = 'John'
   console.log(name)

   // Math
   console.log(5 + 3)
   console.log(10 / 2)

   // String
   console.log('Hello ' + 'World')

   // Array
   console.log([1, 2, 3, 4, 5])

   // Object
   console.log({ name: 'John', age: 30 })
   ```

5. **Observe output**

6. **Coba berbagai hal**

---

## 💡 Tips JavaScript

### ✅ DO

- ✅ Gunakan External JavaScript
- ✅ Check console untuk error
- ✅ Gunakan console.log untuk debug
- ✅ Test code di console terlebih dahulu

### ❌ DON'T

- ❌ Jangan pakai alert/confirm/prompt di production
- ❌ Jangan ignore console errors
- ❌ Jangan code tanpa testing
- ❌ Jangan abaikan security

---

## 📝 Ringkasan

- JavaScript adalah bahasa pemrograman untuk web
- 3 cara menambahkan JS: inline, internal, external
- DOM adalah representation dari HTML dalam bentuk object
- Console adalah tempat untuk logging dan debugging
- Alert, confirm, prompt untuk interaksi sederhana

---

**Selamat! Anda sudah membuat JavaScript pertama!** 🎉

[← Kembali ke CSS](../BAGIAN_2_CSS/BAB_6_Pengenalan_CSS.md) | [INDEX](../INDEX.md) | [Ke BAB 13 →](BAB_13_Variabel_TipeData.md)
