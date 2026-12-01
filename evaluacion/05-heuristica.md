# 5. Evaluación heurística (Nielsen)

Escala de severidad: 0 no es problema · 1 estético · 2 menor · 3 mayor · 4 crítico. Cumplimiento por heurística de 1 a 5.

## 5.1 Resumen por heurística (v1)
| Código | Heurística | Cumplimiento v1 | Hallazgos | Fortalezas |
|---|---|---|---|---|
| H1 | Visibilidad del estado del sistema | 3,0/5 | F-03, F-15, F-16, F-17 | Mensajes 401/409 claros; avisos de carga breves. |
| H2 | Correspondencia con el mundo real | 3,5/5 | F-12, F-17 | Flujo de 7 etapas fiel al taller. |
| H3 | Control y libertad del usuario | 2,5/5 | F-04, F-08, F-20 | «Cancelar» en modales y «Anterior» en etapas. |
| H4 | Consistencia y estándares | 2,0/5 | F-01, F-02, F-06, F-10, F-12, F-18, F-19 | Paleta azul institucional uniforme. |
| H5 | Prevención de errores | 2,5/5 | F-04, F-08, F-09, F-10, F-18 | Validación por campo. |
| H6 | Reconocimiento antes que recuerdo | 2,5/5 | F-06, F-09, F-11, F-15 | Placeholders útiles y listas de sugerencias. |
| H7 | Flexibilidad y eficiencia de uso | 2,5/5 | F-13, F-19 | Búsqueda en vivo. |
| H8 | Diseño estético y minimalista | 2,0/5 | F-01, F-02, F-05, F-07, F-11, F-13, F-15, F-17 | Tipografía limpia en modo claro. |
| H9 | Reconocer, diagnosticar y recuperarse de errores | 3,5/5 | F-03, F-16 | Mensajes de validación específicos en español. |
| H10 | Ayuda y documentación | 2,0/5 | F-03, F-20 | — |

