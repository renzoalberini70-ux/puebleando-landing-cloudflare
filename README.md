# Puebleando — Landing demo

Landing estática (HTML + CSS + GSAP/ScrollTrigger + Lenis desde CDN). No necesita build.

- `index.html` — toda la página (estilos y scripts incluidos)
- `img/` — fotos sacadas de los reels oficiales (@proyecto.puebleando, @brunostoa, @laalemanaregionalesoficial)
- `video/hero.mp4` / `hero.webm` — montaje del hero con clips reales de los reels (720×900, ~6 Mbps)
- `video/reels/` — los 6 reels originales en calidad máxima de Instagram (720×1280, con sonido, sin recomprimir)

Para verla: abrí `index.html` con un servidor local (ej. `npx serve .`) o subí la carpeta a Netlify / Vercel / GitHub Pages.

WhatsApp: todos los botones van a https://wa.me/5493456409936 con un mensaje precargado distinto según el botón.
Las fotos (`img/`) son cuadros extraídos sin pérdida de los reels originales, exportados en WebP calidad 92.
La carpeta pesa ~240 MB por los videos: para producción conviene servir `video/reels/` desde un CDN o Cloudflare R2/Bunny.
