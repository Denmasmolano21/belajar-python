# BAB 5: Semantic HTML & Best Practices

## 🎯 Objektif Pembelajaran

Setelah menyelesaikan BAB ini, Anda akan:

- ✅ Memahami pentingnya semantic HTML
- ✅ Bisa membuat struktur halaman yang semantic
- ✅ Memahami accessibility dalam HTML
- ✅ Mengerti praktik terbaik HTML
- ✅ Bisa menulis HTML yang SEO-friendly

---

## 5.1 Pentingnya Semantic HTML

### Mengapa Semantic HTML Penting?

1. **SEO** - Google memahami struktur konten
2. **Accessibility** - Screen reader bisa baca dengan benar
3. **Maintainability** - Kode lebih mudah dipahami
4. **Browser support** - Better default styling
5. **Future-proof** - Kode tidak akan deprecated

### Contoh Perbedaan

```html
<!-- ❌ Non-semantic (buruk) -->
<div id="header">...</div>
<div id="nav">...</div>
<div id="main-content">
  <div id="article">...</div>
</div>
<div id="footer">...</div>

<!-- ✅ Semantic (baik) -->
<header>...</header>
<nav>...</nav>
<main>
  <article>...</article>
</main>
<footer>...</footer>
```

---

## 5.2 Article vs Section

### Tag `<article>`

Konten **independen** yang bisa berdiri sendiri.

```html
<!-- Blog post -->
<article>
  <h2>Tips Belajar Coding</h2>
  <p>Content...</p>
  <footer>Posted by John on Dec 23, 2024</footer>
</article>

<!-- Forum post -->
<article>
  <h3>How to learn JavaScript?</h3>
  <p>Answer from user...</p>
</article>
```

### Tag `<section>`

Bagian **tematik** dari dokumen. Biasanya punya heading.

```html
<section>
  <h2>Services</h2>
  <p>We offer various services...</p>
  <ul>
    <li>Web Development</li>
    <li>App Development</li>
  </ul>
</section>

<section>
  <h2>About Us</h2>
  <p>Our company history...</p>
</section>
```

### Perbedaan

| Aspek          | Article                     | Section                     |
| -------------- | --------------------------- | --------------------------- |
| **Independen** | Ya, bisa berdiri sendiri    | Tidak, bagian dari dokumen  |
| **Repeatable** | Bisa banyak di satu halaman | Bisa banyak di satu halaman |
| **Contoh**     | Blog post, comment, tweet   | Bab, chapter, section       |

---

## 5.3 Header & Footer

### Tag `<header>`

Header section - biasanya di bagian atas.

```html
<!-- Page header -->
<header>
  <h1>My Website</h1>
  <p>Welcome to my website</p>
</header>

<!-- Section header -->
<section>
  <header>
    <h2>Blog Posts</h2>
    <p>Latest articles</p>
  </header>
  <!-- Posts here -->
</section>

<!-- Article header -->
<article>
  <header>
    <h2>Article Title</h2>
    <p>Posted by John on Dec 23</p>
  </header>
  <!-- Article content -->
</article>
```

### Tag `<footer>`

Footer section - biasanya di bagian bawah.

```html
<!-- Page footer -->
<footer>
  <p>&copy; 2024 My Website</p>
  <nav>
    <a href="#">Privacy</a>
    <a href="#">Terms</a>
  </nav>
</footer>

<!-- Article footer -->
<article>
  <h2>Article Title</h2>
  <p>Content...</p>
  <footer>
    <p>Posted by John | 23 Dec 2024</p>
    <nav>
      <a href="#">Share</a>
      <a href="#">Comment</a>
    </nav>
  </footer>
</article>
```

---

## 5.4 Nav Element

### Tag `<nav>`

Navigasi utama halaman.

```html
<!-- Main navigation -->
<nav>
  <ul>
    <li><a href="/">Home</a></li>
    <li><a href="/about">About</a></li>
    <li><a href="/services">Services</a></li>
    <li><a href="/contact">Contact</a></li>
  </ul>
</nav>

<!-- Breadcrumb navigation -->
<nav>
  <a href="/">Home</a> / <a href="/products">Products</a> /
  <span>Laptop</span>
</nav>

<!-- Related posts -->
<nav>
  <h3>Related Posts</h3>
  <ul>
    <li><a href="#">Post 1</a></li>
    <li><a href="#">Post 2</a></li>
  </ul>
</nav>
```

---

## 5.5 Aside Element

### Tag `<aside>`

Konten yang berkaitan tapi tidak essential.

