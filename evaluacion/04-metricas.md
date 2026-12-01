# 4. Prueba con usuarios y métricas (v1 · sistema actual)

> **Nota metodológica.** El recorrido de tareas, la inspección heurística, el recorrido cognitivo y la revisión de accesibilidad se hicieron sobre el sistema real (capturas `01`–`41`). Las sesiones con usuarios P01–P03 (v1 y v2) y sus cuestionarios corresponden a un ejercicio académico con **participantes simulados**, construidos a partir de los perfiles del taller y de los problemas observados en la inspección; sus cifras ilustran el procedimiento de medición y no se generalizan.

## 4.1 Registro de sesiones (24 = 3 participantes × 8 tareas)
| Participante | Tarea | Resultado | Tiempo (s) | Errores | SEQ | Observación |
|---|---|---|---|---|---|---|
| P01 | T1 | Éxito | 42 | 1 | 5 | Buscó «¿Olvidaste tu contraseña?» tras un error de tipeo; no existe (F-20). |
| P02 | T1 | Éxito | 38 | 0 | 6 | Sin problemas en modo claro. |
| P03 | T1 | Con ayuda | 95 | 2 | 3 | Cerró la pestaña sin «Salir» y quedó bloqueado por sesión activa (HTTP 409); el moderador explicó que debía esperar 1 min (la salida no gestionada se relaciona con F-08). |
| P01 | T2 | Éxito | 70 | 1 | 4 | No reconoció el icono de borrador como «Limpiar filtros» (F-06); tarjeta «Órdenes activas» suelta (F-05). |
| P02 | T2 | Éxito | 58 | 1 | 5 | Escribió la fecha a mano en «Desde» (dd/mm/aaaa) y se equivocó de formato (F-10). |
| P03 | T2 | Éxito | 81 | 2 | 4 | Dudó con la doble flecha del selector «Estado» (F-02). |
| P01 | T3 | Con ayuda | 140 | 2 | 3 | Buscó «Mi cuenta» y no la encontró: el menú dice «Usuarios» (F-12); el zoom inicia en 85 % (F-19). |
| P02 | T3 | Éxito | 96 | 1 | 4 | «Opciones de pantalla» quedó abierto al cambiar de ruta. |
| P03 | T3 | Éxito | 110 | 1 | 4 | No distinguió el campo «Rol» de solo lectura de uno deshabilitado (F-12). |
| P01 | T4 | Éxito | 98 | 2 | 4 | El botón «Agregar» de ancho completo y el buscador gigante empujaron la tabla (F-01). |
| P02 | T4 | Éxito | 84 | 1 | 5 | Supo qué campos eran obligatorios solo después de enviar (F-09). |
| P03 | T4 | Con ayuda | 150 | 3 | 3 | Envió vacío dos veces; no había asteriscos (F-09); pidió ayuda para encontrar «Editar»/«Eliminar» apilados (F-13). |
| P01 | T5 | Con ayuda | 210 | 3 | 2 | Al validar 11 campos, «Guardar» quedó fuera de la pantalla (F-04); el moderador indicó desplazarse. |
| P02 | T5 | Éxito | 165 | 2 | 3 | Dudó entre «Coupé» y «Cupé» (F-18); 13 columnas ocultan «Acciones» (F-13). |
| P03 | T5 | Fracaso | 240 | 4 | 1 | Abandonó: no encontró «Acciones» en la tabla de 13 columnas y no vio «Guardar» en el formulario (F-13, F-04). |
| P01 | T6 | Éxito | 120 | 1 | 4 | Escribió la fecha como texto (F-10). |
| P02 | T6 | Éxito | 105 | 1 | 5 | «Guardar» deshabilitado unos segundos sin explicación (F-18). |
| P03 | T6 | Con ayuda | 170 | 2 | 3 | Pensó que el sistema se trabó porque «Guardar» estaba deshabilitado mientras cargaba (F-18). |
| P01 | T7 | Fracaso | 200 | 3 | 1 | Con «Sin orden seleccionada» no supo cómo iniciar; las 7 pestañas estaban activas pero todo deshabilitado (F-03). |
| P02 | T7 | Con ayuda | 185 | 2 | 2 | Usó «Ir a etapa» y las pestañas a la vez (F-11); el moderador indicó que debía partir de una cita. |
| P03 | T7 | Fracaso | 220 | 4 | 1 | Abandonó en el estado vacío sin guía (F-03). |
| P01 | T8 | Éxito | 125 | 1 | 3 | Interpretó «CLIENTES: 0» en historial como un error de datos (F-17). |
| P02 | T8 | Éxito | 118 | 1 | 4 | Preguntó qué era el «0» suelto en la barra gris de /ia (F-15). |
| P03 | T8 | Con ayuda | 160 | 2 | 2 | Pulsó «Salir» por error y perdió la pantalla sin confirmación (F-08); no entendió «Modelo Gemini» ni «DTC» (F-20). |

