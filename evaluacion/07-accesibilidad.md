# 7. Accesibilidad (WCAG 2.1 AA) y diseño responsive

## 7.1 Lista de verificación
| Criterio | Nombre | v1 | Evidencia v1 | v2 | Evidencia v2 |
|---|---|---|---|---|---|
| 1.1.1 | Contenido no textual (A) | Cumple | Logo con texto alternativo en login. | Cumple | SVG con aria-label; iconos decorativos con aria-hidden. |
| 1.3.1 | Información y relaciones (A) | Incumple | Solo /inicio usa &lt;h1&gt;; saltos de encabezado (F-19). | Cumple | Un &lt;h1&gt; por vista; etiquetas &lt;label for&gt;. |
| 1.4.1 | Uso del color (A) | Cumple | Estados con texto. | Cumple | Insignias con texto; errores con mensaje. |
| 1.4.3 | Contraste mínimo (AA) | Incumple | «Instalar aplicación» en modo oscuro (F-07). | Cumple | Medido: de 6,5:1 a 17,9:1 en claro y de 5,2:1 a 15,7:1 en oscuro (texto y botones). |
| 1.4.4 | Cambio de tamaño del texto (AA) | Incumple | Escala inicial al 85 % (F-19). | Cumple | Texto base de 16 px al 100 %. |
| 1.4.10 | Reflujo (AA) | Incumple | Recorte de tabla a 390 px (F-14). | Parcial | 0 px de desborde en Inicio; Vehículos y Pagos con desplazamiento interno. |
| 2.4.2 | Página titulada (A) | Incumple | &lt;title&gt; fijo en todas las rutas. | Cumple | &lt;title&gt; «Vista · Sistema» en 11 vistas. |
| 2.4.6 | Encabezados y etiquetas (AA) | Parcial | «Usuarios» vs «Mi cuenta» (F-12). | Cumple | Títulos iguales al menú. |
| 2.4.7 | Foco visible (AA) | No evaluado | Sin evidencia de teclado en la auditoría. | Cumple | Anillo de foco de 3 px en todos los controles. |
| 3.3.1 | Identificación de errores (A) | Cumple | Mensajes por campo (21, 28). | Cumple | Mensajes junto al campo y aria-invalid. |
| 3.3.2 | Etiquetas o instrucciones (A) | Incumple | Obligatorios sin indicar (F-09). | Cumple | Asterisco + leyenda. |
| 3.3.3 | Sugerencia ante errores (AA) | Parcial | No orienta en estado vacío (F-03). | Cumple | Formato de placa y rango de hora sugeridos. |
| 4.1.2 | Nombre, función, valor (A) | Parcial | «Rol» readonly sin explicación (F-12). | Cumple | Diálogos con role=dialog y aria-modal. |

Resumen v1: 6 incumplidos, 3 parciales y 1 sin evidencia.
Resumen v2: 12 de 13 cumplidos y 1 parcial (reflujo en Vehículos y Pagos).

## 7.2 Responsive y legibilidad
| Dimensión | Sistema actual (v1) | Capturas v1 | Prototipo (v2) | Capturas v2 |
|---|---|---|---|---|
| Escala y tipografía | Zoom inicial 85 % | 10 | Texto base 16 px, escala 100 % | D03 |
| Contraste modo oscuro | Logo JPG con fondo blanco; «Instalar aplicación» con bajo contraste | 04 | Logo SVG; contraste ≥ 4.5:1 medido | D02 |
| Jerarquía y títulos | &lt;title&gt; fijo; solo /inicio usa &lt;h1&gt; | 07, 19, 37 | &lt;title&gt; por vista y un &lt;h1&gt; en 11 vistas | D01–D20 |
| Etiquetado y ayuda | Borrador sin texto; «0» sin etiqueta; sin asteriscos ni tooltips | 07, 20, 37 | Botones con texto, insignias etiquetadas, asteriscos y «?» | D03, D10, D16 |
| Móvil 390 × 844 | Recorta «Celular» y oculta «Dirección» | 14 | Tarjetas apiladas; 0 px de desborde horizontal | D05 |
| Escritorio 1280 × 800 | Cabecera en 2 filas; buscadores de 133 px; «Acciones» oculta | 07, 19, 23 | Cabecera en 1 fila; buscador de 40 px; columnas técnicas opcionales | D07, D09 |

## 7.3 Cómo se midió la v2
Script de Playwright sobre `prototipo/index.html` (Chromium 1280 × 800 y 390 × 844): número de `<h1>` y `<title>` por vista,
`appearance` de cada `<select>`, alto de los campos (40 px), ancho del botón primario (≤ 156 px en listados), tipo de los
campos de fecha y desborde horizontal (`scrollWidth − innerWidth = 0`). Contraste calculado con la fórmula de luminancia
relativa de WCAG sobre los colores del tema claro y oscuro.
