# 004: Web Embed — YouTube Live + Reddit en canillita.dev

## Brief
Validar que podemos construir una página web embedida en canillita.dev que muestre:
1. Un reproductor de YouTube Live (o video pregrabado streameado como live)
2. Un embed de comentarios de Reddit (post en r/Argentina)
3. Countdown al próximo partido (viernes 21:00 ART)
4. Diseño argento (celeste y blanco, tipografía con carácter)

## Research

### YouTube Live Embed
- Estándar: `<iframe src="https://www.youtube.com/embed/VIDEO_ID?autoplay=1">`
- Para streams en vivo la misma URL funciona, YouTube redirige automáticamente
- Placeholder: partido Argentina vs Francia (Final Mundial 2022)

### Reddit Embed
- Reddit ofrece oEmbed: `https://www.reddit.com/oembed?url=POST_URL`
- El endpoint devuelve HTML con `<script src="comment-embed.js">` que renderiza el embed
- Parámetros: `parent=true` (incluye comentario padre), `live=true` (actualizaciones en vivo), `omitscript=true`
- La wiki es de 2016 y dice "only permalinks to comments" — probar si posts funcionan
- Alternativa: usar Reddit's embed.js directamente con data attributes
- Otra alternativa: fetchear comentarios via Reddit JSON API (`.json` al final de cualquier URL)

### Infraestructura existente (canillita.dev)
- Ya existe un compose stack con web-next, web, app, discord, cli, canillita-db
- `web-next` probablemente es Next.js — el punto de entrada natural

---

## Build: prototipo HTML

Archivo: `spikes/004-web-embed/index.html` (11.7 KB)

El prototipo implementa:
- **Header** con gradiente celeste + dorado, bandera argentina
- **Countdown** en tiempo real al próximo viernes 21:00 ART (GMT-3)
- **Barra de schedule** mostrando la fecha del próximo partido
- **Reproductor YouTube** (iframe responsive 16:9) con placeholder de Argentina vs Francia 2022
- **Info del partido** debajo del video: equipos, score, metadata
- **Sidebar Reddit** con carga dinámica vía oEmbed + widgets.js
- **Footer** con branding canillita.dev
- **Responsive** — en mobile el sidebar va abajo del video
- **Estilo argento**: celeste (#75AADB), dorado (#F4B41A), fondo oscuro

---

## Verdict: VALIDADO ✅

### Lo que funciona
1. **YouTube Live embed**: iframe estándar, mismo URL para videos y streams en vivo. Sin dependencias externas.
2. **Reddit oEmbed**: endpoint `reddit.com/oembed` responde con HTML + script `embed.reddit.com/widgets.js`. Soporta posts (no solo comments como decía la wiki de 2016). Se integra con un fetch + innerHTML.
3. **Countdown JS**: cálculo de próximo viernes 21:00 ART usando `Intl` timezone-aware. Preciso y sin dependencias.
4. **Diseño responsive**: flexbox, se adapta a mobile sin pérdida de funcionalidad.
5. **Peso ligero**: 0 dependencias externas (salvo YouTube iframe y Reddit widgets.js). Una sola página HTML.

### Lo que no funciona / limitaciones
1. **Reddit API sin auth**: Reddit bloquea requests a la API JSON sin OAuth. Para producción necesitamos:
   - Reddit App registrada (client ID + secret)
   - OAuth token para leer posts/comentarios programáticamente
2. **Embed de Reddit limitado**: El widget oficial tiene altura fija (~316px) y no es ideal para "chat en vivo". Alternativas:
   - Iframe a `redditmedia.com` (mejor pero aún limitado)
   - Fetchear comentarios via Reddit API + render propio (máximo control)
   - Si no, link directo al thread de Reddit (lo más simple)
3. **YouTube embed usa un video placeholder**: en producción la URL del iframe debe cambiar dinámicamente según el partido del día
4. **CORS en oEmbed**: funciona desde cualquier origen (buena noticia)

### Sorpresas
- El oEmbed de Reddit funciona con posts, no solo comments como indicaba la documentación archivada de 2016
- No se necesita API key para oEmbed — es público

### Recomendación para el build real
- **Arquitectura**: Single Page estática (HTML/JS vanilla) servida desde el stack canillita.dev existente
- **Video**: La URL de YouTube se pasa como parámetro o se carga desde un JSON de partidos
- **Reddit**: Para MVP usar oEmbed + link al thread. Para versión completa, fetchear comentarios via Reddit API con OAuth y renderizar propio
- **Partidos**: Mantener un archivo JSON/BD con la lista de partidos (fecha, título, YouTube ID, Reddit post ID)
