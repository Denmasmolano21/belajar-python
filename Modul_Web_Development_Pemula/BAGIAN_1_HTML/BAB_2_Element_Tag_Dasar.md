# BAB 2: Element & Tag Dasar HTML

## 🎯 Objektif Pembelajaran

Setelah menyelesaikan BAB ini, Anda akan:

- ✅ Memahami berbagai tag HTML dasar
- ✅ Bisa membuat heading, paragraph, list
- ✅ Bisa membuat link dan gambar
- ✅ Memahami perbedaan antara berbagai tag
- ✅ Bisa menggunakan text formatting

---

## 2.1 Struktur Tag HTML

### Anatomy of HTML Tag

```html
<tagname attributes="value"> Content </tagname>
```

### Jenis Tag

1. **Opening Tag**: `<tagname>`
2. **Content**: Konten di antara tag
3. **Closing Tag**: `</tagname>`
4. **Attribute**: Informasi tambahan

### Contoh

```html
<p class="intro">Ini adalah paragraph</p>
```

| Bagian                 | Penjelasan  |
| ---------------------- | ----------- |
| `<p>`                  | Opening tag |
| `class="intro"`        | Attribute   |
| `Ini adalah paragraph` | Content     |
| `</p>`                 | Closing tag |

---

## 2.2 Tag Heading (h1-h6)

### Apa itu Heading?

Heading digunakan untuk judul atau heading dengan ukuran berbeda-beda.

### 6 Level Heading

```html
<h1>Heading Level 1 (Terbesar)</h1>
<h2>Heading Level 2</h2>
<h3>Heading Level 3</h3>
<h4>Heading Level 4</h4>
<h5>Heading Level 5</h5>
<h6>Heading Level 6 (Terkecil)</h6>
```

### Penggunaan yang Benar

```html
<h1>Judul Utama Website</h1>
<!-- Hanya 1 per halaman -->
<h2>Subjudul</h2>
<!-- Bisa lebih dari 1 -->
<h2>Subjudul Lain</h2>
<h3>Sub-subjudul</h3>
```

### ⚠️ Jangan Menggunakan Heading untuk Styling!

```html
<!-- ❌ SALAH -->
<h1>Ini bukan judul tapi hanya text besar</h1>

<!-- ✅ BENAR -->
<h2>Ini adalah subjudul</h2>
```

---

## 2.3 Tag Paragraph

### Tag `<p>`

Digunakan untuk membuat paragraph atau paragraf.

```html
<p>Ini adalah paragraph pertama.</p>
<p>Ini adalah paragraph kedua.</p>
<p>Ini adalah paragraph ketiga.</p>
```

### Fitur Paragraph

```html
<!-- Browser mengabaikan whitespace dalam HTML -->
<p>
  Ini adalah paragraph dengan banyak break line tapi akan tampil dalam satu
  baris
</p>

<!-- Untuk membuat break line, gunakan <br> -->
<p>Ini adalah baris pertama<br />Ini adalah baris kedua</p>
```

---

## 2.4 Tag Line Break & Horizontal Rule

### Tag `<br>` (Line Break)

Membuat break line (enter) tanpa membuat paragraph baru.

```html
<p>
  John Doe<br />
  123 Main St<br />
  Hometown, CA 12345
</p>
```

### Tag `<hr>` (Horizontal Rule)

Membuat garis horizontal sebagai pemisah.

```html
<h1>Judul</h1>
<hr />
<h2>Subjudul</h2>
<hr />
<h3>Sub-subjudul</h3>
```

### Perbedaan `<br>` vs `<p>`

```html
<!-- <br> - Hanya membuat line break -->
<p>Baris 1<br />Baris 2</p>

<!-- <p> - Membuat paragraph baru dengan spacing -->
<p>Paragraph 1</p>
<p>Paragraph 2</p>
```

---

## 2.5 Text Formatting

### Bold Text

