# ⚡ QUICK REFERENCE - Cheat Sheet

## HTML QUICK REFERENCE

### Struktur Dasar

```html
<!DOCTYPE html>
<html lang="id">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Judul Halaman</title>
  </head>
  <body>
    <!-- Content -->
  </body>
</html>
```

### Text Tags

```html
<h1>Heading 1</h1>
...
<h6>Heading 6</h6>
<p>Paragraph</p>
<strong>Bold & Important</strong>
<em>Italic & Emphasized</em>
<b>Bold</b>
<i>Italic</i>
<u>Underline</u>
<del>Deleted</del>
<ins>Inserted</ins>
<mark>Marked/Highlighted</mark>
<small>Small text</small>
<sub>Subscript</sub>
<sup>Superscript</sup>
```

### Links & Images

```html
<a href="https://example.com">Link</a>
<a href="page.html">Internal Link</a>
<a href="#section">Anchor Link</a>
<img src="image.jpg" alt="Description" />
```

### Lists

```html
<!-- Unordered -->
<ul>
  <li>Item 1</li>
  <li>Item 2</li>
</ul>

<!-- Ordered -->
<ol>
  <li>Step 1</li>
  <li>Step 2</li>
</ol>

<!-- Description -->
<dl>
  <dt>Term</dt>
  <dd>Definition</dd>
</dl>
```

### Forms

```html
<form action="process.php" method="POST">
  <!-- Text inputs -->
  <input type="text" placeholder="Text" />
  <input type="email" required />
  <input type="password" />
  <input type="number" min="0" max="100" />
  <input type="date" />

  <!-- Textarea -->
  <textarea rows="5" cols="40"></textarea>

  <!-- Select -->
  <select>
    <option value="">Select</option>
    <option value="1">Option 1</option>
  </select>

  <!-- Checkbox & Radio -->
  <input type="checkbox" /> Checkbox <input type="radio" name="group" /> Radio

  <!-- Button -->
  <button type="submit">Submit</button>
  <button type="reset">Reset</button>
</form>
```

### Semantic Elements

```html
<header>Header</header>
<nav>Navigation</nav>
<main>Main Content</main>
<article>Article</article>
<section>Section</section>
<aside>Sidebar</aside>
<footer>Footer</footer>
<figure>
  <img src="image.jpg" alt="" />
  <figcaption>Caption</figcaption>
</figure>
```

### Meta Tags

```html
<!-- Charset -->
<meta charset="UTF-8" />

<!-- Viewport (Responsive) -->
<meta name="viewport" content="width=device-width, initial-scale=1.0" />

<!-- Description (SEO) -->
<meta name="description" content="Page description" />

<!-- Keywords -->
<meta name="keywords" content="keyword1, keyword2" />

<!-- Author -->
<meta name="author" content="Author Name" />

<!-- Social Media -->
<meta property="og:title" content="Title" />
<meta property="og:description" content="Description" />
<meta property="og:image" content="image.jpg" />
```

---

## CSS QUICK REFERENCE

### Cara Menambahkan CSS

```html
<!-- External CSS -->
<link rel="stylesheet" href="style.css" />

<!-- Internal CSS -->
<style>
  body {
    color: blue;
  }
</style>

<!-- Inline CSS -->
<p style="color: blue;">Text</p>
```

### Selectors

```css
/* Element */
h1 {
}
p {
}

/* Class */
.classname {
}

/* ID */
#idname {
}

/* Attribute */
[type='text'] {
}

/* Pseudo-class */
a:hover {
}
input:focus {
}

/* Pseudo-element */
p::before {
  content: '→';
}
p::after {
}
```

### Box Model

```css
.box {
  width: 200px;
  height: 100px;
  padding: 10px; /* Space inside */
  border: 2px solid black;
  margin: 20px; /* Space outside */
}

/* Shorthand */
padding: 10px; /* all sides */
padding: 10px 20px; /* top/bottom left/right */
padding: 10px 20px 30px 40px; /* top right bottom left */
```

### Text & Font

```css
.text {
  color: #333;
  font-family: Arial, sans-serif;
  font-size: 16px;
  font-weight: bold; /* 400=normal, 700=bold */
  line-height: 1.5;
  text-align: center; /* left, center, right, justify */
  text-decoration: underline;
  text-transform: uppercase;
}
```

### Colors

```css
color: red; /* Named */
color: #ff0000; /* Hex */
color: rgb(255, 0, 0); /* RGB */
color: rgba(255, 0, 0, 0.5); /* RGBA with opacity */
color: hsl(0, 100%, 50%); /* HSL */
```