## 5.2 Catálogo de hallazgos
| ID | Severidad | Heurística(s) | Pantallas | Problema | Capturas | Recomendación |
|---|---|---|---|---|---|---|
| F-01 | 4 | H8, H4 | /clientes, /vehiculos, /citas, /seguimiento, /historial | Botón «Agregar»/«Actualizar» estirado al 100 % (~805 px) y buscador de ~133 px de alto que empujan las tablas bajo el pliegue. | 18, 19, 22, 23, 36, 40 | Botón primario de ancho automático en la cabecera y buscador de 40 px en la barra de filtros. |
| F-02 | 3 | H4, H8 | Todas las vistas con selectores | Doble flecha superpuesta (nativa + personalizada) que además estira cada selector. | 09, 23, 29, 36, 37, 39 | appearance: none + un único chevron SVG; altura de 40 px. |
| F-03 | 3 | H1, H9, H10 | /servicios | Con «Sin orden seleccionada» no hay guía ni enlace a Agenda, mientras las 7 pestañas siguen activas con campos deshabilitados. | 29–35 | Estado vacío que explica qué hacer, con acciones «Ir a Agenda» y «Cargar orden». |
| F-04 | 3 | H3, H5 | /vehiculos, /citas (modales) | Modales largos sin cabecera/pie fijos: al validar, «Guardar» y «Cancelar» salen de la pantalla. | 25, 28 | Modal con cabecera y pie fijos y desplazamiento interno; formulario de vehículo en 2 pasos. |
| F-05 | 2 | H8 | /inicio | Grilla de 2 columnas para 3 KPI: «Órdenes activas» queda huérfana. | 07–09 | Grilla simétrica de 3 columnas (1 columna en móvil). |
| F-06 | 3 | H6, H4 | /inicio, /clientes, /vehiculos, /citas | «Limpiar filtros» es solo un icono de borrador, sin texto y aislado en su propia fila. | 07, 19, 23, 26 | Botón con icono + texto «Limpiar filtros» junto a los filtros. |
| F-07 | 3 | H8, WCAG 1.4.3 | /login (modo oscuro) | Logo JPG con recuadro blanco sobre fondo oscuro e «Instalar aplicación» con bajo contraste. | 04 | Logo SVG transparente y paleta oscura con contraste ≥ 4.5:1. |
| F-08 | 3 | H3, H5 | Cabecera global (Salir) | «Salir» cierra la sesión al instante, sin confirmación; arriesga pérdida de datos y bloqueo 409. | 41 | Diálogo «¿Cerrar sesión?» con «Seguir trabajando» como opción segura. |
| F-09 | 2 | H5, H6 | /login, /clientes, /vehiculos, /citas | Los campos obligatorios no se indican antes de enviar. | 01, 20, 24 | Asterisco rojo y leyenda «* obligatorio» en todos los formularios. |
| F-10 | 2 | H5, H4 | /inicio, /citas, /ia, /reportes | Fechas como texto «dd/mm/aaaa» en lugar de selector de calendario. | 09, 26, 37, 39 | Campos type="date" y type="time". |
| F-11 | 2 | H6, H8 | /servicios | El selector «Ir a etapa» duplica las 7 pestañas y no muestra progreso. | 29–35 | Stepper único numerado 1–7 con «Etapa n de 7». |
| F-12 | 2 | H2, H4 | /usuarios, /reportes | El menú dice «Usuarios» pero la vista es «Mi cuenta»; /reportes se titula «Sistema mecánico»; «Rol» readonly parece deshabilitado. | 16, 17, 38 | Renombrar a «Mi cuenta», títulos iguales al menú y ayuda en campos bloqueados. |
| F-13 | 3 | H7, H8 | /inicio, /clientes, /vehiculos | Tabla de 13 columnas oculta «Acciones»; sin paginación ni contador; «Editar/Eliminar» apilados. | 07, 19, 23 | Columnas prioritarias + «Ver columnas técnicas», contador «Mostrando n de N», acciones en una fila y paginación. |
| F-14 | 3 | Responsive, WCAG 1.4.10 | /inicio (390 × 844) | En móvil la tabla recorta «Celular» y oculta «Dirección» sin aviso de desplazamiento. | 14 | Filas convertidas en tarjetas apiladas sin scroll horizontal. |
| F-15 | 2 | H1, H8 | /ia | Barra gris de ancho completo con un «0» sin etiqueta. | 37 | Insignia etiquetada «0 cierres sin conclusión». |
| F-16 | 2 | H9, H1 | /ia | Los estados vacíos dicen «con esos filtros» aunque no hay filtros activos. | 37 | Mensaje distinto para «sin registros» y «sin coincidencias». |
| F-17 | 3 | H1, H2 | /historial-completo | 4 KPI apilados que muestran «Clientes: 0» y «Vehículos: 0» frente a 36 y 38 reales, sin explicar que cuentan solo expedientes cerrados. | 40 | KPI en 4 columnas con nota «De 36 clientes registrados». |
| F-18 | 2 | H4, H5 | /vehiculos, /citas | Opción duplicada «Coupé»/«Cupé»; «Guardar» deshabilitado sin aviso mientras carga. | 24, 27 | Lista sin duplicados y aviso «Cargando clientes y vehículos…» en el botón. |
| F-19 | 1 | H4, WCAG 2.4.2 | Global | Zoom inicial de 85 %, cabecera partida en 2 filas, &lt;title&gt; fijo, saltos de encabezado y faltas de tilde. | 07, 10, 28, 35, 36 | Escala 100 %, cabecera de 1 fila, &lt;title&gt; por vista, un &lt;h1&gt; y ortografía revisada. |
| F-20 | 2 | H3, H10 | /login, /ia, /vehiculos | Sin «¿Olvidaste tu contraseña?» y sin ayuda para términos técnicos (Modelo Gemini, DTC, Asegurado/Particular). | 01, 24, 37 | Enlace de recuperación y botones «?» con explicación. |

**Distribución:** 1 crítico, 9 mayores, 9 menores y 1 estético.
Las heurísticas más afectadas son H4 (consistencia) y H8 (diseño minimalista), con 7 y 8 hallazgos.

![Hallazgos por severidad](img/hallazgos-severidad.png)
