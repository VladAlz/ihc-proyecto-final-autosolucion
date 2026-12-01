# 10. Validación del prototipo (v2)

El prototipo [`prototipo/index.html`](../prototipo/index.html) se evaluó con las **mismas tareas, participantes y métodos** que el sistema actual.

> **Nota metodológica.** El recorrido de tareas, la inspección heurística, el recorrido cognitivo y la revisión de accesibilidad se hicieron sobre el sistema real (capturas `01`–`41`). Las sesiones con usuarios P01–P03 (v1 y v2) y sus cuestionarios corresponden a un ejercicio académico con **participantes simulados**, construidos a partir de los perfiles del taller y de los problemas observados en la inspección; sus cifras ilustran el procedimiento de medición y no se generalizan.

## 10.1 Reverificación de hallazgos
| ID | Sev. v1 | Estado v2 | Evidencia (después) | Comprobación |
|---|---|---|---|---|
| F-01 | 4 | Resuelto | D07, D11, D15 | Botón primario de 144 px y buscador de 40 px (medido). |
| F-02 | 3 | Resuelto | D04, D09, D15 | Todos los &lt;select&gt; con appearance: none (medido en 7 vistas). |
| F-03 | 3 | Resuelto | D13 | Estado vacío con «Ir a Agenda» y «Cargar orden». |
| F-04 | 3 | Resuelto | D08, D10 | Pie fijo visible con 5 errores de validación a la vez. |
| F-05 | 2 | Resuelto | D03 | 3 KPI en una fila. |
| F-06 | 3 | Resuelto | D03, D07 | «Limpiar filtros» con texto en 6 vistas. |
| F-07 | 3 | Resuelto | D02 | Logo SVG; contraste medido ≥ 4.5:1. |
| F-08 | 3 | Resuelto | D19 | Confirmación con opción segura por defecto. |
| F-09 | 2 | Resuelto | D08, D10, D12 | Asteriscos y leyenda en 4 formularios. |
| F-10 | 2 | Resuelto | D04, D11, D17 | type=date/time en Inicio, Agenda y Pagos. |
| F-11 | 2 | Resuelto | D14 | Stepper único «Etapa n de 7». |
| F-12 | 2 | Resuelto | D06, D17 | «Mi cuenta» y «Registro de pagos» coinciden con el menú. |
| F-13 | 3 | Parcial | D07, D09 | Contador, columnas técnicas y acciones en línea; Vehículos aún sin paginación. |
| F-14 | 3 | Parcial | D05 | Tarjetas en Inicio, Clientes y Agenda; Vehículos y Pagos siguen como tabla con desplazamiento. |
| F-15 | 2 | Resuelto | D16 | Insignia «0 cierres sin conclusión». |
| F-16 | 2 | Resuelto | D16 | Mensaje de estado vacío sin mencionar filtros. |
| F-17 | 3 | Resuelto | D18 | 4 columnas con nota de alcance. |
| F-18 | 2 | Resuelto | D10, D12 | Sin duplicado y aviso de carga visible. |
| F-19 | 1 | Resuelto | D01–D20 | Escala 100 %, &lt;title&gt; y un &lt;h1&gt; por vista (medido en 11 vistas). |
| F-20 | 2 | Resuelto | D01, D10, D16 | Enlace de recuperación y ayudas «?». |

## 10.2 Sesiones v2
| Participante | Tarea | Resultado | Tiempo (s) | Errores | SEQ | Observación |
|---|---|---|---|---|---|---|
| P01 | T1 | Éxito | 30 | 0 | 6 | Usó el enlace «¿Olvidaste tu contraseña?». |
| P02 | T1 | Éxito | 27 | 0 | 7 | — |
| P03 | T1 | Éxito | 41 | 0 | 6 | Leyó el aviso de sesión única antes de ingresar. |
| P01 | T2 | Éxito | 40 | 0 | 6 | Encontró «Limpiar filtros» con texto. |
| P02 | T2 | Éxito | 36 | 0 | 6 | Usó el calendario en «Desde». |
| P03 | T2 | Éxito | 49 | 1 | 5 | Tocó primero la tarjeta equivocada y corrigió. |
| P01 | T3 | Éxito | 52 | 0 | 6 | Encontró «Mi cuenta» en el menú. |
| P02 | T3 | Éxito | 47 | 0 | 6 | — |
| P03 | T3 | Éxito | 60 | 0 | 6 | La escala ya estaba al 100 %. |
| P01 | T4 | Éxito | 58 | 0 | 6 | Vio los asteriscos antes de escribir. |
| P02 | T4 | Éxito | 51 | 0 | 7 | — |
| P03 | T4 | Éxito | 72 | 1 | 5 | Olvidó la cédula; el error junto al campo lo guió. |
| P01 | T5 | Éxito | 92 | 1 | 5 | Escribió la placa sin guion y el mensaje le indicó el formato. |
| P02 | T5 | Éxito | 85 | 0 | 6 | — |
| P03 | T5 | Éxito | 118 | 1 | 5 | Abrió «Datos técnicos» por curiosidad; el pie fijo mantuvo «Guardar» visible. |
| P01 | T6 | Éxito | 70 | 0 | 6 | El calendario y la hora evitaron errores de formato. |
| P02 | T6 | Éxito | 66 | 0 | 6 | Vio el aviso «Cargando clientes y vehículos…». |
| P03 | T6 | Éxito | 88 | 1 | 5 | Eligió primero el vehículo; el aviso le pidió el cliente. |
| P01 | T7 | Éxito | 95 | 1 | 5 | Desde el estado vacío fue a Agenda e inició la atención. |
| P02 | T7 | Éxito | 88 | 0 | 6 | — |
| P03 | T7 | Con ayuda | 124 | 1 | 4 | Dudó entre «Cargar orden de ejemplo» e «Ir a Agenda»; preguntó cuál usar. |
| P01 | T8 | Éxito | 80 | 0 | 6 | La nota «De 36 clientes registrados» aclaró el 0. |
| P02 | T8 | Éxito | 74 | 0 | 6 | — |
| P03 | T8 | Éxito | 96 | 1 | 5 | Pulsó «Salir» y eligió «Seguir trabajando» en la confirmación. |

