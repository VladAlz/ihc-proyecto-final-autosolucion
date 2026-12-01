# 8. Matriz de hallazgos y triangulación

Fuentes: **H** heurística · **RC** recorrido cognitivo · **PU** prueba con usuarios · **A** accesibilidad/responsive.
Regla: un hallazgo se **confirma** cuando lo detectan al menos dos fuentes independientes.

| ID | Problema | Tareas afectadas | Fuentes | Participantes afectados (v1) | Severidad | Decisión |
|---|---|---|---|---|---|---|
| F-01 | Botón «Agregar»/«Actualizar» estirado al 100 % (~805 px) y buscador de ~133 px de alto que empujan las tablas bajo el pliegue. | T4, T5, T6, T7 | H, RC, PU | 1/3 | 4 | Confirmado |
| F-02 | Doble flecha superpuesta (nativa + personalizada) que además estira cada selector. | T2, T5, T7, T8 | H, PU | 1/3 | 3 | Confirmado |
| F-03 | Con «Sin orden seleccionada» no hay guía ni enlace a Agenda, mientras las 7 pestañas siguen activas con campos deshabilitados. | T7 | H, RC, PU | 2/3 | 3 | Confirmado |
| F-04 | Modales largos sin cabecera/pie fijos: al validar, «Guardar» y «Cancelar» salen de la pantalla. | T5, T6 | H, RC, PU | 2/3 | 3 | Confirmado |
| F-05 | Grilla de 2 columnas para 3 KPI: «Órdenes activas» queda huérfana. | T2 | H, PU | 1/3 | 2 | Confirmado |
| F-06 | «Limpiar filtros» es solo un icono de borrador, sin texto y aislado en su propia fila. | T2, T4, T5, T6 | H, RC, PU | 1/3 | 3 | Confirmado |
| F-07 | Logo JPG con recuadro blanco sobre fondo oscuro e «Instalar aplicación» con bajo contraste. | T1 | H, A | 0/3 | 3 | Confirmado |
| F-08 | «Salir» cierra la sesión al instante, sin confirmación; arriesga pérdida de datos y bloqueo 409. | T1, T8 | H, RC, PU | 1/3 | 3 | Confirmado |
| F-09 | Los campos obligatorios no se indican antes de enviar. | T1, T4, T5, T6 | H, RC, PU, A | 2/3 | 2 | Confirmado |
| F-10 | Fechas como texto «dd/mm/aaaa» en lugar de selector de calendario. | T2, T6 | H, PU | 2/3 | 2 | Confirmado |
| F-11 | El selector «Ir a etapa» duplica las 7 pestañas y no muestra progreso. | T7 | H, RC, PU | 1/3 | 2 | Confirmado |
| F-12 | El menú dice «Usuarios» pero la vista es «Mi cuenta»; /reportes se titula «Sistema mecánico»; «Rol» readonly parece deshabilitado. | T3, T8 | H, RC, PU | 2/3 | 2 | Confirmado |
| F-13 | Tabla de 13 columnas oculta «Acciones»; sin paginación ni contador; «Editar/Eliminar» apilados. | T4, T5 | H, RC, PU | 2/3 | 3 | Confirmado |
| F-14 | En móvil la tabla recorta «Celular» y oculta «Dirección» sin aviso de desplazamiento. | T2 | H, A | 0/3 | 3 | Confirmado |
| F-15 | Barra gris de ancho completo con un «0» sin etiqueta. | T8 | H, RC, PU | 1/3 | 2 | Confirmado |
| F-16 | Los estados vacíos dicen «con esos filtros» aunque no hay filtros activos. | T8 | H | 0/3 | 2 | Probable (solo inspección) |
| F-17 | 4 KPI apilados que muestran «Clientes: 0» y «Vehículos: 0» frente a 36 y 38 reales, sin explicar que cuentan solo expedientes cerrados. | T8 | H, RC, PU | 1/3 | 3 | Confirmado |
| F-18 | Opción duplicada «Coupé»/«Cupé»; «Guardar» deshabilitado sin aviso mientras carga. | T5, T6 | H, RC, PU | 2/3 | 2 | Confirmado |
| F-19 | Zoom inicial de 85 %, cabecera partida en 2 filas, &lt;title&gt; fijo, saltos de encabezado y faltas de tilde. | T3 | H, A, PU | 1/3 | 1 | Confirmado |
| F-20 | Sin «¿Olvidaste tu contraseña?» y sin ayuda para términos técnicos (Modelo Gemini, DTC, Asegurado/Particular). | T1, T8 | H, RC, PU | 2/3 | 2 | Confirmado |

**Resultado:** 19 de 20 hallazgos quedan confirmados por triangulación; F-16 solo aparece en la inspección
(el estado vacío de /ia no se alcanzó con filtros durante las sesiones) y se mantiene como probable.

## Relación con las métricas
- Las 10 sesiones sin éxito sin ayuda (7 con ayuda y 3 fracasos) se explican por 10 hallazgos, todos confirmados: F-03, F-04, F-08, F-09, F-11, F-12, F-13, F-18, F-19, F-20.
- Los 2 fracasos de T7 coinciden con F-03 (estado vacío sin guía) y el de T5 con F-13 + F-04.
