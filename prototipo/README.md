# Prototipo v2 · interfaz mejorada construida con IA

`index.html` es una interfaz de alta fidelidad, autocontenida (HTML5 + CSS + JavaScript, sin dependencias ni conexión),
construida con IA generativa a partir de lo evaluado: el paquete de contexto de la auditoría (mapa del sitio, matrices de
tareas, heurística, recorrido cognitivo, accesibilidad y plan de mejoras) y las capturas del sistema. El equipo la revisó y
completó con las vistas **Agenda**, **Seguimiento de órdenes**, **Registro de pagos** y el **formulario de vehículo en dos pasos**,
necesarias para repetir T5, T6, T7 y T8, y reemplazó todos los datos por **datos ficticios**.

**Cómo abrirlo:** doble clic en `index.html` (o arrastrarlo al navegador).

## Qué incluye
- 11 vistas: Inicio, Mi cuenta, Clientes, Vehículos, Agenda, Órdenes de servicio (stepper de 7 etapas), Seguimiento, Evaluaciones de IA,
  Registro de pagos, Historial completo y Login (claro/oscuro).
- Botón **«Mejoras IHC»** en la cabecera: lista los 20 hallazgos y lleva a la vista donde se corrigió cada uno.
- Modo oscuro con contraste AA, diseño responsive (390 px sin desplazamiento horizontal), confirmación al salir, cierre de diálogos con Esc.

## Trazabilidad hallazgo → cambio
| Hallazgo | Cambio en el prototipo | Vista |
|---|---|---|
| F-01 | Botón primario de ancho automático en la cabecera y buscador de 40 px en la barra de filtros. | D07, D11, D15 |
| F-02 | appearance: none + un único chevron SVG; altura de 40 px. | D04, D09, D15 |
| F-03 | Estado vacío que explica qué hacer, con acciones «Ir a Agenda» y «Cargar orden». | D13 |
| F-04 | Modal con cabecera y pie fijos y desplazamiento interno; formulario de vehículo en 2 pasos. | D08, D10 |
| F-05 | Grilla simétrica de 3 columnas (1 columna en móvil). | D03 |
| F-06 | Botón con icono + texto «Limpiar filtros» junto a los filtros. | D03, D07 |
| F-07 | Logo SVG transparente y paleta oscura con contraste ≥ 4.5:1. | D02 |
| F-08 | Diálogo «¿Cerrar sesión?» con «Seguir trabajando» como opción segura. | D19 |
| F-09 | Asterisco rojo y leyenda «* obligatorio» en todos los formularios. | D08, D10, D12 |
| F-10 | Campos type="date" y type="time". | D04, D11, D17 |
| F-11 | Stepper único numerado 1–7 con «Etapa n de 7». | D14 |
| F-12 | Renombrar a «Mi cuenta», títulos iguales al menú y ayuda en campos bloqueados. | D06, D17 |
| F-13 | Columnas prioritarias + «Ver columnas técnicas», contador «Mostrando n de N», acciones en una fila y paginación. | D07, D09 |
| F-14 | Filas convertidas en tarjetas apiladas sin scroll horizontal. | D05 |
| F-15 | Insignia etiquetada «0 cierres sin conclusión». | D16 |
| F-16 | Mensaje distinto para «sin registros» y «sin coincidencias». | D16 |
| F-17 | KPI en 4 columnas con nota «De 36 clientes registrados». | D18 |
| F-18 | Lista sin duplicados y aviso «Cargando clientes y vehículos…» en el botón. | D10, D12 |
| F-19 | Escala 100 %, cabecera de 1 fila, &lt;title&gt; por vista, un &lt;h1&gt; y ortografía revisada. | D01–D20 |
| F-20 | Enlace de recuperación y botones «?» con explicación. | D01, D10, D16 |

Las capturas de cada vista están en [`evidencias/despues/`](../evidencias/despues/).
