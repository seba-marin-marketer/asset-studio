# 02 — Catálogo de formatos

Medidas exactas, layouts sugeridos y reglas específicas por formato. Render siempre con `device_scale_factor=2` (retina) — el archivo PNG saldrá al doble de las dimensiones listadas, que es lo correcto.

## LinkedIn

### Banner perfil personal
- **Dimensiones:** 1584×396 px
- **Zona segura mobile:** centro 1128×191 px (lo que se ve en app sin recortes)
- **Zona crítica:** los primeros 396px de la izquierda quedan tapados por la foto de perfil en desktop
- **Layout default:** texto en zona derecha (de 500px en adelante hacia la derecha), patrón punteado de fondo, posible flecha lima apuntando a un CTA
- **Reglas:** mensaje principal grande (titular), subtítulo descriptivo (rol/promesa), URL/handle en pequeño. Máximo 3 niveles tipográficos.

### Banner empresa LinkedIn
- **Dimensiones:** 1128×191 px
- **Layout:** muy horizontal, jerarquía de izquierda a derecha. Título + subtítulo + URL.

### Post imagen única LinkedIn (cuadrada)
- **Dimensiones:** 1080×1080 px (también acepta 1200×1200)
- **Layout:** centrada, jerarquía vertical clara. Headline grande, body opcional, firma abajo.

### Post imagen vertical LinkedIn
- **Dimensiones:** 1080×1350 px (4:5)
- **Layout:** mejor performance que cuadrado en feed. Más espacio para mensaje.

## Instagram

### Post cuadrado
- **Dimensiones:** 1080×1080 px

### Post vertical
- **Dimensiones:** 1080×1350 px

### Story / Reel cover
- **Dimensiones:** 1080×1920 px (9:16)
- **Zona segura:** evitar primeros 250px arriba (header IG) y últimos 250px abajo (CTAs)
- **Layout:** centrar contenido en zona 1080×1420 segura

## YouTube

### Miniatura video
- **Dimensiones:** 1280×720 px (16:9)
- **Layout:** texto MUY grande (ocupa 60-70% del alto en su zona), foto rostro o elemento visual fuerte, máximo contraste
- **Reglas:** legible a 320px de ancho (cuando se ve pequeña en feed). Test: si en thumbnail no se lee el titular, falla.
- **Excepción de sistema:** aquí sí va `--text-white` puro y a veces un emoji o elemento gráfico llamativo. Bajamos densidad, subimos contraste.

### Banner canal YouTube
- **Dimensiones:** 2560×1440 px
- **Zona segura TV:** centro 1546×423 px
- **Zona segura mobile:** centro 1546×423 px (la única zona visible en todos los devices)

## Email / Newsletter

### Header email
- **Dimensiones:** 1200×400 px (ancho estándar email)
- **Layout:** logo/nombre izquierda, mensaje central, posible CTA o decoración derecha
- **Considerar:** se ve a 600px de ancho en muchos clientes — el texto debe ser legible al 50%.

### Banner dentro de email
- **Dimensiones:** 1200×600 px
- **Layout:** más espacio para mensaje + visual de apoyo.

## Open Graph / Link preview

### OG image (Twitter, LinkedIn, Facebook)
- **Dimensiones:** 1200×630 px (1.91:1)
- **Layout:** título grande, subtítulo, branding sutil. Pensar que se ve junto a un link, no aislada.
- **Reglas:** el texto debe sobrevivir al recorte 1.91:1 de algunos clientes que recortan a 16:9.

## Documentos

### Portada PDF / propuesta / lead magnet
- **Dimensiones:** 816×1056 px (Carta US a 96dpi) o 794×1123 px (A4 a 96dpi)
- **Layout:** título grande arriba o al medio, subtítulo, autor/fecha, branding sebastianmarin.net abajo.

### Portada vertical (formato 2:3 tipo libro)
- **Dimensiones:** 1080×1620 px

## Videoconferencia

### Fondo Zoom / Google Meet
- **Dimensiones:** 1920×1080 px (Full HD)
- **Layout:** zona central derecha o izquierda libre (donde va la cabeza del usuario), branding lateral. NO poner texto crítico en el centro — queda tapado por el rostro.
- **Reglas:** los fondos virtuales se invierten en algunas plataformas (espejo). Texto puede aparecer al revés. Validar antes de entregar como final.

## Eventos / Charlas

### Banner charla / convención (horizontal)
- **Dimensiones:** 1920×1080 px
- **Layout:** título evento, fecha, foto speaker, logos.

### Anuncio charla cuadrado (para redes)
- **Dimensiones:** 1080×1080 px
- **Layout:** "Voy a hablar en X" + foto + fecha + ubicación.

## Gráficas tipográficas

### Cita / "Frases que remecen"
- **Dimensiones:** 1080×1080 px (default IG/LinkedIn) o 1080×1350 px (vertical)
- **Layout:** cita centrada o alineada izquierda, palabra clave en lima, atribución abajo, branding sutil.
- **Reglas:** menos es más. Patrón punteado opcional. Ghost letter de la inicial puede funcionar.

## Tabla rápida de viewport para Playwright

| Asset | viewport width | viewport height |
|---|---|---|
| Banner LinkedIn | 1584 | 396 |
| Banner empresa LI | 1128 | 191 |
| Post cuadrado | 1080 | 1080 |
| Post vertical 4:5 | 1080 | 1350 |
| Story IG | 1080 | 1920 |
| Miniatura YT | 1280 | 720 |
| Banner canal YT | 2560 | 1440 |
| Header email | 1200 | 400 |
| OG image | 1200 | 630 |
| Portada PDF carta | 816 | 1056 |
| Portada PDF A4 | 794 | 1123 |
| Fondo Zoom | 1920 | 1080 |
| Banner evento | 1920 | 1080 |

Recordatorio: render siempre `device_scale_factor=2`. PNG resultante saldrá al doble (calidad retina).
