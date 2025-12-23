# BAB 3: Struktur Dokumen HTML

## 🎯 Objektif Pembelajaran

Setelah menyelesaikan BAB ini, Anda akan:

- ✅ Memahami struktur lengkap dokumen HTML
- ✅ Mengerti pentingnya semantic HTML
- ✅ Bisa menggunakan meta tags dengan benar
- ✅ Bisa membuat struktur halaman yang semantic
- ✅ Memahami SEO dasar melalui HTML

---

## 3.1 Element HTML (Root)

### Struktur Root

```html
<!DOCTYPE html>
<html lang="id">
  <!-- Content -->
</html>
```

### Atribut `lang`

Menyebutkan bahasa konten dalam halaman:

```html
<!-- Bahasa Indonesia -->
<html lang="id">
  <!-- Bahasa Inggris -->
  <html lang="en">
    <!-- Bahasa Spanyol -->
    <html lang="es"></html>
  </html>
</html>
```

---

## 3.2 Element Head

### Apa itu `<head>`?

`<head>` berisi **metadata** dan informasi tentang halaman yang **tidak ditampilkan langsung** di browser.

### Struktur Head

```html
<!DOCTYPE html>
<html lang="id">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Judul Halaman</title>
    <meta name="description" content="Deskripsi halaman" />
    <link rel="stylesheet" href="style.css" />
    <style>
      /* CSS internal */
    </style>
  </head>
  <body>
    <!-- Content -->
  </body>
</html>
```

---

## 3.3 Meta Tags

### Meta Charset

Mendefinisikan encoding karakter halaman:

```html
<meta charset="UTF-8" />
```

**UTF-8** = Mendukung semua bahasa di dunia (termasuk emoji!)

### Meta Viewport

Mengatur ukuran viewport untuk responsive design:

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
```

**Penjelasan:**

- `width=device-width` → Lebar sama dengan device width
- `initial-scale=1.0` → Zoom awal 100%

**Penting untuk:** Mobile-friendly design!

### Meta Description

Menampilkan deskripsi di hasil pencarian Google:

```html
<meta name="description" content="Ini adalah website saya yang hebat" />
```

### Meta Keywords

Kata kunci untuk SEO (kurang penting sekarang):

```html
<meta name="keywords" content="html, css, javascript, web development" />
```

### Meta Author

Penulis halaman:

```html
<meta name="author" content="John Doe" />
```

---

## 3.4 Title & Description

### Tag `<title>`

Menampilkan judul di tab browser:

```html
<title>Toko Online Kami - Beli Produk Berkualitas</title>
```

**Penting untuk:**

- SEO (Google gunakan title di hasil pencarian)
- User experience (membantu user tahu halaman mana)

### Best Practices Title

```html
<!-- ✅ BAIK -->
<title>Rumah - PT Indonesia Properti</title>

<!-- ❌ BURUK -->
<title>Homepage</title>
```

---

## 3.5 Charset & Viewport

### Mengapa Charset?

Memastikan karakter special (ñ, ü, ® dll) ditampilkan dengan benar.

```html
<!-- Selalu gunakan UTF-8 -->
<meta charset="UTF-8" />
```

### Mengapa Viewport?

Membuat website terlihat baik di semua device (mobile, tablet, desktop).

```html
<!-- Wajib untuk responsive design -->
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
```

---

## 3.6 Semantic HTML

### Apa itu Semantic HTML?

**Semantic** = Menggunakan tag yang memiliki makna, bukan hanya `<div>` untuk segalanya.

### Non-Semantic vs Semantic

```html
<!-- ❌ Non-semantic (tidak bermakna) -->
<div id="header">...</div>
<div id="nav">...</div>
<div id="main">...</div>
<div id="footer">...</div>

<!-- ✅ Semantic (bermakna) -->
<header>...</header>
<nav>...</nav>
<main>...</main>
<footer>...</footer>
```

### Semantic Elements

| Tag            | Fungsi                       |
| -------------- | ---------------------------- |
| `<header>`     | Header halaman atau section  |
| `<nav>`        | Navigation links             |
| `<main>`       | Main content halaman         |
| `<article>`    | Artikel independen           |
| `<section>`    | Section dari content         |
| `<aside>`      | Sidebar atau related content |
| `<footer>`     | Footer halaman atau section  |
| `<figure>`     | Gambar dengan caption        |
| `<figcaption>` | Caption untuk figure         |

### Struktur Halaman Semantic

```html
<!DOCTYPE html>
<html lang="id">
  <head>
    <title>Blog Kami</title>
  </head>
  <body>
    <header>
      <h1>My Blog</h1>
      <nav>
        <a href="/">Home</a>
        <a href="/about">About</a>
        <a href="/contact">Contact</a>
      </nav>
    </header>

    <main>
      <article>
        <h2>Judul Artikel</h2>
        <p>Konten artikel...</p>
        <figure>
          <img src="image.jpg" alt="Deskripsi" />
          <figcaption>Keterangan gambar</figcaption>
        </figure>
      </article>

      <aside>
        <h3>Related Articles</h3>
        <ul>
          <li><a href="#">Artikel 1</a></li>
          <li><a href="#">Artikel 2</a></li>
        </ul>
      </aside>
    </main>

    <footer>
      <p>&copy; 2024 My Blog. All rights reserved.</p>
    </footer>
  </body>
