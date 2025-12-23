# PROJECT 1: Website Portfolio Pribadi

## 🎯 Objektif Project

Membuat **website portfolio pribadi** yang menampilkan:

- Profile / About Anda
- Skills yang Anda miliki
- Portfolio projects
- Contact form
- Fully responsive design

**Durasi:** 15-20 jam  
**Skills:** HTML5 + CSS3 + JavaScript

---

## 📋 Requirements

### Fitur Wajib

- ✅ Header dengan logo/nama
- ✅ Navigation menu yang responsive
- ✅ Hero section yang menarik
- ✅ About section
- ✅ Skills section
- ✅ Portfolio/Projects showcase
- ✅ Contact form
- ✅ Footer
- ✅ Mobile responsive
- ✅ Smooth scroll

### Fitur Optional

- 📊 Dark mode toggle
- 📱 Hamburger menu untuk mobile
- 💬 Testimonials section
- 📈 Stats/counter
- 🎨 Smooth animations
- 📮 Form validation & submission

---

## 🎨 Struktur & Layout

### Desktop Layout

```
┌─────────────────────────────────┐
│  Header (Logo + Navigation)     │
├─────────────────────────────────┤
│  Hero Section                   │
│  (Tagline + CTA)                │
├─────────────────────────────────┤
│  About Section                  │
│  (Bio + Photo)                  │
├─────────────────────────────────┤
│  Skills Section                 │
│  (Skill bars / badges)          │
├─────────────────────────────────┤
│  Portfolio Section              │
│  (Project cards - grid)         │
├─────────────────────────────────┤
│  Contact Section                │
│  (Contact form)                 │
├─────────────────────────────────┤
│  Footer                         │
│  (Copyright + Social links)     │
└─────────────────────────────────┘
```

### Mobile Layout

- Single column
- Hamburger menu
- Stacked sections
- Touch-friendly buttons

---

## 📝 Step-by-Step Guide

### Step 1: Setup & Planning (30 menit)

1. Buat folder project
2. Buat file struktur:
   ```
   portfolio/
   ├── index.html
   ├── css/
   │   └── style.css
   ├── js/
   │   └── script.js
   ├── images/
   │   └── (portfolio images)
   └── README.md
   ```
3. Plan content dan design
4. Sketsa layout

### Step 2: HTML Structure (2-3 jam)

1. Buat semantic HTML structure
2. Create section dengan id untuk scroll
3. Add images, links, content
4. Form dengan proper input types
5. Validate dengan W3C validator

### Step 3: CSS Styling (4-5 jam)

1. Reset & base styles
2. Header & navigation styling
3. Hero section styling
4. Section layouts dengan Flexbox/Grid
5. Card components
6. Form styling
7. Media queries untuk responsive
8. Fine-tuning colors & spacing

### Step 4: JavaScript Interactivity (3-4 jam)

1. Hamburger menu toggle
2. Smooth scrolling navigation
3. Form validation
4. Form submission (email integration)
5. Scroll animations
6. Dark mode toggle (optional)
7. Active nav highlighting

### Step 5: Optimization & Testing (2-3 jam)

1. Cross-browser testing
2. Mobile responsiveness check
3. Performance optimization
4. Accessibility check
5. SEO optimization

### Step 6: Deployment (1 jam)

1. Deploy ke Netlify / GitHub Pages
2. Custom domain (optional)
3. SSL certificate
4. Test live version

---

## 💻 Code Examples

### HTML Structure

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>John Doe - Full Stack Developer</title>
    <link rel="stylesheet" href="css/style.css" />
  </head>
  <body>
    <!-- Navigation -->
    <header class="header">
      <div class="container">
        <h1 class="logo">John Doe</h1>
        <nav class="nav">
          <ul>
            <li><a href="#home">Home</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#skills">Skills</a></li>
            <li><a href="#portfolio">Portfolio</a></li>
            <li><a href="#contact">Contact</a></li>
          </ul>
        </nav>
      </div>
    </header>

    <!-- Hero -->
    <section id="home" class="hero">
      <div class="container">
        <h2>Hi, I'm John Doe</h2>
        <p>
          Full Stack Web Developer | Passionate about creating amazing websites
        </p>
        <button class="cta-btn">Get In Touch</button>
      </div>
    </section>

    <!-- About -->
    <section id="about" class="about">
      <div class="container">
        <h2>About Me</h2>
        <div class="about-content">
          <img src="images/profile.jpg" alt="Profile photo" />
          <div>
            <p>I'm a passionate web developer with 3+ years of experience...</p>
            <p>I specialize in HTML, CSS, JavaScript, React, and Node.js.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Skills -->
    <section id="skills" class="skills">
      <div class="container">
        <h2>Skills</h2>
        <div class="skills-grid">
          <div class="skill">
            <h3>Frontend</h3>
            <ul>
              <li>HTML5</li>
              <li>CSS3</li>
              <li>JavaScript</li>
              <li>React</li>
            </ul>
          </div>
          <div class="skill">
            <h3>Backend</h3>
            <ul>
              <li>Node.js</li>
              <li>Express</li>
              <li>MongoDB</li>
              <li>REST APIs</li>
            </ul>
          </div>
          <div class="skill">
            <h3>Tools</h3>
            <ul>
              <li>Git</li>
              <li>GitHub</li>
              <li>VS Code</li>
              <li>Figma</li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <!-- Portfolio -->
    <section id="portfolio" class="portfolio">
      <div class="container">
        <h2>Portfolio</h2>
        <div class="projects-grid">
          <article class="project-card">
            <img src="images/project1.jpg" alt="Project 1" />
            <h3>E-Commerce Website</h3>
            <p>Full-stack e-commerce platform with Stripe integration</p>
            <div class="tech-stack">
              <span>React</span>
              <span>Node.js</span>
              <span>MongoDB</span>
            </div>
            <a href="#" class="project-link">View Project →</a>
          </article>
          <!-- More projects... -->
        </div>
      </div>
    </section>

    <!-- Contact -->
    <section id="contact" class="contact">
      <div class="container">
        <h2>Get In Touch</h2>
        <form class="contact-form">
          <input type="text" placeholder="Your Name" required />
          <input type="email" placeholder="Your Email" required />
          <textarea placeholder="Your Message" rows="5" required></textarea>
          <button type="submit" class="btn-submit">Send Message</button>
        </form>
      </div>
    </section>

    <!-- Footer -->
    <footer class="footer">
      <p>&copy; 2024 John Doe. All rights reserved.</p>
      <div class="social-links">
        <a href="https://github.com">GitHub</a>
        <a href="https://linkedin.com">LinkedIn</a>
        <a href="https://twitter.com">Twitter</a>
      </div>
    </footer>

    <script src="js/script.js"></script>
  </body>
