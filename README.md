# Asset Studio — Claude Skill

Skill para Claude que produce assets gráficos individuales listos para publicar. Banners, portadas, gráficas de cita, miniaturas, headers, OG images, stories y más.

**Si ya tienes un sistema visual** → lo aplica directo.
**Si partes desde cero** → te hace 5 preguntas, construye tu sistema y produce.

Output: PNG retina (2x) + HTML standalone con fuentes embebidas.

---

## Ejemplos de uso

> "Necesito un banner nuevo para LinkedIn"

> "Arma una gráfica de cita con esta frase: [frase]"

> "Hazme una miniatura para YouTube. Todavía no tengo branding definido."

> "Diseña la portada de mi lead magnet. Mis colores son azul marino y naranja."

> "Actualiza mi header del newsletter" + [sube imagen del header actual]

---

## Formatos incluidos

| Plataforma | Formatos |
|---|---|
| LinkedIn | Banner perfil, banner empresa, post cuadrado, post vertical |
| Instagram | Post cuadrado, post vertical, story |
| YouTube | Miniatura, banner canal |
| Email | Header, banner |
| Web | OG image / link preview |
| Documentos | Portada PDF, portada lead magnet |
| Video | Fondo Zoom / Google Meet |
| Eventos | Banner charla, anuncio speaker |

---

## Requisitos

- Claude con herramientas habilitadas (bash, create_file, present_files)
- Playwright: `pip install playwright && playwright install chromium`
- Python 3.10+
- Acceso a internet para descargar fuentes la primera vez (luego quedan embebidas)

---

## Instalación

### Opción A — Entorno con filesystem montado (Claude Cowork / Claude.ai Pro con tools)

```bash
# Clona el repo
git clone https://github.com/tu-usuario/asset-studio.git

# Copia a la carpeta de skills de Claude
cp -r asset-studio/ /mnt/skills/user/
```

El skill se activa automáticamente cuando Claude detecta que pides una pieza gráfica.

### Opción B — Uso manual en cualquier conversación

1. Descarga o clona el repo
2. En una conversación con Claude, adjunta `SKILL.md`
3. Di: *"Usa este skill para producir el asset que te voy a pedir"*

---

## Cómo funciona el flujo híbrido

```
Usuario inicia conversación
        │
        ▼
¿Ya tienes sistema visual?
        │
   ┌────┴────┐
  SÍ        NO
   │         │
   ▼         ▼
Recoger    Discovery de marca
paleta,    (5 preguntas)
tipo,         │
estilo        ▼
   │      Propuesta de sistema
   │      visual + validación
   └────┬────┘
        │
        ▼
   Brief del asset
   (formato, texto, CTA)
        │
        ▼
   Producción HTML
   (fuentes embebidas,
    dimensiones exactas)
        │
        ▼
   Render Playwright
   device_scale_factor=2
        │
        ▼
   PNG retina + HTML
   listos para publicar
```

---

## Estructura del repo

```
asset-studio/
├── SKILL.md                         ← instrucciones para Claude
├── README.md                        ← este archivo
├── assets/
│   └── (fonts_embedded.css)         ← generado al primer uso
└── references/
    ├── 01-sistema-visual-generico.md ← principios universales de diseño
    ├── 02-formatos.md                ← medidas exactas por plataforma
    ├── 03-template-html.md           ← template HTML + snippets + script fuentes
    └── 04-fuentes-disponibles.md     ← catálogo de Google Fonts curadas por estilo
```

---

## Personalización

Para adaptar el skill a tu marca específica, edita `references/01-sistema-visual-generico.md` y agrega una sección con tu paleta y tipografía como "sistema predeterminado". Así Claude lo aplica sin preguntar cada vez.

---

## Créditos

Desarrollado por [Sebastián Marín](https://sebastianmarin.net) — Consultor de Marketing B2B · CMO Fraccional.

Inspirado en la arquitectura de [Carrusel Studio](https://github.com/ruva-ia/carrusel-studio) de Ruva IA.

---

## Licencia

MIT — libre de usar, modificar y redistribuir con atribución.