### Display & Layout

```css
.element {
  display: block; /* Full width */
  display: inline; /* Only content width */
  display: inline-block; /* Hybrid */
  display: none; /* Hidden */

  /* Flexbox */
  display: flex;
  justify-content: center;
  align-items: center;
  flex-direction: row;

  /* Grid */
  display: grid;
  grid-template-columns: 1fr 2fr 1fr;
  gap: 20px;
}
```

### Positioning

```css
position: static; /* Default */
position: relative; /* Relative to normal position */
position: absolute; /* Relative to nearest positioned parent */
position: fixed; /* Relative to viewport */
position: sticky; /* Sticky scroll */

top: 10px;
right: 10px;
bottom: 10px;
left: 10px;
z-index: 10;
```

### Flexbox

```css
.container {
  display: flex;
  justify-content: center; /* Horizontal align */
  align-items: center; /* Vertical align */
  flex-direction: row; /* Direction */
  flex-wrap: wrap; /* Wrap items */
  gap: 10px; /* Space between items */
}

.item {
  flex: 1; /* Grow equally */
  flex-grow: 1;
  flex-shrink: 1;
  order: 1; /* Order of items */
}
```

### Grid

```css
.container {
  display: grid;
  grid-template-columns: 1fr 2fr 1fr;
  grid-template-rows: 100px auto 100px;
  gap: 20px;
}

.item {
  grid-column: 1 / 3; /* Span 2 columns */
  grid-row: 1 / 3; /* Span 2 rows */
}
```

### Media Queries (Responsive)

```css
/* Desktop first */
.container {
  width: 1200px;
}

@media (max-width: 768px) {
  /* Tablet */
  .container {
    width: 100%;
  }
}

@media (max-width: 480px) {
  /* Mobile */
  .container {
    width: 100%;
  }
}

/* Mobile first */
.container {
  width: 100%;
}

@media (min-width: 768px) {
  /* Tablet and up */
  .container {
    width: 750px;
  }
}

@media (min-width: 1200px) {
  /* Desktop and up */
  .container {
    width: 1170px;
  }
}
```

### Transitions & Animations

```css
.element {
  transition: color 0.3s ease;
}

.element:hover {
  color: red;
}

@keyframes slideIn {
  from {
    transform: translateX(-100%);
  }
  to {
    transform: translateX(0);
  }
}

.element {
  animation: slideIn 0.5s ease forwards;
}
```

### Common Properties

```css
opacity: 0.5; /* Transparency */
transform: rotate(45deg); /* Transform */
transform: scale(1.5); /* Scale */
transform: translateX(10px); /* Move */
box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
border-radius: 8px;
cursor: pointer;
background-color: #f0f0f0;
background-image: url('bg.jpg');
border: 1px solid #ddd;
```

---

## JAVASCRIPT QUICK REFERENCE

### Variables

```javascript
let name = 'John' // Can be changed
const age = 30 // Cannot be changed
var city = 'NYC' // Old way (avoid)
```

### Data Types

```javascript
let string = 'Hello'
let number = 42
let float = 3.14
let boolean = true
let array = [1, 2, 3]
let object = { name: 'John', age: 30 }
let nullVal = null
let undefined
```

### Operators

```javascript
// Arithmetic
5 + 3 // 8
5 - 3 // 2
5 * 3 // 15
5 / 3 // 1.67
5 % 3 // 2 (modulo)
5 ** 2 // 25 (exponent)

// Comparison
5 == '5' // true
5 === '5' // false (strict)
5 != 3 // true
5 !== '5' // true

// Logical
true && false // false (AND)
true || false // true (OR)
!true // false (NOT)
```

### Conditional

```javascript
// If
if (age > 18) {
  console.log('Adult')
}

// If-else
if (age > 18) {
  console.log('Adult')
} else {
  console.log('Minor')
}

// Switch
switch (day) {
  case 1:
    console.log('Monday')
    break
  case 2:
    console.log('Tuesday')
    break
  default:
    console.log('Other')
}

// Ternary
age > 18 ? 'Adult' : 'Minor'
```

### Loops

```javascript
// For loop
for (let i = 0; i < 10; i++) {
  console.log(i)
}

// While loop
while (i < 10) {
  i++
}

// For-in (objects)
for (let key in object) {
  console.log(object[key])
}

// For-of (arrays)
for (let item of array) {
  console.log(item)
}

// Array methods
array.forEach((item) => console.log(item))
array.map((item) => item * 2)
array.filter((item) => item > 5)
```