```html
<!-- Sidebar -->
<aside>
  <h3>Recent Posts</h3>
  <ul>
    <li><a href="#">Post 1</a></li>
    <li><a href="#">Post 2</a></li>
  </ul>
</aside>

<!-- Pull quote -->
<aside>
  <blockquote>
    <p>The future is now.</p>
    <p>— Famous Person</p>
  </blockquote>
</aside>

<!-- Advertisement -->
<aside>
  <h3>Sponsored</h3>
  <!-- Ad content -->
</aside>
```

---

## 5.6 Figure & Figcaption

### Tag `<figure>` & `<figcaption>`

Gambar dengan keterangan.

```html
<!-- Simple figure -->
<figure>
  <img src="chart.png" alt="Sales chart" />
  <figcaption>Sales by month</figcaption>
</figure>

<!-- Code figure -->
<figure>
  <pre><code>
    function hello() {
      console.log("Hello");
    }
  </code></pre>
  <figcaption>Hello function</figcaption>
</figure>

<!-- Multiple images -->
<figure>
  <img src="img1.jpg" alt="Image 1" />
  <img src="img2.jpg" alt="Image 2" />
  <figcaption>Two related images</figcaption>
</figure>
```

---

## 5.7 SEO & Semantic HTML

### Bagaimana Semantic HTML Membantu SEO?

1. **Google memahami struktur** - Menggunakan `<article>`, `<section>`, dll
2. **Keywords di heading** - `<h1>`, `<h2>` penting untuk keywords
3. **Alt text untuk gambar** - Membantu Google index gambar
4. **Structured data** - Google bisa extract informasi dengan mudah

### SEO Best Practices

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <title>Best Coffee Shops in NYC | Coffee Guide</title>
    <meta
      name="description"
      content="Discover the best coffee shops in New York City"
    />
  </head>
  <body>
    <header>
      <h1>Best Coffee Shops in NYC</h1>
    </header>

    <nav>
      <!-- Navigation -->
    </nav>

    <main>
      <article>
        <h2>Top 10 Coffee Shops</h2>

        <section>
          <h3>1. Coffee Shop A</h3>
          <figure>
            <img src="shop-a.jpg" alt="Coffee Shop A exterior" />
            <figcaption>Coffee Shop A in Manhattan</figcaption>
          </figure>
          <p>Description...</p>
        </section>

        <section>
          <h3>2. Coffee Shop B</h3>
          <figure>
            <img src="shop-b.jpg" alt="Coffee Shop B interior" />
            <figcaption>Coffee Shop B seating area</figcaption>
          </figure>
          <p>Description...</p>
        </section>
      </article>

      <aside>
        <h3>Related Articles</h3>
        <ul>
          <li><a href="#">Best Cafes in LA</a></li>
          <li><a href="#">Coffee Culture</a></li>
        </ul>
      </aside>
    </main>

    <footer>
      <p>&copy; 2024 Coffee Guide</p>
    </footer>
  </body>
</html>
```

---

## 5.8 Accessibility Best Practices

### ARIA Labels

```html
<!-- Descriptive labels -->
<button aria-label="Close menu">×</button>

<!-- ARIA role -->
<div role="alert">Error message</div>

<!-- ARIA live region -->
<div aria-live="polite">
  <!-- Dynamic content -->
</div>
```

### Semantic HTML untuk Accessibility

```html
<!-- ✅ BAIK -->
<button>Click me</button>
<input type="email" />
<img src="photo.jpg" alt="Photo description" />
<nav><!-- navigation --></nav>

<!-- ❌ BURUK -->
<div onclick="alert('hi')">Click me</div>
<div>input email</div>
<img src="photo.jpg" />
<div id="nav"><!-- navigation --></div>
```

---

## 🔨 Latihan 5.1: Konversi Non-Semantic ke Semantic

### Tugas

Ubah struktur non-semantic menjadi semantic HTML.

### Before (Non-semantic)

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Blog</title>
  </head>
  <body>
    <div id="header">
      <h1>My Blog</h1>
      <div id="nav">
        <a href="/">Home</a>
        <a href="/about">About</a>
      </div>
    </div>

    <div id="main">
      <div class="post">
        <h2>Post Title</h2>
        <p>Post content...</p>
        <div class="meta">Posted on Dec 23</div>
      </div>
    </div>

    <div id="footer">
      <p>&copy; 2024</p>
    </div>
  </body>
</html>
```

### After (Semantic)

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My Blog</title>
  </head>
  <body>
    <header>
      <h1>My Blog</h1>
      <nav>
        <ul>
          <li><a href="/">Home</a></li>
          <li><a href="/about">About</a></li>
        </ul>
      </nav>
    </header>

    <main>
      <article>
        <h2>Post Title</h2>
        <p>Post content...</p>
        <footer>
          <time datetime="2024-12-23">Posted on Dec 23, 2024</time>
        </footer>
      </article>
    </main>

    <footer>
      <p>&copy; 2024 My Blog</p>
    </footer>
  </body>
