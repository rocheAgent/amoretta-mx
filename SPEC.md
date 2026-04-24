# SPEC.md — Amoretta.mx

## Proyecto

**Nombre:** Amoretta.mx Landing Page  
**Descripción:** Landing page premium para marca de velas aromáticas artesanales. Catálogo por olores y signos zodiacales. Experiencia inmersiva con scroll vertical, estética luxury-minimalista.

---

## Paleta de Colores

| Rol | Nombre | Hex | Uso |
|-----|--------|-----|-----|
| Primary | Champagne | `#F5E6CC` | Fondos principales |
| Secondary | Obsidian | `#1A1A1A` | Texto, headers |
| Accent | Rose Gold | `#B76E79` | CTAs, highlights, bordes |
| Accent Alt | Sage | `#A3B18A` | Badges zodiacales, tags |
| Surface | Warm White | `#FAF8F5` | Secciones alternas |
| Muted | Warm Gray | `#8C8279` | Texto secundario |

---

## Tipografía

| Rol | Font | Fallback | Weight |
|-----|------|----------|--------|
| Headings | Cormorant Garamond | Georgia, serif | 300, 600 |
| Body | Inter | system-ui, sans-serif | 400, 500 |

Google Fonts: `Cormorant+Garamond:wght@300;600&Inter:wght@400;500`

---

## Estructura de Secciones

1. **Hero** — Nombre "Amoretta", tagline, CTA "Descubre tu vela", imagen placeholder de vela encendida
2. **Sobre Nosotros** — Breve historia de la marca, filosofía artesanal, imagen placeholder taller
3. **Colección por Olores** — Grid de velas organizadas por aroma (lavanda, vainilla, cedro, jazmín, eucalipto, sándalo). Cards con imagen placeholder + nombre + precio
4. **Colección Zodiacal** — Grid de 12 velas zodiacales. Cada card: signo, elemento, descripción breve. Filtro por elemento (fuego/tierra/aire/agua)
5. **Destacado / Producto del Mes** — Sección full-width con la vela destacada, historia del aroma
6. **Testimonios** — 3 testimonios con quote, nombre, avatar placeholder
7. **Contacto** — Formulario (nombre, email, mensaje) + links a Instagram, TikTok, WhatsApp
8. **Footer** — Logo, links, redes sociales, copyright

---

## Componentes UI

| Componente | Estados | Notas |
|------------|---------|-------|
| Navbar | fixed, scrolled | Transparente → opaca al hacer scroll |
| Button | default, hover, disabled | Primary (Rose Gold), Secondary (outline) |
| ProductCard | default, hover, active | Imagen + nombre + precio + badge zodiacal |
| ZodiacFilter | inactive, active | Toggle por elemento (fuego/tierra/aire/agua) |
| TestimonialCard | default | Avatar + quote + nombre |
| ContactForm | empty, focused, error, success | Validación client-side |
| SectionTitle | default | Subrayado decorativo con acento |
| SocialLinks | default, hover | Iconos SVG inline |
| Badge | zodiac, scent | Pill small sobre card |

---

## Stack Tecnológico

- **HTML5** semántico
- **CSS3** (Custom Properties, Grid, Flexbox, scroll-snap)
- **JavaScript vanila** (ES Modules, IntersectionObserver para animaciones)
- **Sin framework** — landing page estática, sin build step
- **Hosting sugerido:** Netlify/Vercel (deploy directo de carpeta)

---

## Assets Necesarios

### Iconos (SVG inline)
- Instagram, TikTok, WhatsApp
- Fuego, Tierra, Aire, Agua (elementos zodiacales)
- Decorativos: separator/ornament

### Imágenes Placeholder
- `hero-candle.jpg` — vela encendida, mood oscuro
- `about-workshop.jpg` — taller artesanal
- `product-*.jpg` — 6 velas por olor (300×400)
- `zodiac-*.jpg` — 12 velas zodiacales (300×400)
- `featured-candle.jpg` — producto destacado (full-width)
- `avatar-*.jpg` — 3 avatares testimonio (80×80)

### Fuentes
- Cormorant Garamond (Google Fonts)
- Inter (Google Fonts)

---

## Convenciones

- Nombres de archivo: kebab-case
- Clases CSS: BEM (`product-card__badge--zodiac`)
- Breakpoints: mobile-first (480, 768, 1024, 1280)
- Animaciones: fade-in + translateY al entrar viewport (IntersectionObserver)