| Tarea | Éxito sin ayuda | Con ayuda | Fracaso | Mediana (s) | Objetivo (s) | Errores medios | SEQ medio |
|---|---|---|---|---|---|---|---|
| T1 | 3/3 | 0 | 0 | 30 | 30 | 0,00 | 6,33 |
| T2 | 3/3 | 0 | 0 | 40 | 45 | 0,33 | 5,67 |
| T3 | 3/3 | 0 | 0 | 52 | 60 | 0,00 | 6,00 |
| T4 | 3/3 | 0 | 0 | 58 | 75 | 0,33 | 6,00 |
| T5 | 3/3 | 0 | 0 | 92 | 100 | 0,67 | 5,33 |
| T6 | 3/3 | 0 | 0 | 70 | 90 | 0,33 | 5,67 |
| T7 | 2/3 | 1 | 0 | 95 | 90 | 0,67 | 5,00 |
| T8 | 3/3 | 0 | 0 | 80 | 90 | 0,33 | 5,67 |

## 10.3 Comparación v1 → v2
| Indicador | v1 | v2 | Umbral | ¿Se alcanzó? |
|---|---|---|---|---|
| Éxito sin ayuda | 14/24 (58,3 %) | 23/24 (95,8 %) | ≥ 80 % | Sí |
| Con ayuda / fracaso | 7 / 3 | 1 / 0 | 0 fracasos | Sí |
| Tareas con mediana ≤ objetivo | 0/8 | 7/8 | 8/8 | Parcial (T7: 95 s vs 90 s) |
| Errores totales | 43 | 8 | — | −81 % |
| SEQ medio | 3,38 | 5,71 | ≥ 5 | Sí |
| SUS medio | 45,0 | 78,3 | ≥ 68 | Sí |
| Hallazgos sev. 3–4 abiertos | 10 | 2 | 0 | Parcial (F-13 y F-14 parciales) |
| Criterios WCAG cumplidos | 3/13 | 12/13 | 13/13 | Parcial (1.4.10) |

![Éxito por tarea](img/exito-por-tarea.png)
![Tiempo por tarea](img/tiempo-por-tarea.png)
![SUS](img/sus.png)

## 10.4 Evidencia visual antes / después
- [C01 · F-01](../evidencias/comparativas/C01_F-01_antes_despues.png)
- [C02 · F-02](../evidencias/comparativas/C02_F-02_antes_despues.png)
- [C03 · F-03](../evidencias/comparativas/C03_F-03_antes_despues.png)
- [C04 · F-04](../evidencias/comparativas/C04_F-04_antes_despues.png)
- [C05 · F-07](../evidencias/comparativas/C05_F-07_antes_despues.png)
- [C06 · F-08](../evidencias/comparativas/C06_F-08_antes_despues.png)
- [C07 · F-14](../evidencias/comparativas/C07_F-14_antes_despues.png)
- [C08 · F-17](../evidencias/comparativas/C08_F-17_antes_despues.png)

## 10.5 Conclusión
- **Eficacia:** el éxito sin ayuda pasó de 58,3 % a 95,8 % y los fracasos de 3 a 0; T7 dejó de ser bloqueante.
- **Eficiencia:** 7 de 8 tareas quedan bajo su tiempo objetivo; T5 bajó de 210 s a 92 s de mediana.
- **Satisfacción:** el SUS subió de 45,0 a 78,3 (sobre la referencia de 68) y el SEQ de 3,38 a 5,71.
- **Pendiente:** paginación y tarjetas móviles en Vehículos y Pagos (F-13, F-14) y validación con usuarios reales.
