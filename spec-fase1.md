# Spec: Generador de Sistema de Diseño Web — Fase 1
Fecha: 13 de julio de 2026

## Overview
Una herramienta HTML de un solo archivo (sin servidor, sin login, sin red) que a partir de un logo o color, una industria y un tipo de sitio, calcula automáticamente un sistema de diseño completo — color, tipografía, espaciado, grid y componentes — y lo muestra junto en una vista resumen de 6 pestañas, listo para exportar como Variables CSS. Está pensada para que un freelance de diseño genere sistemas coherentes para sus clientes en minutos en vez de armarlos a mano.

## Usuarios objetivo
El propio freelance de diseño (no el cliente final). Hoy arma paletas, tipografías, espaciados y componentes a mano para cada cliente nuevo, lo cual es lento y propenso a inconsistencias entre sistemas. Usa esta herramienta como paso previo a construir el sitio del cliente (por ejemplo, en Elementor).

## Alcance

### La v1 SÍ hace
1. **Input inicial obligatorio**: subir un logo o ingresar un color hex manualmente, elegir industria y tipo de sitio (dropdowns) — no se puede avanzar sin esto.
2. **Cálculo automático de las 6 pestañas**: Color (con reglas duras por industria y contraste WCAG), Tipografía (escala modular + par de fuentes curado), Espaciado (grid de 8pt por densidad), Grid (breakpoints móvil/tablet/desktop), Componentes (tamaños por densidad) y Export (Variables CSS).
3. **Ajustes en vivo**: cambiar densidad (compacto/medio/generoso) y unidad de salida (rem/px) recalcula todo el sistema al instante, sin recargar.
4. **Export copiable**: botón para copiar el bloque de Variables CSS (`:root`) generado.

### La v1 NO hace
- No genera la guía Elementor paso a paso (queda para v2).
- No permite login, guardado de configuraciones ni base de datos.
- No hace llamadas de red ni usa APIs externas (ni de fuentes, ni de color).
- No permite elegir manualmente el esquema de armonía de color — se calcula automático según industria.
- No tiene radio de borde configurable de forma interactiva — usa un valor por defecto en v1.
- No tiene vista previa tipo landing page real renderizada.

## Comportamiento esperado
1. El usuario abre el archivo HTML con doble clic (no necesita servidor).
2. Ve una pantalla inicial que pide: logo (subir imagen) o un color hex manual, industria (dropdown) y tipo de sitio (dropdown). No puede continuar sin al menos un color y una industria seleccionados.
3. Si sube un logo, el sistema intenta extraer su color dominante. Si el logo no tiene un color dominante claro (por ejemplo, es blanco y negro o muy plano), se le pide ingresar un hex manualmente en su lugar.
4. Al completar los datos, aparecen las 6 pestañas con todo calculado y coherente entre sí: paleta de color con variantes claras/oscuras, escala tipográfica con el par de fuentes correspondiente, espaciado según densidad, grid de breakpoints, tamaños de componentes, y las Variables CSS listas.
5. El usuario puede cambiar densidad y unidad de salida en cualquier momento desde la vista resumen; todas las pestañas se recalculan en vivo.
6. Si un color calculado no pasa el contraste WCAG AA mínimo, el sistema ajusta automáticamente su luminosidad y muestra un aviso visual indicando que ese color fue ajustado.
7. El usuario copia el bloque de Variables CSS con un botón "copiar" al portapapeles.

## Errores y seguridad
- **Sin logo ni hex**: el formulario inicial no avanza; se muestra un mensaje pidiendo un color (logo o hex).
- **Logo sin color dominante claro**: no se bloquea al usuario sin salida — se le pide ingresar el hex manualmente para continuar.
- **Color fuera del rango de tono permitido para la industria**: se reemplaza automáticamente por el color ancla de esa industria (regla ya definida en el proyecto); el usuario ve el color final aplicado, no un mensaje técnico.
- **Contraste WCAG AA fallido**: se ajusta la luminosidad automáticamente y se muestra un aviso visual junto al color afectado.
- **Datos y privacidad**: no hay login, no hay red, no hay almacenamiento persistente — todo el estado vive en memoria del navegador mientras el archivo está abierto, y se pierde al cerrarlo (aceptado para v1, ya que no hay guardado de configuraciones en esta fase).

## Éxito
El flujo completo funciona de punta a punta con un logo real de un cliente: subir/ingresar color → elegir industria y tipo de sitio → ver las 6 pestañas calculadas y coherentes → copiar las Variables CSS — sin bugs, en menos de 1 día de desarrollo. La tipografía puede calcularse y mostrarse aunque las fuentes `.woff2` reales todavía no estén instaladas en `/fonts` (eso no bloquea el éxito de esta fase).

## V2 (opcional)
- Guía Elementor paso a paso (traducir los valores calculados en instrucciones concretas de Global Fonts, Global Colors y paddings/márgenes).
- Radio de borde configurable de forma interactiva (de cuadrado a píldora).
- Ajuste fino de paletas ancla por industria, si al aplicarlas a un cliente real algo no cierra visualmente.
- Instalación de fuentes `.woff2` reales en `/fonts` (tarea de infraestructura, no de código).
