# 03 — Template HTML base + snippets

## Estructura base universal

```html
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Asset Seba</title>
<style>
  /* Importar fuentes embebidas — copiar contenido de assets/fonts_embedded.css aquí */
  @font-face {
    font-family: 'Space Grotesk';
    font-weight: 700;
    src: url(data:font/woff2;base64,...) format('woff2');
  }
  @font-face {
    font-family: 'Inter';
    font-weight: 400;
    src: url(data:font/woff2;base64,...) format('woff2');
  }
  @font-face {
    font-family: 'Inter';
    font-weight: 500;
    src: url(data:font/woff2;base64,...) format('woff2');
  }

  :root {
    --bg-deep: #0D0B1E;
    --bg-purple: #3D1B8E;
    --accent-lime: #C8FF00;
    --text-soft: #E8E4FF;
    --text-white: #FFFFFF;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  html, body {
    width: ANCHOpx;        /* reemplazar con ancho exacto */
    height: ALTOpx;        /* reemplazar con alto exacto */
    overflow: hidden;
    font-family: 'Inter', sans-serif;
    color: var(--text-soft);
    background: var(--bg-purple); /* o --bg-deep según asset */
  }

  .canvas {
    position: relative;
    width: 100%;
    height: 100%;
    overflow: hidden;
  }

  h1, h2, h3 {
    font-family: 'Space Grotesk', sans-serif;
    font-weight: 700;
    letter-spacing: -0.02em;
    line-height: 1.05;
    text-align: left;
  }
</style>
</head>
<body>
<div class="canvas">
  <!-- contenido del asset -->
</div>
</body>
</html>
```

## Snippet 1 — Patrón punteado de fondo

```html
<div class="dot-pattern"></div>

<style>
.dot-pattern {
  position: absolute;
  inset: 0;
  background-image: radial-gradient(circle, rgba(232, 228, 255, 0.22) 1.5px, transparent 1.5px);
  background-size: 22px 22px;
  pointer-events: none;
  z-index: 1;
}
</style>
```

Variantes: cambiar `background-size` a 16px (más denso) o 32px (más aireado). Cambiar opacidad 0.10 (sutil) a 0.30 (marcado).

## Snippet 2 — Ghost letter

```html
<div class="ghost-letter">M</div>

<style>
.ghost-letter {
  position: absolute;
  font-family: 'Space Grotesk', sans-serif;
  font-weight: 700;
  font-size: 600px;
  color: rgba(232, 228, 255, 0.06);
  line-height: 0.8;
  top: -100px;
  right: -50px;
  user-select: none;
  pointer-events: none;
  z-index: 0;
}
</style>
```

Ajustar `font-size`, posición y opacidad según formato. Para miniaturas YouTube subir opacidad a 0.10. Para banner LinkedIn bajar a 0.05.

## Snippet 3 — Flecha lima trazada (estilo banner actual)

```html
<svg class="lime-arrow" width="180" height="120" viewBox="0 0 180 120" fill="none">
  <path d="M 10 20 Q 70 10, 120 50 T 165 95"
        stroke="#C8FF00"
        stroke-width="5"
        stroke-linecap="round"
        fill="none"/>
  <path d="M 145 80 L 165 95 L 150 110"
        stroke="#C8FF00"
        stroke-width="5"
        stroke-linecap="round"
        stroke-linejoin="round"
        fill="none"/>
</svg>

<style>
.lime-arrow {
  position: absolute;
  z-index: 5;
  /* posicionar según asset */
}
</style>
```

Ajustar el path para que la flecha apunte al elemento correcto (CTA, ícono, dato).

## Snippet 4 — Círculo geométrico semi-transparente

```html
<div class="geo-circle"></div>

<style>
.geo-circle {
  position: absolute;
  width: 400px;
  height: 400px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(200, 255, 0, 0.15) 0%, transparent 70%);
  /* o relleno plano: background: rgba(200, 255, 0, 0.18); */
  z-index: 1;
}
</style>
```

## Snippet 5 — Bloque firma

```html
<div class="signature">
  <div class="signature-line"></div>
  <p>Sebastián Marín · sebastianmarin.net</p>
</div>

<style>
.signature {
  position: absolute;
  bottom: 24px;
  left: 48px;
  z-index: 10;
}
.signature-line {
  width: 40px;
  height: 2px;
  background: var(--accent-lime);
  margin-bottom: 12px;
}
.signature p {
  font-family: 'Inter', sans-serif;
  font-weight: 500;
  font-size: 18px;
  color: rgba(232, 228, 255, 0.75);
  letter-spacing: 0.02em;
}
</style>
```

## Snippet 6 — Bloque texto principal banner LinkedIn

```html
<div class="content">
  <h2 class="meta">Consultor B2B · CMO Fraccional · Docente</h2>
  <h1 class="headline">
    Sistemas de revenue<br>
    predecible para <span class="accent">empresas B2B</span>
  </h1>
  <p class="cta">→ sebastianmarin.net</p>
</div>

<style>
.content {
  position: absolute;
  top: 50%;
  left: 540px;          /* después de zona tapada por foto perfil */
  right: 80px;
  transform: translateY(-50%);
  z-index: 5;
}
.meta {
  font-family: 'Inter', sans-serif;
  font-weight: 500;
  font-size: 22px;
  color: var(--text-soft);
  margin-bottom: 16px;
  text-transform: none;
  letter-spacing: 0;
  line-height: 1.3;
}
.headline {
  font-size: 64px;
  color: var(--text-white);
  line-height: 1.05;
  margin-bottom: 20px;
}
.headline .accent {
  color: var(--accent-lime);
}
.cta {
  font-family: 'Inter', sans-serif;
  font-weight: 500;
  font-size: 22px;
  color: var(--text-soft);
}
</style>
```

## Script Playwright — render genérico

```python
import asyncio
from pathlib import Path
from playwright.async_api import async_playwright

async def render_asset(html_path: str, png_path: str, width: int, height: int):
    async with async_playwright() as p:
        browser = await p.chromium.launch()
        ctx = await browser.new_context(
            viewport={"width": width, "height": height},
            device_scale_factor=2
        )
        page = await ctx.new_page()
        await page.goto(f"file://{Path(html_path).resolve()}")
        await page.wait_for_load_state("networkidle")
        await page.screenshot(path=png_path, omit_background=False, full_page=False)
        await browser.close()

# uso:
# asyncio.run(render_asset("/home/claude/banner.html", "/mnt/user-data/outputs/banner.png", 1584, 396))
```

## Errores comunes a evitar

- **Olvidar `overflow: hidden` en body** → el ghost letter o formas geométricas se escapan del viewport y aparecen recortadas raras.
- **Usar `vh`/`vw`** → render fijo, NO responsive. Usar `px` siempre.
- **Olvidar `device_scale_factor=2`** → PNG sale en baja resolución, se ve borroso al subir a LinkedIn.
- **Cargar fuentes desde Google Fonts CDN** → en algunos entornos de render no hay internet, las fuentes fallan, cae a Arial. Siempre embebidas.
- **Texto muy pegado al borde** → siempre dejar mínimo 40-60px de margen al borde (más en formatos grandes).
- **`text-align: center` por default** → rompe el sistema. Solo centrar en gráficas de cita.
