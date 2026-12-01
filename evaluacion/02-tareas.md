# 2. Tareas de la evaluación

Ocho tareas que cubren los diez módulos del sistema. Cada tarea tiene un estado inicial controlado, un criterio de
éxito observable, un tiempo objetivo (lo que tarda un usuario que conoce el flujo) y un tiempo máximo (a partir del
cual se registra fracaso si no hay ayuda).

| Tarea | Nombre | Escenario (se lee al participante) | Estado inicial | Criterio de éxito | Objetivo | Máximo | Pasos óptimos | Ruta | Capturas |
|---|---|---|---|---|---|---|---|---|---|
| T1 | Iniciar sesión y recuperarse de errores | Eres el mecánico del turno. Ingresa al sistema con la cuenta asignada; si el sistema muestra un error, resuélvelo. | Navegador en /login, sesión cerrada en todos los dispositivos. | Llega a «Inicio» con la sesión iniciada. | 30 s | 60 s | 3 | `/login` | 01–06 |
| T2 | Consultar indicadores y filtrar en Inicio | Revisa cuántas órdenes están activas hoy y busca al cliente «Ana Torres» en el detalle; luego deja la tabla como estaba. | Sesión iniciada en /inicio, sin filtros. | Dice el número de órdenes activas, encuentra al cliente y limpia los filtros. | 45 s | 90 s | 2 | `/inicio` | 07–15 |
| T3 | Navegar y revisar sus datos de cuenta | Comprueba que tu número de celular registrado sea correcto y cambia la escala de pantalla a 100 %. | Sesión iniciada en /inicio, menú cerrado. | Abre su cuenta, ve el celular y la escala queda en 100 %. | 60 s | 120 s | 3 | `/usuarios` | 10–12, 16–18 |
| T4 | Buscar y registrar un cliente | Busca si el cliente con cédula 1700000099 existe; si no existe, regístralo con nombre y celular. | Sesión iniciada en /clientes, cliente inexistente. | El nuevo cliente aparece en la lista sin errores de validación. | 75 s | 120 s | 3 | `/clientes` | 18–22 |
| T5 | Filtrar y registrar un vehículo | Encuentra las camionetas Toyota registradas y luego registra la camioneta ABC-1099 del cliente anterior. | Sesión iniciada en /vehiculos, sin filtros. | Filtra correctamente y el vehículo queda guardado. | 100 s | 180 s | 3 | `/vehiculos` | 23–25 |
| T6 | Agendar una cita | Agenda una cita para mañana a las 10:00 para la camioneta ABC-1099 por mantenimiento. | Sesión iniciada en /citas, sin citas para mañana. | La cita aparece en la agenda con fecha y hora correctas. | 90 s | 150 s | 3 | `/citas` | 26–28 |
| T7 | Iniciar la atención de una orden | El cliente llegó con su camioneta: inicia la recepción del vehículo en Órdenes de servicio y revisa en qué fase va. | Sesión iniciada en /servicios, ninguna orden seleccionada. | Llega a la etapa 1 (Recepción) de la orden y la ve en Seguimiento. | 90 s | 180 s | 2 | `/servicios · /seguimiento-servicios` | 29–36 |
| T8 | Consultar IA, pagos e historial y salir | Revisa si hay diagnósticos de IA sin concluir, cuánto dinero se recibió este mes y cuántos clientes tienen historial; luego cierra sesión. | Sesión iniciada en /inicio. | Responde las tres preguntas correctamente y cierra la sesión de forma segura. | 90 s | 150 s | 4 | `/ia · /reportes · /historial-completo` | 37–41 |

## Matriz de recorrido por tareas (inspección sobre el sistema real)
Ejecutada por el equipo evaluador con la cuenta asignada, contando pasos óptimos frente a observados.

| Tarea | Pasos óptimos / observados | Resultado | Fricción detectada | Carga cognitiva |
|---|---|---|---|---|
| T1 | 3 / 3–5 | Éxito con fricción | Sin «¿Olvidaste tu contraseña?»; logo JPG y bajo contraste en modo oscuro; bloqueo 409 obliga a esperar hasta 60 s. | Baja-media |
| T2 | 2 / 3 | Éxito con fricción | «Órdenes activas» huérfana; borrador sin texto; fechas en texto; doble flecha; recorte en móvil. | Media |
| T3 | 3 / 4–5 | Éxito con fricción | Zoom inicial 85 %; «Opciones de pantalla» persiste entre rutas; «Usuarios» muestra «Mi cuenta». | Media |
| T4 | 3 / 4 | Éxito con fricción | Botón de 805 px y buscador de 133 px; obligatorios sin asterisco; acciones apiladas. | Media |
| T5 | 3 / 5 | Éxito con fricción | 13 columnas ocultan «Acciones»; sin paginación; «Guardar» sale de vista al validar; «Coupé»/«Cupé». | Alta |
| T6 | 3 / 4 | Éxito con fricción | «Guardar» deshabilitado sin aviso; fecha en texto; «cedula» sin tilde. | Media |
| T7 | 2 / bloqueado | Bloqueo parcial | Sin orden seleccionada no hay guía; 7 pestañas activas con campos deshabilitados; «Ir a etapa» duplicado. | Alta |
| T8 | 4 / 5 | Éxito con fricción | «0» suelto en /ia; «Clientes: 0» en historial; «Salir» sin confirmación. | Media-alta |

Las capturas se encuentran en [`evidencias/antes/`](../evidencias/antes/) con el número indicado.
