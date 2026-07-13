# Generador de Sistema de Diseño Web — Resumen del Proyecto

Proyecto final del curso de Claude Code. Decisiones cerradas, optimizadas para construir en **menos de 1 día** sin agrandar el alcance.

---

## 1. Stack y arquitectura

- **Un solo archivo HTML**, vanilla JS, sin build, sin frameworks, sin `<script type="module">` (para poder abrirlo con doble clic sin servidor local).
- Sin login, sin base de datos, sin llamadas de red, sin API keys.
- Estado central único (`state`) con: logo/color base, industria, tipo de sitio, densidad, esquema de armonía, unidad de salida (rem/px).
- Funciones puras independientes por sistema: `calcColor()`, `calcTypography()`, `calcSpacing()`, `calcGrid()`, `calcComponents()`.
- Un `render()` que redibuja las 6 pestañas cada vez que cambia un input.
- **Orden de construcción:** Color → Tipografía → Espaciado → Grid → Componentes → Export. Si el tiempo aprieta, Componentes y la guía Elementor son lo primero que se recorta.

**Pendiente de tu parte (no es código, es infraestructura):** las fuentes reales `.woff2` hay que bajarlas de Google Fonts (licencia OFL) y ponerlas en una carpeta `/fonts`. El HTML ya va a traer el `@font-face` armado apuntando ahí — si las fuentes no cargan, es porque falta ese paso, no un bug.

---

## 2. Color — reglas duras por industria

Regla general: el color **primario** sale del logo (extracción client-side con canvas + clustering) o del hex ingresado. Los colores **secundario/acento** se calculan con el esquema de armonía elegido (complementario, análogo, tríada, monocromático, split-complementario) — pero si el resultado matemático cae fuera del rango de tono permitido para la industria, se reemplaza por el color ancla fijo de esa industria. No hay negociación matemática: gana la industria.

| Industria | Rango de tono (hue) permitido | Color ancla de respaldo |
|---|---|---|
| Belleza | 300–360° (rosa/magenta) y 30–50° (dorado) | Dorado `#C9A227` |
| Salud | 150–220° (verde-azul, confianza/calma) | Verde menta `#4CAF93` |
| Tecnología | 200–260° (azul-púrpura, futurista) | Púrpura `#6C5CE7` |
| Legal | 210–230° (azul marino) y 350–10° (vino) | Azul marino `#1B2A4A` |
| Gastronomía | 0–40° (rojo/naranja/mostaza, apetito) | Mostaza `#E1A100` |
| ONG | 150–190° (verde) y 15–30° (terracota) | Terracota `#C1694F` |
| Otro | Sin restricción | Se usa la armonía matemática pura |

Cada color incluye variante clara y oscura (+/- luminosidad) y se valida contraste WCAG AA mínimo para texto sobre fondo.

---

## 3. Tipografía

- Base fija: **16px = 1rem**.
- Escala modular según tipo de sitio (afecta el "drama" visual de los títulos):

| Tipo de sitio | Ratio de escala |
|---|---|
| Landing | 1.333 (cuarta justa — más dramático, conversión) |
| Corporativo | 1.25 (tercera mayor — conservador) |
| E-commerce | 1.2 (tercera menor — compacto, prioriza densidad de producto) |
| Blog | 1.25 (prioriza legibilidad) |

- H1–H6, párrafo y caption se calculan como potencias del ratio desde la base.
- Interlineado (Material Design): encabezados 1.15–1.3, párrafo 1.5, caption 1.4.
- H1–H3 usan `clamp()` para escalar fluido entre móvil y desktop. H4–caption quedan fijos en rem (no necesitan fluidez).
- Pares de fuentes: **lista curada de 7 pares** (uno por industria + uno neutral para "otro"), todos de Google Fonts con licencia OFL, autohospedados. No se generan pares dinámicamente ni se consulta ninguna API.

---

## 4. Espaciado — grid de 8pt (Material Design)

Escala base: `4, 8, 16, 24, 32, 48, 64, 96, 128` (px, convertible a rem).

Espaciado relacional por densidad:

| Densidad | Chico (título→subtítulo) | Mediano (entre componentes) | Grande (fin de sección→inicio de otra) |
|---|---|---|---|
| Compacto | 8 | 16 | 32 |
| Medio | 16 | 24 | 48 |
| Generoso | 24 | 32 | 64 |

Ajuste adicional por tipo de sitio: landing sube un escalón (más aire, más impacto emocional), e-commerce baja un escalón (más densidad de producto por pantalla), corporativo/blog/ONG quedan en el valor base de la tabla.

---

## 5. Grid — breakpoints (convención Material Design)

| Breakpoint | Columnas | Gutter | Margen |
|---|---|---|---|
| Móvil (<600px) | 4 | 16px | 16dp |
| Tablet (600–905px) | 8 | 24px | 24dp |
| Desktop (>905px) | 12 | 24px | 24dp |

---

## 6. Componentes

- Alto de botón según densidad: compacto 40px, medio 44px, generoso 48px.
- Padding horizontal proporcional (16–32px).
- Radio de borde configurable por el usuario: de 0 (cuadrado) a full/píldora.
- Área táctil mínima 48×48dp en todo elemento interactivo en móvil, aunque el botón visual sea más chico (se logra con padding invisible si hace falta).

---

## 7. Reglas de unidades

- Tipografía y espaciado: **rem** (nunca px, por accesibilidad).
- Radios de borde: **px**.
- Contenedores/columnas: **% o fr**.
- El usuario puede elegir rem o px como preferencia general de salida; se convierte automáticamente.

---

## 8. Export (formato final)

Dos salidas, generadas juntas al final:

1. **Variables CSS** (`:root { ... }`) listas para copiar.
2. **Guía de configuración Elementor paso a paso**: qué poner en Global Fonts, qué poner en Global Colors, y qué valores usar en paddings/márgenes de sección — con los valores ya calculados, no genéricos.

Todo el sistema (las 6 pestañas: Color / Tipografía / Espaciado / Grid / Componentes / Export) se ve junto en una vista de resumen final.

---

## Riesgos que quedan abiertos (a tener en cuenta hoy, no a resolver ahora)

1. Las paletas ancla de arriba son un punto de partida razonable, no verdad absoluta — si algo no te cierra al verlo aplicado, se ajusta rápido, no se re-diseña desde cero.
2. Sin los `.woff2` reales en `/fonts`, la tipografía se calcula pero no se ve con la fuente final hasta que los bajes.
3. Con el tiempo que tenés, Componentes y la guía Elementor son los primeros candidatos a recortar si hace falta — ya está aceptado, no es una sorpresa a la 1am.
