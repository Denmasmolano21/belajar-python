# BAB 6: Pengenalan CSS

## 🎯 Objektif Pembelajaran

Setelah menyelesaikan BAB ini, Anda akan:

- ✅ Memahami apa itu CSS dan fungsinya
- ✅ Bisa menambahkan CSS ke HTML
- ✅ Memahami syntax CSS dasar
- ✅ Mengerti color dan typography
- ✅ Membuat website dengan styling sederhana

---

## 6.1 Apa itu CSS?

**CSS** = Cascading Style Sheets

CSS adalah bahasa styling untuk membuat website terlihat cantik. CSS mengontrol:

- 🎨 Warna
- 📝 Font & Typography
- 📏 Ukuran & Spacing
- 📍 Layout & Positioning
- ✨ Animasi & Effects

### Analogi CSS

```
HTML  = Kerangka rumah
CSS   = Cat, dekorasi, furniture
JavaScript = Listrik, AC, kompor
```

---

## 6.2 Cara Menambahkan CSS

### Cara 1: Inline CSS

CSS langsung di tag HTML:

```html
<p style="color: blue; font-size: 18px;">Text biru</p>
<h1 style="color: red;">Heading merah</h1>
```

**Kelebihan:** Cepat, langsung
**Kekurangan:** Tidak reusable, susah maintain

---

### Cara 2: Internal CSS

CSS di dalam tag `<style>` di `<head>`:

```html
<!DOCTYPE html>
<html>
  <head>
    <style>
      h1 {
        color: blue;
        font-size: 24px;
      }

      p {
        color: gray;
        line-height: 1.5;
      }
    </style>
  </head>
  <body>
    <h1>Heading</h1>
    <p>Paragraph</p>
  </body>
</html>
```

**Kelebihan:** Lebih organized, reusable dalam halaman
**Kekurangan:** Tidak bisa share antar halaman

---

### Cara 3: External CSS

CSS di file terpisah (best practice):

**HTML file:**

```html
<!DOCTYPE html>
<html>
  <head>
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <h1>Heading</h1>
    <p>Paragraph</p>
  </body>
</html>
```

**style.css file:**

```css
h1 {
  color: blue;
  font-size: 24px;
}

p {
  color: gray;
  line-height: 1.5;
}
```

**Kelebihan:** Reusable, clean, maintainable
**Kekurangan:** File terpisah

### Rekomendasi

✅ **Gunakan External CSS untuk production**

---

## 6.3 Syntax CSS

### Struktur CSS Rule

```css
selector {
  property: value;
  property: value;
}
```

### Contoh

```css
h1 {
  color: blue; /* property: value; */
  font-size: 24px;
  text-align: center;
}
```

### Penjelasan

| Bagian  | Fungsi                             |
| ------- | ---------------------------------- |
| `h1`    | Selector (tag mana yang distyling) |
| `color` | Property (apa yang diubah)         |
| `blue`  | Value (nilai property)             |
| `;`     | Pemisah properti                   |
| `{}`    | Pembatas rule                      |

---

## 6.4 Comment CSS

```css
/* Single line comment */

/* Multi-line comment
   yang lebih panjang
   dan bisa beberapa baris */

/* ===== SECTION TITLE ===== */

/* ===== Navigation Styling ===== */
nav {
  background-color: #333;
}
```

---

## 6.5 Warna di CSS

### Named Colors

```css
color: red;
color: blue;
color: green;
color: yellow;
color: purple;
color: orange;
```

### Hex Colors

```css
color: #000000; /* Black */
color: #ffffff; /* White */
color: #ff0000; /* Red */
color: #00ff00; /* Green */
color: #0000ff; /* Blue */
```

### RGB Colors

```css
color: rgb(255, 0, 0); /* Red */
color: rgb(0, 255, 0); /* Green */
color: rgb(0, 0, 255); /* Blue */
color: rgb(128, 128, 128); /* Gray */
```

### RGBA Colors (dengan transparency)

```css
color: rgba(255, 0, 0, 0.5); /* Red dengan 50% opacity */
color: rgba(0, 0, 0, 0.8); /* Black dengan 80% opacity */
```

### HSL Colors

```css
color: hsl(0, 100%, 50%); /* Red */
color: hsl(120, 100%, 50%); /* Green */
color: hsl(240, 100%, 50%); /* Blue */
```

### Pilih Warna

Tools:

- https://htmlcolorcodes.com/
- https://color-hex.com/
- Browser DevTools eyedropper

---

## 6.6 Font & Text Properties

### Font Family

```css
font-family: Arial, sans-serif; /* Fallback */
font-family: 'Times New Roman', serif; /* Dengan spasi */
font-family: Courier New, monospace;
```

### Font Size

```css
font-size: 16px; /* Pixels */
font-size: 1.5em; /* Relative to parent */
font-size: 100%; /* Percentage */
font-size: 1.5rem; /* Relative to root */
```