</html>
```

---

## 3.7 Div & Span

### Tag `<div>` (Division)

Elemen block yang digunakan sebagai container:

```html
<div class="container">
  <h2>Judul Section</h2>
  <p>Konten dalam section</p>
</div>
```

**Karakteristik:**

- Block element (ambil seluruh width)
- Digunakan untuk grouping konten
- Tidak semantic, tapi berguna untuk layout

### Tag `<span>` (Span)

Elemen inline untuk styling bagian kecil text:

```html
<p>
  Harga normal <span class="diskon">Rp 100.000</span> sekarang hanya Rp 50.000
</p>
```

**Karakteristik:**

- Inline element (hanya ambil space yang dibutuhkan)
- Digunakan untuk styling bagian text
- Tidak semantic

### Perbedaan Div vs Span

```html
<!-- Div: block element -->
<div>
  Text di div
  <div>Text di div lagi</div>
</div>

<!-- Span: inline element -->
<span>Text di span</span>
<span>Text di span lagi</span>
```

---

## 🔨 Latihan 3.1: Struktur Dokumen Lengkap

### Tugas

Buat dokumen HTML dengan struktur lengkap dan semantic.

### Kode

```html
<!DOCTYPE html>
<html lang="id">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="description" content="Website portfolio saya" />
    <title>Portfolio - John Doe</title>
  </head>
  <body>
    <header>
      <h1>John Doe</h1>
      <nav>
        <a href="#about">Tentang</a>
        <a href="#projects">Project</a>
        <a href="#contact">Kontak</a>
      </nav>
    </header>

    <main>
      <section id="about">
        <h2>Tentang Saya</h2>
        <p>Saya adalah web developer yang passionate...</p>
      </section>

      <section id="projects">
        <h2>Project Saya</h2>
        <article>
          <h3>Website E-Commerce</h3>
          <figure>
            <img src="ecommerce.jpg" alt="E-Commerce Website" />
            <figcaption>Project e-commerce terbaru saya</figcaption>
          </figure>
          <p>Deskripsi project...</p>
        </article>
      </section>

      <aside>
        <h3>Skills</h3>
        <ul>
          <li>HTML</li>
          <li>CSS</li>
          <li>JavaScript</li>
        </ul>
      </aside>
    </main>

    <footer>
      <p>&copy; 2024 John Doe. All rights reserved.</p>
      <nav>
        <a href="#">Privacy</a>
        <a href="#">Terms</a>
      </nav>
    </footer>
  </body>
</html>
```

---

## 🔨 Latihan 3.2: Menambahkan Meta Tags

### Tugas

Buat dokumen HTML dengan meta tags yang lengkap untuk SEO.

### Kode

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <!-- Charset -->
    <meta charset="UTF-8" />

    <!-- Viewport untuk responsive -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />

    <!-- SEO -->
    <title>Toko Online - Jual Produk Berkualitas</title>
    <meta
      name="description"
      content="Toko online terpercaya menjual produk berkualitas dengan harga terbaik"
    />
    <meta
      name="keywords"
      content="toko online, belanja online, produk berkualitas"
    />
    <meta name="author" content="Toko Online" />

    <!-- Social Media (Open Graph) -->
    <meta property="og:title" content="Toko Online - Belanja Sekarang" />
    <meta
      property="og:description"
      content="Belanja produk berkualitas dengan harga terbaik"
    />
    <meta property="og:image" content="image.jpg" />
  </head>
  <body>
    <h1>Selamat datang di Toko Online Kami</h1>
  </body>
</html>
```

---

## 💡 Tips SEO dengan HTML

### ✅ Best Practices

1. **Gunakan semantic HTML** - `<header>`, `<nav>`, `<main>` dll
2. **Title yang deskriptif** - Bukan hanya "Homepage"
3. **Meta description** - 150-160 karakter yang menarik
4. **Alt text untuk gambar** - Membantu SEO dan accessibility
5. **Heading hierarchy** - h1 → h2 → h3 (tidak boleh loncat)
6. **Internal links** - Link ke halaman lain di website

### ❌ Kesalahan Umum

- ❌ Multiple `<h1>` di satu halaman
- ❌ Heading loncat (h1 langsung ke h3)
- ❌ Gambar tanpa alt text
- ❌ Title terlalu panjang atau pendek
- ❌ Tidak gunakan semantic HTML

---

## 📝 Ringkasan

| Element           | Fungsi                      |
| ----------------- | --------------------------- |
| `<head>`          | Metadata & info halaman     |
| `<title>`         | Judul halaman (penting SEO) |
| `<meta charset>`  | Encoding karakter           |
| `<meta viewport>` | Responsive design           |
| `<header>`        | Header section              |
| `<nav>`           | Navigation                  |
| `<main>`          | Main content                |
| `<article>`       | Artikel                     |
| `<section>`       | Section                     |
| `<aside>`         | Sidebar                     |
| `<footer>`        | Footer                      |

---

**Sempurna! Anda sudah menguasai struktur HTML yang baik!** 🎉

[← Kembali ke BAB 2](BAB_2_Element_Tag_Dasar.md) | [INDEX](../INDEX.md) | [Ke BAB 4 →](BAB_4_Form_Input.md)
