# PROJECT 2: Landing Page Komersial

## 🎯 Objektif Project

Membuat **landing page** profesional untuk bisnis/produk yang:

- Menarik perhatian pengunjung
- Menjelaskan value proposition
- Mendorong action (signup, download, purchase)
- Fully responsive
- High conversion

**Durasi:** 12-15 jam  
**Skills:** HTML5 + CSS3 + JavaScript

---

## 📋 Section-Wise Breakdown

### 1. Hero Section

```
[Background image/gradient]
    ↓
[Big headline]
[Sub-headline]
[CTA Button]
    ↓
```

**Content Example:**

- Headline: "Build Your Dream Website in Minutes"
- Subheadline: "No coding required. Trusted by 10,000+ creators"
- Button: "Start Free Trial" / "Get Started"

**HTML:**

```html
<section class="hero">
  <div class="hero-content">
    <h1>Build Your Dream Website in Minutes</h1>
    <p>No coding required. Trusted by 10,000+ creators</p>
    <button class="cta-primary">Start Free Trial</button>
  </div>
  <div class="hero-image">
    <img src="hero.jpg" alt="Dashboard preview" />
  </div>
</section>
```

---

### 2. Features Section

Showcase main benefits/features

```html
<section class="features">
  <h2>Why Choose Us?</h2>
  <div class="features-grid">
    <div class="feature-card">
      <div class="icon">🚀</div>
      <h3>Easy to Use</h3>
      <p>Intuitive interface makes building websites simple</p>
    </div>
    <div class="feature-card">
      <div class="icon">⚡</div>
      <h3>Lightning Fast</h3>
      <p>Optimized performance for best user experience</p>
    </div>
    <div class="feature-card">
      <div class="icon">🔒</div>
      <h3>Secure</h3>
      <p>Enterprise-grade security for your data</p>
    </div>
  </div>
</section>
```

---

### 3. How It Works Section

Step-by-step explanation

```html
<section class="how-it-works">
  <h2>How It Works</h2>
  <div class="steps">
    <div class="step">
      <span class="step-number">1</span>
      <h3>Sign Up</h3>
      <p>Create your account in 30 seconds</p>
    </div>
    <div class="step">
      <span class="step-number">2</span>
      <h3>Choose Template</h3>
      <p>Pick from 100+ professional templates</p>
    </div>
    <div class="step">
      <span class="step-number">3</span>
      <h3>Customize</h3>
      <p>Drag & drop to customize your site</p>
    </div>
    <div class="step">
      <span class="step-number">4</span>
      <h3>Launch</h3>
      <p>Publish and share with the world</p>
    </div>
  </div>
</section>
```

---

### 4. Pricing Section

Show different plan options

```html
<section class="pricing">
  <h2>Simple, Transparent Pricing</h2>
  <div class="pricing-cards">
    <div class="plan basic">
      <h3>Starter</h3>
      <p class="price">$29<span>/month</span></p>
      <ul>
        <li>✓ 3 Websites</li>
        <li>✓ 10GB Storage</li>
        <li>✗ Priority Support</li>
      </ul>
      <button class="btn-secondary">Get Started</button>
    </div>
    <div class="plan popular">
      <div class="badge">Most Popular</div>
      <h3>Professional</h3>
      <p class="price">$79<span>/month</span></p>
      <ul>
        <li>✓ Unlimited Websites</li>
        <li>✓ 100GB Storage</li>
        <li>✓ Priority Support</li>
      </ul>
      <button class="btn-primary">Start Free Trial</button>
    </div>
    <div class="plan enterprise">
      <h3>Enterprise</h3>
      <p class="price">Custom</p>
      <ul>
        <li>✓ Dedicated Manager</li>
        <li>✓ Custom Features</li>
        <li>✓ 24/7 Support</li>
      </ul>
      <button class="btn-secondary">Contact Sales</button>
    </div>
  </div>
</section>
```

---

### 5. Testimonials Section

Social proof dari customers

```html
<section class="testimonials">
  <h2>What Our Customers Say</h2>
  <div class="testimonial-cards">
    <div class="testimonial">
      <p>"Best tool for building websites. Highly recommended!"</p>
      <div class="author">
        <img src="user1.jpg" alt="Sarah" />
        <div>
          <p class="name">Sarah Johnson</p>
          <p class="title">Founder, Design Studio</p>
        </div>
      </div>
    </div>
    <!-- More testimonials... -->
  </div>
</section>
```

---

### 6. CTA Section

Final call to action

```html
<section class="cta-final">
  <h2>Ready to Get Started?</h2>
  <p>Join thousands of creators building amazing websites</p>
  <button class="btn-large">Start Your Free Trial Today</button>
  <p class="note">No credit card required</p>
</section>
```

---

## 🎨 CSS Tips for Landing Page

### Gradient Backgrounds

```css
.hero {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}
```

### Button Styles

```css
.cta-primary {
  background: #007bff;
  color: white;
  padding: 12px 32px;
  border: none;
  border-radius: 4px;
  font-size: 16px;
  cursor: pointer;
  transition: all 0.3s;
}

.cta-primary:hover {
  background: #0056b3;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 123, 255, 0.4);
}
```

### Card Hover Effects

```css
.feature-card {
  transition: all 0.3s;
}

.feature-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 12px 24px rgba(0, 0, 0, 0.15);
}
```

---

## 💻 JavaScript Features

### Smooth Scroll to Sections

```javascript
document.querySelectorAll('a[href^="#"]').forEach((anchor) => {
  anchor.addEventListener('click', function (e) {
    e.preventDefault()
    document.querySelector(this.getAttribute('href')).scrollIntoView({
      behavior: 'smooth',
    })
  })
})
```

### Newsletter Signup

```javascript
const signupForm = document.querySelector('.newsletter-form')
signupForm?.addEventListener('submit', async (e) => {
  e.preventDefault()
  const email = e.target.email.value

  // Send to backend
  try {
    const response = await fetch('/api/subscribe', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ email }),
    })
    alert('Thank you for subscribing!')
  } catch (error) {
    alert('Error subscribing. Please try again.')
  }
})
```

---

## ✅ Landing Page Checklist

- [ ] Compelling headline & subheadline
- [ ] Clear value proposition
- [ ] Benefits/features clearly explained
- [ ] Social proof (testimonials)
- [ ] Pricing comparison (if applicable)
- [ ] Multiple CTAs (call-to-action)
- [ ] Professional design
- [ ] Mobile responsive
- [ ] Fast loading speed
- [ ] No distractions / clear focus
- [ ] Form validation
- [ ] Analytics setup (Google Analytics)

---

## 🚀 Best Practices

1. **One primary goal** - What do you want visitors to do?
2. **Clear hierarchy** - Most important info first
3. **Trust signals** - Reviews, testimonials, badges
4. **Remove friction** - Easy signup/navigation
5. **Fast loading** - Optimize images, minimize CSS/JS
6. **Mobile first** - Design mobile experience first
7. **A/B testing** - Test headlines, buttons, colors
8. **Analytics** - Track visitor behavior

---

[← PROJECT 1](PROJECT_1_Portfolio.md) | [INDEX](../INDEX.md) | [PROJECT 3 →](PROJECT_3_Todo_App.md)