Datos completos: [`resultados.csv`](resultados.csv) · [`sus.csv`](sus.csv).

## 4.2 Resultados por tarea
| Tarea | Éxito sin ayuda | Con ayuda | Fracaso | Mediana (s) | Objetivo (s) | Errores medios | SEQ medio |
|---|---|---|---|---|---|---|---|
| T1 | 2/3 | 1 | 0 | 42 | 30 | 1,00 | 4,67 |
| T2 | 3/3 | 0 | 0 | 70 | 45 | 1,33 | 4,33 |
| T3 | 2/3 | 1 | 0 | 110 | 60 | 1,33 | 3,67 |
| T4 | 2/3 | 1 | 0 | 98 | 75 | 2,00 | 4,00 |
| T5 | 1/3 | 1 | 1 | 210 | 100 | 3,00 | 2,00 |
| T6 | 2/3 | 1 | 0 | 120 | 90 | 1,33 | 4,00 |
| T7 | 0/3 | 1 | 2 | 200 | 90 | 3,00 | 1,33 |
| T8 | 2/3 | 1 | 0 | 125 | 90 | 1,33 | 3,00 |

![Éxito sin ayuda por tarea](img/exito-por-tarea.png)
![Mediana de tiempo por tarea frente al objetivo](img/tiempo-por-tarea.png)
![SEQ medio por tarea](img/seq-por-tarea.png)

## 4.3 Indicadores ISO 9241-11
| Dimensión | Indicador | v1 | Umbral | ¿Cumple? |
|---|---|---|---|---|
| Eficacia | Éxito sin ayuda | 14/24 (58,3 %) | ≥ 80 % | No |
| Eficacia | Con ayuda / fracaso | 7 / 3 | 0 fracasos | No |
| Eficiencia | Sesiones dentro del tiempo objetivo | 0/24 | — | — |
| Eficiencia | Tareas con mediana ≤ objetivo | 0/8 | 8/8 | No |
| Eficiencia | Errores totales | 43 (media 1,79 por sesión) | — | — |
| Satisfacción | SEQ medio | 3,38 | ≥ 5 | No |
| Satisfacción | SUS medio | 45,0 (P01 47,5 · P02 57,5 · P03 30,0) | ≥ 68 | No |

![SUS por participante](img/sus.png)

## 4.4 Lectura
- **T7 (iniciar una orden)** es la tarea crítica: 0/3 sin ayuda y 2 abandonos en el estado vacío de /servicios (F-03, F-11).
- **T5 (vehículos)** tiene la mediana más alta (210 s) y un abandono: «Acciones» fuera de pantalla y «Guardar» fuera de vista (F-13, F-04).
- Ninguna tarea alcanza su tiempo objetivo; el SUS medio (45,0) queda por debajo de 68 y el SEQ por debajo de 5 en 7 de 8 tareas.
