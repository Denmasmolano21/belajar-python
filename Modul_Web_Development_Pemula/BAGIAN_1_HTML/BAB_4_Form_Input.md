# BAB 4: Form & Input HTML

## 🎯 Objektif Pembelajaran

Setelah menyelesaikan BAB ini, Anda akan:

- ✅ Memahami cara membuat form HTML
- ✅ Mengerti berbagai input types
- ✅ Bisa membuat form validation
- ✅ Memahami form submission
- ✅ Bisa membuat form yang user-friendly

---

## 4.1 Tag Form

### Struktur Form

```html
<form action="process.php" method="POST">
  <!-- Input fields -->
  <input type="text" />
  <input type="submit" />
</form>
```

### Atribut Form

| Atribut  | Fungsi                  |
| -------- | ----------------------- |
| `action` | URL yang memproses form |
| `method` | GET atau POST           |
| `name`   | Nama form               |

### GET vs POST

```html
<!-- GET: Data dalam URL (tidak aman untuk sensitif) -->
<form action="search.php" method="GET">
  <input type="text" name="q" />
  <input type="submit" />
</form>

<!-- POST: Data dalam body (lebih aman) -->
<form action="login.php" method="POST">
  <input type="email" name="email" />
  <input type="password" name="password" />
  <input type="submit" />
</form>
```

---

## 4.2 Input Types

### Text Input

```html
<!-- Regular text -->
<input type="text" name="username" placeholder="Username" />

<!-- Email -->
<input type="email" name="email" placeholder="Email" />

<!-- Password -->
<input type="password" name="password" placeholder="Password" />

<!-- Number -->
<input type="number" name="age" min="0" max="120" />

<!-- Date -->
<input type="date" name="birthdate" />

<!-- Time -->
<input type="time" name="waktu" />

<!-- URL -->
<input type="url" name="website" placeholder="https://example.com" />

<!-- Search -->
<input type="search" name="search" placeholder="Search..." />
```

### Form Controls

```html
<!-- Label (penting untuk accessibility) -->
<label for="username">Username:</label>
<input type="text" id="username" name="username" />

<!-- Placeholder -->
<input type="email" placeholder="Email anda" />

<!-- Required -->
<input type="email" required />

<!-- Disabled -->
<input type="text" disabled />

<!-- Readonly -->
<input type="text" value="Cannot change" readonly />
```

---

## 4.3 Textarea

```html
<!-- Multi-line text input -->
<textarea name="message" rows="5" cols="40">
Default text here
</textarea>

<!-- Better approach -->
<label for="message">Message:</label>
<textarea id="message" name="message" rows="5" cols="40"></textarea>
```

---

## 4.4 Select & Option

```html
<label for="country">Country:</label>
<select id="country" name="country">
  <option value="">Select a country</option>
  <option value="id">Indonesia</option>
  <option value="my">Malaysia</option>
  <option value="sg">Singapore</option>
  <option value="th">Thailand</option>
</select>

<!-- Multiple select -->
<select name="hobbies" multiple>
  <option value="coding">Coding</option>
  <option value="gaming">Gaming</option>
  <option value="reading">Reading</option>
</select>

<!-- Grouped options -->
<select name="city">
  <optgroup label="Java">
    <option>Jakarta</option>
    <option>Bandung</option>
  </optgroup>
  <optgroup label="Sumatra">
    <option>Medan</option>
    <option>Palembang</option>
  </optgroup>
</select>
```

---

## 4.5 Checkbox & Radio

### Checkbox

```html
<!-- Untuk multiple selections -->
<label> <input type="checkbox" name="agree" /> I agree to terms </label>

<label>
  <input type="checkbox" name="newsletter" /> Subscribe to newsletter
</label>

<!-- Dengan label terpisah -->
<input type="checkbox" id="agree" name="agree" />
<label for="agree">I agree to terms</label>
```

### Radio Button

```html
<!-- Untuk single selection -->
<label> <input type="radio" name="gender" value="male" /> Male </label>

<label> <input type="radio" name="gender" value="female" /> Female </label>

<label> <input type="radio" name="gender" value="other" /> Other </label>
```

---

## 4.6 Button

### Submit Button

```html
<!-- Type submit untuk submit form -->
<button type="submit">Login</button>
<input type="submit" value="Login" />

<!-- Default value -->
<input type="submit" />
<!-- Tombol "Submit" -->
```

### Reset Button

```html
<!-- Clear semua input -->
<button type="reset">Clear</button>
<input type="reset" value="Clear" />
```

### Regular Button

```html
<!-- Tidak submit form, hanya untuk JavaScript -->
<button type="button">Click me</button>
```

---

## 4.7 Form Attributes

```html
<!-- Required field -->
<input type="email" required />

<!-- Disabled field -->
<input type="text" disabled />

<!-- Readonly (bisa dilihat tapi tidak bisa diubah) -->
<input type="text" value="John" readonly />

<!-- Min & Max -->
<input type="number" min="0" max="100" />

<!-- Length -->
<input type="password" minlength="8" maxlength="20" />

<!-- Pattern (regex) -->
<input type="text" pattern="[A-Za-z]+" title="Only letters allowed" />

<!-- Placeholder -->
<input type="email" placeholder="your@email.com" />

<!-- Autocomplete -->
<input type="email" autocomplete="email" />

<!-- Autofocus -->
<input type="text" autofocus />
```

---

