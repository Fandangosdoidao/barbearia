# BarberPrime — Premium Barbershop Landing Page

A high-conversion, single-file landing page for a premium barbershop brand. Built with vanilla HTML, CSS, and JavaScript — no frameworks or build tools required.

---

## Features

- **Single file** — all CSS and JS are internal; one file to deploy
- **Mobile-first responsive** — designed from 320 px up, with breakpoints at 640 px (tablet) and 1024 px (desktop)
- **Scroll animations** — elements fade/slide in via `IntersectionObserver` with staggered sibling delays
- **Service cards hover effects** — lift, gold border reveal, and image zoom on hover
- **Floating WhatsApp button** — fixed, always visible, with a pulsing green glow animation
- **Sticky navbar** — transparent on top, solid on scroll, with hamburger menu for mobile
- **Google Fonts** — Oswald (headings) + Inter (body)
- **Unsplash images** — all photos fetched from Unsplash CDN with `object-fit: cover`
- **Accessible markup** — semantic HTML5 elements (`<header>`, `<section>`, `<article>`, `<footer>`), ARIA labels, and keyboard-navigable hamburger

---

## Sections

| Section | Description |
|---|---|
| **Navbar** | Sticky header with logo, desktop nav links, CTA button, and mobile hamburger |
| **Hero** | Full-viewport background image with overlay, headline, and two CTAs |
| **Stats Bar** | Four key numbers (experience, clients, barbers, rating) |
| **Services** | Six service cards with image, name, description, price, and duration |
| **About** | Two-column layout with image, floating badge, feature list |
| **Gallery** | Bento-style image grid (responsive columns: 2 → 3 → 4) |
| **Testimonials** | Three client reviews with avatar, name, and star rating |
| **CTA** | WhatsApp booking call-to-action with phone fallback |
| **Footer** | Brand description, quick links, and contact info |

---

## Customization

### WhatsApp number
Replace every occurrence of `5511999999999` with the real number in international format (country code + DDD + number, no spaces or symbols):

```
https://wa.me/YOUR_NUMBER_HERE
```

### Colors
All brand colors are defined as CSS custom properties in `:root`:

```css
--gold:       #c9a84c;  /* primary accent */
--gold-light: #e8c76b;  /* hover state */
--dark:       #0d0d0d;  /* page background */
--dark-2:     #1a1a1a;  /* card / section background */
--dark-3:     #252525;  /* deeper surface */
```

### Images
All `src` attributes point to Unsplash URLs. Replace with your own images — any URL that returns an image will work. To use local files, copy them into the project folder and update the `src` paths accordingly.

### Prices and services
Edit the `<article class="service-card">` blocks inside the **Services** section directly in the HTML.

---

## File Structure

```
barbearia/
├── index.html   ← entire project (HTML + CSS + JS)
└── README.md
```

---

## Browser Support

Works in all modern browsers (Chrome, Firefox, Safari, Edge). Requires ES6+ for `IntersectionObserver` and `const`/`let` — no polyfills included.

---

## Performance Notes

- Hero image uses `loading="eager"`; all other images use `loading="lazy"`
- Google Fonts loaded with `preconnect` hints to minimize render-blocking
- No external JS libraries — zero runtime dependencies

---

## License

Free to use for personal and commercial portfolio projects.
