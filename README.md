# NANO GS — Magia

Web de Nano GS: cursos de magia, vídeos de TikTok y contacto. Negro y rojo, inspirada en el estilo "Echo".

- `index.html` — la página entera (HTML + CSS + JS, sin build).
- `assets/` — logo (ases y mano de esqueleto), foto de la silla, favicon.

## Ver en local

Abre `index.html` en el navegador, o sirve la carpeta:

```bash
npx serve .
```

## Publicar

Es un sitio estático: Vercel, Netlify, GitHub Pages o Render (static site) sirven la raíz tal cual.

## Editar

- **TikTok / Instagram**: `@nanogs.magic`. El perfil de TikTok se incrusta con el embed oficial de creador (`tiktok.com/embed.js`).
- **Contacto**: no hay backend. El formulario copia el mensaje y abre el chat de Instagram (`INSTAGRAM_DM` al principio del `<script>`).
- **Cursos**: los bloques `<article class="service">` de la sección `#cursos`; si añades uno, añádelo también al `<select>` del formulario.