```html
<!-- Semantik (untuk screen reader) -->
<strong>Ini adalah text penting</strong>

<!-- Styling (visual hanya) -->
<b>Ini adalah bold text</b>
```

### Italic Text

```html
<!-- Semantik (untuk screen reader) -->
<em>Ini adalah text yang ditekankan</em>

<!-- Styling (visual hanya) -->
<i>Ini adalah italic text</i>
```

### Underline Text

```html
<u>Ini adalah text yang di-underline</u>
```

### Deleted & Inserted Text

```html
<!-- Deleted text dengan line-through -->
<del>Text yang dihapus</del>

<!-- Inserted text dengan underline -->
<ins>Text yang ditambahkan</ins>
```

### Mark Text

```html
<!-- Highlighted text -->
<mark>Ini adalah text yang di-highlight</mark>
```

### Contoh Kombinasi

```html
<p>
  <strong>Perhatian:</strong> Harga
  <del>Rp 100.000</del>
  <ins>Rp 50.000</ins>
  dan ketersediaan <mark>terbatas</mark>.
</p>
```

---

## 2.6 Tag Links (Anchor)

### Tag `<a>` (Anchor)

Digunakan untuk membuat link ke halaman lain atau website lain.

```html
<a href="https://www.google.com">Klik di sini</a>
```

### Atribut `href`

```html
<!-- Link ke website eksternal -->
<a href="https://www.google.com">Google</a>

<!-- Link ke file lokal -->
<a href="index.html">Beranda</a>

<!-- Link ke folder -->
<a href="pages/about.html">Tentang Kami</a>

<!-- Link ke external file -->
<a href="../files/document.pdf">Download PDF</a>
```

### Target Link

```html
<!-- Buka di tab/window sama (default) -->
<a href="https://google.com">Google</a>

<!-- Buka di tab/window baru -->
<a href="https://google.com" target="_blank">Google</a>
```

### Internal Links

```html
<!-- Link ke section dalam halaman yang sama -->
<a href="#section1">Ke Section 1</a>

<h2 id="section1">Section 1</h2>
```

---

## 2.7 Tag Images

### Tag `<img>` (Image)

Digunakan untuk menampilkan gambar.

```html
<img src="image.jpg" alt="Deskripsi gambar" />
```

### Atribut Penting

```html
<!-- src: lokasi file gambar (wajib) -->
<img src="photo.jpg" />

<!-- alt: deskripsi jika gambar tidak bisa dimuat (wajib) -->
<img src="photo.jpg" alt="Foto profil saya" />

<!-- width & height: ukuran gambar -->
<img src="photo.jpg" alt="Foto" width="200" height="150" />

<!-- Kombinasi -->
<img src="photo.jpg" alt="Foto profil" width="200" height="200" />
```

### Gambar dari Berbagai Sumber

```html
<!-- File lokal -->
<img src="images/photo.jpg" alt="Foto" />

<!-- URL eksternal -->
<img src="https://example.com/photo.jpg" alt="Foto" />

<!-- Folder parent -->
<img src="../images/photo.jpg" alt="Foto" />
```

---

## 2.8 Tag Lists

### Unordered List (Bullet Points)

```html
<ul>
  <li>Item 1</li>
  <li>Item 2</li>
  <li>Item 3</li>
</ul>
```

**Hasil:**

- Item 1
- Item 2
- Item 3

### Ordered List (Numbered)

```html
<ol>
  <li>Langkah pertama</li>
  <li>Langkah kedua</li>
  <li>Langkah ketiga</li>
</ol>
```

**Hasil:**

1. Langkah pertama
2. Langkah kedua
3. Langkah ketiga

### Nested Lists (List di dalam List)

```html
<ul>
  <li>
    Buah-buahan
    <ul>
      <li>Apel</li>
      <li>Jeruk</li>
      <li>Mangga</li>
    </ul>
  </li>
  <li>
    Sayuran
    <ul>
      <li>Bayam</li>
      <li>Wortel</li>
    </ul>
  </li>
</ul>
```

