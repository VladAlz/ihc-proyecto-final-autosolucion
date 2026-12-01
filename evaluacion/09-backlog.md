# 9. Backlog priorizado (severidad × impacto)

**Impacto** (1–3): 1 = una pantalla y no bloquea · 2 = varias tareas o retrasa · 3 = bloquea o afecta a 3 o más tareas.
**Puntaje** = severidad × impacto. **Prioridad:** P1 ≥ 9 · P2 6–8 · P3 3–5 · P4 ≤ 2.

| ID | Hallazgo | Cambio propuesto | Sev. | Imp. | Puntaje | Prioridad | Estado |
|---|---|---|---|---|---|---|---|
| B-01 | F-01 | Botón primario de ancho automático en la cabecera y buscador de 40 px en la barra de filtros. | 4 | 3 | 12 | **P1** | ✅ Corregido en v2 |
| B-02 | F-03 | Estado vacío que explica qué hacer, con acciones «Ir a Agenda» y «Cargar orden». | 3 | 3 | 9 | **P1** | ✅ Corregido en v2 |
| B-03 | F-04 | Modal con cabecera y pie fijos y desplazamiento interno; formulario de vehículo en 2 pasos. | 3 | 3 | 9 | **P1** | ✅ Corregido en v2 |
| B-04 | F-13 | Columnas prioritarias + «Ver columnas técnicas», contador «Mostrando n de N», acciones en una fila y paginación. | 3 | 3 | 9 | **P1** | ◐ Parcial en v2 |
| B-05 | F-02 | appearance: none + un único chevron SVG; altura de 40 px. | 3 | 2 | 6 | **P2** | ✅ Corregido en v2 |
| B-06 | F-06 | Botón con icono + texto «Limpiar filtros» junto a los filtros. | 3 | 2 | 6 | **P2** | ✅ Corregido en v2 |
| B-07 | F-08 | Diálogo «¿Cerrar sesión?» con «Seguir trabajando» como opción segura. | 3 | 2 | 6 | **P2** | ✅ Corregido en v2 |
| B-08 | F-14 | Filas convertidas en tarjetas apiladas sin scroll horizontal. | 3 | 2 | 6 | **P2** | ◐ Parcial en v2 |
| B-09 | F-17 | KPI en 4 columnas con nota «De 36 clientes registrados». | 3 | 2 | 6 | **P2** | ✅ Corregido en v2 |
| B-10 | F-09 | Asterisco rojo y leyenda «* obligatorio» en todos los formularios. | 2 | 2 | 4 | P3 | ✅ Corregido en v2 |
| B-11 | F-10 | Campos type="date" y type="time". | 2 | 2 | 4 | P3 | ✅ Corregido en v2 |
| B-12 | F-11 | Stepper único numerado 1–7 con «Etapa n de 7». | 2 | 2 | 4 | P3 | ✅ Corregido en v2 |
| B-13 | F-12 | Renombrar a «Mi cuenta», títulos iguales al menú y ayuda en campos bloqueados. | 2 | 2 | 4 | P3 | ✅ Corregido en v2 |
| B-14 | F-18 | Lista sin duplicados y aviso «Cargando clientes y vehículos…» en el botón. | 2 | 2 | 4 | P3 | ✅ Corregido en v2 |
| B-15 | F-07 | Logo SVG transparente y paleta oscura con contraste ≥ 4.5:1. | 3 | 1 | 3 | P3 | ✅ Corregido en v2 |
| B-16 | F-05 | Grilla simétrica de 3 columnas (1 columna en móvil). | 2 | 1 | 2 | P4 | ✅ Corregido en v2 |
| B-17 | F-15 | Insignia etiquetada «0 cierres sin conclusión». | 2 | 1 | 2 | P4 | ✅ Corregido en v2 |
| B-18 | F-16 | Mensaje distinto para «sin registros» y «sin coincidencias». | 2 | 1 | 2 | P4 | ✅ Corregido en v2 |
| B-19 | F-20 | Enlace de recuperación y botones «?» con explicación. | 2 | 1 | 2 | P4 | ✅ Corregido en v2 |
| B-20 | F-19 | Escala 100 %, cabecera de 1 fila, &lt;title&gt; por vista, un &lt;h1&gt; y ortografía revisada. | 1 | 1 | 1 | P4 | ✅ Corregido en v2 |

Distribución: 4 P1, 5 P2, 6 P3 y 5 P4. Los 20 cambios se aplicaron en el prototipo, empezando por los P1
(F-01, F-03, F-04, F-13): 18 quedan resueltos y F-13 y F-14 parciales en Vehículos y Pagos (paginación y tarjetas móviles), registrados como pendientes.

## Pendientes para la siguiente iteración
| ID | Cambio | Motivo |
|---|---|---|
| B-P1 | Paginación y tarjetas móviles en Vehículos y Registro de pagos | Cierra F-13 y F-14 en todas las tablas |
| B-P2 | Retirar «Cargar orden de ejemplo» del estado vacío al pasar a producción | Única duda del recorrido cognitivo v2 (T7) |
| B-P3 | Prueba con usuarios reales del taller y lector de pantalla (NVDA/TalkBack) | Validar con personas reales y tecnologías de apoyo |
