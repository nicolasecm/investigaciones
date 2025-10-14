# Landing "Investigaciones Profesionales" — Astro + Tailwind CSS

Landing estática, SEO-friendly y accesible basada en las imágenes de referencia. Construida con Astro 5 y Tailwind CSS 4 (plugin Vite oficial).

## 🚀 Stack
- Astro 5 (render estático)
- Tailwind CSS 4 (`@tailwindcss/vite`)
- Formulario serverless: Web3Forms/Formspree (configurable)

## 📁 Estructura
```
/
├─ public/
│  ├─ images/hero.svg
│  ├─ fonts/fonts.css (coloca aquí tus .woff2)
│  ├─ favicon.svg  site.webmanifest  robots.txt  sitemap.xml
├─ src/
│  ├─ components/
│  │  ├─ Header.astro  Hero.astro  Features.astro  Benefits.astro
│  │  ├─ Pricing.astro  Testimonials.astro  FAQ.astro
│  │  ├─ ContactForm.astro  FinalCTA.astro  Footer.astro
│  ├─ layouts/BaseLayout.astro
│  ├─ pages/index.astro
│  └─ styles/global.css (tokens y utilidades Tailwind)
├─ .env.example
├─ astro.config.mjs  tailwind.config.mjs
└─ package.json
```

## ▶️ Uso
```bash
npm install
npm run dev   # http://localhost:4321
npm run build # salida en ./dist
npm run preview
```

Edita `astro.config.mjs` y asigna tu dominio real en `site` para canónicos/OG/robots/sitemap.

## 🔠 Tipografías (auto-hospedadas)
- Recomendadas por estética de las imágenes: Poppins (600/700) para headings y Inter (400/500) para texto.
- Descarga .woff2 desde google-webfonts-helper y ubícalos en `public/fonts/`.
- Actualiza `public/fonts/fonts.css` con las URLs reales y, si quieres, activa los `<link rel="preload">` comentados en `src/layouts/BaseLayout.astro`.

## 🎨 Guía de Estilos
- Paleta:
  - Primario (navy): `#0E2A66`
  - Primario 400: `#5A8CFF`
  - Acento (amarillo): `#F5C223`
  - Éxito CTA (verde): `#16A34A`
  - Grises: Tailwind Slate
- Botones: sólidos, sin bordes blancos, hover con sombra sutil.
- Cards: `rounded-xl`, sombra suave, `ring-1` gris claro.
- Tipografía: headings 32–48px; párrafo 16–18px.

## 🔒 Accesibilidad
- Link "Saltar al contenido" en `BaseLayout.astro`.
- Focus visible (AA) definido en `src/styles/global.css`.
- Navegación por teclado; `aria-label` en navegación/CTAs.

## 📈 SEO y Metadatos
- Head en `BaseLayout.astro` con `title`, `description`, `og:*`, `twitter:*`.
- `robots.txt` y `sitemap.xml` en `public/` (cambia la URL a tu dominio).
- `site.webmanifest` + `favicon.svg`.

## 🧩 Analítica ligera
En `BaseLayout.astro` hay hooks comentados para Plausible o Umami. Descomenta y ajusta tu dominio/ID.

## 📮 Formularios
Configura uno de los dos proveedores via `.env`:
```
WEB3FORMS_ACCESS_KEY=tu_key
FORMSPREE_ID=tu_id
```

## ☑️ Rendimiento (presupuesto/mediciones)
- LCP objetivo < 2.0s (4G rápido). Hero `fetchpriority="high"` y `loading="eager"`.
- CLS ≈ 0 (sin fuentes FOUT si usas preload + woff2).
- JS inicial ≈ 0 KB (sin hidratar componentes). CSS purgado por Tailwind.
- Lighthouse estimado: Performance ≥ 95, Best Practices 100, SEO ≥ 95, Accesibilidad ≥ 90.

## ☁️ Deploy
### Netlify
1) Nuevo sitio de Git o carpeta. Build: `npm run build`  Publish dir: `dist`.
2) Variables de entorno: añade `WEB3FORMS_ACCESS_KEY` o `FORMSPREE_ID` si aplica.

### Cloudflare Pages
1) Create Project → Framework preset: None.
2) Build command: `npm run build`  Output: `dist`.

## Notas
- El archivo `src/styles/global.css` usa directivas de Tailwind v4 como `@theme` y `@apply`. Algunos linters pueden marcarlas como warning, pero son válidas en build.
- Sustituye números de teléfono/WhatsApp y correos por los reales.

