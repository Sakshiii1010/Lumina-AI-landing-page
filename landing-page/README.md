# LUMINA AI — Responsive Landing Page

> A stunning, responsive landing page for a fictional AI SaaS product.

## 🚀 Live Preview

Open `index.html` in any modern browser to view the landing page.

---

## 🛠 Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Markup** | HTML5 (Semantic) | Structure, accessibility, SEO |
| **Styling** | Pure CSS3 | Layout, animations, theming |
| **Scripting** | Vanilla JavaScript (ES6+) | Interactivity & animations |
| **Fonts** | Google Fonts (Syne + DM Sans) | Typography |
| **Images** | Pravatar.cc (CDN) | Placeholder avatars |

**Zero frameworks. Zero build tools. Zero dependencies.**

---

## ✨ Features Built

### Design
- 🌑 Deep dark theme with CSS custom properties (variables)
- 🎨 Gradient mesh background with animated floating orbs
- 🔤 Distinctive typography: **Syne** (display/headings) + **DM Sans** (body)
- 📐 CSS Grid & Flexbox responsive layouts
- 🌟 Noise texture overlay for depth

### Sections
1. **Navbar** — Sticky with blur backdrop on scroll, mobile hamburger menu
2. **Hero** — Two-column layout with animated dashboard mockup
3. **Logo Bar** — Infinite CSS marquee animation
4. **Features** — Bento-style grid with hover glow effects
5. **How It Works** — Step-by-step numbered process
6. **Stats** — Animated counter numbers on scroll
7. **Testimonials** — Card grid with featured highlight
8. **Pricing** — Three-tier cards with featured scaling
9. **CTA** — Full-width call-to-action with orb background
10. **Footer** — Multi-column with social links

### Animations & Interactions
- ✨ **Custom cursor** — Dot + ring follower with hover scale effects
- 🌊 **Particle canvas** — Connected node network in hero background
- 🎞️ **Scroll reveals** — IntersectionObserver-based entrance animations
- 📊 **Counter animations** — EaseOutExpo number counting
- 🃏 **3D card tilt** — Mouse-tracking perspective on feature/pricing cards
- ⌨️ **Typewriter effect** — CSS animation in dashboard mockup
- 🎪 **Hero float** — CSS keyframe card levitation
- 📱 **Mobile menu** — Slide-in overlay with hamburger → X transition

### Responsive Breakpoints
- `1024px` — Single-column hero, 2-col features
- `768px` — Mobile nav, stacked layouts
- `480px` — Fine-tuned mobile spacing

---

## 📁 File Structure

```
landing-page/
├── index.html     ← Main HTML (semantic, accessible)
├── style.css      ← All styles (CSS variables, responsive)
├── main.js        ← All JavaScript (vanilla ES6+)
└── README.md      ← You're here!
```

---

## 🚀 Deploy to GitHub Pages

1. Push this folder to a GitHub repository
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)`
4. Visit `https://yourusername.github.io/repo-name`

---

## 💡 Design Decisions

- **No frameworks** — Demonstrates pure CSS/JS mastery, fastest load time
- **CSS custom properties** — Single source of truth for all colors/spacing
- **IntersectionObserver** — Performant scroll animations (no scroll event listeners)
- **requestAnimationFrame** — Smooth 60fps canvas particles
- **Google Fonts preconnect** — Faster font loading
- **Semantic HTML** — `<nav>`, `<section>`, `<footer>`, `<article>` for accessibility

---

*Built with ❤️ — LUMINA AI Landing Page*