</html>
```

### CSS Basic Structure

```css
/* Reset & Base */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Poppins', sans-serif;
  color: #333;
  line-height: 1.6;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

/* Header */
.header {
  background: white;
  padding: 1rem 0;
  position: sticky;
  top: 0;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
}

.header .container {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.nav ul {
  display: flex;
  list-style: none;
  gap: 2rem;
}

.nav a {
  text-decoration: none;
  color: #333;
  transition: color 0.3s;
}

.nav a:hover {
  color: #007bff;
}

/* Hero */
.hero {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 8rem 0;
  text-align: center;
}

.hero h2 {
  font-size: 3rem;
  margin-bottom: 1rem;
}

/* Sections */
section {
  padding: 4rem 0;
}

section h2 {
  font-size: 2.5rem;
  margin-bottom: 2rem;
  text-align: center;
}

/* Grid Layouts */
.skills-grid,
.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
}

/* Cards */
.project-card {
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s;
}

.project-card:hover {
  transform: translateY(-5px);
}

.project-card img {
  width: 100%;
  height: 200px;
  object-fit: cover;
}

.project-card h3 {
  padding: 1rem;
}

/* Responsive */
@media (max-width: 768px) {
  .nav ul {
    flex-direction: column;
    gap: 1rem;
  }

  .hero h2 {
    font-size: 2rem;
  }

  .skills-grid,
  .projects-grid {
    grid-template-columns: 1fr;
  }
}
```

### JavaScript Interactivity

```javascript
// Smooth scrolling
document.querySelectorAll('a[href^="#"]').forEach((anchor) => {
  anchor.addEventListener('click', function (e) {
    e.preventDefault()
    const target = document.querySelector(this.getAttribute('href'))
    target.scrollIntoView({ behavior: 'smooth' })
  })
})

// Form validation & submission
const form = document.querySelector('.contact-form')
if (form) {
  form.addEventListener('submit', (e) => {
    e.preventDefault()

    const name = form.querySelector('input[type="text"]').value
    const email = form.querySelector('input[type="email"]').value
    const message = form.querySelector('textarea').value

    if (name && email && message) {
      // Send email (integrate with backend or service)
      alert('Message sent successfully!')
      form.reset()
    } else {
      alert('Please fill all fields')
    }
  })
}

// Scroll animation for nav
window.addEventListener('scroll', () => {
  const header = document.querySelector('.header')
  if (window.scrollY > 50) {
    header.style.boxShadow = '0 4px 10px rgba(0,0,0,0.1)'
  } else {
    header.style.boxShadow = '0 2px 5px rgba(0,0,0,0.1)'
  }
})
```

---

## ✅ Checklist Project

Sebelum selesai, pastikan:

- [ ] Responsive design tested di mobile, tablet, desktop
- [ ] All links berfungsi
- [ ] Images optimized untuk web
- [ ] Form validation bekerja
- [ ] No console errors
- [ ] Cross-browser testing done
- [ ] SEO optimization done
- [ ] Performance check with Lighthouse
- [ ] Accessibility check (WCAG)
- [ ] Code documented

---

## 🚀 Deployment Options

1. **Netlify** (Recommended)

   - Push code ke GitHub
   - Connect ke Netlify
   - Auto deploy

2. **GitHub Pages**

   - Free hosting
   - Good for static sites

3. **Vercel**

   - Optimized untuk frontend
   - Great performance

4. **Traditional Hosting**
   - cpanel based hosting
   - More flexibility

---

## 💡 Tips Sukses

1. **Mulai dari HTML** - Jangan langsung styling
2. **Mobile first** - Design mobile dulu, then desktop
3. **Version control** - Use Git dari awal
4. **Commit regularly** - Save progress
5. **Test often** - Test di browser selama coding
6. **Keep it simple** - Kompleks bisa dimulai nanti
7. **Ask for feedback** - Share dengan teman

---

[← Kembali ke INDEX](../INDEX.md) | [PROJECT 2 →](PROJECT_2_Landing_Page.md)