## 4.8 HTML5 Validation

```html
<!-- Email validation -->
<input type="email" required />

<!-- Number range -->
<input type="number" min="1" max="100" required />

<!-- Pattern validation -->
<input type="text" pattern="[0-9]{3}-[0-9]{4}" title="Format: 123-4567" />

<!-- Custom message -->
<input type="email" required title="Please enter valid email" />

<!-- Disabled validation -->
<form novalidate>
  <input type="email" />
</form>
```

---

## 🔨 Latihan 4.1: Form Contact Lengkap

### Tugas

Buat form contact dengan berbagai input types dan validation.

### Kode

```html
<!DOCTYPE html>
<html lang="id">
  <head>
    <meta charset="UTF-8" />
    <title>Form Contact</title>
  </head>
  <body>
    <h1>Form Contact</h1>

    <form action="send_email.php" method="POST">
      <!-- Text input -->
      <label for="name">Nama:</label>
      <input type="text" id="name" name="name" required />
      <br /><br />

      <!-- Email input -->
      <label for="email">Email:</label>
      <input type="email" id="email" name="email" required />
      <br /><br />

      <!-- Phone -->
      <label for="phone">Telepon:</label>
      <input type="tel" id="phone" name="phone" pattern="[0-9]+" required />
      <br /><br />

      <!-- Textarea -->
      <label for="message">Pesan:</label><br />
      <textarea
        id="message"
        name="message"
        rows="5"
        cols="40"
        required
      ></textarea>
      <br /><br />

      <!-- Checkbox -->
      <label>
        <input type="checkbox" name="subscribe" />
        Subscribe to newsletter
      </label>
      <br /><br />

      <!-- Submit & Reset -->
      <button type="submit">Kirim</button>
      <button type="reset">Bersihkan</button>
    </form>
  </body>
</html>
```

---

## 🔨 Latihan 4.2: Survey Form

### Tugas

Buat form survey dengan checkbox, radio buttons, dan select.

### Kode

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Survey Form</title>
  </head>
  <body>
    <h1>Customer Survey</h1>

    <form action="process_survey.php" method="POST">
      <!-- Text -->
      <label for="name">Nama:</label>
      <input type="text" id="name" name="name" required />
      <br /><br />

      <!-- Radio buttons -->
      <fieldset>
        <legend>Kepuasan Anda?</legend>
        <label>
          <input type="radio" name="satisfaction" value="very_satisfied" />
          Sangat Puas </label
        ><br />
        <label>
          <input type="radio" name="satisfaction" value="satisfied" />
          Puas </label
        ><br />
        <label>
          <input type="radio" name="satisfaction" value="neutral" />
          Netral </label
        ><br />
        <label>
          <input type="radio" name="satisfaction" value="dissatisfied" />
          Tidak Puas
        </label>
      </fieldset>
      <br />

      <!-- Select -->
      <label for="product">Produk:</label>
      <select id="product" name="product" required>
        <option value="">Pilih produk</option>
        <option value="laptop">Laptop</option>
        <option value="phone">Smartphone</option>
        <option value="tablet">Tablet</option>
      </select>
      <br /><br />

      <!-- Checkboxes -->
      <fieldset>
        <legend>Fitur mana yang paling puas?</legend>
        <label>
          <input type="checkbox" name="features" value="quality" />
          Kualitas </label
        ><br />
        <label>
          <input type="checkbox" name="features" value="price" />
          Harga </label
        ><br />
        <label>
          <input type="checkbox" name="features" value="support" />
          Customer Support
        </label>
      </fieldset>
      <br />

      <!-- Textarea -->
      <label for="comment">Komentar:</label><br />
      <textarea id="comment" name="comment" rows="4" cols="40"></textarea>
      <br /><br />

      <!-- Submit -->
      <button type="submit">Kirim Survey</button>
    </form>
  </body>
</html>
```

---

## 💡 Tips Form Design

### ✅ Best Practices

1. **Gunakan `<label>`** - Lebih accessible dan user-friendly
2. **Group related fields** - Gunakan `<fieldset>` dan `<legend>`
3. **Provide feedback** - Error messages, success messages
4. **Validate server-side** - Jangan hanya HTML validation
5. **Clear layout** - Jangan terlalu banyak input di satu baris
6. **Required indicator** - Tunjukkan field mana yang wajib

### ❌ Kesalahan Umum

- ❌ Input tanpa label
- ❌ Terlalu banyak form di satu halaman
- ❌ Tidak validate di server
- ❌ Submit button yang sulit ditemukan
- ❌ Error message yang membingungkan

---

## 📝 Ringkasan

| Element      | Fungsi               |
| ------------ | -------------------- |
| `<form>`     | Container form       |
| `<input>`    | Input field          |
| `<label>`    | Label untuk input    |
| `<textarea>` | Multi-line text      |
| `<select>`   | Dropdown             |
| `<option>`   | Pilihan di select    |
| `<checkbox>` | Multi-select         |
| `<radio>`    | Single-select        |
| `<button>`   | Tombol               |
| `<fieldset>` | Group related fields |
| `<legend>`   | Title untuk fieldset |

---

**Bagus! Sekarang Anda bisa membuat form yang baik!** 🎉

[← Kembali ke BAB 3](BAB_3_Struktur_Dokumen.md) | [INDEX](../INDEX.md) | [Ke BAB 5 →](BAB_5_Semantic_HTML.md)
