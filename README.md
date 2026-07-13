# Generador de Sistema de Diseño Web

Herramienta de un solo archivo HTML que, a partir del **logo o color** de un cliente y su **industria** y **tipo de sitio**, calcula automáticamente un sistema de diseño completo y coherente: **color, tipografía, espaciado, grid y componentes**, listo para exportar como **Variables CSS**.

Pensada para freelance de diseño: genera sistemas coherentes en minutos en lugar de armarlos a mano para cada cliente.

## Uso

Abrí **`generador-sistema-diseno.html`** con doble clic. No necesita servidor, ni instalación, ni conexión a internet — es un único archivo autocontenido (las fuentes Cal Sans e Inter y el logo van incrustados).

1. Subí el logo del cliente (se extrae su color dominante en el navegador, sin subirlo a ningún lado) o ingresá un color hex.
2. Elegí industria y tipo de sitio.
3. Presioná **Generar sistema**.
4. Explorá las 6 pestañas — Color, Tipografía, Espaciado, Grid, Componentes, Export — y copiá el bloque de Variables CSS.

Podés cambiar **densidad** (compacto/medio/generoso) y **unidad de salida** (rem/px) en vivo; todo se recalcula al instante.

## Qué hace el cálculo

- **Color**: extracción del logo (canvas + clustering) o hex. Los secundario/acento salen del esquema de armonía por industria; si el tono cae fuera del rango permitido para esa industria, se reemplaza por su color ancla. Cada color trae variante clara/oscura y se valida contraste **WCAG AA** (ajusta la luminosidad y avisa si hizo falta).
- **Tipografía**: escala modular según tipo de sitio (ratio 1.2–1.333), H1–H3 fluidos con `clamp()`, par de fuentes curado por industria.
- **Espaciado**: grid de 8pt (Material Design), espaciado relacional por densidad, ajustado por tipo de sitio.
- **Grid**: breakpoints móvil / tablet / desktop.
- **Componentes**: alto de botón, padding y área táctil mínima por densidad.
- **Export**: bloque `:root { ... }` de Variables CSS copiable.

## Estructura del proyecto

| Archivo | Qué es |
|---|---|
| `generador-sistema-diseno.html` | **La herramienta** — entregable final, autocontenido |
| `contexto-proyecto-design-system-generator-resumen.md` | Decisiones y reglas del proyecto |
| `roadmap-generador-sistema-de-diseño.md` | Roadmap de fases |
| `spec-fase1.md` | Especificación de la Fase 1 (lo implementado) |
| `logo-generador.png` | Logo de la herramienta |
| `Diseño generador del sistema-handoff.zip` | Handoff de diseño original (prototipo + design system) |

## Estado

**Fase 1 completa**: flujo end-to-end funcional (input → 6 pestañas → export CSS).

Pendiente para Fase 2: guía paso a paso para Elementor, radio de borde configurable, y las fuentes `.woff2` reales del sistema generado en `/fonts` (hoy la previsualización tipográfica usa la fuente del sistema).