</html>
```

---

## 🔨 Latihan 5.2: Membuat Blog Page yang Proper

### Tugas

Buat halaman blog yang fully semantic dengan multiple articles.

### Kode

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="description" content="Welcome to my tech blog" />
    <title>Tech Blog - Articles & Tutorials</title>
  </head>
  <body>
    <header>
      <h1>Tech Blog</h1>
      <p>Learn web development and programming</p>
      <nav>
        <ul>
          <li><a href="/">Home</a></li>
          <li><a href="/categories">Categories</a></li>
          <li><a href="/about">About</a></li>
          <li><a href="/contact">Contact</a></li>
        </ul>
      </nav>
    </header>

    <main>
      <article>
        <header>
          <h2>Getting Started with HTML</h2>
          <p>Learn the basics of HTML</p>
        </header>
        <figure>
          <img src="html.jpg" alt="HTML code" />
          <figcaption>HTML is the foundation of web development</figcaption>
        </figure>
        <p>HTML is the markup language used to create web pages...</p>
        <footer>
          <time datetime="2024-12-20">Published on December 20, 2024</time>
          by <span>John Doe</span> | <a href="#comments">3 Comments</a>
        </footer>
      </article>

      <article>
        <header>
          <h2>CSS Layout Techniques</h2>
          <p>Flexbox and CSS Grid</p>
        </header>
        <figure>
          <img src="css-layout.jpg" alt="CSS layout" />
          <figcaption>CSS offers powerful layout options</figcaption>
        </figure>
        <p>Modern CSS provides two powerful layout techniques...</p>
        <footer>
          <time datetime="2024-12-15">Published on December 15, 2024</time>
          by <span>John Doe</span> | <a href="#comments">5 Comments</a>
        </footer>
      </article>

      <aside>
        <section>
          <h3>Recent Posts</h3>
          <nav>
            <ul>
              <li><a href="#">Getting Started with HTML</a></li>
              <li><a href="#">CSS Layout Techniques</a></li>
              <li><a href="#">JavaScript Basics</a></li>
            </ul>
          </nav>
        </section>

        <section>
          <h3>Categories</h3>
          <nav>
            <ul>
              <li><a href="#">HTML</a></li>
              <li><a href="#">CSS</a></li>
              <li><a href="#">JavaScript</a></li>
            </ul>
          </nav>
        </section>
      </aside>
    </main>

    <footer>
      <section>
        <h3>About This Blog</h3>
        <p>Welcome to my tech blog where I share...</p>
      </section>
      <nav>
        <h3>Links</h3>
        <ul>
          <li><a href="#">Privacy</a></li>
          <li><a href="#">Terms</a></li>
          <li><a href="#">Sitemap</a></li>
        </ul>
      </nav>
      <p>&copy; 2024 Tech Blog. All rights reserved.</p>
    </footer>
  </body>
</html>
```

---

## 💡 Semantic HTML Checklist

### ✅ Sebelum Selesai, Pastikan:

- [ ] Gunakan `<header>`, `<nav>`, `<main>`, `<footer>`
- [ ] Gunakan `<article>` untuk independent content
- [ ] Gunakan `<section>` untuk thematic grouping
- [ ] Gunakan `<aside>` untuk sidebar/related content
- [ ] Gunakan `<figure>` dan `<figcaption>` untuk gambar
- [ ] Semua `<img>` punya alt text
- [ ] Heading hierarchy yang benar (h1 → h2 → h3)
- [ ] Hanya 1 `<h1>` per halaman
- [ ] Gunakan `<label>` untuk form input
- [ ] Meta description di-set dengan baik

---

## 📝 Ringkasan Semantic Elements

| Tag            | Fungsi              | Contoh                      |
| -------------- | ------------------- | --------------------------- |
| `<header>`     | Header section      | Site header, article header |
| `<nav>`        | Navigation          | Main menu, breadcrumb       |
| `<main>`       | Main content        | Page content                |
| `<article>`    | Independent content | Blog post, comment          |
| `<section>`    | Thematic group      | Chapter, section            |
| `<aside>`      | Related content     | Sidebar, ad                 |
| `<footer>`     | Footer section      | Site footer, article info   |
| `<figure>`     | Diagram/image       | Photo, chart                |
| `<figcaption>` | Caption             | Image caption               |
| `<time>`       | Date/time           | Publication date            |

---

**Sempurna! Anda sudah menguasai HTML yang baik dan semantic!** 🎉

Sekarang saatnya belajar **CSS** untuk membuat website terlihat cantik!

[← Kembali ke BAB 4](BAB_4_Form_Input.md) | [INDEX](../INDEX.md) | [Ke CSS →](../BAGIAN_2_CSS/BAB_6_Pengenalan_CSS.md)