### Functions

```javascript
// Regular function
function greet(name) {
  return `Hello, ${name}`
}

// Arrow function
const greet = (name) => `Hello, ${name}`

// Anonymous function
const greet = function (name) {
  return `Hello, ${name}`
}

// Function with default parameter
function greet(name = 'Guest') {
  return `Hello, ${name}`
}
```

### DOM Manipulation

```javascript
// Select elements
document.getElementById('id')
document.querySelector('.class')
document.querySelectorAll('.class')
document.getElementsByTagName('p')

// Change content
element.textContent = 'New text'
element.innerHTML = '<b>Bold</b>'

// Change attributes
element.setAttribute('class', 'new-class')
element.getAttribute('class')

// Change style
element.style.color = 'red'
element.style.display = 'none'

// Add/remove class
element.classList.add('active')
element.classList.remove('active')
element.classList.toggle('active')

// Create/remove elements
const newElement = document.createElement('div')
document.body.appendChild(newElement)
element.remove()
```

### Events

```javascript
// Event listener
element.addEventListener('click', () => {
  console.log('Clicked!')
})

// Common events
click, dblclick, mouseenter, mouseleave
keydown, keyup, keypress
input, change, submit
focus, blur
```

### Array Methods

```javascript
let arr = [1, 2, 3, 4, 5]

arr.push(6) // Add to end → [1,2,3,4,5,6]
arr.pop() // Remove last → [1,2,3,4,5]
arr.unshift(0) // Add to start → [0,1,2,3,4,5]
arr.shift() // Remove first → [1,2,3,4,5]

arr.map((x) => x * 2) // [2,4,6,8,10]
arr.filter((x) => x > 2) // [3,4,5]
arr.find((x) => x > 3) // 4
arr.some((x) => x > 3) // true
arr.every((x) => x > 0) // true
arr.indexOf(3) // 2
arr.includes(3) // true
arr.join(',') // "1,2,3,4,5"
arr.reverse() // [5,4,3,2,1]
arr.slice(1, 3) // [2,3]
```

### Object

```javascript
const person = {
  name: 'John',
  age: 30,
  greet() {
    return `Hello, ${this.name}`
  },
}

person.name // "John"
person['age'] // 30
Object.keys(person) // ["name", "age", "greet"]
Object.values(person) // ["John", 30, fn]
Object.entries(person) // [["name", "John"], ...]
```

### Strings

```javascript
let str = 'Hello World'

str.length // 11
str.toUpperCase() // "HELLO WORLD"
str.toLowerCase() // "hello world"
str.charAt(0) // "H"
str.charCodeAt(0) // 72
str.indexOf('o') // 4
str.lastIndexOf('o') // 7
str.slice(0, 5) // "Hello"
str.substring(0, 5) // "Hello"
str.substr(0, 5) // "Hello"
str.split(' ') // ["Hello", "World"]
str.includes('World') // true
str.startsWith('Hello') // true
str.endsWith('orld') // true
str.repeat(2) // "Hello WorldHello World"
str.trim() // Remove spaces
str.replace('World', 'Universe')
;`Template ${variable}` // Template literal
```

### Console

```javascript
console.log('Message')
console.warn('Warning')
console.error('Error')
console.table(array)
console.time('label')
console.timeEnd('label')
console.trace()
```

---

## COMMON PATTERNS

### Form Validation

```javascript
document.getElementById('form').addEventListener('submit', (e) => {
  e.preventDefault()
  const email = document.getElementById('email').value
  if (email.includes('@')) {
    console.log('Valid email')
  } else {
    console.log('Invalid email')
  }
})
```

### Toggle Class

```javascript
button.addEventListener('click', () => {
  element.classList.toggle('active')
})
```

### Fetch API

```javascript
fetch('https://api.example.com/data')
  .then((response) => response.json())
  .then((data) => console.log(data))
  .catch((error) => console.log(error))

// Or async/await
async function getData() {
  const response = await fetch('url')
  const data = await response.json()
  return data
}
```

### Local Storage

```javascript
// Save
localStorage.setItem('key', 'value')

// Get
localStorage.getItem('key')

// Remove
localStorage.removeItem('key')

// Clear all
localStorage.clear()
```

---

**Print halaman ini atau bookmark untuk referensi cepat!** 📌

[← Kembali ke HOME](../README.md) | [INDEX](../INDEX.md)
