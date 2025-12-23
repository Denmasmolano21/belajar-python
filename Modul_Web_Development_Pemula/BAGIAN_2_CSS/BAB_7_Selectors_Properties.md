# BAB 7: Selectors & Properties CSS

## 🎯 Objektif Pembelajaran

Setelah menyelesaikan BAB ini, Anda akan:

- ✅ Menguasai berbagai CSS selectors
- ✅ Memahami pseudo-classes dan pseudo-elements
- ✅ Bisa menggunakan combinator selectors
- ✅ Mengerti specificity dan cascade
- ✅ Membuat CSS yang lebih powerful dan reusable

---

## 7.1 Element Selector

Menargetkan HTML elements:

```css
p {
  color: blue;
}

h1,
h2,
h3 {
  font-weight: bold;
}

* {
  margin: 0;
  padding: 0;
}
```

---

## 7.2 Class Selector

Menargetkan elements dengan class:

```css
.container {
  max-width: 1200px;
}

.text-center {
  text-align: center;
}

.btn.primary {
  background: blue;
}
```

---

## 7.3 ID Selector

Menargetkan element dengan ID (specificity tinggi):

```css
#header {
  background: #333;
}

#main-content {
  padding: 20px;
}
```

---

## 7.4 Attribute Selector

Menargetkan berdasarkan attribute:

```css
/* Exact match */
input[type='email'] {
  border: 1px solid blue;
}

/* Contains */
a[href*='google'] {
  color: blue;
}

/* Starts with */
img[src^='http'] {
  border: 1px solid #ddd;
}

/* Ends with */
a[href$='.pdf'] {
  color: red;
}
```

---

## 7.5 Pseudo-class

Styling based on element state:

```css
/* Hover */
a:hover {
  color: red;
  text-decoration: underline;
}

/* Active */
button:active {
  opacity: 0.8;
}

/* Focus */
input:focus {
  outline: 2px solid blue;
}

/* Visited */
a:visited {
  color: purple;
}

/* First child */
li:first-child {
  font-weight: bold;
}

/* Last child */
li:last-child {
  border-bottom: none;
}

/* Nth child */
li:nth-child(2n) {
  background: #f0f0f0;
}

/* Not */
p:not(.special) {
  color: gray;
}

/* Disabled */
input:disabled {
  background: #f0f0f0;
  cursor: not-allowed;
}
```

---

## 7.6 Pseudo-element

Styling virtual elements:

```css
/* Before */
p::before {
  content: '→ ';
  color: red;
}

/* After */
p::after {
  content: ' ←';
  color: blue;
}

/* First line */
p::first-line {
  font-weight: bold;
}

/* First letter */
p::first-letter {
  font-size: 2em;
  color: blue;
}

/* Selection */
::selection {
  background: yellow;
  color: black;
}
```

---

## 7.7 Combinator Selectors

Menggabungkan selectors:

```css
/* Descendant (space) */
.container p {
  color: blue;
}

/* Child (>) */
.container > p {
  color: blue;
}

/* Adjacent sibling (+) */
h2 + p {
  color: gray;
}

/* General sibling (~) */
h2 ~ p {
  color: gray;
}
```

---

## 7.8 Specificity & Cascade

### Specificity Order (dari terendah ke tertinggi)

1. Element: 1 point
2. Class: 10 points
3. ID: 100 points
4. Inline: 1000 points

### Contoh

```css
/* Specificity: 1 (element) */
p {
  color: blue;
}

/* Specificity: 10 (class) → Menang */
.highlight {
  color: red;
}

/* Specificity: 100 (ID) → Menang */
#special {
  color: green;
}

/* Specificity: 1000 (inline) → Menang */
```

### !important (jangan gunakan)

```css
p {
  color: blue !important; /* ❌ Overrides semua */
}
```

---

## 🔨 Latihan 7.1: Menggunakan Berbagai Selectors

### Tugas

Buat CSS dengan berbagai selector types.

### Code

```html
<!DOCTYPE html>
<html>
  <head>
    <style>
      /* Element */
      body {
        font-family: Arial;
      }

      /* Class */
      .highlight {
        background: yellow;
        padding: 5px;
      }

      /* ID */
      #special {
        color: red;
        font-weight: bold;
      }

      /* Attribute */
      input[type='text'] {
        border: 2px solid blue;
        padding: 8px;
      }

      /* Pseudo-class */
      a:hover {
        color: orange;
        text-decoration: underline;
      }

      /* Combinator */
      .container > p {
        color: gray;
      }

      /* Multiple */
      h1,
      h2,
      h3 {
        color: #333;
        margin-bottom: 10px;
      }
    </style>
  </head>
  <body>
    <div class="container">
      <h1>Page Title</h1>
      <p id="special">Special paragraph</p>
      <p class="highlight">Highlighted text</p>
      <p>Normal paragraph</p>
      <p>Another <a href="#">link</a> here</p>
      <input type="text" placeholder="Enter text" />
    </div>
  </body>
</html>
```

---

[← Kembali ke BAB 6](BAB_6_Pengenalan_CSS.md) | [INDEX](../INDEX.md)