### Font Weight

```css
font-weight: normal; /* 400 */
font-weight: bold; /* 700 */
font-weight: 300; /* Light */
font-weight: 600; /* Semi-bold */
font-weight: 900; /* Extra bold */
```

### Text Alignment

```css
text-align: left; /* Default */
text-align: center;
text-align: right;
text-align: justify;
```

### Line Height

```css
line-height: 1.5; /* 1.5x font size */
line-height: 20px; /* Fixed height */
line-height: 150%; /* Percentage */
```

### Text Decoration

```css
text-decoration: none;
text-decoration: underline;
text-decoration: overline;
text-decoration: line-through;
```

### Text Transform

```css
text-transform: uppercase;
text-transform: lowercase;
text-transform: capitalize;
```

### Letter Spacing

```css
letter-spacing: 2px; /* Space between characters */
letter-spacing: normal;
```

### Complete Example

```css
h1 {
  font-family: 'Arial', sans-serif;
  font-size: 32px;
  font-weight: bold;
  color: #333;
  text-align: center;
  line-height: 1.4;
  letter-spacing: 2px;
}

p {
  font-family: 'Georgia', serif;
  font-size: 16px;
  color: #666;
  line-height: 1.6;
  text-align: justify;
}
```

---

## 🔨 Latihan 6.1: Styling Dokumen HTML

### Tugas

Buat HTML dengan internal CSS untuk styling.

### Code

**HTML:**

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Latihan CSS</title>
    <style>
      body {
        font-family: Arial, sans-serif;
        background-color: #f5f5f5;
        color: #333;
        line-height: 1.6;
      }

      h1 {
        color: #2c3e50;
        text-align: center;
        font-size: 2.5em;
        border-bottom: 3px solid #3498db;
        padding-bottom: 10px;
      }

      h2 {
        color: #34495e;
        font-size: 1.8em;
        margin-top: 30px;
      }

      p {
        font-size: 16px;
        text-align: justify;
        margin-bottom: 15px;
      }

      .highlight {
        background-color: #fff9e6;
        padding: 5px 10px;
        border-left: 4px solid #f39c12;
      }
    </style>
  </head>
  <body>
    <h1>Belajar CSS</h1>

    <h2>Pengenalan</h2>
    <p>CSS digunakan untuk styling website.</p>

    <h2>Fitur CSS</h2>
    <p class="highlight">
      CSS bisa mengubah warna, ukuran, layout, dan banyak lagi!
    </p>

    <h2>Kesimpulan</h2>
    <p>CSS sangat powerful untuk membuat website yang indah.</p>
  </body>
</html>
```

---

## 🔨 Latihan 6.2: Mengubah Warna dan Font

### Tugas

Ubah warna dan font di dokumen sesuai kreativitas Anda.

### Tips

1. Pilih color palette di https://coolors.co/
2. Gunakan Google Fonts untuk font yang bagus
3. Combine beberapa warna yang harmonis

### Contoh

```html
<!DOCTYPE html>
<html>
  <head>
    <title>My Styled Page</title>
    <link
      href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;700&display=swap"
      rel="stylesheet"
    />
    <style>
      body {
        font-family: 'Poppins', sans-serif;
        background-color: #1a1a2e;
        color: #eee;
      }

      h1 {
        color: #00d4ff;
        text-shadow: 0 0 10px #00d4ff;
      }

      p {
        color: #ccc;
        font-size: 18px;
      }

      .cta {
        background-color: #f7971e;
        color: white;
        padding: 10px 20px;
        text-align: center;
      }
    </style>
  </head>
  <body>
    <h1>Welcome to My Site</h1>
    <p>This is a colorful website with custom fonts.</p>
    <div class="cta">Call to Action Button</div>
  </body>
</html>
```

---

## 💡 Tips CSS

### ✅ DO

- ✅ Gunakan External CSS
- ✅ Gunakan meaningful names
- ✅ Organize CSS dengan comments
- ✅ Gunakan konsisten warna

### ❌ DON'T

- ❌ Jangan inline CSS terlalu banyak
- ❌ Jangan asal-asalan pilih warna
- ❌ Jangan duplikat CSS
- ❌ Jangan lupa semicolon

---

## 📝 Ringkasan

- CSS digunakan untuk styling website
- 3 cara menambahkan CSS: inline, internal, external
- Syntax CSS: `selector { property: value; }`
- Warna bisa hex, rgb, named, atau hsl
- Font properties: family, size, weight, style

---

**Bagus! Sekarang Anda bisa styling dengan CSS! 🎨**

[← Kembali ke HTML](../BAGIAN_1_HTML/BAB_5_Semantic_HTML.md) | [INDEX](../INDEX.md) | [Ke BAB 7 →](BAB_7_Selectors_Properties.md)
