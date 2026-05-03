# 04 — Catálogo de fuentes curadas por estilo

Fuentes de Google Fonts organizadas por carácter de marca. Todas son embebibles via API de Google Fonts.

Para embeber cualquiera de estas fuentes en el HTML, usar el script de `references/03-template-html.md` con el nombre exacto listado aquí.

---

## Técnico · Preciso · Confiable

| Familia | Peso recomendado | Rol ideal | Nota |
|---|---|---|---|
| Space Grotesk | 700 | Headline | Geométrica con personalidad, no genérica |
| DM Sans | 700 | Headline | Limpia y moderna |
| IBM Plex Sans | 700 | Headline | Técnica, corporativa sin ser aburrida |
| Syne | 700, 800 | Headline | Geométrica con tensión |
| Inter | 400, 500 | Body | La más neutra y legible en pantalla |
| DM Sans | 400 | Body | Cálida y legible |

**Combinaciones sugeridas:**
- Space Grotesk 700 + Inter 400 → técnico accesible
- Syne 800 + DM Sans 400 → técnico con energía
- IBM Plex Sans 700 + IBM Plex Sans 400 → cohesión total

---

## Elegante · Sofisticado · Premium

| Familia | Peso | Rol | Nota |
|---|---|---|---|
| Playfair Display | 700, 900 | Headline | Serif clásica con autoridad |
| Cormorant Garamond | 600, 700 | Headline | Refinada, editorial |
| Libre Baskerville | 700 | Headline | Serif legible y seria |
| DM Serif Display | 400 | Headline | Serif moderna liviana |
| Lato | 300, 400 | Body | Humanista neutra |
| Source Sans 3 | 300, 400 | Body | Legible y discreta |

**Combinaciones sugeridas:**
- Playfair Display 700 + Lato 300 → lujo accesible
- Cormorant Garamond 600 + Source Sans 3 400 → editorial premium

---

## Enérgico · Disruptivo · Atrevido

| Familia | Peso | Rol | Nota |
|---|---|---|---|
| Bebas Neue | 400 (es solo 400, es condensada bold) | Headline | Impacto puro, todo caps |
| Barlow Condensed | 700, 800 | Headline | Condensada y directa |
| Oswald | 600, 700 | Headline | Fuerza sin perder legibilidad |
| Anton | 400 | Headline | Muy bold, muy condensada |
| Nunito | 700 | Body o headline secundario | Redondeada, da balance |
| Barlow | 400, 500 | Body | Par natural de Barlow Condensed |

**Combinaciones sugeridas:**
- Bebas Neue + Barlow 400 → deportivo / disruptivo
- Oswald 700 + Nunito 400 → energía con calidez

---

## Cercano · Humano · Cálido

| Familia | Peso | Rol | Nota |
|---|---|---|---|
| Nunito | 700, 800 | Headline | Redondeada, amigable |
| Quicksand | 600, 700 | Headline | Suave y cercana |
| Poppins | 600, 700 | Headline | Geométrica redonda, muy popular |
| Raleway | 700 | Headline | Elegante pero accesible |
| Nunito | 400 | Body | Consistencia total |
| Lato | 400 | Body | Cálida y legible |

**Combinaciones sugeridas:**
- Poppins 700 + Poppins 400 → cohesión + modernidad amigable
- Quicksand 700 + Lato 400 → cálido + fácil de leer

---

## Creativo · Expresivo · Artístico

| Familia | Peso | Rol | Nota |
|---|---|---|---|
| Syne | 700, 800 | Headline | Experimental, espaciado peculiar |
| Space Mono | 700 | Headline | Monoespaciada, muy técnica-artística |
| Josefin Sans | 700 | Headline | Geométrica con aire retro |
| Archivo | 700 | Headline | Versátil y con personalidad |
| Space Mono | 400 | Body | Consistencia con el headline (uso selectivo) |
| Inter | 400 | Body | Contraste neutro |

**Combinaciones sugeridas:**
- Syne 800 + Inter 400 → creativo técnico
- Josefin Sans 700 + Inter 300 → retro moderno

---

## URLs de la API para embeber

Reemplazar `FAMILIA` con el nombre exacto (con + en lugar de espacios):

```
https://fonts.googleapis.com/css2?family=FAMILIA:wght@400;700&display=swap
```

Ejemplos:
```
Space+Grotesk:wght@700
Inter:wght@400;500
Playfair+Display:wght@700
Bebas+Neue
Poppins:wght@400;600;700
```

El script de embed en `references/03-template-html.md` acepta cualquiera de estas URLs y convierte las fuentes a base64.

---

## Regla de oro para elegir tipografía sin saber de diseño

Si no sabes qué elegir, pregúntate: **¿mi marca es más Sans-serif o Serif?**

- **Sans-serif** → tecnología, negocios, modernidad, claridad → casi siempre la respuesta correcta para marcas personales B2B
- **Serif** → autoridad, tradición, lujo, editorial → funciona en consultoría senior, finanzas, moda premium

Dentro de Sans-serif, segunda pregunta: **¿geométrica (fría/técnica) o humanista (cálida/cercana)?**
- Geométrica: Space Grotesk, DM Sans, Syne, Poppins
- Humanista: Inter, Nunito, Lato, Raleway
