# Roadmap: Generador de Sistema de Diseño Web
Fecha: 13 de julio de 2026

## La idea en una frase
Una herramienta HTML de un solo archivo que, a partir del logo/color y la industria de un cliente, calcula automáticamente color, tipografía, espaciado, grid y componentes, y los muestra juntos en una vista resumen — para que tú (freelance de diseño) generes sistemas de diseño coherentes en minutos en vez de a mano.

## La acción core
Ver las 6 pestañas juntas en la vista resumen: cargar un logo/color + industria + tipo de sitio, y que el sistema completo (Color, Tipografía, Espaciado, Grid, Componentes, Export) aparezca calculado y coherente en un solo lugar. Todo lo demás — la extracción de color, las reglas por industria, las escalas — existe para alimentar esa vista.

## Fase 1 — Lanzamiento
La validación que definiste es "que funcione end-to-end con un logo real sin bugs". Eso significa que, a diferencia de un lanzamiento típico de 3-4 features, aquí la Fase 1 necesariamente incluye el pipeline completo — es lo que el propio documento del proyecto ya definió como orden de construcción. La única pieza que se recorta de esta fase es la guía Elementor (ver Fase 2), porque no es necesaria para "ver las 6 pestañas juntas".

| # | Feature | Por qué va primero | Depende de |
|---|---------|--------------------|------------|
| 1 | Armazón: estado central + estructura de las 6 pestañas + `render()` | Sin esto no hay dónde mostrar nada; todo lo demás se engancha aquí | — |
| 2 | Color: extracción de logo/hex + reglas duras por industria + contraste WCAG | Es el input que condiciona visualmente todo el resto del sistema | #1 |
| 3 | Tipografía: escala modular + pares de fuentes curados | Sistema independiente de color, mecánico una vez fijada la base de 16px | #1 |
| 4 | Espaciado + Grid | Ambos son tablas de lookup (densidad y breakpoints), mismo esfuerzo bajo, van juntas | #1 |
| 5 | Componentes: alto de botón, radio, área táctil | También lookup por densidad, bajo esfuerzo, completa las 6 pestañas | #1 |
| 6 | Vista resumen + Export de Variables CSS (`:root`) | Es la acción core: junta las 6 pestañas y entrega el primer output copiable | #2, #3, #4, #5 |

Nota: la guía Elementor paso a paso (parte de Export) queda fuera de esta fase a propósito — el documento del proyecto ya la señala como primer candidato a recortar, y no es necesaria para cumplir tu criterio de validación.

## Fase 2 — Mejora
Lo que se gana una vez que el pipeline completo ya funciona y lo probaste con un cliente real:

1. **Guía Elementor paso a paso** — traducir los valores ya calculados (Global Fonts, Global Colors, paddings/márgenes) en instrucciones concretas. Se deja para después porque es más trabajo manual de "traducción" que cálculo, y no bloquea que veas las 6 pestañas.
2. **Ajuste de paletas ancla por industria** — si al aplicar una paleta a un cliente real algo no cierra visualmente, se afina el color ancla o el rango de tono de esa industria puntual (riesgo ya identificado en el proyecto: son punto de partida, no verdad absoluta).
3. **Radio de borde configurable por el usuario** — en Fase 1 los componentes usan un radio por defecto; aquí se agrega el control interactivo para que vos elijas de cuadrado a píldora.
4. **Fuentes reales `.woff2` en `/fonts`** — no es código, es la tarea de infraestructura pendiente (bajar de Google Fonts, licencia OFL) para que la tipografía se vea con la fuente final y no solo calculada.

## Backlog
Ideas que no se pierden, pero que no bloquean el lanzamiento — y en algunos casos, son vanidad disfrazada de feature:

- **Selector de armonía de color más fino / manual** — el sistema ya calcula automáticamente con reglas duras por industria; dar control manual adicional es una mejora de UX, no algo que la acción core necesite.
- **Guardado de configuraciones (login, base de datos)** — explícitamente fuera de alcance del proyecto (sin login, sin DB, sin red).
- **Vista previa en vivo tipo landing page real** renderizada con el sistema generado — suena impresionante pero es alto esfuerzo y no acerca a ver las 6 pestañas resumidas; es candidato clásico de "feature de vanidad" hasta que el core esté probado.
- **Más de 7 pares de fuentes o carga dinámica desde la API de Google Fonts** — el proyecto fija la lista curada a propósito para evitar llamadas de red; ampliarla depende de que el core ya esté validado.
- **Dark mode toggle en la vista resumen** — cosmético, no afecta si el sistema calculado es correcto.

## Siguiente paso
Convertir la Fase 1 en spec con `/crear-specs`, usando este roadmap como contexto.
