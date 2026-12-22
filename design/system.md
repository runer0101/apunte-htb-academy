# Sistema de diseño — HTB Academy · Apunte de study notes

Documento de referencia del **sistema de diseño vigente** del cuaderno de estudio. Describe los
tokens reales que se aplican desde `assets/css/style.css` (única fuente de verdad) y las reglas de
componente que se derivan de ellos.

- **Fuente de verdad:** `assets/css/style.css` — bloque `:root` (tema claro) y bloque
  `[data-theme="dark"]` (tema oscuro).
- **Tablero visual:** [`system.html`](system.html) (mismo directorio), renderiza los mismos tokens
  en claro y en oscuro.
- **Inventario:** 50 variables CSS (`50` en `:root`, de las cuales `34` se redefinen en
  `[data-theme="dark"]`): 37 de color, 7 de radio, 4 de sombra/foco y 2 de layout.

Regla de mantenimiento: si cambia un token en `assets/css/style.css`, se actualizan las dos
fuentes (`system.md` y `system.html`) en el mismo cambio y se anota en el [Log](#log).

## Colores

Cada token aparece con su valor del tema claro (origen `:root`) y, cuando existe, con su valor del tema oscuro (origen `[data-theme="dark"]`). Los tokens que solo existen en `:root` no se redefinen en el tema oscuro.

### Superficies

Fondo y dos niveles de superficie (contenedores y bandas secundarias).

| Token | Valor | Origen |
| --- | --- | --- |
| `--bg` | `#f2f6f5` | `:root` |
| `--bg` | `#090c0e` | `[data-theme="dark"]` |
| `--surface` | `#ffffff` | `:root` |
| `--surface` | `#111619` | `[data-theme="dark"]` |
| `--surface-2` | `#f7faf9` | `:root` |
| `--surface-2` | `#151b1f` | `[data-theme="dark"]` |

### Líneas y bordes

Separadores y contornos; `--line-strong` se usa en scrollbars y bordes marcados.

| Token | Valor | Origen |
| --- | --- | --- |
| `--line` | `#dae4e1` | `:root` |
| `--line` | `#242e33` | `[data-theme="dark"]` |
| `--line-soft` | `#e9f0ee` | `:root` |
| `--line-soft` | `#1c2429` | `[data-theme="dark"]` |
| `--line-strong` | `#c2d2ce` | `:root` |
| `--line-strong` | `#2f3b40` | `[data-theme="dark"]` |

### Texto

Jerarquía de tres niveles sobre superficies claras u oscuras.

| Token | Valor | Origen |
| --- | --- | --- |
| `--ink` | `#0f1614` | `:root` |
| `--ink` | `#e9edef` | `[data-theme="dark"]` |
| `--muted` | `#4c5d58` | `:root` |
| `--muted` | `#a2b0b6` | `[data-theme="dark"]` |
| `--faint` | `#5d706a` | `:root` |
| `--faint` | `#7c8c93` | `[data-theme="dark"]` |

### Acento (verde)

Color de marca: enlaces, foco, progreso y estados correctos.

| Token | Valor | Origen |
| --- | --- | --- |
| `--accent` | `#0b9c72` | `:root` |
| `--accent` | `#12d197` | `[data-theme="dark"]` |
| `--accent-2` | `#13b98b` | `:root` |
| `--accent-2` | `#2ee7a8` | `[data-theme="dark"]` |
| `--accent-ink` | `#056849` | `:root` |
| `--accent-ink` | `#5fe3b3` | `[data-theme="dark"]` |
| `--on-accent` | `#ffffff` | `:root` |
| `--on-accent` | `#04231a` | `[data-theme="dark"]` |
| `--accent-soft` | `rgba(11,156,114,.10)` | `:root` |
| `--accent-soft` | `rgba(18,209,151,.12)` | `[data-theme="dark"]` |
| `--accent-line` | `rgba(11,156,114,.30)` | `:root` |
| `--accent-line` | `rgba(18,209,151,.30)` | `[data-theme="dark"]` |
| `--grad-accent` | `linear-gradient(135deg,#0b9c72,#12b981 52%,#3ad0a0)` | `:root` |
| `--grad-accent` | `linear-gradient(135deg,#0fa87c,#12d197 55%,#4ee8b8)` | `[data-theme="dark"]` |

### Ámbar (avisos y trampas)

Estados de advertencia y contenido que puede inducir a error.

| Token | Valor | Origen |
| --- | --- | --- |
| `--amber-ink` | `#7a4a06` | `:root` |
| `--amber-ink` | `#fcd34d` | `[data-theme="dark"]` |
| `--amber-mid` | `#b45309` | `:root` |
| `--amber-mid` | `#f0a92b` | `[data-theme="dark"]` |
| `--amber-soft` | `rgba(224,135,0,.10)` | `:root` |
| `--amber-soft` | `rgba(245,166,35,.12)` | `[data-theme="dark"]` |
| `--amber-line` | `rgba(224,135,0,.30)` | `:root` |
| `--amber-line` | `rgba(245,166,35,.28)` | `[data-theme="dark"]` |

### Rosa (malicioso / incorrecto)

Contenido malicioso, escaneos sospechosos y respuestas incorrectas.

| Token | Valor | Origen |
| --- | --- | --- |
| `--rose` | `#e11d48` | `:root` |
| `--rose` | `#fb7185` | `[data-theme="dark"]` |
| `--rose-ink` | `#9f1239` | `:root` |
| `--rose-ink` | `#fda4af` | `[data-theme="dark"]` |
| `--rose-soft` | `rgba(225,29,72,.08)` | `:root` |
| `--rose-soft` | `rgba(251,113,133,.10)` | `[data-theme="dark"]` |
| `--rose-line` | `rgba(225,29,72,.26)` | `:root` |
| `--rose-line` | `rgba(251,113,133,.28)` | `[data-theme="dark"]` |

### Azul y slate (auxiliares)

Etiquetas de idioma y bloques de apoyo (`--blue-ink` acompaña a `--slate-ink`).

| Token | Valor | Origen |
| --- | --- | --- |
| `--blue-ink` | `#1d4ed8` | `:root` |
| `--blue-ink` | `#8ab4ff` | `[data-theme="dark"]` |
| `--slate-ink` | `#475569` | `:root` |
| `--slate-ink` | `#a7b4c0` | `[data-theme="dark"]` |
| `--slate-soft` | `rgba(100,116,139,.07)` | `:root` |
| `--slate-soft` | `rgba(148,163,184,.10)` | `[data-theme="dark"]` |
| `--slate-line` | `#cbd5e1` | `:root` |
| `--slate-line` | `#3a4650` | `[data-theme="dark"]` |

### Bloques de código

Fondos del código en línea (`--code-bg-2`) y de comandos (`--code-bg`).

| Token | Valor | Origen |
| --- | --- | --- |
| `--code-bg` | `rgba(255,255,255,.75)` | `:root` |
| `--code-bg` | `rgba(255,255,255,.06)` | `[data-theme="dark"]` |
| `--code-bg-2` | `#edf3f1` | `:root` |
| `--code-bg-2` | `#1b2226` | `[data-theme="dark"]` |

### Capas OSI

Colores de las capas del modelo OSI. Solo existen en `:root`: el tema oscuro los hereda sin cambios.

| Token | Valor | Origen |
| --- | --- | --- |
| `--l7` | `#8b5cf6` | `:root` |
| `--l6` | `#3b82f6` | `:root` |
| `--l5` | `#06b6d4` | `:root` |
| `--l4` | `#10b981` | `:root` |
| `--l3` | `#f59e0b` | `:root` |
| `--l2` | `#f43f5e` | `:root` |
| `--l1` | `#64748b` | `:root` |

## Tipografía

Dos familias, servidas por Google Fonts desde `index.html` (`Outfit:wght@400;500;600;700` y
`JetBrains+Mono:wght@400;500`), más `Material Symbols Rounded` para los iconos (`.mi` y el icono de
tema `.theme-icon::before`). El CSS no declara variables de tipografía: las pilas que siguen son
las literales de `assets/css/style.css`.

### Familias

| Token | Valor | Origen |
| --- | --- | --- |
| `--font-sans` | `'Outfit',system-ui,-apple-system,'Segoe UI',sans-serif` | `body` en `assets/css/style.css` |
| `--font-mono` | `'JetBrains Mono',ui-monospace,SFMono-Regular,Menlo,monospace` | `code`, `.mono` en `assets/css/style.css` |

### Escala

| Elemento | Tamaño | Peso | Detalle | Uso |
| --- | --- | --- | --- | --- |
| `h1` | `clamp(30px,4.6vw,46px)` | `600` | letra -.032em / interlineado 1.08 | Título de portada (`.hero h1`). |
| `h2` | `clamp(16.5px,1.9vw,19.5px)` | `600` | letra -.014em / interlineado 1.3 | Encabezado de sección. |
| `h3` | `15px – 16px` | `600` | interlineado 1.35 – 1.4 | Título de tarjeta (`.analysis-phase h3`, `.baseline-panel-head h3`, `.mode-h .t`). |
| `body` | `clamp(15.5px,.28vw + 14.9px,17px)` | `400` | interlineado 1.68 | Texto base del documento. |
| `.lede` | `clamp(16px,1.9vw,18.5px)` | `400` | interlineado 1.62 | Entradilla de portada. |
| `.sub` | `clamp(14.5px,1.5vw,15.8px)` | `400` | interlineado 1.68 | Bajada bajo un encabezado. |
| texto de bloque | `14px` | `400` | interlineado 1.5 – 1.62 | Párrafos de tabla, `.why`, `.an`, `.use p`. |
| texto de interfaz | `13.5px` | `500 – 600` | — | Botones (`.btn`), títulos de control. |
| texto pequeño | `13px` | `400 – 600` | — | Texto auxiliar y numerales (`.baseline-controls`, `.track-legend`). |
| etiqueta | `11.5px` | `600` | mayúsculas, letra .14em | Antetítulo (`.eyebrow`), `th` (11px), `.sidenav .sn-title` (11px). |
| `code` en línea | `12.5px` | `400` | — | Código dentro de párrafos (`.why code`, `td code`). |
| bloque de código | `12px / 1.6` | `400` | — | Comandos (`.tcp-line>code`, `.command-flow code` a 11px). |
| datos mono | `13px` | `500` | — | Cifras y datos (`.rb-info b`, `.case-facts b` a 11px). |
| etiqueta mono | `10px` | `500` | mayúsculas, letra .09em | Etiquetas de bloque (`.qlab`, `.qen::before`, `.qes::before`). |

### Pesos

| Token | Valor | Uso |
| --- | --- | --- |
| `400` | `font-weight:400` | Regular — cuerpo de texto y descripciones (`body`, `.sub`, `p`, `td`). |
| `500` | `font-weight:500` | Medio — etiquetas, rótulos y datos mono (`code`, `.qlab`, `.ans`, `.mstate`). |
| `600` | `font-weight:600` | Semibold — títulos y botones (`h1`, `h2`, `h3`, `.btn`, `.modcard .mtitle`). |
| `700` | `font-weight:700` | Bold — acentos puntuales (`.command-step`, `.timeline-dot`, `.event-number`). |

## Espaciado

`assets/css/style.css` **no declara variables de espaciado**: los espaciados se escriben como
valores `px` literales (y algunos `clamp()`) en cada regla. La escala siguiente documenta los
valores que existen en el CSS; los nombres de la primera columna son nomenclatura de este
documento y **no** son variables CSS (no deben usarse como `var(--espacio-*)` sin añadir antes la
variable al CSS).

| Escala | Valor | Uso representativo en el CSS |
| --- | --- | --- |
| `espacio-2` | `2px` | Relleno vertical de chips y etiquetas pequeñas (`.qlab`, `.mstate`, `.phase-tag`). |
| `espacio-4` | `4px` | Desplazamientos mínimos y radios de esquinas de 4 px (`.warn code`, `.trap code`). |
| `espacio-6` | `6px` | Separación entre icono y texto (`.iconbtn`, `.legend-dot`), relleno corto (`.pcard .alt`). |
| `espacio-8` | `8px` | Relleno de celdas de código, gutter de rejillas (`.an code`, `.tcp-line-parts span`). |
| `espacio-10` | `10px` | Relleno vertical de botones y cajas de comando (`.command-flow>div`). |
| `espacio-12` | `12px` | Relleno interior de etiquetas grandes y filas (`.qb .row`, `.tc`, `.an2`). |
| `espacio-14` | `14px` | Separación entre tarjetas apiladas (`.uses`, `.cmp`, `.modes`), relleno de `.why-wrap`. |
| `espacio-16` | `16px` | Relleno de bloques (`table td`, `.card`, `.vis`), separación de párrafos. |
| `espacio-20` | `20px` | Relleno de tarjetas de módulo y secciones (`.modcard`, `.use`, `.track`). |
| `espacio-24` | `24px` | Relleno de bloques grandes (`.vis`, `.wf`, `.bpf`, `.enc`, `.stack2`). |
| `espacio-30` | `30px` | Separación superior de cada bloque de preguntas (`.qblock`). |
| `espacio-38` | `38px` | Separación superior de cada bloque de preguntas (`.qblock` `margin-top`). |
| `espacio-44` | `44px` | Separación entre la barra lateral y el contenido (`.layout`). |
| `espacio-64` | `64px` | Relleno vertical de la envoltura principal (`.wrap`, `clamp(38px,6vw,64px)`). |

Además del espaciado fijo, el CSS usa `clamp()` para los espaciados que dependen del ancho de
la ventana: `padding:clamp(38px,6vw,64px) clamp(14px,3.2vw,24px) clamp(64px,8vw,96px)` en `.wrap`,
`padding:clamp(10px,1.4vw,12px) clamp(14px,3vw,24px)` en `.topbar-in` y
`padding:clamp(14px,3vw,18px)` en `.qb` por debajo de 860px.

## Radios

Escala de radios declarada en `:root`. El tema oscuro no redefine ninguno.

| Token | Valor | Origen |
| --- | --- | --- |
| `--r-2xs` | `6px` | `:root` |
| `--r-xs` | `8px` | `:root` |
| `--r-sm` | `10px` | `:root` |
| `--r-md` | `14px` | `:root` |
| `--r-lg` | `18px` | `:root` |
| `--r-pill` | `999px` | `:root` |
| `--radius` | `var(--r-lg)` | `:root` |

`--radius` es el alias que usan las superficies (`--r-lg`, 18px); el resto de radios se aplican
directamente en los componentes (`--r-sm` en `.btn`, `--r-xs` en chips, `--r-pill` en píldoras).

## Sombras

Profundidad en dos capas (contacto + difuminado) más el anillo de foco. El tema oscuro usa
sombras negras más densas.

| Token | Valor | Origen |
| --- | --- | --- |
| `--shadow-sm` | `0 1px 2px rgba(15,32,27,.06),0 1px 1px rgba(15,32,27,.04)` | `:root` |
| `--shadow-sm` | `0 1px 2px rgba(0,0,0,.40)` | `[data-theme="dark"]` |
| `--shadow` | `0 2px 4px rgba(15,32,27,.04),0 10px 22px -8px rgba(15,32,27,.12)` | `:root` |
| `--shadow` | `0 2px 6px rgba(0,0,0,.35),0 12px 26px -10px rgba(0,0,0,.50)` | `[data-theme="dark"]` |
| `--shadow-lg` | `0 4px 10px rgba(15,32,27,.05),0 20px 44px -14px rgba(15,32,27,.20)` | `:root` |
| `--shadow-lg` | `0 20px 46px -16px rgba(0,0,0,.60)` | `[data-theme="dark"]` |
| `--ring` | `0 0 0 3px rgba(11,156,114,.30)` | `:root` |
| `--ring` | `0 0 0 3px rgba(18,209,151,.35)` | `[data-theme="dark"]` |

El anillo `--ring` se aplica como `box-shadow` en `:focus-visible`; los elementos interactivos
(`a`, `button`, `input`, `select`, `textarea`, `summary`, `[tabindex]`) usan además
`outline:3px solid var(--accent)` con `outline-offset:2px`.

## Layout

Dos tokens de layout que se ajustan por breakpoint.

| Token | Valor | Origen |
| --- | --- | --- |
| `--maxw` | `1040px` | `:root` |
| `--gutter` | `clamp(14px,3.2vw,24px)` | `:root` |

`--maxw` es responsive: pasa a `1000px` en `≤1280px`, a `940px` en `≤1120px` y a `100%` en
`≤980px`. En `≤560px` se fuerza `--maxw:100%` y `--gutter:14px`.

## Reglas de componente

Una línea de regla por componente. Los tokens citados son los de `assets/css/style.css`.


- `.card` — Superficie base: fondo `var(--surface)`, borde `1px solid var(--line)`, radio `var(--radius)` (`--r-lg`, 18px) y sombra `var(--shadow)`.
- `.btn` — Botón secundario: fondo `var(--surface)`, borde `1px solid var(--line)`, radio `var(--r-sm)` (10px), texto `var(--ink)` a 13.5px/600, sombra `var(--shadow-sm)`; en `:hover` el borde pasa a `var(--accent-line)` y el texto a `var(--accent-ink)`.
- `.btn-pri` — Botón primario: fondo `var(--grad-accent)` (135°, `#0b9c72` → `#12b981` 52% → `#3ad0a0`; en oscuro `#0fa87c` → `#12d197` 55% → `#4ee8b8`) con un velo `linear-gradient(rgba(3,32,24,.50),rgba(3,32,24,.50))` encima para que el texto blanco supere 4.5:1, borde transparente, texto `#fff` a 13.5px/600, sombra `var(--shadow-sm)`; en `:hover` sube a `var(--shadow)`.
- `.hero-deco` — Capa decorativa del hero: `position:absolute; inset:0` sin eventos de puntero, dos radiales con `--accent` (17 %) y `--accent-2` (13 %) y una retícula de 34px con `color-mix(in srgb, var(--ink) 6%, transparent)` que se difumina con `mask-image`; se oculta en `prefers-reduced-motion` y `forced-colors`.
- `.hero-cta` — Fila de llamadas a la acción del hero: `display:flex; flex-wrap:wrap; gap:10px; margin-top:26px`; en `≤560px` ocupa el ancho completo.
- `.qlab` — Chip / etiqueta de bloque: JetBrains Mono 10px/500, mayúsculas con letra `.09em`, relleno `2px 7px`, radio 5px; cada variante fija su color y su borde: `.l-en` (`--blue-ink` sobre `--slate-soft`), `.l-es` (`--slate-ink` sobre `--slate-soft`), `.l-an` (`--amber-ink` sobre `--amber-soft`) y `.l-wy` (`--amber-mid` sobre `--amber-soft`).
- `.qb` — Tarjeta de pregunta: relleno `18px 20px`, fondo `var(--surface)`, borde `1px solid var(--line)`, radio 13px, sombra `var(--shadow-sm)`; en `:hover` el borde pasa a `var(--accent-line)`, el fondo se tiñe con `--accent-soft` y la sombra a `var(--shadow)`.
- `.qen` / `.qes` — Bloques de enunciado: borde izquierdo de 3px (`--blue-ink` en `.qen`, `--slate-line` en `.qes`), radio `0 10px 10px 0`, fondo `var(--surface)`, texto `var(--ink)` a 15.5px/600 (`.qen`) y `var(--muted)` a 14.5px (`.qes`); la etiqueta interna la genera `::before` en JetBrains Mono 10px.
- `.ans` — Respuesta: JetBrains Mono 14.5px/500, color `var(--accent-ink)`, fondo `var(--accent-soft)`, borde `1px solid var(--accent-line)`, relleno `6px 13px`, radio 8px; la variante `.ans.f` pasa a `--amber-ink` / `--amber-soft` / `--amber-line`.
- `.mbar` — Barra de progreso del módulo: pista de 7px con radio 5px sobre `var(--code-bg-2)` y borde interior `1px` de `--line` al 50%; el relleno `i` usa `linear-gradient(90deg,var(--accent),#58d9ad)` y, en variante `.idle`, `var(--line)`.
- `.rb-track` — Barra de progreso del quiz: 110px × 6px, radio 4px, pista `var(--line)`; el relleno `i` es `var(--accent)` y anima su anchura en `.3s`.
- `table` — Tabla simple: ancho 100%, `border-collapse:collapse`, 14px; `th` en 11px/600, mayúsculas con letra `.1em`, texto `var(--faint)` sobre `var(--surface-2)`; `td` con relleno `12px 18px` y separador `1px solid var(--line-soft)`.
- bloque de código — Comandos: contenedor `.tcp-line` con borde `1px solid var(--line)` y radio 11px; el `code` interior usa `var(--code-bg)`, texto `var(--accent-ink)`, JetBrains Mono 12px/1.6 y relleno 16px con desplazamiento horizontal.
- `.mstate` — Badge de estado de módulo: 10px/600, mayúsculas con letra `.05em`, relleno `2px 8px`, radio 20px; `.ok` usa `--accent-soft` / `--accent-ink` / `--accent-line` y `.todo` usa `--code-bg-2` / `--faint` / `--line` (`.wip` usa la familia ámbar).

## Origen

| Origen | Qué contiene |
| --- | --- |
| `assets/css/style.css` → `:root` | Tokens del tema claro (sección «1. Design tokens»): 50 variables. |
| `assets/css/style.css` → `[data-theme="dark"]` | Tokens del tema oscuro (sección «1. Design tokens»): 34 variables redefinidas. |
| `assets/css/style.css` → `body`, `code`, `.mono` | Pilas tipográficas (`--font-sans`, `--font-mono`). |
| `assets/css/style.css` → secciones «2. Reset» a «24. Pulido visual global» | Reglas de componente reproducidas en el tablero. |
| `assets/css/style.css` → sección «26. Accesibilidad» | `prefers-reduced-motion`, `forced-colors` y reglas de foco. |
| `index.html` → `<link>` de Google Fonts | `Outfit:wght@400;500;600;700` y `JetBrains+Mono:wght@400;500`. |
| `assets/js/app.js` | Alternancia de tema: `document.documentElement.dataset.theme` recibe `"dark"` o `"light"`. |

El tema oscuro se aplica con `[data-theme="dark"]` sobre cualquier ancestro, por lo que el tablero
puede mostrar ambos temas a la vez.


## Log

| Fecha | Cambio | Detalle |
| --- | --- | --- |
| 2026-11-21 | Documento creado a partir de `assets/css/style.css` | Se compararon los 52 tokens de `:root` y los 37 de `[data-theme="dark"]` con la lista de referencia del encargo: **no hay ninguna diferencia de valor**. Los tokens listados en el encargo coinciden literalmente con el CSS. |
| 2026-11-21 | Tokens no incluidos en la lista de referencia | El CSS define además `--l7`, `--l6`, `--l5`, `--l4`, `--l3`, `--l2` y `--l1` (colores de las capas OSI), que solo existen en `:root` y quedan documentados en «Colores → Capas OSI». |
| 2026-11-21 | Espaciado sin variables | El CSS no define variables de espaciado: la escala documentada en «Espaciado» recoge los valores `px` literales presentes en el archivo. Los nombres de esa escala son nomenclatura de este documento, no variables CSS. |
| 2026-11-21 | Observación de contraste (no modificada) | El texto blanco de `.btn-pri` sobre `--grad-accent` mide entre `1.96:1` (extremo claro `#3ad0a0`) y `3.49:1` (`--accent` `#0b9c72`): no alcanza el 4.5:1 de AA para texto normal. El sitio no se modifica en este encargo; queda registrado para decisión del responsable de diseño. Los pares de texto sobre superficies (`--ink`, `--muted`, `--accent-ink`, `--amber-ink`, `--rose-ink`, `--blue-ink`, `--slate-ink`) sí superan AA en ambos temas, según la tabla de contraste de `system.html`. |
| 2026-11-21 | Contraste de `--faint` (no modificado) | `--faint` sobre `--surface` mide 4.18:1 en tema claro (por debajo del 4.5:1 de AA) y 5.23:1 en tema oscuro. Se usa en texto de 10–11 px (`th`, `.modcard .mtag`, `.modcard .mmeta`, `.mstate.todo`). El CSS no se modifica en este encargo; queda registrado para decisión del responsable de diseño. |
| 2026-11-21 | Tablero visual (`design/system.html`) | El tablero replica los tokens con las mismas variables CSS: los valores de las muestras y los ratios de contraste se calculan en vivo en el navegador. El cromo del tablero usa `--muted` (6,40:1) en sus textos pequeños para mantener AA, mientras que los componentes se reproducen sin retocar, de modo que el tablero refleja el sistema real (incluidos sus puntos débiles). |
| 2026-11-21 | `--maxw` es responsive | `--maxw` pasa de `1040px` a `960px` (≤1200px), `920px` (≤1080px) y `100%` (≤980px). El valor de referencia documentado es `1040px`. |
| 2026-12-22 | Reconciliación con el CSS vigente | El rediseño dejó el inventario en **50 variables** en `:root` y **34** en `[data-theme="dark"]` (37 y 30 de color). `--faint` claro pasa a `#5d706a`; `--surface-3`, `--amber`, `--shadow-xl` y `--r-xl` ya no existen en el CSS y se retiraron del documento y del tablero; se documentan `--gutter` (`clamp(14px,3.2vw,24px)`) y `--r-2xs` (6px). Las tablas de tokens, `system.html` y este documento vuelven a coincidir literalmente con `assets/css/style.css`. |
| 2026-12-22 | `--maxw` y `--gutter` reales | `--maxw` pasa a `1000px` (≤1280px), `940px` (≤1120px) y `100%` (≤980px); en `≤560px` se fija `--maxw:100%` y `--gutter:14px`. Corrige la fila anterior, que citaba valores que el CSS no aplica. |
| 2026-12-22 | Iconos Material Symbols y tema | Los iconos dibujados a mano (SVG en línea, flechas CSS, glifos ◈/☰ y los SVG ocultos del tema) se sustituyeron por Material Symbols Rounded (`.mi`). El icono claro/oscuro usa `light_mode`/`dark_mode` en `.theme-icon::before`; se retiró `@font-face` de Symbols Nerd Font porque ya no se usa en el sitio. |
| 2026-12-22 | Contraste resuelto (AA) | El velo de `.btn-pri` sube de `.45` a `.50`: texto blanco sobre cada parada del degradado = **5.39–7.79:1** en tema claro y **4.57–7.16:1** en oscuro (antes 4.03:1 quedaba por debajo de AA en oscuro). `--faint` sobre `--surface` mide **5.26:1** en claro y **5.23:1** en oscuro. El par de `--on-accent` que el tablero mide es sobre `--accent-ink` (su uso real en el CSS): **6.81:1** en claro y **10.41:1** en oscuro; ya no se lista `--on-accent` sobre `--accent`. |
