# BAB 1: Pengenalan HTML

## 🎯 Objektif Pembelajaran

Setelah menyelesaikan BAB ini, Anda akan:

- ✅ Memahami apa itu HTML dan fungsinya
- ✅ Mengerti struktur dasar dokumen HTML
- ✅ Bisa membuat dokumen HTML pertama
- ✅ Memahami perbedaan antara berbagai HTML tags
- ✅ Setup tools untuk membuat website

---

## 1.1 Apa itu HTML?

**HTML** = Hypertext Markup Language

HTML adalah **bahasa markup** yang digunakan untuk membuat struktur konten website. HTML memberitahu browser apa yang harus ditampilkan.

### Analogi Sederhana

```
Rumah terbuat dari:
- Kerangka (HTML)      → Struktur
- Cat & Dekorasi (CSS) → Tampilan
- Listrik & Plumbing (JavaScript) → Fungsi
```

### Apa yang HTML Lakukan?

- ✅ Membuat struktur konten
- ✅ Membuat heading, paragraph, list
- ✅ Membuat link dan button
- ✅ Embed gambar dan video
- ✅ Membuat form untuk input

### Apa yang HTML TIDAK Bisa Lakukan?

- ❌ Membuat desain yang cantik (itu CSS)
- ❌ Membuat website interaktif (itu JavaScript)
- ❌ Menyimpan data (itu Database)
- ❌ Komunikasi dengan server (itu backend)

---

## 1.2 Sejarah HTML

| Tahun | Versi     | Catatan                            |
| ----- | --------- | ---------------------------------- |
| 1989  | HTML 1.0  | Versi pertama oleh Tim Berners-Lee |
| 1995  | HTML 2.0  | Tambahan form                      |
| 1997  | HTML 3.2  | Tambahan table                     |
| 1999  | HTML 4.01 | Lebih terstruktur                  |
| 2000  | XHTML     | Versi XML dari HTML                |
| 2014  | HTML5     | Versi terbaru & modern             |

**Sekarang kita menggunakan HTML5** (versi modern)

---

## 1.3 Versi HTML

### HTML vs XHTML vs HTML5

```html
<!-- HTML 4.01 -->
<br />

<!-- XHTML -->
<br />

<!-- HTML5 (sekarang) -->
<br />
```

HTML5 adalah versi terbaru dan yang paling banyak digunakan saat ini.

---

## 1.4 Browser & DOCTYPE

### Apa itu DOCTYPE?

DOCTYPE memberi tahu browser bahwa dokumen adalah HTML5:

```html
<!DOCTYPE html>
```

### Daftar Browser Utama

| Browser | Vendor    | Penggunaan |
| ------- | --------- | ---------- |
| Chrome  | Google    | 65%        |
| Safari  | Apple     | 20%        |
| Firefox | Mozilla   | 10%        |
| Edge    | Microsoft | 5%         |

Setiap browser menampilkan website sedikit berbeda, jadi harus ditest di semua browser.

---

## 1.5 Setup Editor & Browser

### Langkah 1: Install VS Code

1. Download dari https://code.visualstudio.com/
2. Install dan buka
3. Buka folder project
4. Buat file baru dengan nama `index.html`

### Langkah 2: Install Extension (Optional)

1. Buka Extensions (Ctrl + Shift + X)
2. Cari "Live Server"
3. Click Install
4. Klik kanan file → "Open with Live Server"

### Langkah 3: Setup Browser

1. Buka Chrome atau Firefox
2. Download DevTools extension (optional)
3. Tekan F12 untuk buka Developer Tools

---

## 📚 Struktur Dasar HTML

### Tag Utama HTML

```html
<!DOCTYPE html>
<html>
  <head>
    <!-- Metadata & Title -->
  </head>
  <body>
    <!-- Konten website -->
  </body>
</html>
```

### Penjelasan

| Tag               | Fungsi                                     |
| ----------------- | ------------------------------------------ |
| `<!DOCTYPE html>` | Deklarasi tipe dokumen (harus paling awal) |
| `<html>`          | Root element, pembungkus semua konten      |
| `<head>`          | Metadata, title, CSS, dan info lainnya     |
| `<body>`          | Konten yang ditampilkan di browser         |

---

## 🔨 Latihan 1.1: Membuat Dokumen HTML Pertama

### Tugas

Buat file HTML dengan struktur dasar dan tampilkan di browser.

### Langkah-Langkah

1. **Buat folder project**

   ```
   D:\Denmas\Belajar\Web_Development\
     └── latihan_1\
   ```

2. **Buat file `index.html`**

   ```html
   <!DOCTYPE html>
   <html>
     <head>
       <title>Halaman Pertamaku</title>
     </head>
     <body>
       <h1>Selamat Datang!</h1>
       <p>Ini adalah website pertamaku.</p>
     </body>
   </html>
   ```

3. **Buka di browser**

   - Klik kanan file → Open with Live Server
   - Atau buka file dengan drag ke browser

4. **Lihat hasilnya**
   - Browser menampilkan heading dan paragraph

### Hasil yang Diharapkan

```
Selamat Datang!
Ini adalah website pertamaku.
```

---

## 🔨 Latihan 1.2: Mengeksplorasi Developer Tools

### Tugas

Buka website (apapun) dan eksplorasi HTML-nya menggunakan DevTools.

### Langkah-Langkah

1. **Buka website apapun** (contoh: google.com)

2. **Tekan F12** untuk buka DevTools

3. **Explore Elements**

   - Lihat struktur HTML
   - Klik icon inspect element
   - Hover over elemen dan lihat highlight

4. **Lihat berbagai section**

   - `<head>` → title, meta tags
   - `<body>` → content

5. **Catat observations**
   - Struktur organik HTML
   - Bagaimana tag-tag digunakan
   - Relationship antar tag

---

## 💡 Tips & Trik

### ✅ DO

- ✅ Selalu mulai dengan `<!DOCTYPE html>`
- ✅ Gunakan indentation yang benar
- ✅ Tutup semua tag dengan benar
- ✅ Gunakan meaningful names

### ❌ DON'T

- ❌ Jangan lupa DOCTYPE
- ❌ Jangan indent yang berantakan
- ❌ Jangan pakai tag yang sudah deprecated
- ❌ Jangan asal nesting tag

---

## 🔗 Resources

- **W3Schools HTML**: https://www.w3schools.com/html/
- **MDN HTML Guide**: https://developer.mozilla.org/en-US/docs/Web/HTML
- **HTML Validator**: https://validator.w3.org/

---

## 📝 Ringkasan

- HTML adalah bahasa markup untuk struktur konten
- Setiap dokumen HTML harus dimulai dengan `<!DOCTYPE html>`
- Struktur dasar: `<html>`, `<head>`, `<body>`
- Browser menampilkan konten dari `<body>`
- `<head>` berisi metadata dan title

---

**Selamat! Anda sudah belajar HTML dasar. Mari ke BAB selanjutnya!** 🎉

[← Kembali ke INDEX](../INDEX.md) | [Ke BAB 2 →](BAB_2_Element_Tag_Dasar.md)
