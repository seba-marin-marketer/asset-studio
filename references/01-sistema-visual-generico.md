# 01 — Principios de sistema visual genérico

Esta reference define reglas universales de diseño que aplican a cualquier marca, independiente de su paleta o tipografía específica.

---

## Construcción de paleta desde cero

### Proceso de 4 tokens mínimos

Todo sistema visual necesita al menos 4 roles de color:

| Token | Rol | Regla |
|---|---|---|
| `--bg` | Fondo principal | El color que ocupa más superficie |
| `--secondary` | Complemento / fondo secundario | Mismo mood que el bg, más oscuro o más claro |
| `--accent` | Acento / llamada a la acción | Alto contraste contra el fondo. Máximo 10-15% de la superficie |
| `--text` | Texto principal | Mínimo ratio de contraste 4.5:1 contra el fondo |

### Paletas por arquetipo de marca

**Serio / Técnico / Confiable**
- Fondos oscuros (navy, grafito, negro cálido) + texto casi blanco + acento frío (azul eléctrico, cian, verde lima)
- Evitar: pasteles, gradientes suaves, colores saturados como fondo

**Elegante / Sofisticado / Premium**
- Fondos neutros oscuros (negro puro, carbón, verde bosque muy oscuro) + texto crema/marfil + acento metálico o cobre
- Evitar: saturación alta, múltiples colores, elementos decorativos recargados

**Enérgico / Disruptivo / Atrevido**
- Fondos saturados (morado, azul eléctrico, verde) + texto claro + acento de choque (lima, naranja, magenta)
- Cuidado: el acento de choque debe ser puntual o satura

**Cercano / Humano / Cálido**
- Fondos cálidos claros u oscuros (terracota, ocre, arena, marrón) + texto oscuro o claro según fondo + acento tierra
- Evitar: colores fríos como dominantes, geometría muy rígida

**Minimalista / Calmado / Preciso**
- Fondos blancos o gris muy claro + texto casi negro + acento único y puntual
- Regla de oro: cuanto menos color, más poder tiene el que uses

### Contraste mínimo obligatorio

- Texto sobre fondo: ratio mínimo **4.5:1** (WCAG AA)
- Texto grande (>24px bold): ratio mínimo **3:1**
- Verificar siempre con la fórmula de luminancia relativa o usar una herramienta de contraste

---

## Tipografía: reglas universales

### Combinaciones que siempre funcionan

| Headlines | Body | Carácter |
|---|---|---|
| Sans-serif geométrica bold | Sans-serif humanista regular | Técnico + accesible |
| Serif display | Sans-serif neutra | Elegante + legible |
| Sans-serif condensada bold | Sans-serif regular | Denso + directo |
| Monoespaciada bold | Sans-serif regular | Técnico + diferente |
| Sans-serif bold peso pesado | Misma familia peso ligero | Cohesión máxima |

### Jerarquía de tamaños por formato

| Formato | H1 (px) | H2 (px) | Body (px) | Meta/URL (px) |
|---|---|---|---|---|
| Banner LinkedIn (1584×396) | 60-80 | 32-44 | 20-26 | 16-20 |
| Header email (1200×400) | 52-70 | 30-40 | 18-24 | 14-18 |
| OG image (1200×630) | 64-96 | 36-48 | 22-28 | 16-20 |
| Miniatura YouTube (1280×720) | 90-130 | 44-64 | — | — |
| Post cuadrado (1080×1080) | 72-96 | 36-48 | 22-28 | 18-22 |
| Story (1080×1920) | 80-110 | 40-52 | 24-30 | 18-22 |
| Gráfica cita (1080×1080) | 56-80 | — | 20-26 | 16-20 |
| Portada PDF carta (816×1056) | 56-72 | 28-38 | 16-20 | 14-16 |

### Reglas tipográficas universales

- `text-align: left` por defecto. Centrado solo en gráficas de cita o cuando el layout lo exige.
- `line-height: 1.0-1.1` para H1 ≥ 60px, `1.3-1.5` para body
- `letter-spacing: -0.02em` en fonts geométricas bold en tamaños grandes
- Máximo 2 familias tipográficas por pieza
- Máximo 3 niveles de jerarquía por pieza (H1 + H2/meta + body)

---

## Elementos gráficos: catálogo genérico

### Cuándo usar cada uno

| Elemento | Cuándo usar | Cuándo NO |
|---|---|---|
| Patrón de fondo (puntos, líneas, grilla) | Marcas técnicas, piezas anchas, cuando hay mucho espacio vacío | Miniaturas YT (compite con texto), piezas muy densas |
| Ghost element (texto gigante semitransparente) | Piezas cuadradas o anchas con aire, como elemento de profundidad | Piezas pequeñas, alta densidad de texto |
| Formas geométricas sólidas | Marcas directas, estructura visual fuerte | Marcas orgánicas, cálidas, artísticas |
| Formas orgánicas / blobs | Marcas creativas, bienestar, educación informal | Marcas técnicas o corporativas |
| Línea divisoria | Separar zonas de contenido, dar ritmo horizontal | Piezas muy simples donde rompe el aire |
| Punto / círculo de acento | Junto a un titular, como marcador visual | Como único elemento decorativo (queda pobre) |
| Textura de ruido sutil | Fondos para evitar planos muertos, añadir profundidad | Impresión física (el ruido desaparece o genera moiré) |

### CSS snippets por elemento

**Patrón de puntos**
```css
background-image: radial-gradient(circle, rgba(255,255,255,0.2) 1.5px, transparent 1.5px);
background-size: 20px 20px;
```

**Ghost element**
```css
font-size: 500px;
color: rgba(255, 255, 255, 0.05);
position: absolute;
pointer-events: none;
user-select: none;
```

**Textura de ruido (SVG filter)**
```css
filter: url("data:image/svg+xml,..."); /* ver template HTML */
```

---

## Densidad visual por formato

| Formato | Densidad recomendada | Razonamiento |
|---|---|---|
| Banner LinkedIn | Media | Se ve en pantalla ancha, hay espacio pero también texto mínimo |
| Miniatura YouTube | Baja densidad, alto contraste | Se ve pequeña en feed — solo 1 mensaje, grande |
| Post cuadrado | Media-alta | Feed de scroll, necesita parar el ojo |
| Story | Media | Pantalla completa, puede respirar más |
| OG image | Baja-media | Contexto de link sharing, no es protagonista |
| Portada PDF | Media-alta | Se ve grande, puede tener más detalle |
| Header email | Baja | El email tiene mucho contenido alrededor |
| Gráfica de cita | Baja | El texto ES el elemento. Nada compite con él |

---

## Los 5 errores más comunes en assets de marca personal

1. **Demasiados colores.** Más de 3 colores activos en una pieza = ruido visual.
2. **Texto muy pequeño.** Especialmente en banners y miniaturas que se ven reducidos.
3. **Sin jerarquía clara.** Todo el mismo tamaño = nada llama la atención.
4. **Fondo y texto sin suficiente contraste.** Gris medio sobre gris claro = ilegible.
5. **Centrar todo.** El centrado en diseño digital es para casos concretos, no el default.