### Description List

```html
<dl>
  <dt>HTML</dt>
  <dd>Hypertext Markup Language</dd>

  <dt>CSS</dt>
  <dd>Cascading Style Sheets</dd>
</dl>
```

---

## 🔨 Latihan 2.1: Dokumen dengan Berbagai Tag

### Tugas

Buat dokumen HTML yang menggunakan semua tag yang telah dipelajari.

### Kode

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Latihan Tag HTML</title>
  </head>
  <body>
    <h1>Belajar HTML</h1>
    <hr />

    <h2>Pengenalan</h2>
    <p>
      Ini adalah <strong>latihan membuat dokumen HTML</strong> dengan berbagai
      <em>tag dasar</em>.
    </p>

    <h2>Daftar Tag</h2>
    <ul>
      <li>Heading (h1-h6)</li>
      <li>Paragraph (p)</li>
      <li>Link (a)</li>
      <li>Image (img)</li>
    </ul>

    <h2>Gambar</h2>
    <img src="image.jpg" alt="Deskripsi gambar" width="200" />

    <h2>Link</h2>
    <p>
      Kunjungi <a href="https://google.com" target="_blank">Google</a> atau
      <a href="index.html">Kembali ke beranda</a>.
    </p>
  </body>
</html>
```

---

## 🔨 Latihan 2.2: Membuat List dan Link

### Tugas

Buat halaman dengan list produk yang setiap item bisa di-klik.

### Kode

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Produk Kami</title>
  </head>
  <body>
    <h1>Produk Kami</h1>

    <h2>Kategori Produk</h2>
    <ul>
      <li>
        <strong>Elektronik</strong>
        <ul>
          <li><a href="laptop.html">Laptop</a></li>
          <li><a href="hp.html">Smartphone</a></li>
          <li><a href="tablet.html">Tablet</a></li>
        </ul>
      </li>
      <li>
        <strong>Fashion</strong>
        <ul>
          <li><a href="shirt.html">Kaos</a></li>
          <li><a href="pants.html">Celana</a></li>
          <li><a href="shoes.html">Sepatu</a></li>
        </ul>
      </li>
    </ul>

    <hr />
    <p>Kembali ke <a href="index.html">halaman utama</a></p>
  </body>
</html>
```

---

## 💡 Tips & Trik

### ✅ DO

- ✅ Gunakan `<strong>` dan `<em>` untuk semantic meaning
- ✅ Selalu gunakan atribut `alt` untuk gambar
- ✅ Gunakan link relatif untuk file lokal
- ✅ Gunakan `target="_blank"` untuk link eksternal

### ❌ DON'T

- ❌ Jangan gunakan `<b>` dan `<i>` untuk semantic
- ❌ Jangan lupa alt text pada gambar
- ❌ Jangan gunakan banyak `<br>` untuk spacing
- ❌ Jangan pakai gambar yang terlalu besar

---

## 📝 Ringkasan

| Tag                    | Fungsi                        |
| ---------------------- | ----------------------------- |
| `<h1>`-`<h6>`          | Heading dengan berbagai level |
| `<p>`                  | Paragraph                     |
| `<br>`                 | Line break                    |
| `<hr>`                 | Horizontal line               |
| `<strong>`, `<b>`      | Bold text                     |
| `<em>`, `<i>`          | Italic text                   |
| `<u>`                  | Underline                     |
| `<del>`, `<ins>`       | Deleted & inserted text       |
| `<mark>`               | Highlight text                |
| `<a>`                  | Link (anchor)                 |
| `<img>`                | Image                         |
| `<ul>`, `<ol>`, `<li>` | Lists                         |

---

**Bagus! Anda sudah belajar tag-tag dasar HTML. Mari lanjut ke BAB 3!** 🎉

[← Kembali ke BAB 1](BAB_1_Pengenalan_HTML.md) | [INDEX](../INDEX.md) | [Ke BAB 3 →](BAB_3_Struktur_Dokumen.md)
